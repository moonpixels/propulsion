# Verify the delivered change

What observable evidence demonstrates that the agreed behaviour works and existing behaviour remains intact?

## Establish the baseline

Inspect relevant test commands, project checks, CI and working changes. Record enough of the initial state to attribute failures and preserve concurrent edits. Run a focused baseline where the existing outcome, risk or likely failures warrant it. For a repair, capture the original failure and repeat the same check after implementation.

## Use progressive verification

- After each meaningful increment, check the affected behaviour against an independently known expectation. Run focused tests and applicable validators. Investigate unexpected results before building on them.
- Without new tests, exercise the consuming code or inspect a concrete output. For a timeout change, validate the configuration and check the value the client consumes. Compilation alone cannot establish that.
- For relevant visual or interactive changes, use the browser directly. Exercise the changed journey and inspect the rendered result. A successful build alone leaves appearance and interaction unverified.
- After the final simplification, run required project commands, the complete applicable test suite and configured formatting, lint, static analysis, type and build checks. Reuse current results where commands overlap. Include existing browser suites required by project checks.
- Inspect automatic fixes and generated changes. Refresh any evidence they invalidate. Review the final diff, including relevant untracked files, against the agreed scope.

## Resolve failures by ownership

Investigate every failure. Repair introduced failures wherever they occur and existing failures in affected modules. Preserve the intended behaviour and the strength of tests and quality checks. Resolve material intent changes with the user before proceeding.

Verify unrelated failures against the baseline or an isolated comparison where needed. Leave them untouched and flag them to the user. A previously failing unrelated check need not block a verified change. If it prevents the relevant suite from running, or a required outcome remains unverified, state exactly what is blocked and leave the work incomplete.

A failed billing test during avatar work needs investigation. If the same test fails on the original code and does not affect avatar checks, disclose it. If it fails because both modules consume a changed helper, fix the regression.
