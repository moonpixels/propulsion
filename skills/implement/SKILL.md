---
name: implement
description: Deliver a complete, verified software change. Use when asked to create or modify software, including features, fixes, configuration, tests and refactoring. Leave discussion and assessment read-only.
---

# Implement

## Overview

Deliver the confirmed behaviour with the least code and complexity it requires. Leave affected modules easier to maintain and obtain independent review before handoff.

## References

Read each reference when its condition applies.

- [Verification](references/verification.md) before selecting checks or changing code.

## Rules

Apply every relevant rule.

- Own design, package selection, implementation, testing, simplification, verification and review decisions in the main conversation. Delegate only evidence gathering through `research` and independent assessment through `code-review`.
- Scale work to the actual decisions and risks. Keep routine planning and engineering judgements internal. Preserve unrelated work and stop at local delivery unless separately authorised.
- Invoke the `debug` skill for every unexplained failure, whether reported or encountered during delivery. Require a supported diagnosis before repair. Keep this implementation active and reuse the diagnosis while its evidence holds.
- Correct the cause at its owner across every confirmed occurrence. Respect the caller's scope for opportunistic improvements and pre-existing defects.
- When new evidence changes the agreement or exposes a material user choice, pause affected work. Invoke the `elicit` skill and obtain confirmation before continuing.
- Resolve routine technical choices independently. Invoke the `research` skill for material uncertainty requiring investigation. Require sufficient evidence before dependent work.

## Steps

Complete these steps in order.

1. Establish scope and identify observable evidence of success before editing.
    - Accept the calling skill's scope without further confirmation only if the user explicitly invoked it, its instructions define that invocation as authorisation for the requested work and all material decisions are resolved.
    - Otherwise invoke the `elicit` skill. Reuse a confirmed synthesis when it still covers the whole outcome or obtain explicit agreement before editing.
2. Inspect project instructions, affected modules, consumers and current checks. Establish the baseline needed to distinguish regressions. What existing functionality would avoid writing and maintaining this code?
    - Prefer suitable existing and framework-native solutions. Apply **Convention over Configuration**. Consult official documentation for installed versions before introducing or materially changing framework or dependency usage. Look for native replacements for bespoke code in scope.
    - Invoke the `select-packages` skill before writing substantial custom code for a common capability or adopting a new package. Resolve selection before integrating a justified dependency.
3. Invoke the `modular-design` skill for structural decisions. Invoke the `test-design` skill to assess new and existing protection in each affected module. When it is inapplicable, continue with existing checks and direct verification.
4. Invoke the `refactor-code` skill for the affected capability before and throughout implementation. Deliver one independently verifiable behaviour at a time. Follow the testing decision for each increment, verify it and simplify while it works. Finish with the module-wide simplification pass.
5. Run comprehensive final verification. Resolve failures in scope and refresh affected evidence after every correction. If a blocker prevents meaningful verification, report incomplete work.
6. Invoke the `code-review` skill on the resulting change with the confirmed synthesis, scope, project constraints and verification evidence. Require a current independent assessment. Evaluate every finding against the code and agreement. Apply justified corrections, reject unsupported or disproportionate suggestions for a concrete reason and investigate uncertainty. Repeat verification after edits and repeat independent review after material changes.

## Output

Return the following.

- Briefly state the outcome, verification and independent review result. For repairs include the cause and decisive evidence. Mention significant decisions, unrelated failures, blockers and material limitations where applicable. Omit routine process details and finding logs.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] The final behaviour matches the complete confirmed agreement, including any revised decisions.
- [ ] Affected modules and tests were inspected for simplifications and all justified changes verified. No introduced or in-scope failure remains. Unrelated failures are evidenced and disclosed.
- [ ] Current evidence establishes the outcome. Independent review covers the delivered behaviour and design. Every finding is resolved.
