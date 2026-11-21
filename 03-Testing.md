## Testing

- **Contract**: run MCP Inspector against the gateway; verify `tools/list` per role.
- **Policy**: table-driven tests for allow/deny globs.
- **Chaos**: kill upstreams, inject latency, verify breaker and degraded listing.
- **Load**: concurrent `tools/call` with k6; check per-tool concurrency limits and p95 overhead (target: gateway adds <10 ms excluding upstream time).