---
name: define-product
description: Define a software product and document its intended behaviour in PRODUCT.md. Use when developing a rough idea, defining an existing product or revising what it should do.
disable-model-invocation: true
---

# Define product

## Overview

Define the whole product so a fresh agent can build it without the discovery conversation. Leave prioritisation, release planning, technical design and implementation to subsequent work.

## References

Read each reference when its condition applies.

- [Product discovery](references/discovery.md) before exploring the idea or change.
- [Product document](references/product-document.md) before checking coverage for confirmation.

## Rules

Apply every relevant rule.

- When external evidence could materially inform a decision, invoke the `research` skill with the question and relevant context. Investigate competing products, user feedback, existing solutions or domain constraints as applicable. Use the findings before settling the decision.
- On revision, trace the change through the whole product. Reopen affected decisions and preserve unaffected agreements.

## Steps

Complete these steps in order.

1. Inspect existing product guidance and `PRODUCT.md` where available. For an existing product, trace representative journeys through the code, tests and public contracts. Distinguish observed behaviour from intended behaviour. Surface discrepancies.
2. Invoke the `elicit` skill with the idea or change, evidence and discovery guidance. Resolve every material product decision. Before asking for confirmation, test the whole definition for coverage and completeness against both references.
3. After explicit confirmation of the whole, invoke the `write-prose` skill with the confirmed definition, evidence, document guidance and [product template](assets/product-template.md). Write for the user and a fresh implementing agent. If a missing decision emerges, return to step 2.
4. Save the verified prose to the project root as `PRODUCT.md`. Reread it against the confirmed definition and check coverage in both directions.

## Output

Return the following.

- The document path, what was defined or changed and any material limitations.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] The user confirmed the whole definition before writing, including informed acceptance of each material unvalidated assumption.
- [ ] Every need, journey, feature and shared requirement is accounted for. No contradiction or missing product decision remains.
- [ ] The saved `PRODUCT.md` matches the confirmed definition, including affected behaviour, unaffected agreements and scope boundaries.
