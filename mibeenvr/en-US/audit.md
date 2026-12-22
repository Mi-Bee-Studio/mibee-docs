# Audit Log

Since v0.15, the NVR records **write operations** into the `audit_log` table, so you can answer "who changed what, and when".

## What is recorded

- Every non-GET/HEAD/OPTIONS API request (failed logins included: a 401 lands as `denied`);
- Fields: UTC timestamp, actor (BasicAuth username; session-token requests as `session`), role (the authenticated role — RBAC since v0.15), method, path, result (`success` / `denied` / `error`), client IP.

**Not recorded**: request bodies, query strings (to avoid `?token=` leaks), or response bodies.

## Viewing

The "Settings → Audit Log" panel: filter by actor / action / result / time window, with one-click CSV export (since v0.16.1). Command-line equivalent:

```bash
# Last 100 entries
curl -u admin:password 'http://<NVR address>:9090/api/audit?limit=100'

# Filter by actor / action / time (RFC3339)
curl -u admin:password 'http://<NVR address>:9090/api/audit?actor=family&action=DELETE&from=2026-12-01T00:00:00Z'

# CSV export
curl -u admin:password -o audit.csv 'http://<NVR address>:9090/api/audit/export.csv?limit=5000'
```

The JSON response is `{ "entries": [...], "count": N }`; each entry carries `id, ts, actor, role, action, target, result, ip, detail`.

## Writes and retention

- Audit writes are **asynchronous**: each request performs a single non-blocking enqueue and is never slowed down by auditing; entries are dropped and counted when the queue is full.
- Writes are batched (every second or every 64 entries); records older than **30 days** are purged hourly.
- The table is created automatically with the v45 schema — no manual step is needed on upgrade.

## Notes

- Multi-user roles and RBAC are enforced since v0.15 — see [Users and Roles](users-roles.md). The `role` field records the authenticated role, and a write rejected by RBAC is stored with `result=denied`.
- Auditing is retrospective; the RBAC middleware makes the allow/deny decision before the handler runs.

## Not the same thing as "model decision audit"

Some competing products (e.g. OpenNVR) use "audit" to mean **model decision auditing** — recording which model weight fingerprint produced each alert. MiBee NVR's audit log is a different dimension: **who changed what NVR configuration, and when** (the `/api/audit` endpoint above). Same word, different things — don't conflate the two when comparing products.
