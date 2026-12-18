---
name: modular-design
description: Design cohesive modules with simple interfaces. Use when assigning responsibilities, changing domain rules or dependencies, or assessing architecture and public contracts.
---

# Modular design

## Overview

Keep each business decision local to its owner. Give callers the smallest contract that expresses a complete operation.

## References

Read each reference when its condition applies.

- [Design examples](references/design-examples.md) when choosing owners, public operations or file boundaries.
- [Design techniques](references/techniques.md) when assessing dependencies, state, invariants or alternative designs.

## Rules

Apply every relevant rule.

- For requested edits outside an active implementation, invoke the `implement` skill with the requested outcome. During assessment or review, work read-only.
- Apply **Evolutionary Design**. Follow explicit project constraints and idiomatic framework conventions. Improve poor local precedent within the affected capability. Migrate necessary consumers without reorganising unrelated modules.
- Apply the **Single Responsibility Principle** and **High Cohesion**. Group by domain capability. Give independently changing decisions separate owners. Keep supporting types, helpers and rules near their use through **Locality of Behaviour**.
- Use **Information Hiding** and **Deep Modules**. Keep delivery code thin. Hide representations, protocols and sequencing behind complete operations. Preserve **Low Coupling** through public contracts.
- Prefer small files and functions. Apply **Separation of Concerns** to files and a **Single Level of Abstraction** within functions. Simplify before splitting. Would a split reduce what readers must understand at once or increase the places they must look?
- Apply **DRY** to knowledge. Would both occurrences necessarily change for the same reason? Keep independent policies separate even when today's values coincide. **Avoid Hasty Abstractions (AHA)**.
- Apply **KISS** and **YAGNI**. Require an abstraction to hide knowledge, protect an invariant, isolate a dependency or own real variation. Apply the **deletion test**. Would complexity disappear or spill into callers?
- Use **Intention-Revealing Names** and the project's **Ubiquitous Language**. Omit context already supplied by the owner. Prefer **self-documenting code**. Retain required documentation and comments explaining non-obvious constraints, reasoning or trade-offs.

## Steps

Complete these steps in order.

1. Trace realistic caller usage through owners and consumers. Establish required inputs, outcomes, errors, effects, ordering and invariants.
2. For consequential changes to boundaries, interfaces, ownership, representations or dependencies, **Design It Twice**. Compare two viable designs internally on caller burden, hidden knowledge, locality of change and implementation cost. Surface only material user decisions.
3. Walk a plausible rule change through the chosen design. Which unrelated parts of the application need to know? Remove avoidable coordination and leaked knowledge.

## Output

Return the following.

- For a design request, give the proposed owner, caller contract and why changes stay local. For an assessment, identify concrete problems and focused remedies. During implementation, apply the design directly.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Each affected decision has a coherent owner. Callers can use it without coordinating internal stages.
- [ ] Consequential choices considered two viable designs. Each retained abstraction and split reduces a demonstrated burden.
- [ ] The design localises rule changes and respects domain vocabulary, project constraints and scope.
