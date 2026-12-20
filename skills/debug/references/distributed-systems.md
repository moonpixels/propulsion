# Distributed systems

## Reconstruct one logical operation

Apply **distributed tracing**. Follow a single operation through entry, dispatch, transport, consumption, commit and acknowledgement. Compare the same operation across boundaries before comparing aggregates.

- Distinguish the business operation, request, message, delivery attempt and resulting effect. A retry can change the request ID and keep the operation ID.
- Use trace and span relationships, message metadata and committed versions to establish **happens-before** relationships. Allow for clock skew, sampling, batching and broken trace propagation.
- At each handoff compare what the sender produced with what the receiver consumed. Check routing, schema versions, defaults, serialisation and units.
- Treat missing spans as gaps until capture coverage is known. Use redacted identifiers. Replay only against isolated local targets.

## Locate the first broken guarantee

| Symptom            | Distinguishing check                                                                                                              |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| Duplicate effect   | Match each commit to a distinct publish, delivery, handler and transaction. Inspect retry and idempotency ownership.              |
| Missing effect     | Compare the committed source change, outbound record, routing, dead-letter state, acknowledgement and consumer commit.            |
| Stale read         | Compare committed and served versions. Check replica lag, invalidation and the promised consistency window.                       |
| Reordered updates  | Trace sequence or version per entity through partitioning, retries and concurrent consumers.                                      |
| Timeout            | Follow the remaining deadline across queues, connection acquisition, downstream work and retries. Check cancellation propagation. |
| Partial completion | Identify durable effects before the failure and observe what replay or compensation does to each.                                 |

## Separate a lost reply from a failed operation

When a client times out and retries, keep the same logical operation. Compare two possible executions before recommending a retry.

```text
A   request → timeout before commit → rollback → retry → one commit
B   request → commit → reply lost → retry → second commit
```

A client timeout fits both. For B, correlate authoritative commits and the key used on each attempt. In an isolated harness, drop only the first reply after commit. Predict a second attempt but one durable effect under an idempotent contract. Determine whether the key changed, expired or was checked separately from the write. A longer timeout cannot establish safe replay.
