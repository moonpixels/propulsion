# Failure isolation

## Minimise an input or sequence

Apply **delta debugging** to a large request, dataset, configuration or sequence of actions. Preserve the original and use the same failure classifier throughout.

1. Split the case into coherent partitions. Preserve syntax, setup and dependencies.
2. Try subsets and their complements from equivalent initial state. Keep a reduction only if it preserves the exact failure.
3. If no reduction works, try finer partitions. Stop when the case is useful for diagnosis or no single remaining unit can be removed at this granularity.

When an import silently loses a row, the first half and second half can each pass alone. If two distant identifiers collide after normalisation, retaining one row from each half can still reproduce the loss. Removing a required header and provoking a parser error teaches nothing about that collision.

A minimal case can expose a necessary combination without identifying why it fails. Trace the remaining interaction and retain the full input for verification.

## Locate a transition

Use **bisection** for ordered revisions, dependency versions or configurations when a stable pass changes to a stable failure.

1. Confirm both endpoints with the same check and comparable toolchain, dependencies and state. Isolate historical runs from the working tree.
2. Test a midpoint and retain the interval containing the transition. Skip untestable states. If outcomes fluctuate, stabilise the classifier before relying on it.
3. Inspect the candidate change and test its predicted effect. If several transitions or skipped states prevent a unique answer, retain that uncertainty.

For an automated `git bisect run` check, map the actual result deliberately.

| Outcome for a missing-row regression    | Exit  |
| --------------------------------------- | ----- |
| Complete export                         | `0`   |
| Same row loss                           | `1`   |
| Incompatible build or unrelated failure | `125` |

A build error passed straight through as `1` can implicate the wrong revision. End your bisect session and restore the original checkout. The first bad revision narrows the search to a change. Trace the specific operation that drops the row.
