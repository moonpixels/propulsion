---
name: test-design
description: Protect meaningful behaviour with maintainable regression tests. Use when deciding whether a change needs coverage or writing, repairing, assessing or retiring tests.
---

# Test design

## Overview

Apply only where a testing framework already exists. Keep the smallest suite that detects worthwhile regressions through stable, supported entry points.

## Inputs

Resolve every prerequisite before proceeding. Ask for missing inputs and report any remaining blocker.

- An existing testing framework for the affected code. Check project commands, dependencies and suites, including established language-native tests. If absent, stop this skill silently without adding infrastructure, recommending a framework or reporting a gap. Leave direct verification to the caller.

## References

Read each reference when its condition applies.

- [Test eligibility](references/eligibility.md) when deciding what to add, retain, replace or remove.
- [Behavioural tests](references/test-techniques.md) before writing or assessing assertions and cases.
- [Entry points](references/entry-examples.md) when selecting a seam for UI, HTTP, command, job or library behaviour.
- [Fixtures and test doubles](references/test-doubles.md) when arranging state, persistence, external interactions, time or randomness.

## Rules

Apply every relevant rule.

- For requested test changes outside active delivery, invoke the `implement` skill. In assessments and reviews, apply these standards read-only and leave execution of the implementation cycle to the caller.
- Derive expectations from confirmed requirements or contracts independently of the implementation. Use observed behaviour as authority only for agreed **characterisation tests**.
- Apply **risk-based testing** to every proposed and existing test in the affected module. Identify the promise, plausible regression, protection already provided by tests and automated checks, and whether extra confidence earns its maintenance cost. If this test disappeared, what meaningful regression could escape?
- Prefer **behavioural testing** through the complete seam with real application collaborators. Use isolated units for significant rules that need independent protection or cases costly to exercise through the application. Avoid duplicating protection across layers.
- Favour framework-native testing facilities. Restrict doubles to external boundaries and sources of nondeterminism. Add automated browser tests only on explicit user request. Direct browser verification belongs to implementation.
- Preserve unique protection for surviving requirements. Remove obsolete and redundant tests and orphaned scaffolding. Never add a test solely to prove retired functionality stays deleted.
- Never weaken an expectation to accommodate incorrect behaviour. Could we rewrite the internals without breaking this test if the behaviour stayed the same?

## Steps

Complete these steps in order.

1. Decide eligibility before changing production behaviour. Select the smallest stable seam that exercises the full promise. If no new protection is warranted, use existing checks and direct verification.
2. For eligible behavioural changes, apply **vertical-slice TDD** to one promise at a time.
    - **Red**. Write or adapt one test. Observe failure for the intended reason. Reuse an accurate existing failure. Resolve setup, syntax and import errors first.
    - **Green**. Implement just enough to fulfil the promise. Run the test to confirm it passes.
    - **Refactor**. Simplify while green and rerun affected tests before the next slice.
3. Retain a worthwhile case already satisfied by an earlier slice. Keep correct code intact. Test-only work, characterisation and behaviour-preserving refactoring require no manufactured failure.
4. Reassess retained cases and run affected tests after final edits. Leave broader checks to the caller.

## Output

Return the following.

- Give the caller the coverage decision, relevant failure and passing evidence, and any execution blocker. In assessments, identify unsupported risks or unnecessary tests and their remedies.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Each retained or recommended test detects a meaningful regression at a justified cost and tolerates internal refactoring.
- [ ] Changes removed obsolete tests and fixtures while preserving unique protection for surviving promises.
- [ ] Each applicable slice demonstrated the intended failure before implementation and passed before the next slice.
- [ ] Affected tests pass after edits. Read-only assessments left the project unchanged.
