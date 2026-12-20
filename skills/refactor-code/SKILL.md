---
name: refactor-code
description: Simplify code while preserving behaviour. Use when refactoring, assessing complexity, investigating code smells or looking for unnecessary code in a change, module or codebase.
---

# Refactor code

## Overview

Remove unnecessary decisions, state and indirection throughout the affected capability. Keep the simplest readable implementation that honours every supported contract.

## References

Read each reference when its condition applies.

- [Complexity metrics](references/metrics.md) when project tools supply measurements or findings.
- [Code smells](references/smells.md) before inspecting a module. Use its technique map to select the relevant families below.
- [Deletion](references/deletion.md) for redundant code, comments, options or parallel paths.
- [Functions and algorithms](references/functions.md) for mixed levels, obscure expressions, loops or repeated work.
- [Control flow](references/conditions.md) for branching, nesting, flags or duplicated outcomes.
- [State and representation](references/state.md) for mutable, duplicated, primitive or inconsistent data.
- [Interfaces](references/interfaces.md) for awkward calls, parameters, construction or exposed mutations.
- [Ownership and delegation](references/ownership.md) for scattered rules, misplaced behaviour, library gaps or pass-through layers.
- [Variants and inheritance](references/variants.md) for type codes, repeated dispatch or hierarchies.
- [Validation and failures](references/failures.md) for guards, fallbacks, error handling or state that can change between checks.

## Rules

Apply every relevant rule.

- For edits outside an active implementation, invoke the `implement` skill with the requested refactoring. Within implementation, do the work yourself. In assessments and reviews, inspect read-only and recommend changes.
- Apply the **Boy Scout Rule**. Consider all code and tests in the affected module, including unchanged files. Would leaving this code unchanged make the resulting implementation unnecessarily complicated or harder to maintain? Migrate necessary consumers. Leave unrelated work alone.
- Prefer deletion and direct code before adding machinery. Require a concrete reduction in reader burden. Fewer lines, lower scores and extra layers can hide the same complexity.
- Invoke the `modular-design` skill for ownership and abstraction decisions. Invoke the `test-design` skill for test retention and coverage decisions. Reuse current assessments. Respect the caller's edit boundary.
- Preserve outcomes, errors, effects, ordering, compatibility and required performance. Separate intentional behaviour changes. Resolve uncertain preservation before editing.
- Use the JavaScript examples as patterns. Apply the language's own idioms, evaluation rules and framework contracts.

## Steps

Complete these steps in order.

1. Trace the capability from supported entries to consumers and effects. Establish the preservation baseline and how to verify it.
2. Discover existing complexity checks in project guidance, tasks, lint configuration and CI. During implementation, run applicable project tools or reuse current results. During read-only assessment, use supplied evidence or safe read-only checks. Honour configured thresholds. Never install tooling or estimate missing scores.
3. Always inspect source. Follow signals to concrete smells, test each suspicion against actual callers and identify the burden a change would remove. Include duplicate responsibilities, speculative defences and orphaned artefacts even when tools report nothing.
4. Apply **Preparatory Refactoring** when it simplifies the upcoming change. Use **Opportunistic Refactoring** throughout delivery. Change one coherent thing at a time and verify preservation after each. In assessments, give the equivalent transformation and verification advice.
5. Reinspect the whole affected module after the solution works. Refresh comparable measurements where available. Follow removals through callers, registrations, tests and dependencies. Resolve remaining justified simplifications and verify the result.

## Output

Return the following.

- For assessments, give each location, concrete burden, suitable transformation and preservation check or gap. Report material evidence limits. During implementation, return only significant changes and unresolved issues to the caller.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Source inspection covered the affected capability regardless of tool availability. Available project signals were investigated in context.
- [ ] Each applied transformation reduced a demonstrated burden, preserved the contract and left no newly orphaned artefacts.
- [ ] Final inspection and applicable measurements reflect the resulting code. Read-only work left the project unchanged.
