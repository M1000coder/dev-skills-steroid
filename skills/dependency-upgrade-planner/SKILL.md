---
name: dependency-upgrade-planner
description: "Plans a major-version dependency upgrade from changelogs and actual code usage. Use when a framework or library release forces a migration."
---

# Dependency Upgrade Planner

Turn a scary major upgrade into ordered, testable steps sized by real usage in the codebase.

## Inputs to gather first
- Package name with current and target versions
- Lockfile and package manifest
- Test command and CI configuration

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Read the official migration guide and list every breaking change between the two versions
2. Grep the codebase for each affected API and count real call sites per change
3. Sort changes into automated codemod, manual edit, and behavior-change buckets
4. Sequence the work so the app compiles and tests pass after each step
5. Pin transitive dependencies that would otherwise jump in the same pull request
6. Draft the pull request description with verification steps and rollback instructions

## Output format
Ordered upgrade plan with call-site counts, codemod list, and a verification checklist.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Base impact on grep results, not on the changelog alone
- Never bundle unrelated major upgrades into one step
- Flag any change with no test coverage as unverified, not safe
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Plan our upgrade from React Router 5 to 6; tell me which routes actually use removed APIs.
