# TokenFlux Request Lifecycle & Resilience Guide

A plain-English walkthrough of the core mechanisms shown in the TokenFlux system architecture and request state graph.

![TokenFlux System Architecture](./images/tokenflux-architecture.jpg)

![TokenFlux Request Lifecycle & Failover State Graph](./images/tokenflux-state-graph.jpg)

---

## 1. Atomic Edge Quotas with Redis/Valkey Lua

**Lua** is a lightweight scripting language embedded directly inside Redis and Amazon ElastiCache Valkey.

* **The problem without Lua:** If the Go gateway ran separate `GET tokens_left`, checked the balance in Go, and then sent `DECRBY` to Redis, two concurrent requests from the same **Tenant** could both read `"100 left"` at the same microsecond and both pass (a check-then-act race condition), while paying multiple network round trips.
* **With Lua:** TokenFlux sends a single Lua script to Redis/Valkey. Redis executes the entire script **single-threaded and atomically** as one indivisible step in a single network trip: check RPM, check estimated prompt-token TPM, deduct, and return allow or deny (`429`).

---

## 2. Tenant-Isolated Semantic Cache

TokenFlux checks both exact and **meaning-similar** questions, strictly isolated to each **Tenant**, **Routing Tier**, and `data_residency` scope (see [ADR-0002](./adr/0002-local-embedder-and-scoped-cache.md)).

1. **Example Hit:** Suppose **Tenant A** asks *"How do I restart a Kubernetes pod?"* The local TEI embedder (`all-MiniLM-L6-v2`) converts the normalized messages into a 384-dimensional vector and stores the vector + response tagged to **Tenant A**. Next, **Tenant A** asks *"What's the command to restart a pod in k8s?"* Vector search queries **only Tenant A's** namespace; because cosine similarity exceeds `0.92`, TokenFlux returns a **Cache Hit** immediately (`$0` LLM cost, ~10ms response).
2. **Tenant Isolation:** If **Tenant B** asks the exact same question, vector search queries **only Tenant B's** namespace and gets a **Cache Miss**. Tenant B can never see Tenant A's cached prompts or answers, preventing cross-tenant data leaks and cache poisoning.
3. **Bypass Rules:** If `X-Cache-Bypass: true` is set, `temperature > 0.2` (non-deterministic output requested), or `tools`/`functions` are attached, TokenFlux skips the **Semantic Cache** completely.

---

## 3. Circuit Breaker State Machine (`5x 5xx/Timeout -> 30s Open -> Half-Open`)

Each **Backend** (such as `vLLM`) has a Circuit Breaker (`CB`) that stops TokenFlux from wasting latency hammering a failing server:

1. **Closed (Normal):** Requests dispatch to the **Backend** normally.
2. **`5x 5xx/Timeout`:** If `vLLM` fails **5 consecutive times** with a server error (`5xx`), connection failure, or `1500ms` TTFT deadline expiration:
3. **`-> 30s Open`:** The breaker trips **Open for 30 seconds**. While open, TokenFlux does not wait `1500ms` per request trying `vLLM` — it skips `vLLM` in `0ms` and sends eligible traffic straight to Amazon Bedrock.
4. **`-> Half-Open`:** After 30 seconds, the breaker moves to **Half-Open** and permits a small probe (1–3 requests) to hit `vLLM`:
   - If the probe succeeds → the breaker resets to **Closed** and normal traffic resumes.
   - If the probe fails → the breaker snaps back to **Open** for another 30 seconds.

> [!NOTE]
> A `429` ("Too Many Requests" / busy) response triggers immediate **Failover** for that request **without** tripping the 30-second global circuit breaker.

---

## 4. Dual Role of `5a. Dispatch Primary (vLLM)` and `5b. Dispatch Bedrock`

Amazon Bedrock (`5b`) serves **two distinct roles** in the request graph:

1. **Direct Route for Complex / Cloud Traffic:** When Step 4 (`Complexity & Policy Router`) evaluates a complex prompt, tool-heavy payload, or cloud-pinned **Routing Tier** (`reasoning`), the request routes **directly from Step 4 to `5b`**, bypassing `vLLM` altogether.
2. **Failover Target for Simple / Local Traffic:** When Step 4 selects `5a` (`vLLM` — low cost, low latency), `5b` (`Bedrock`) acts as the backup target if `vLLM` fails inside the **Pre-TTFT Boundary** — **unless** the **Tenant**'s **Policy** specifies `data_residency: local_only`, in which case cloud dispatch is forbidden and TokenFlux returns `503 Service Unavailable`.

---

## 5. Pre-TTFT Failover (`429 / 5xx / 1500ms Timeout / Open CB -> Cancel Primary Ctx -> Failover`)

This transition captures the **4 triggers** on `vLLM` (`5a`) and the **2 cleanup/recovery steps** before switching to `Bedrock` (`5b`):

* **Four Failover Triggers (before the first token is sent):**
  1. **`429`:** `vLLM` is overloaded and throttled the request.
  2. **`5xx`:** `vLLM` crashed or returned an upstream server error.
  3. **`1500ms Timeout`:** `vLLM` accepted the connection or stalled without emitting a first non-empty token before the **Pre-TTFT Boundary** deadline expired.
  4. **`Open CB`:** `vLLM`'s circuit breaker is already Open from prior failures.
* **`-> Cancel Primary Ctx`:** Go cancels `vLLM`'s `context.Context`, immediately closing the upstream HTTP request so `vLLM` stops burning GPU compute on an abandoned generation and TokenFlux leaks zero goroutines.
* **`-> Failover`:** Because TokenFlux withholds HTTP `200 OK` headers until the first token arrives (see [ADR-0001](./adr/0001-pre-ttft-failover-boundary.md)), the caller has not received partial output yet. TokenFlux transparently re-dispatches the request to `5b` (`Bedrock`), sets `X-TokenFlux-Failover: true`, and returns a clean response with zero visible error.
