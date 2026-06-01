# incident-response-runbooks

Battle-tested **SRE runbooks, SLO definitions, and postmortem templates** for operating production
systems. This is the operational knowledge that keeps services reliable — written so that whoever is
on-call at 3am can act with confidence.

## Contents

```
.
├── runbooks/
│   ├── high-cpu.md
│   ├── high-error-rate.md
│   ├── pod-crashloop.md
│   └── database-connection-exhaustion.md
├── slo/
│   └── slo-definitions.md          # SLI/SLO/error-budget framework
└── templates/
    ├── postmortem-template.md      # Blameless postmortem
    └── incident-comms-template.md  # Status-page / stakeholder updates
```

## What this demonstrates

- SRE operational maturity: runbooks, SLOs, error budgets, blameless postmortems
- Clear incident structure: detect → triage → mitigate → resolve → learn
- Communication discipline during incidents
- The mindset that reliability is engineered, not hoped for

## How to use

1. Adapt the SLO framework in [`slo/slo-definitions.md`](slo/slo-definitions.md) to your services.
2. Wire alerts (see the
   [observability-stack](https://github.com/durrello/observability-stack)) to the matching runbook.
3. When an incident happens, follow the runbook; afterwards, fill in the postmortem template.

## Philosophy

> Every incident is a learning opportunity. Blameless postmortems over blame culture. A system you
> can't observe is a system you can't trust.

## License

MIT
