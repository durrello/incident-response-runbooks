# Runbook: Pod in CrashLoopBackOff

**Alert:** `PodRestarting` / `KubePodCrashLooping`
**Severity:** warning → critical if customer-facing

## 1. Detect / confirm

```bash
kubectl get pods -n <ns> | grep -i crash
kubectl describe pod <pod> -n <ns>          # check events + last state
kubectl logs <pod> -n <ns> --previous       # logs from the crashed container
```

## 2. Common causes & fixes

| Symptom | Likely cause | Action |
|---------|-------------|--------|
| `OOMKilled` in last state | Memory limit too low | Raise `resources.limits.memory`; check for a leak |
| Exit code 1 immediately | App config / missing env/secret | Verify ConfigMap/Secret + env vars |
| Readiness/liveness failing | Probe misconfigured or slow start | Increase `initialDelaySeconds`; fix probe path |
| `CreateContainerConfigError` | Missing Secret/ConfigMap | `kubectl get secret/configmap -n <ns>` |
| ImagePullBackOff | Bad tag / registry auth | Fix image tag; check `imagePullSecrets` |

## 3. Mitigate

```bash
# Roll back to the last known-good revision
kubectl rollout undo deployment/<name> -n <ns>
kubectl rollout status deployment/<name> -n <ns>
```

If a single node is implicated, cordon and drain it:

```bash
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
```

## 4. Resolve & verify

- Confirm pods are `Running` and `Ready`.
- Confirm error rate / latency SLIs recovered (see observability dashboards).

## 5. Follow up

- File a postmortem if customer-facing (use the template).
- If memory/probe related, codify the fix in the Helm values so it can't regress.
