# Runbook: Database Connection Exhaustion

**Alert:** DB connections near `max_connections`, or app errors like "too many connections"
**Severity:** critical (usually customer-facing)

## 1. Confirm

```sql
-- PostgreSQL
SELECT count(*) FROM pg_stat_activity;
SHOW max_connections;
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;
```

Look for many `idle in transaction` connections — a classic leak signature.

## 2. Causes & actions

| Cause | Action |
|-------|--------|
| No connection pooler | Add PgBouncer / RDS Proxy in front of the DB |
| Pool size × replicas > max | Reduce per-pod pool size or DB max_connections math |
| Connection leak (idle in txn) | Find the offending service; fix unclosed transactions |
| Traffic spike | Scale read replicas; shed load |

## 3. Mitigate

```sql
-- Terminate idle-in-transaction connections older than 10 min (carefully)
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND now() - state_change > interval '10 minutes';
```

Restart the leaking service if a deploy introduced the leak; roll back if needed.

## 4. Prevent recurrence

- Put a connection pooler in front of the database (the durable fix).
- Set sane pool sizes: `replicas × pool_size` must stay under `max_connections` with headroom.
- Add an SLO alert on connection-pool saturation, not just raw DB connections.
