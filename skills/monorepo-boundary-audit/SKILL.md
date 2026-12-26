---
name: monorepo-boundary-audit
description: "Maps illegal cross-package imports and circular dependencies in a monorepo. Use when builds slow down or packages tangle together."
---

# Monorepo Boundary Audit

Produce a dependency graph verdict with the smallest set of moves that restores clean package boundaries.

## Inputs to gather first
- Workspace layout and package manifests
- Import lint or boundary rules if any
- Build tool configuration

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Extract every cross-package import and build the package dependency graph
2. Detect cycles and rank them by how many packages they entangle
3. Flag deep imports that bypass a package's public entry point
4. Identify shared code that belongs in a lower-level package versus duplicated utilities
5. Propose moves in dependency order so each step keeps the build green
6. Draft boundary lint rules that would have caught each violation found

## Output format
Cycle and violation report, ordered refactor steps, and ready-to-add lint rules.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never propose a big-bang restructure when incremental moves work
- Distinguish type-only imports from runtime imports before ranking severity
- Do not move code across ownership lines without naming the owning team
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Audit our pnpm monorepo: which packages import each other in circles and what do we move first?
