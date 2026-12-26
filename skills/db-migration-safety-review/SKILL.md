---
name: db-migration-safety-review
description: "Reviews a SQL migration for locks, downtime, and rollback risk on large tables. Use before applying schema changes to production."
---

# Database Migration Safety Review

Approve, reshape, or split a migration into expand-and-contract steps that deploy without downtime.

## Inputs to gather first
- Migration SQL or ORM migration file
- Approximate row counts for touched tables
- Database engine and version

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. List every DDL statement and mark which ones take an exclusive lock on this engine version
2. Estimate backfill cost from row counts and flag single-transaction updates over one million rows
3. Check for missing indexes on new foreign keys and unique constraints added without deduplication
4. Rewrite risky steps into expand, backfill in batches, then contract phases
5. Write the rollback for each phase and note which steps are irreversible
6. Produce a deploy checklist with lock timeout, statement timeout, and monitoring queries

## Output format
Risk-rated review, phased migration plan, rollback script outline, and deploy checklist.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never recommend running an unbatched backfill on a hot table during peak traffic
- Call out irreversible steps explicitly instead of hiding them in a rollback claim
- Do not invent row counts; ask or mark estimates as assumed
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Review this migration adding a NOT NULL column to our 40M-row orders table before Friday's deploy.
