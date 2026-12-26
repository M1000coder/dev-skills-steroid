---
name: legacy-module-strangler
description: "Plans incremental replacement of a legacy module behind an adapter instead of a rewrite. Use when a feared module blocks every feature."
---

# Legacy Module Strangler

Define a strangler-fig path where old and new implementations coexist and traffic shifts gradually.

## Inputs to gather first
- Legacy module entry points and callers
- Behavior quirks and known bugs callers depend on
- Test coverage around the module

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Inventory every caller and the exact functions, events, and side effects they rely on
2. Write characterization tests capturing current behavior, including bugs callers depend on
3. Design an adapter interface that hides the legacy module behind one seam
4. Route callers through the adapter without changing behavior, then verify with the tests
5. Implement the replacement behind the same interface, one capability at a time
6. Shift traffic by percentage with a kill switch, then delete the legacy path last

## Output format
Caller inventory, adapter design, phased migration plan, and deletion criteria.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never start with a rewrite; behavior parity comes before new design
- Preserve depended-upon bugs until callers explicitly agree to change
- Each phase must be independently revertible
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Our 2016 billing module scares everyone; plan how to replace it without a big-bang rewrite.
