# Incident Communication Templates

Clear, calm, frequent updates reduce panic and build trust. Update on a cadence even if there's
"nothing new."

## Initial (within minutes)

> **Investigating** — We're aware of an issue affecting <service/feature> beginning at <time UTC>.
> Customers may experience <symptom>. We're investigating and will share an update within 30 minutes.

## Update (every 30 min, or on change)

> **Identified** — We've identified the cause as <high-level cause> and are <action>. <Service> is
> <degraded/partially restored>. Next update by <time>.

## Resolved

> **Resolved** — As of <time UTC>, <service> is fully operational. The issue lasted <duration> and
> was caused by <one-line cause>. We'll publish a postmortem with follow-up actions. Thank you for
> your patience.

## Internal (engineering channel)

```
[SEV2] checkout-api elevated 5xx
IC: @name   Comms: @name   Ops: @name
Status: mitigating (rollback in progress)
Impact: ~12% checkout failures since 14:07 UTC
Next update: 14:30 UTC
Doc: <link to incident doc>
```

## Roles

- **Incident Commander (IC):** coordinates, makes decisions, owns comms cadence.
- **Ops/Operations lead:** hands on keyboard, executes mitigations.
- **Comms lead:** external/stakeholder updates so the IC can focus.
