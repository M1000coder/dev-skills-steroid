---
name: feature-flag-cleanup
description: "Finds stale feature flags and removes them safely branch by branch. Use when flags pile up after launches and nobody remembers which are live."
---

# Feature Flag Cleanup

Retire fully launched or abandoned flags without changing behavior for any user segment.

## Inputs to gather first
- Flag inventory with creation dates and owners
- Flag evaluation metrics or last-evaluated timestamps
- Codebase access for flag references

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Sort flags by age and last evaluation; mark candidates untouched for 90 days
2. For each candidate, confirm rollout is at 0% or 100% in every environment
3. Grep all references and map which branch survives for the winning state
4. Remove the dead branch, the flag check, and now-unused imports in one commit per flag
5. Run the test suite and delete flag-specific tests that only covered the dead branch
6. List flags needing owner confirmation instead of deleting them on assumption

## Output format
Per-flag removal plan with surviving-branch proof, plus a needs-confirmation list.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never remove a flag that still segments users or guards a kill switch
- One flag per commit so any removal can be reverted alone
- Do not guess rollout state; require metrics or owner confirmation
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> We have 140 flags and half predate last year; tell me which are safe to delete this sprint.
