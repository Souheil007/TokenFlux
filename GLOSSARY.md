# TokenFlux

An OpenAI-compatible AI traffic controller that routes, caches, rate-limits, and fails over inference requests across local and cloud **Backends**.

## Language

**Tenant**:
An API consumer organization that owns API keys, a **Policy**, and **Quota** budgets.
_Avoid_: Client, customer, account

**Policy**:
Per-**Tenant** routing constraints (`prefer_local`, `max_latency_ms`, `data_residency`) that govern **Backend** selection and **Failover** eligibility.
_Avoid_: Rule, config, profile

**Quota**:
Atomic per-**Tenant** rate and volume budgets (requests per minute and tokens per minute) enforced before inference execution.
_Avoid_: Limit, cap, allowance

**Provider**:
The upstream adapter family (`vllm` or `bedrock`) responsible for translating between TokenFlux's normalized request/stream contract and a model serving protocol.
_Avoid_: Driver, client, connector

**Backend**:
A concrete configured inference endpoint and model target handled by a **Provider**, serving as the unit of circuit breaking and **Failover**.
_Avoid_: Upstream, target, node

**Routing Tier**:
A logical model alias (such as `auto`, `fast`, or `reasoning`) requested by a **Tenant** and resolved to an ordered set of **Backends**.
_Avoid_: Model name, lane, pool

**Pre-TTFT Boundary**:
The point before HTTP `200 OK` headers and the first non-empty response token are flushed to the caller, inside which **Failover** to another **Backend** is permitted.
_Avoid_: Retry window, warm-up phase

**Failover**:
Automatic cancellation of a primary **Backend** inside the **Pre-TTFT Boundary** and re-dispatch to an eligible fallback **Backend** permitted by the **Tenant**'s **Policy**.
_Avoid_: Fallback, retry, reroute

**Semantic Cache**:
A **Tenant**- and **Routing Tier**-isolated vector index storing normalized prompt embeddings and responses, bypassed for high-temperature, tool-calling, or `X-Cache-Bypass` requests.
_Avoid_: Prompt cache, KV cache, response store
