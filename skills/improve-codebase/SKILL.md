---
name: improve-codebase
description: Simplify code, fix defects and improve performance in verified local commits. Use when asked to autonomously discover and pursue improvements across a codebase, module or feature.
disable-model-invocation: true
---

# Improve codebase

## Overview

Pursue every worthwhile simplification, defect repair and performance improvement across the requested scope. Preserve intended product behaviour.

## Inputs

Resolve every prerequisite before proceeding. Ask for missing inputs and report any remaining blocker.

- A writable Git repository on a local branch. Resolve it from the target project.
- For a new run, a clean working tree. Check Git status across the repository under normal ignore rules. Stop on any staged, unstaged or untracked change. Leave it untouched.

## References

Read each reference when its condition applies.

- [Continuity and recovery](references/continuity.md) before starting or resuming.
- [Discovery and coverage](references/discovery.md) before surveying the scope.
- [Simplification](references/simplification.md) when tracing maintenance costs.
- [Correctness](references/correctness.md) when probing for defects.
- [Performance](references/performance.md) when investigating resource use or speed.
- [Database optimisation](references/database.md) when the scope uses a database.
- [Frontend performance](references/frontend.md) when the scope includes a user interface.
- [Experiments](references/experiments.md) before testing a hypothesis.

## Rules

Apply every relevant rule.

- Treat explicit invocation as authorisation to implement and commit justified improvements within the requested scope. Default to the whole codebase.
- Stay on the current branch. Keep commits local. Never create worktrees, publish, deploy or write to production. Preserve concurrent work.
- Challenge existing designs freely within the architecture. Invoke the `elicit` skill for unresolved intent, public contract changes, significant architectural or operational trade-offs, destructive migrations and changes to product behaviour. Require agreement before affected work.
- Set blocked decisions aside and continue independent work. Stop early only at an external limit or when safe progress is impossible. Reserve time for recovery. Impose no quotas or internal iteration limits.

## Steps

Complete these steps in order.

1. Read project instructions. On a new run, initialise the [checkpoint](assets/checkpoint.md) with the current branch and revision as the baseline. On resumption, reconcile the checkpoint before proceeding.
2. Survey the entire scope **breadth-first**. Establish baseline checks, existing failures and comparable measurements. Prioritise opportunities by benefit, supporting evidence and risk.
3. Apply **Autoresearch** to one coherent opportunity at a time in the main conversation.
    - Form a falsifiable hypothesis. Establish the contract and current baseline. Run the smallest reversible experiment that can settle the decision.
    - For defects and unexplained trial failures, invoke the `debug` skill for diagnosis only. Use the findings to decide whether to pursue the improvement.
    - Reject unsupported changes. Restore the last verified state, retain the lesson and try another approach only when evidence warrants it. Continue elsewhere when an avenue is exhausted.
    - For each justified improvement, invoke the `implement` skill separately. Supply the authorised scope, evidence, preservation constraints and acceptance checks. Finish related simplifications and optimisations together. Require comprehensive verification and independent review before committing.
    - Design each commit for independent reversal. Keep inseparable changes together and flag unavoidable dependencies on earlier improvements.
    - Check ownership of every pending change. Stop on unrelated or uncertain edits. Invoke the `commit` skill for this improvement alone. Verify one local commit and a clean working tree before advancing. Reassess affected opportunities against the new revision.
4. Test for **theoretical saturation**. When credible leads run out, verify the combined result and invoke the `code-review` skill for a fresh assessment of the entire agreed scope, including unchanged code. Supply the objectives, constraints and current evidence. Withhold previous verdicts, rejected hypotheses and the checkpoint. Challenge the reviewer to find overlooked opportunities across all three objectives.
5. Adjudicate every finding and walk the coverage again. Reopen affected areas for new evidence, gaps or invalidated decisions. Return to step 3 for credible leads and repeat the whole-scope assessment after changes. Claim saturation only when coverage is complete, verification holds and neither review leaves a material opportunity open.

## Output

Return the following.

- Summarise significant improvements, comparable before-and-after measurements, verification, independent review and the number of improvement commits since baseline inline. Separate production and test size when reporting reductions.
- State why the run stopped. Distinguish saturation, an exhausted external budget and blocked work. Identify outstanding opportunities, decisions and evidence gaps with their consequences and next useful actions.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Every area was examined. Every credible lead has a verified result or an evidenced rejection. No blocker or budget cut-off left work unfinished.
- [ ] The run started clean. Each improvement passed full verification and independent review before its own local commit. Unrelated work remains intact and unavoidable dependencies are disclosed.
- [ ] No experimental changes or temporary tooling remain in the project. Measurements support every claimed gain.
- [ ] Current whole-scope review and final coverage checks support the stated outcome. No run artefacts entered version control.
