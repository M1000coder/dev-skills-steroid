---
name: code-review-risk-ranker
description: "Reads a large pull request and orders files by review risk so humans start where bugs hide. Use when a diff is too big to review linearly."
---

# Code Review Risk Ranker

Give reviewers a risk-ordered reading path with specific questions per file.

## Inputs to gather first
- Pull request diff or branch comparison
- List of changed files with line counts
- Areas with past incidents or low test coverage

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Classify each file: logic, config, migration, test, generated, or mechanical rename
2. Score risk by blast radius, auth or money handling, and absence of tests
3. Read the highest-risk files fully and note concrete failure scenarios
4. Check that tests actually assert the new behavior, not just execute it
5. Write per-file review questions a human can answer in minutes
6. Summarize what can be skimmed safely and why

## Output format
Risk-ordered review path with per-file questions and skim-safe list.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never approve on the reviewer's behalf; rank and question only
- Do not flag style issues ahead of correctness risks
- Mark generated and vendored files explicitly so they are not hand-reviewed
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> This PR touches 90 files; tell me the five I must read carefully and what to check in each.
