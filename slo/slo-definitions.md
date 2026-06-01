# SLO Definitions & Error Budgets

A practical SLI/SLO framework. SLOs turn "is it up?" into measurable, agreed targets, and error
budgets turn reliability into a number teams can spend.

## Definitions

- **SLI (Service Level Indicator):** a measured signal of service health (e.g. % of requests served
  in < 300ms).
- **SLO (Service Level Objective):** the target for an SLI over a window (e.g. 99.9% over 30 days).
- **Error budget:** `1 - SLO`. At 99.9%, you may be "unhealthy" 0.1% of the time — about 43m/30d.

## Core SLIs to track

| SLI | Definition | Good event |
|-----|-----------|------------|
| Availability | successful requests / total | non-5xx response |
| Latency | requests faster than threshold | < 300ms |
| Error rate | non-error requests / total | not 5xx |
| Freshness (data) | data updated within window | < 5m stale |

## Example SLO spec

```yaml
service: checkout-api
window: 30d
objectives:
  - sli: availability
    target: 99.9%        # error budget: 43m12s / 30d
  - sli: latency_p95
    threshold: 300ms
    target: 99.0%
alerting:
  # Multi-window, multi-burn-rate (Google SRE workbook).
  - severity: page
    long_window: 1h
    short_window: 5m
    burn_rate: 14.4      # exhausts budget in ~2 days
  - severity: ticket
    long_window: 6h
    short_window: 30m
    burn_rate: 6
```

## Error-budget policy

- **Budget remaining:** ship features freely.
- **Budget low (< 25%):** freeze risky changes; prioritise reliability work.
- **Budget exhausted:** feature freeze until the service is back within SLO; run a postmortem.

## Why burn-rate alerting

Alerting on raw thresholds creates noise. Burn-rate alerting pages only when you're consuming the
error budget fast enough to matter — fewer, more meaningful pages.
