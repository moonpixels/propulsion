# Investigation

## Recognise the failure

Define a **test oracle** from the intended contract. Use the supported entry point closest to the report. Preserve the inputs, invocation, revision, effective settings and state needed to replay it before clearing caches, restarting or changing versions.

For an ordered export missing its last row, use the expected rows to distinguish three outcomes.

| Result                                  | Classification            |
| --------------------------------------- | ------------------------- |
| Export succeeds but omits the final row | Same failure              |
| All expected rows appear in order       | Pass                      |
| Export cannot open its destination      | Inconclusive for row loss |

A temporary reproducer can isolate the problem. Check that it exercises the same path and fails for the same reason. Leave permanent coverage decisions to implementation.

## Locate the first divergence

Apply **backward slicing**. Start at the wrong result. Follow only the producers, control decisions and earlier writes that determine it. Close the gap between the last valid state and the first invalid one. Inspect callers when a failing operation received an already invalid value.

| Missing observation               | Targeted probe                                                   |
| --------------------------------- | ---------------------------------------------------------------- |
| Which operation changed a value?  | Watchpoint on the write, with its call stack                     |
| Which input selected this branch? | Conditional breakpoint at the decision                           |
| Where was a field lost?           | Compare the same item on entry and exit at successive boundaries |
| Which path handled this request?  | Trace the request identity through dispatch and effects          |

Prefer existing traces. For temporary instrumentation, tag probes for removal and capture only the distinguishing fields. Check whether instrumentation changes timing or state.

## Compare like with like

Use **differential debugging**. Match a working execution on contract, input, lifecycle and environment. Compare setup, state, control flow and teardown. Vary suspected differences independently. A working example may simply avoid the trigger.

When a search returns the previous tenant's results, compare the same query across tenants with a cold then warm cache.

```text
                           First search   Second search
Tenant at handler          A              B
Cache lookup key           q              q
Database query             A              skipped
Rows returned              A              A
```

The key loses the tenant distinction. Test whether B receives its own rows on a cold lookup, then vary only the tenant on a warm lookup. Filtering the returned rows could hide the leak while still denying B its own results.

## Assess captured evidence

Match the capture to the deployed revision, source mapping, input and execution identity. Check sampling and missing events. A crash frame can locate the reader of invalid state. A trace showing the writer, the wrong value and its uninterrupted path to that reader can establish the cause. If another writer could intervene, seek the missing observation before selecting a repair.
