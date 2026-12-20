---
name: upgrade-dependencies
description: Upgrade project dependencies and modernise the code that uses them. Use when asked to update packages, frameworks, runtimes, build tools, CI dependencies, container images or installed skills.
disable-model-invocation: true
---

# Upgrade dependencies

## Overview

Upgrade every in-scope dependency to the latest stable release allowed by the agreed constraints. Preserve user-facing behaviour and use the upgraded capabilities to simplify the codebase.

## References

Read each reference when its condition applies.

- [Discovery](references/discovery.md) before inventorying project dependencies.
- [Targets and sequencing](references/targets.md) when assessing available upgrades or resolving constraints.
- [Migration and modernisation](references/upgrade-techniques.md) before researching the first batch.
- [Verification and recovery](references/verification.md) before changing any project files.

## Rules

Apply every relevant rule.

- Treat explicit invocation as authorisation for routine project upgrades, including major package and framework releases. Honour user limits and deliberate project restrictions. Leave global installations, machine configuration, commits, publication and deployment alone.
- Obtain user agreement for major environment upgrades, changes to external build, hosting, deployment or operational requirements, changes to platform support, dependency replacements, destructive migrations or significant architectural changes.
- Invoke the `elicit` skill to resolve material decisions before affected work. Surface known decisions together with current and proposed versions, impact, dependent upgrades and a recommendation.
- Adapt application code to preserve user-facing behaviour on the target release. Migration effort and changed defaults never justify settling for an older version.
- Preserve existing work and security controls. Never force resolution, bypass compatibility checks or weaken integrity guarantees to make an upgrade pass.

## Steps

Complete these steps in order.

1. Discover project-owned dependencies and linked version declarations. Identify the actual environment and working changes. Run baseline project checks and available security audits.
2. Choose targets and plan reversible batches. Prioritise security fixes and prerequisites. Resolve known user decisions upfront. When a replacement is needed, invoke the `select-packages` skill to evaluate alternatives before seeking agreement.
3. If no change is available within scope, report the evidence and any blockers. Otherwise invoke the `implement` skill once for the whole authorised change. Supply the targets, scope, constraints, baseline, decisions and verification requirements. Run the remaining steps inside that workflow. Treat each batch as an increment.
4. For each batch, apply **incremental migration**.
    - Invoke the `research` skill for the batch. Require version-specific evidence covering the whole upgrade interval for every directly managed dependency before changing it.
    - Checkpoint the current state. Use native upgrade tooling. Complete required migrations, then apply justified modernisation throughout affected usage.
    - Verify the batch before advancing. Diagnose failures, recover unsuccessful changes and continue independent upgrades where safe.
5. Reproduce the final installation, repeat audits and outdated discovery, and reconcile every in-scope item. Require comprehensive verification and independent review of the combined change through the active implementation.

## Output

Return the following.

- Summarise significant upgrades, simplifications, removals, verification, review and security findings inline. For each constrained target, name the newer release and the constraint. Explain each outstanding upgrade, unresolved vulnerability or verification gap with its consequence and next action. Link decisive sources where useful. Leave routine version changes in the diff. Create no report files.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Every retained in-scope dependency resolves to its latest stable release within agreed constraints. Any unmet target leaves the upgrade incomplete. Material changes have user agreement.
- [ ] Release evidence covers every direct upgrade. All applicable migrations and justified simplifications are complete.
- [ ] For changes, the installation is reproducible, checks establish compatibility and preserved behaviour, and independent review covers the final result.
- [ ] No unsuccessful batch changes remain. Security findings, blocked work and unverified environments are explicit.
