---
name: incident-triage-runner
description: "Structures the first 30 minutes of a production incident: impact, timeline, and mitigation. Use when an alert fires and nobody owns the response yet."
---

# Incident Triage Runner

Establish user impact, a single incident lead, and the fastest safe mitigation before deep debugging.

## Inputs to gather first
- Alert text and dashboard links
- Recent deploys and feature-flag changes
- On-call roster and escalation policy

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. State user impact in one sentence: who is affected, since when, and how badly
2. Build a timeline from alert, deploy, and flag-change timestamps in one timezone
3. Assign incident lead, comms owner, and investigator roles by name
4. Check the last deploy and flag flips first; prepare rollback before root-cause hunting
5. Post a status update with impact, current action, and next update time
6. Open a follow-up list separating mitigation, root cause, and prevention items

## Output format
Impact statement, timeline, role assignments, mitigation decision, and status update draft.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Mitigate before diagnosing; never let root-cause work delay a known rollback
- Do not speculate publicly about cause before evidence exists
- Keep one timeline and one lead; no parallel uncoordinated fixes
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Checkout error rate just hit 12% after the 14:00 deploy; run triage and draft the first status update.
