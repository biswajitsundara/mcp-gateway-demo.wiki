**1. Multi-team tool access**
- Engineers get GitHub + read-only Postgres; support gets Jira + docs.
- Same gateway URL, different `tools/list` per role via JWT claims.

**2. Safe database access for agents**
- Upstream uses a read-only DB user; gateway rejects `pg__execute` unless role is `admin`.
- Add argument checks (e.g., statement allowlist, `LIMIT` enforcement, max rows).

**3. Human-in-the-loop for destructive actions**
- `require_approval` tools pause; gateway posts to Slack/webhook, returns result after approval or times out with a clear error.

**4. Upstream outage**
- Circuit breaker opens after N consecutive failures; gateway omits that upstream's tools from `tools/list` (or marks degraded) and returns fast errors.
- Retry only idempotent/read tools; never auto-retry writes.

**5. Credential isolation**
- Clients hold only a gateway token. Upstream secrets live in Vault/KMS and are injected at connect time; rotate without client changes.

**6. Cost / abuse control**
- Per-user RPS, per-tool concurrency, and daily quotas; return `429` with `Retry-After`.

**7. Upstream rollout**
- Pin upstream versions; run canary upstream (`github@v2`) for a subset of users; diff `tools/list` schema before promoting to catch breaking changes.
