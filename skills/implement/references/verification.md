# Verify the delivered change

What observable evidence demonstrates that the agreed behaviour works and existing behaviour remains intact?

## Establish the baseline

Inspect relevant test commands, project checks, CI and working changes. Record enough of the initial state to attribute failures and preserve concurrent edits. Run a focused baseline where the existing outcome, risk or likely failures warrant it.

## Verify a repair

- Carry forward the original failure, conditions and predicted observations from diagnosis. After the final change, replay the full case under equivalent conditions. Check both the responsible operation and the outcome for every affected path.
- For intermittent or performance failures, repeat comparable runs. Compare failure rates or measurement distributions and account for variation.
- If replay is impractical, exercise the closest faithful alternative. State precisely what it establishes and what remains unverified. Leave the repair incomplete if the evidence cannot establish the correction.
- If results contradict the diagnosis, undo only the unsupported changes from this attempt. Preserve valid regression protection and unrelated work. Resume the `debug` skill with the new evidence before another repair.

An export now finishes within a longer timeout. If the diagnosis predicted elimination of repeated queries, check the query count and complete output under the original workload. A timeout increase alone leaves the cause intact.

## Use progressive verification

- After each meaningful increment, check the affected behaviour against an independently known expectation. Run focused tests and applicable validators. Investigate unexpected results before building on them.
- Without new tests, exercise the consuming code or inspect a concrete output. For a timeout change, validate the configuration and check the value the client consumes. Compilation alone cannot establish that.
- For relevant visual or interactive changes, use the browser directly. Exercise the changed journey and inspect the rendered result. A successful build alone leaves appearance and interaction unverified.
- After the final simplification, run required project commands, the complete applicable test suite and configured formatting, lint, static analysis, type and build checks. Reuse current results where commands overlap. Include existing browser suites required by project checks.
- Inspect automatic fixes and generated changes. Refresh any evidence they invalidate. Review the final diff, including relevant untracked files, against the agreed scope.

## Resolve failures by ownership

Investigate unexpected failures. Repair introduced regressions wherever they occur. Preserve intended behaviour and the strength of tests and quality checks.

For general implementation, fix existing failures in affected modules. A narrower brief takes precedence. Keep refactors behaviour-preserving and targeted repairs limited to the diagnosed defect across modules. Return separate defects to the caller for independent resolution.

Verify unrelated failures against the baseline or an isolated comparison where needed. Leave them untouched and flag them to the user. A previously failing unrelated check need not block a verified change. If it prevents the relevant suite from running, or a required outcome remains unverified, state exactly what is blocked and leave the work incomplete.

A failed billing test during avatar work needs investigation. If the same test fails on the original code and does not affect avatar checks, disclose it. If it fails because both modules consume a changed helper, fix the regression.
