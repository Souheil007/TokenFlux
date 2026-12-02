# Optimistic TPM Quota Accounting and Fail-Open Control Dependencies

TokenFlux checks RPM and debits estimated prompt tokens atomically via a Redis/Valkey Lua token-bucket script before dispatch, then debits actual `completion_tokens` asynchronously after the response finishes; if Redis/Valkey is unreachable, both the **Semantic Cache** and **Quota** limiter fail open with error telemetry rather than rejecting traffic with `503`.

## Considered Options

- **Pessimistic `max_tokens` reservation with post-response refund**: Rejected because callers frequently omit `max_tokens` or pass large upper bounds (e.g., `4096`), causing false `429` rejections under normal concurrency.
- **Fail-closed rate limiting on Redis outage**: Rejected because a transient cache/state blip should not take down inference availability across all **Tenants**.

## Consequences

- Under extreme concurrency at a **Tenant**'s exact TPM ceiling, in-flight completions can momentarily overshoot the minute budget by the completion tokens of already-admitted requests before the post-response debit settles.
