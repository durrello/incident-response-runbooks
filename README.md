# Incident Response Runbooks

> Battle-tested SRE runbooks, SLO definitions, and postmortem templates for operating production systems.

[![CI](https://github.com/durrello/incident-response-runbooks/actions/workflows/ci.yml/badge.svg)](https://github.com/durrello/incident-response-runbooks/actions/workflows/ci.yml)

## Problem Statement

When a production system breaks at 3 AM, you need clear, step-by-step instructions — not guesswork.
Most teams lose critical minutes during incidents because operational knowledge lives in people's
heads instead of in version-controlled, searchable documents. This repo provides a ready-to-use
incident response framework: runbooks for common failure modes, an SLI/SLO/error-budget framework,
blameless postmortem templates, and stakeholder communication templates.

## Architecture

```mermaid
flowchart LR
    A[Alert Fires] --> B{On-call picks up}
    B --> C[Open matching Runbook]
    C --> D[Detect → Triage → Mitigate → Resolve]
    D --> E[Fill Postmortem Template]
    E --> F[Action Items → Prevent Recurrence]

    G[SLO Framework] -.->|defines thresholds| A
    H[Incident Comms Template] -.->|stakeholder updates| D
```

## Contents

| Path | Description |
|------|-------------|
| `runbooks/high-cpu.md` | High CPU usage (> 85% for 5m) — confirm scope, scale/profile/fix |
| `runbooks/high-error-rate.md` | 5xx error rate > 5% — rollback, dependency check, scale |
| `runbooks/pod-crashloop.md` | CrashLoopBackOff — OOMKill, config errors, probe failures |
| `runbooks/database-connection-exhaustion.md` | Connection pool saturation — pooler, leak detection |
| `slo/slo-definitions.md` | SLI/SLO/error-budget framework with burn-rate alerting |
| `templates/postmortem-template.md` | Blameless postmortem (timeline, root cause, action items) |
| `templates/incident-comms-template.md` | Status-page and stakeholder update templates |

## Project Structure

```
.
├── .github/workflows/
│   └── ci.yml                        # Markdown linting on push/PR
├── runbooks/
│   ├── high-cpu.md
│   ├── high-error-rate.md
│   ├── pod-crashloop.md
│   └── database-connection-exhaustion.md
├── slo/
│   └── slo-definitions.md            # SLI/SLO/error-budget framework
├── templates/
│   ├── postmortem-template.md        # Blameless postmortem
│   └── incident-comms-template.md    # Status-page / stakeholder updates
├── .markdownlint.json
├── LICENSE
└── README.md
```

## Quick Start

1. **Adopt the SLO framework** — adapt [`slo/slo-definitions.md`](slo/slo-definitions.md) to your
   services. Define SLIs (availability, latency, error rate) and set targets.

2. **Wire alerts to runbooks** — when an alert fires (e.g. `HighErrorRate`), link directly to the
   matching runbook. Works with any alerting tool (PagerDuty, Opsgenie, Prometheus Alertmanager).

3. **Follow the runbook during an incident** — each runbook follows the structure:
   Detect → Triage → Mitigate → Resolve → Follow up.

4. **Run a blameless postmortem** — after the incident, fill in
   [`templates/postmortem-template.md`](templates/postmortem-template.md) within 48 hours.

5. **Communicate clearly** — use
   [`templates/incident-comms-template.md`](templates/incident-comms-template.md) for stakeholder
   updates during the incident.

## Runbook Structure

Every runbook follows the same pattern so responders don't have to think about format:

1. **Alert context** — which alert fires, severity, escalation path
2. **Confirm / detect** — commands to confirm the issue scope
3. **Causes & actions table** — common causes paired with specific fixes
4. **Mitigate** — commands to stop the bleeding (rollback, scale, restart)
5. **Follow up** — prevent recurrence (postmortem, Helm values, new alerts)

## SLO Framework Highlights

- **Multi-window burn-rate alerting** (Google SRE workbook approach) — fewer, more meaningful pages
- **Error-budget policy** — budget remaining → ship freely; budget low → freeze risky changes; budget exhausted → feature freeze + postmortem
- **Core SLIs:** availability, latency (p95), error rate, data freshness

## What This Demonstrates

- **SRE operational maturity:** runbooks, SLOs, error budgets, blameless postmortems
- **Incident structure:** detect → triage → mitigate → resolve → learn
- **Communication discipline** during incidents (IC, ops lead, comms lead roles)
- **Kubernetes-native troubleshooting:** `kubectl` commands for CPU, pods, deployments
- **Database reliability:** connection pooling, leak detection, PostgreSQL diagnostics
- **The mindset that reliability is engineered, not hoped for**

## Philosophy

> Every incident is a learning opportunity. Blameless postmortems over blame culture. A system you
> can't observe is a system you can't trust.

## Related

- [observability-stack](https://github.com/durrello/observability-stack) — Prometheus + Grafana + Loki stack (wire alerts to these runbooks)
- [kubernetes-monitoring-helm-chart](https://github.com/durrello/kubernetes-monitoring-helm-chart) — Helm chart with PrometheusRule alerts that reference these runbooks
- [durrellgemuh.com](https://durrellgemuh.com) — Blog with SRE and DevOps articles

## License

MIT


---

<div align="center">

### Built by

**Durrell Gemuh** - Founder @ NextGen Playground | DevOps & Cloud Infrastructure Engineer | AWS Community Builder

[![Portfolio](https://img.shields.io/badge/Portfolio-durrellgemuh.com-000?style=flat-square&logo=vercel)](https://durrellgemuh.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-durrello-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/durrello/)
[![Dev.to](https://img.shields.io/badge/Dev.to-durrello-0A0A0A?style=flat-square&logo=devdotto)](https://dev.to/durrello)
[![X](https://img.shields.io/badge/X-@durrelloo-000?style=flat-square&logo=x)](https://x.com/durrelloo)
[![GitHub](https://img.shields.io/badge/GitHub-durrello-181717?style=flat-square&logo=github)](https://github.com/durrello)
[![Email](https://img.shields.io/badge/Email-durrell.gemuh.a@gmail.com-EA4335?style=flat-square&logo=gmail)](mailto:durrell.gemuh.a@gmail.com)

---

⭐ **Star this repo** if you found it useful - it helps others discover it!

</div>
