---
name: performance-regression-profiler
description: "Compares before-and-after profiles to pinpoint a slowdown to a function or query. Use when latency or CPU rose after a release."
---

# Performance Regression Profiler

Attribute a regression to a specific change with numbers, then propose the cheapest fix.

## Inputs to gather first
- Baseline and current latency or CPU metrics
- Profile captures or slow-query logs
- Commits between the two measurements

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Confirm the regression is real: same traffic mix, same percentile, same time window
2. Diff the two profiles and rank functions by added self-time
3. Correlate the top functions with commits merged in the window
4. Check database queries for new N+1 patterns, missing indexes, or larger result sets
5. Reproduce locally with a benchmark that fails at the regressed number
6. Propose fixes ranked by expected gain versus risk, starting with revert if impact is severe

## Output format
Attribution report with quantified hotspots, suspect commits, and ranked fixes.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never compare averages across different traffic mixes; use matching percentiles
- Do not optimize code that does not appear in the profile diff
- State measurement noise before declaring a small delta a regression
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> p95 on /search went from 180ms to 420ms after Tuesday's release; find which change did it.
