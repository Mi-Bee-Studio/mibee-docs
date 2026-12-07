# Audit Log

Since v0.15, the NVR records **write operations** into the `audit_log` table, so you can answer "who changed what, and when".

## What is recorded

- Every non-GET/HEAD/OPTIONS API request (failed logins count too: a 401 lands a `denied` entry);
- Each entry carries: UTC timestamp, actor (login username; API-key requests are identified by key), role (the real role: admin / operator / viewer), method, path, result (`success` / `denied` / `error`), client IP.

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

Returns JSON: `{ "entries": [...], "count": N }`; each entry has `id, ts, actor, role, action, target, result, ip, detail`.

## Writes and retention

- Audit writes are **asynchronous**: each request performs a single non-blocking enqueue and is never slowed down by auditing; entries are dropped and counted when the queue is full.
- Writes are batched (every second or every 64 entries); records older than **30 days** are purged hourly.
- The table is created automatically with the v45 schema — no manual step is needed on upgrade.

## Notes

- Writes issued by browser sessions are audited too; requests rejected by RBAC land as `denied` and are retrievable in the panel via the result filter.
- Audit is after-the-fact forensics, not access control — enforcement lives in the RBAC middleware (see [Users and Roles](users-roles.md)).
