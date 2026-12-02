# Use a Local 384-Dim TEI Embedder and Tenant-Scoped Semantic Cache

TokenFlux runs HuggingFace Text Embeddings Inference (`all-MiniLM-L6-v2`, 384 dimensions) as a local sidecar rather than calling a remote embedding API, and namespaces every vector index query by `Tenant`, `Routing Tier`, and `data_residency` scope (bypassed when `X-Cache-Bypass: true`, `temperature > 0.2`, or `tools` are present).

## Considered Options

- **Remote embedding API (OpenAI / Bedrock Titan Embeddings)**: Rejected because every cache miss would pay external network RTT and per-request embedding spend on the critical path.
- **Global cross-tenant cache**: Rejected because prompts and responses could leak across **Tenants** or violate `local_only` **Policies**.

## Consequences

- Switching embedding models later requires rebuilding the Redis/Valkey HNSW vector index because vector dimensionality (`384`) is baked into the index schema.
- If the local embedder or Redis/Valkey cache is unreachable, requests fail open to inference rather than blocking callers.
