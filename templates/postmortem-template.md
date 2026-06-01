# Postmortem: <Incident Title>

> Blameless. We analyse systems and processes, not people.

| Field | Value |
|-------|-------|
| Date | YYYY-MM-DD |
| Authors | |
| Status | Draft / In review / Complete |
| Severity | SEV1 / SEV2 / SEV3 |
| Duration | HH:MM (start → resolved) |
| Customer impact | e.g. 12% of checkout requests failed for 23 minutes |

## Summary

Two or three sentences: what happened, the impact, and the resolution.

## Timeline (UTC)

| Time | Event |
|------|-------|
| 14:02 | Deploy of v1.8.0 to prod |
| 14:07 | Error-rate alert fired |
| 14:11 | On-call acknowledged; began triage |
| 14:19 | Rolled back to v1.7.4 |
| 14:25 | Error rate recovered; incident resolved |

## Root cause

What actually caused it (the technical root cause, found via the "5 whys").

## Detection

How was it detected? How long until detection? Could it have been faster?

## Resolution

What stopped the impact?

## What went well / what went poorly

- Went well: …
- Went poorly: …

## Action items

| Action | Owner | Due | Type |
|--------|-------|-----|------|
| Add integration test for X | | | prevent |
| Improve alert Y burn-rate | | | detect |
| Add connection pooler | | | mitigate |
