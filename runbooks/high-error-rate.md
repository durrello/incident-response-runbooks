# Runbook: High 5xx Error Rate

**Alert:** `HighErrorRate` (5xx rate > 5% for 5m)
**Severity:** critical (customer-facing)

## 1. Triage (first 5 minutes)

- Acknowledge the page. Open the service dashboard.
- Check the blast radius: one endpoint or all? One region/AZ or global?
- Check recent changes: deploys, config, feature flags, infra in the last hour.

```bash
kubectl rollout history deployment/<name> -n <ns>
# Recent deploy correlating with the spike? Strong rollback candidate.
```

## 2. Most common causes

| Cause | Signal | Action |
|-------|--------|--------|
| Bad deploy | spike starts at deploy time | `kubectl rollout undo` |
| Dependency down | errors mention a downstream | check that dependency's health/runbook |
| DB saturation | DB CPU/conns maxed | see database-connection-exhaustion runbook |
| Resource exhaustion | OOM / CPU throttling | scale out / raise limits |
| Expired cert / auth | 5xx + TLS/401 in logs | rotate cert / credential |

## 3. Mitigate first, diagnose later

The priority is stopping customer impact:

```bash
# Fastest lever: roll back the last deploy
kubectl rollout undo deployment/<name> -n <ns>

# Or scale out if it's load-related
kubectl scale deployment/<name> -n <ns> --replicas=<n>
```

If a feature flag is implicated, disable it.

## 4. Verify recovery

- 5xx rate back under SLO threshold.
- Latency normal; error budget burn stopped.

## 5. Follow up

- Blameless postmortem within 48h.
- Add/adjust an alert or test so this specific failure is caught earlier next time.
