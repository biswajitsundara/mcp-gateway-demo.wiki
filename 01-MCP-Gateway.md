A single entry point between MCP clients (agents, IDEs, apps) and many upstream MCP servers. 
- It centralizes **auth, routing, policy, rate limiting, and observability** so clients connect once and servers stay simple.

```
 Clients (Claude, IDE, agents)
          │  Streamable HTTP + OAuth/JWT
          ▼
 ┌─────────────────────────────┐
 │         MCP Gateway         │
 │  authN/Z · policy · routing │
 │  rate limit · audit · cache │
 └──────┬──────────┬───────────┘
        │          │          │
   github-mcp   postgres-mcp   jira-mcp   (stdio / HTTP upstreams)
```

## 1. Why a gateway

- **One endpoint, many servers**: clients configure a single URL instead of N servers.
- **Central security**: credentials for upstreams never reach clients; per-user/per-tool access control.
- **Governance**: audit logs, quotas, allow/deny lists, human-approval hooks for risky tools.
- **Operability**: health checks, circuit breakers, metrics, version pinning of upstreams.


## 2. Core responsibilities

| Concern | Behavior |
|---|---|
| Auth | Validate JWT/OAuth token at the edge; map identity → roles/scopes |
| Aggregation | Merge `tools/list`, `resources/list`, `prompts/list` from all upstreams |
| Namespacing | Prefix to avoid collisions: `github__create_issue`, `pg__query` |
| Routing | Parse prefix → forward `tools/call` to the owning upstream |
| Policy | Allow/deny per role, argument validation, destructive-tool gating |
| Resilience | Timeouts, retries (idempotent only), circuit breaker per upstream |
| Observability | Structured audit log, OpenTelemetry traces, Prometheus metrics |
