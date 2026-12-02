# Defer HTTP 200 OK and Lock Failover at the Pre-TTFT Boundary

TokenFlux withholds HTTP `200 OK` headers and response flushing until the chosen Backend emits its first non-empty response token (or full JSON payload for `stream: false`). Before that Pre-TTFT Boundary, connection errors, `429`/`5xx` responses, or TTFT deadline expirations cancel the primary Backend context and fail over cleanly to a fallback Backend; once the first token is flushed, mid-stream failures emit a structured SSE error event and terminate without switching Backends.

## Considered Options

- **Flush `200 OK` on upstream headers, splice fallback on failure**: Rejected because partial tokens from a primary model cannot be cleanly continued by a second model with different tokenization, style, or latency, producing corrupted outputs.
- **Buffer the entire response before replying**: Rejected because it destroys streaming TTFT and breaks SSE interactivity.

## Consequences

- Clients experience slightly delayed response headers up to the TTFT timeout when a primary Backend stalls silently, in exchange for zero spliced responses and seamless pre-TTFT failover.
