---
name: flaky-test-bisector
description: "Isolates why a test passes and fails intermittently by hunting order, timing, and shared-state causes. Use when CI is red without a code change."
---

# Flaky Test Bisector

Identify the smallest reproducible trigger for a flaky test and propose a deterministic fix.

## Inputs to gather first
- Failing test name and recent CI logs
- Test runner command and seed options
- Recent merges touching shared fixtures

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Re-run the single test in isolation 20 times and record the failure rate
2. Run it with shuffled order and fixed seeds to separate order dependence from timing
3. Search the test and fixtures for sleeps, wall-clock reads, random data, and global state
4. Bisect the suite by halving neighboring tests until the polluting test is isolated
5. Classify the root cause: shared state, race, time, network, or resource exhaustion
6. Propose a fix that removes the nondeterminism, plus a quarantine note if it cannot land today

## Output format
Root-cause verdict with reproduction recipe, failure rate, and a concrete fix or quarantine plan.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never fix flakiness by adding retries or longer sleeps without naming the cause
- Report failure rates from actual runs, not impressions
- Do not delete or skip the test without an owner and an expiry date
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> CheckoutTest.test_applies_coupon fails about one CI run in five; find what makes it flaky.
