# Runbook: High CPU Usage

**Alert:** `HighCpuUsage` (> 85% for 5m)
**Severity:** warning → critical if it causes latency/errors

## 1. Confirm scope

```bash
kubectl top pods -n <ns> --sort-by=cpu
kubectl top nodes
```

Is it one pod, one node, or the whole service? Check whether latency/error SLIs are affected — high
CPU alone isn't an incident unless it hurts users.

## 2. Causes & actions

| Cause | Action |
|-------|--------|
| Genuine load increase | Scale out (HPA should handle it — check it's working) |
| CPU throttling (limits too low) | Raise `resources.limits.cpu`; verify requests are realistic |
| Hot loop / inefficient code | Profile; correlate with a recent deploy |
| Noisy neighbour on node | Check node-level usage; reschedule with anti-affinity |

## 3. Mitigate

```bash
# Verify / force horizontal scaling
kubectl get hpa -n <ns>
kubectl scale deployment/<name> -n <ns> --replicas=<n>
```

## 4. Follow up

- If the HPA didn't react, fix its metrics/targets.
- If throttling, codify new limits in Helm values.
