---
name: api-contract-diff-checker
description: "Compares two OpenAPI or GraphQL schema versions and flags breaking changes. Use before releasing an API or merging a schema pull request."
---

# API Contract Diff Checker

Produce a release-ready list of breaking, risky, and safe contract changes with migration notes for consumers.

## Inputs to gather first
- Old schema file or git ref
- New schema file or git ref
- Known consumers and their pinned versions

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Parse both schemas and normalize paths, operations, types, and enum values into a comparable table
2. Diff removed endpoints, renamed fields, narrowed types, and newly required parameters first
3. Check response changes separately: removed fields, nullable flips, and status-code changes
4. Classify each change as breaking, risky, or additive with a one-line consumer impact
5. For every breaking change, draft a deprecation path with a dual-publish window and sunset date
6. Emit a changelog section and a consumer notification draft grouped by severity

## Output format
Severity-grouped diff report, deprecation plan, and ready-to-paste changelog entry.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never call a change safe just because tests pass; judge from the consumer contract
- Flag undocumented behavior changes as unknown instead of guessing intent
- Do not edit the schema; report and propose only
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Compare openapi-v2.yaml against openapi-v3.yaml and tell me what will break our mobile app pinned to v2.
