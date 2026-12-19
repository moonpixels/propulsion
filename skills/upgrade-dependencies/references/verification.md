# Verification and recovery

## Checkpoint each batch

Use **checkpointing** before mutation. Preserve the exact pre-batch state, including user edits, lockfiles, generated files and earlier verified work. Know how to restore the installation as well as tracked files. Use an isolated copy where a tool might overwrite existing work. A source rollback cannot undo a data migration.

## Verify the increment

- Compare requested, declared and resolved versions. Inspect dependency graph changes, sources, checksums, lifecycle scripts, CI permissions and codemod output. Investigate unexpected changes before accepting them.
- Check peer and platform requirements, compiler diagnostics and deprecations. Exercise the affected behaviours and run focused checks plus any mandatory project checks. Resolve regressions before dependent work.
- Distinguish baseline failures from new ones. A successful install or unchanged exit code alone cannot demonstrate a working migration.

## Recover without losing progress

Use the active implementation's debugging process for unexplained failures. Repair missed migrations or compatibility issues and repeat the checks against the same target. If a new environment requirement emerges, resolve it with the user before revising the target.

Before retrying from a failed state, restore only that attempt's changes. Regenerate the installed state from the checkpoint's lockfiles and verify the previous behaviour. Preserve concurrent edits. If restoration is uncertain, stop affected work and report the exact risk.

For example, if a plugin upgrade fails after a verified formatter upgrade, restoring the lockfile from the last Git commit could undo both upgrades and a user's earlier edits. Restore the pre-plugin state and verify the formatter still resolves to its upgraded version.

## Verify the whole result

Use the owning tool's clean, locked installation in a suitable environment. Where no lockfile is intended, verify a fresh resolution against the project's declared constraints. Inspect the resulting graph and check actual runtime and platform requirements.

Run available audits again and compare findings. Repeat discovery across all original surfaces. For each remaining update, identify the constraint, evidence and next action. Include target-environment checks in final implementation verification.

A CI pin for PHP 8.5 and a passing local suite on PHP 8.4 establish only the configured target and local result. Exercise 8.5 where possible. Disclose untested environments and leave any required but unverified outcome incomplete.
