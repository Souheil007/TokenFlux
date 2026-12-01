# TokenFlux — Project Scope Document

## 1. Executive Summary

**TokenFlux** is a high-concurrency, OpenAI-compatible AI traffic controller (LLM gateway) written in Go (`1.23+`) that sits between client applications and heterogeneous model backends: self-hosted **vLLM** for low-cost/low-latency local inference and **Amazon Bedrock** (`Converse` / `ConverseStream`) for high-complexity reasoning and overflow capacity.

Its core purpose is threefold:

1. **Reduce inference spend** by serving repeated or semantically similar prompts from a tenant-isolated vector cache and routing simple requests to local models.
2. **Minimize tail latency** using a lightweight Go data plane, a local embedding sidecar, and strict Time-To-First-Token (TTFT) budgets.
3. **Eliminate user-facing errors** during provider slowdowns, `429` throttling, or `5xx` outages through per-backend circuit breakers and seamless pre-TTFT failover.

---

## 2. Goals & Success Criteria

### Engineering & Product Goals

- Expose a drop-in OpenAI-compatible `POST /v1/chat/completions` endpoint supporting both JSON (`stream: false`) and Server-Sent Events (`stream: true`).
- Enforce atomic, per-tenant RPM/TPM budgets at the edge using Redis/Valkey Lua scripts.
- Deliver low-latency semantic caching without remote embedding API calls on the critical path.
- Route deterministically using tenant policies and fast prompt-complexity heuristics.
- Guarantee zero goroutine or upstream-generation leaks when clients disconnect mid-stream.
- Ship reproducible local (`docker-compose.yml`, `kind` + Helm) and ephemeral AWS (`Terraform`) environments.

### Portfolio & Benchmark Targets (Definition of Done)

The MVP is complete when all of the following are measured, captured, and documented in `README.md` and `docs/DECISIONS.md`:

- **Proxy Overhead:** `< 10ms` (targeting `< 5ms`) added to TTFT at `200` concurrent SSE streams in `k6`.
- **Cache Performance:** Measurable latency and cost-per-10k-requests reduction comparing cache-hit vs. cache-miss workloads.
- **Failover Reliability:** `0` dropped requests during simulated upstream `429`/timeout faults prior to first token emission.
- **Observability Proof:** Exported Grafana dashboard JSON + screenshots captured from ephemeral AWS ECS Fargate runs before running `terraform destroy`.
- **Kubernetes Readiness:** Validated Helm chart in `deploy/k8s/` tested locally via `kind` (Deployment, Service, HPA, liveness/readiness probes).

---

## 3. Scope Boundaries (In-Scope vs. Out-of-Scope)

### In Scope (v1 MVP)

- **API Surface:** `POST /v1/chat/completions` (JSON + SSE streaming), `/healthz` / `/readyz` probes, and Prometheus `/metrics`.
- **Auth & Rate Limiting:** API key / tenant ID validation middleware; atomic per-tenant RPM and TPM token-bucket enforcement in Redis/Valkey via Lua; `trace_id` propagation.
- **Semantic Caching:** Normalized prompt embedding via local `all-MiniLM-L6-v2` sidecar (HuggingFace TEI or ONNX), tenant-namespaced vector similarity lookup (e.g., cosine similarity `> 0.92`), TTL management, and `X-Cache-Bypass: true` override.
- **Routing & Resilience:** Policy evaluation (`prefer_local`, `max_latency_ms`, `data_residency`), deterministic complexity heuristic (token count + lightweight classifier), exponential backoff with jitter, per-provider circuit breakers, strict pre-TTFT timeout (e.g., `1500ms`) failover from vLLM to Bedrock, and clean SSE error termination on mid-stream drops.
- **Providers & Mock Tooling:** vLLM OpenAI-compatible adapter, AWS SDK for Go v2 Bedrock `Converse`/`ConverseStream` adapter, and a configurable Go `mock-upstream` server for fault injection (`429`, `5xx`, artificial TTFT/stream latency).
- **Telemetry & Audit:** Prometheus metrics (TTFT, TPOT, p95 latency, cache hit rate, fallbacks, `$/1k` requests), OpenTelemetry spans, and a non-blocking buffered Go channel writing structured JSON (`slog`) non-PII audit logs to `stdout`.
- **Infrastructure & Load Testing:** Multi-stage Docker builds (`distroless`/`scratch`), `docker-compose.yml` local stack, `k6` load test suite, Helm chart (`deploy/k8s/`), and ephemeral Terraform modules (`infra/terraform/`).

### Out of Scope (v1 Non-Goals)

To prevent scope creep and surprise cloud bills, the following are explicitly excluded from v1:

- **Mid-stream model splicing:** Once HTTP `200 OK` and the first SSE token are flushed, TokenFlux will **not** attempt to resume or splice generation onto a second model; it emits a structured SSE error event and closes cleanly.
- **Broad OpenAI endpoint parity:** No `/v1/embeddings`, `/v1/images`, `/v1/audio`, or Assistants/Batch APIs exposed to external clients in v1.
- **SQS / Kafka audit pipelines:** Audit logging uses async `slog` to `stdout` (ingested natively by CloudWatch on ECS Fargate) rather than adding message broker infrastructure.
- **Remote embedding calls on cache path:** External embedding APIs are excluded from the hot path to avoid network latency on every cache miss.
- **Always-on cloud hosting:** AWS infrastructure is strictly ephemeral (`terraform apply` → benchmark → capture proof → `terraform destroy`).
- **Python control/data plane:** Go owns the entire proxy, routing, rate-limiting, streaming, and failover path; Python/ONNX is restricted strictly to the ML sidecar if needed.

---

## 4. System Architecture & Request Flow

```mermaid
flowchart LR
    C["Client App (/v1/chat/completions)"] --> M["Auth, Tenant Context & Lua RPM/TPM Limiter"]
    M -->|"Allowed + trace_id"| E{"X-Cache-Bypass?"}
    E -->|"false"| EMB["Local Embedder (all-MiniLM-L6-v2)"]
    EMB --> VEC["Redis/Valkey Vector Search (Tenant Namespace)"]
    VEC -->|"Hit (sim > 0.92)"| RES["Return / Stream Cached Response"]
    E -->|"true"| RTR["Complexity & Policy Router"]
    VEC -->|"Miss"| RTR
    RTR -->|"Simple + Local Policy OK"| VLLM["vLLM Adapter (Primary)"]
    RTR -->|"Complex / Overflow / Residency"| BED["Amazon Bedrock Adapter (Converse/Stream)"]
    VLLM -->|"Pre-TTFT Timeout / 429 / 5xx / Open CB"| BED
    VLLM -->|"First Token Emitted"| STREAM["Flush 200 OK + SSE Stream"]
    BED -->|"First Token Emitted"| STREAM
    M -.->|"Non-blocking Channel"| AUD["Async slog Audit Worker (stdout) + OTel/Prom"]
```

### Request Lifecycle Stages

1. **Auth, Tenant Context & Atomic Rate Limiting:**
   - Validates API key and resolves `tenant_id` and tenant policy.
   - Executes an atomic Redis/Valkey Lua token-bucket script checking both RPM and estimated TPM budgets.
   - Attaches a unique `trace_id` to context and response/audit metadata.
2. **Low-Latency Semantic Cache Lookup:**
   - Skipped if `X-Cache-Bypass: true` is present.
   - Normalizes the prompt and requests an embedding vector from the local `all-MiniLM-L6-v2` container.
   - Queries Redis/Valkey vector search scoped strictly to the tenant's namespace to prevent cross-tenant cache poisoning.
   - On similarity `> 0.92`, returns JSON or replays an SSE stream immediately.
3. **Complexity & Policy Router:**
   - Evaluates tenant rules (`prefer_local`, `max_latency_ms`, `data_residency`).
   - Runs a fast deterministic heuristic (prompt token count + lightweight complexity signals) to classify simple vs. complex workloads.
   - Routes simple workloads to vLLM and complex/overflow workloads to Amazon Bedrock.
4. **Resilient Execution & Pre-TTFT Failover:**
   - **Pre-TTFT Boundary:** Enforces a strict TTFT deadline (e.g., `1500ms`) and checks per-backend circuit breakers. If vLLM fails to connect, returns `429`/`5xx`, trips its breaker, or exceeds the TTFT budget before writing the first token, TokenFlux cancels the vLLM context and fails over to Bedrock.
   - **Mid-Stream Failures:** After `200 OK` and the first token are flushed, upstream drops emit a structured SSE error event and close the stream cleanly.
   - **Leak Prevention:** Propagates `req.Context().Done()` down to all upstream HTTP/SDK calls so client disconnects immediately cancel upstream generation and reclaim goroutines.
5. **Async Telemetry & Audit:**
   - Records Prometheus histograms/counters and OpenTelemetry trace spans.
   - Enqueues non-PII usage/routing events into a bounded, non-blocking Go channel drained by an async `slog` worker writing JSON to `stdout`.

---

## 5. Tech Stack

| Layer                          | Technology                                                                            | Role & Justification                                                                                                                              |
| :----------------------------- | :------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Control & Data Plane**       | Go `1.23+` (`net/http`, `http.Flusher`, `log/slog`)                                   | High-concurrency SSE streaming with minimal RAM, sub-5ms overhead, single static binary (~15MB distroless image).                                 |
| **Cloud AI Provider**          | `aws-sdk-go-v2` (Amazon Bedrock Runtime)                                              | `Converse` and `ConverseStream` APIs for unified managed model invocation.                                                                        |
| **Local AI & Embeddings**      | vLLM + `all-MiniLM-L6-v2` (TEI or ONNX)                                               | OpenAI-compatible local serving with continuous batching/prefix caching; local embedding sidecar eliminates external API latency on cache misses. |
| **State, Vector & Rate Limit** | `redis/redis-stack-server` (local) / ElastiCache Valkey (AWS)                         | Vector similarity search for semantic caching and atomic Lua token-bucket execution.                                                              |
| **Fault Simulation**           | Custom Go `mock-upstream`                                                             | Reproducible `429`, `5xx`, slow-TTFT, and mid-stream drop testing in CI/local Compose.                                                            |
| **Observability**              | OpenTelemetry, Prometheus, Grafana                                                    | Metrics (`TTFT`, `TPOT`, `p95`, cache hit rate, fallbacks, `$/1k` requests), distributed traces, and dashboards.                                  |
| **Load Testing**               | `k6`                                                                                  | Concurrent SSE streaming, burst traffic, cache hit vs. miss, and failover verification scripts.                                                   |
| **Infrastructure & Packaging** | Docker, Terraform, AWS (ECS Fargate, Secrets Manager, CloudWatch, IAM), Helm + `kind` | Reproducible local K8s validation and zero-waste ephemeral AWS benchmarking.                                                                      |

---

## 6. Phased Delivery Plan (3-Week MVP)

| Phase                                | Timeline              | Scope & Key Deliverables                                                                                                                                                                                              | Exit Criteria                                                                                                                                                              |
| :----------------------------------- | :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Phase 1: Core Proxy & Streaming**  | Week 1 (Days 1–4)     | Go HTTP server for `/v1/chat/completions` (JSON + SSE), `Provider` interface, vLLM + Bedrock `ConverseStream` adapters, `req.Context()` cancellation propagation, and Go `mock-upstream` in `docker-compose.yml`.     | Streaming and non-streaming requests pass end-to-end against `mock-upstream` and Bedrock; client disconnect cancels upstream calls with zero goroutine leaks.              |
| **Phase 2: Routing & Resilience**    | Week 1–2 (Days 5–7)   | Deterministic complexity/policy router, exponential backoff with jitter, per-provider circuit breakers, and strict pre-TTFT automatic failover from vLLM to Bedrock.                                                  | Simulated `429`/timeout faults in `mock-upstream` seamlessly fail over pre-TTFT to fallback with `0` dropped requests; mid-stream faults emit clean SSE error events.      |
| **Phase 3: Cache & Rate Limiting**   | Week 2 (Days 8–11)    | Tenant-isolated semantic cache (`redis/redis-stack-server` + local `all-MiniLM-L6-v2` embedder), `X-Cache-Bypass` header, TTL management, and atomic Redis Lua RPM/TPM token-bucket limiter.                          | Cache hits bypass upstream generation; `X-Cache-Bypass: true` forces fresh inference; tenant namespaces remain strictly isolated; rate limits enforce atomic RPM/TPM caps. |
| **Phase 4: Observability & k6**      | Week 2–3 (Days 12–15) | Prometheus `/metrics` (TTFT, TPOT, p95, cache hit rate, fallbacks, `$/1k` requests), OpenTelemetry spans, async `slog` audit worker, exported Grafana dashboard JSON, and `k6` test suite.                            | `k6` benchmarks run cleanly across cache vs. no-cache, direct vs. gateway, and 200-VU burst SSE traffic; Grafana renders all core SLIs.                                    |
| **Phase 5: Ephemeral AWS IaC & K8s** | Week 3 (Days 16–21)   | Terraform modules (ECS Fargate, VPC, ElastiCache Valkey with vector search, Secrets Manager, CloudWatch, least-privilege IAM), Helm chart in `deploy/k8s/` validated on `kind`, `docs/DECISIONS.md`, and `README.md`. | `terraform apply` → `k6` benchmarks → Grafana evidence captured → `terraform destroy` verified clean; Helm chart deploys and passes probes on `kind`.                      |

---

## 7. Planned Repository Structure

```text
tokenflux/
├── cmd/gateway/             # Entrypoint, config loading, graceful shutdown
├── internal/
│   ├── proxy/               # OpenAI-compatible HTTP + SSE streaming handler
│   ├── router/              # Complexity heuristic, policy rules, pre-TTFT failover
│   ├── provider/            # vLLM adapter, Bedrock ConverseStream adapter, circuit breaker
│   ├── cache/               # Semantic cache, local embedder client, Redis/Valkey client
│   ├── ratelimit/           # Atomic Redis Lua token-bucket limiter
│   └── telemetry/           # Prometheus metrics, OTel tracing, async slog audit worker
├── mock-upstream/           # Lightweight Go mock LLM server (configurable latency & 429s)
├── infra/terraform/         # ECS Fargate, VPC, IAM, Secrets Manager, ElastiCache, CloudWatch
├── deploy/k8s/              # Helm chart (Deployment, Service, HPA, health probes)
├── benchmarks/k6/           # Streaming & burst load test scripts + captured results
├── docs/DECISIONS.md        # Architecture trade-offs, failure modes, and cost math
├── docker-compose.yml       # Gateway + mock/vLLM + redis-stack + embedder + Prometheus/Grafana
├── PROJECT_SCOPE.md         # Master scope, boundaries, milestones, and acceptance criteria
└── README.md                # Architecture diagram + k6 benchmark table
```

---

## 8. Key Architecture & Failure-Mode Decisions (`docs/DECISIONS.md`)

The following design trade-offs are core deliverables and must be documented with concrete rationale and failure-mode analysis:

1. **Why failover only happens pre-TTFT:** Prevents incoherent multi-model output splicing after `200 OK` and initial tokens have been flushed to the client.
2. **How SSE goroutine leaks are prevented:** Strict `req.Context().Done()` propagation and clean upstream body/stream termination on client disconnect.
3. **How tenant namespaces prevent cache poisoning:** Enforced tenant-ID key/index isolation in Redis/Valkey vector queries so Tenant A's cached responses can never leak to Tenant B.
4. **Why a local embedder beats a remote embedding API:** Eliminates variable external network RTT and per-request embedding spend on every cache miss.
5. **Why async `slog` to `stdout` replaces SQS in v1:** Eliminates queue infrastructure complexity while preserving non-blocking request latency and native CloudWatch ingestion on ECS Fargate.

---

## 9. Assumptions, Constraints & Risks

| Risk / Constraint                             | Impact                                                                               | Mitigation in Scope                                                                                                                                      |
| :-------------------------------------------- | :----------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cloud spend overrun**                       | Unexpected ElastiCache / Fargate / Bedrock bills.                                    | Ephemeral AWS workflow (`terraform apply` → test → `terraform destroy` same session); budget alerts; `mock-upstream` for day-to-day dev.                 |
| **Local GPU availability for vLLM**           | Developer machine may lack GPU/VRAM to run full vLLM models locally.                 | `docker-compose.yml` uses `mock-upstream` as the drop-in OpenAI-compatible local backend for fault/latency testing, with vLLM configurable via base URL. |
| **Redis Stack vs. ElastiCache Valkey parity** | Vector search syntax or module differences between local Redis Stack and AWS Valkey. | Abstract vector index creation and KNN query behind `internal/cache` interfaces and verify schema compatibility early in Phase 3 / Phase 5.              |
| **Scope creep into non-gateway features**     | Delayed MVP (e.g., building a web UI, RAG pipeline, or multi-provider sprawl).       | Strict adherence to `/v1/chat/completions` + vLLM + Bedrock + the 5-phase 3-week schedule.                                                               |
