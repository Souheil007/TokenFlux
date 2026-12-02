# System Design Interview Review & Whiteboard Critique

Notes from stress-testing an initial whiteboard sketch for **TokenFlux** against common senior/staff system design interview follow-ups.

---

## 1. Original Whiteboard Sketch

![Original Whiteboard Sketch](./images/whiteboard-sketch.png)

### What Already Worked Well

- **Multi-tenant ingress (`Tenant A, B, C`):** Established isolation boundaries (per-tenant quotas and cache namespacing) from the start.
- **`200 OK when TTFT < 1500` + Failover:** Captured the hardest detail of LLM gateway design—withholding HTTP `200 OK` headers until the first non-empty token arrives so pre-TTFT failures do not leak broken streams or splice two models together.
- **Cache + heterogeneous primary/backup servers:** Clearly separated fast local `vLLM` from managed cloud `Amazon Bedrock`.

---

## 2. Four Interviewer Challenges & Fixes

### Challenge 1: `websocket` Contradicts `200 OK` (Use **HTTP + SSE**)

- **The Trap:** Drawing `websocket` at the bottom while labeling `200 ok when we get TTFT < 1500` above creates a protocol contradiction.
- **Fix:** Replace `websocket` with **HTTP + SSE (`text/event-stream`)**.

### Challenge 2: `Workers (queue)` Shouldn't Sit on the Hot Path & `Cache` Lives in the Gateway

- **The Trap:** Putting a `Workers / queue` box in front of inference implies head-of-line queuing, and grouping `Cache` inside the same box as `vLLM` + `Bedrock` makes it look like the model servers own the cache.
- **Fix:** Replace `Workers / queue` with the **Stateless Go Gateway (1 goroutine per request)**, and move **Lua Quota Limiter**, **Semantic Cache (TEI + Redis/Valkey)**, and **Router** into the Gateway tier _before_ `vLLM` and `Bedrock`.

### Challenge 3: Missing the Direct `Complexity & Policy Router` Path to Bedrock

- **The Trap:** Only reaching `Bedrock` via failover from `vLLM` implies every heavy prompt wastes time hitting `vLLM` first, and leaves `data_residency: local_only` unaddressed.
- **Fix:** Add a deterministic **Complexity & Policy Router** inside the Gateway with two paths:
  - **Simple + Local OK** → `vLLM` (fails over to `Bedrock` _only_ if Policy permits; returns `503` under `data_residency: local_only`).
  - **Complex / Overflow / Cloud Tier** → **directly to `Bedrock`**.

### Challenge 4: Missing Circuit Breakers, Post-TTFT Drops, and Disconnect Cancellation

When claiming _"200 OK when TTFT < 1500ms"_, interviewers immediately ask three follow-ups:

1. **"What if `vLLM` is completely down — do you waste 1500ms per user?"** → **Circuit Breaker (`CB`)**: `5x 5xx/Timeout -> 30s Open -> Half-Open` skips dead `vLLM` in `0ms`.
2. **"What if it drops _after_ token #10?"** → **Post-TTFT Locked Stream**: emit a structured OpenAI-style SSE error JSON + `[DONE]` and close cleanly (never splice two models).
3. **"What if the user closes their browser mid-stream?"** → **Context Leak Guard**: propagate `req.Context().Done()` to cancel upstream generation immediately with zero leaked goroutines.

---

## 3. Follow-Up Q&A on the Challenges

### Q1: Why won't WebSocket work here? Can a WebSocket not send an HTTP event, or is the problem that WebSockets do not wait?

It is **not** that WebSockets cannot wait or cannot stream tokens (for example, OpenAI's Realtime voice API uses WebSockets). The issue is what happens to **HTTP semantics, load balancing, and OpenAI compatibility**:

1. **HTTP status codes end at `101 Switching Protocols`:**
   - A WebSocket connection starts with `Upgrade: websocket`, and the server immediately responds **`101 Switching Protocols`** at connect time—before any prompt is sent.
   - Once upgraded to raw WebSocket frames, HTTP is over: you **cannot** send per-request HTTP `200 OK`, `429 Too Many Requests` (`Retry-After`), `400`, or `503` status codes. Every error has to be wrapped inside custom JSON frame envelopes.
   - With **HTTP + SSE (`POST /v1/chat/completions`)**, every prompt has its own HTTP response: TokenFlux holds headers until the **Pre-TTFT Boundary**, returns real HTTP `429`/`503` on failure, or flushes `HTTP 200 OK` (`Content-Type: text/event-stream`) once the first token arrives.
2. **Unidirectional workload vs. full-duplex overhead:**
   - Chat completion is strictly **1 request in → N tokens out**. Full-duplex WebSockets add ping/pong heartbeats, reconnect state, and request-ID multiplexing complexity without benefit (WebSockets shine for bidirectional audio/voice, not chat completions).
3. **Drop-in OpenAI SDK compatibility & stateless L7 load balancing:**
   - OpenAI SDKs, `curl`, and `k6` expect `POST /v1/chat/completions` over HTTP JSON or HTTP SSE.
   - WebSockets pin long-lived stateful TCP connections to single pods during scaling or rolling deploys, whereas HTTP + SSE lets ALB/Kubernetes balance each request across any healthy pod.

> **Interview one-liner:** _"WebSockets are built for bidirectional realtime streams like voice, whereas LLM chat generation is unidirectional. HTTP + SSE preserves per-request HTTP status codes (`200`/`429`/`503`) at the pre-TTFT boundary, stateless L7 load balancing, and drop-in OpenAI SDK compatibility."_

---

### Q2: So Go goroutines allow us to handle concurrent users without a `Workers / queue` pool?

**Yes.** In Go, `net/http` automatically spawns **1 lightweight goroutine per incoming HTTP request**, allowing hundreds or thousands of users to hold open SSE streams concurrently:

1. **Tiny memory footprint (~2 KB per goroutine):** Holding 200–1,000 open SSE connections takes only a few megabytes of RAM (compared to ~1–2 MB per OS thread).
2. **I/O-bound multiplexing:** An LLM gateway spends ~99% of its time waiting on network I/O (Redis, TEI, vLLM, or Bedrock). While a goroutine waits for the next token chunk, Go's runtime netpoller parks it off the OS thread at near-zero CPU cost.
3. **Why an ingress `Workers / queue` hurts TTFT:** A fixed worker pool + queue causes **head-of-line blocking**—if 20 streams take 10 seconds each, User #21 asking a cached question gets stuck waiting in the queue instead of receiving a **10ms Semantic Cache hit**.
4. **How backpressure works without an ingress queue:**
   - **Per-Tenant Edge Quotas (`429`)** via atomic Redis/Valkey Lua (`< 1ms`).
   - **Pre-TTFT Failover + Circuit Breakers** spill load/faults off local `vLLM` onto `Amazon Bedrock`.
   - **Bounded upstream HTTP pools + `req.Context().Done()`** cap connections and terminate abandoned streams immediately.
   - **Where a queue _does_ belong:** An out-of-band **bounded buffered Go channel** behind the request path for **non-blocking async `slog` JSON audit logs** to `stdout` (CloudWatch).

> **Interview one-liner:** _"We avoid a worker queue on the synchronous SSE path because head-of-line blocking destroys TTFT and stalls cache hits; Go's `net/http` gives each request a ~2 KB goroutine multiplexed over non-blocking I/O, while Redis Lua quotas, circuit breakers, and Bedrock failover handle backpressure."_

---

## 4. Target Reference Diagrams

For the corrected production architecture and state transitions, see:

- [TokenFlux System Design & SSE Blueprint](./images/tokenflux-system-design.jpg)
- [TokenFlux Request Lifecycle & Failover State Graph](./images/tokenflux-state-graph.jpg)
- [Request Lifecycle & Resilience Guide](./REQUEST_LIFECYCLE.md)
