# Search for broken promises

Use **invariant analysis**. Identify what must hold at each boundary. Seek a reachable input or sequence that breaks it. Derive the expected result independently of the suspect code.

| Risk                          | Probe                                                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Boundaries and representation | Compare empty, first, last and just-outside values. Follow rounding, units, time zones and inclusive limits across conversions. |
| Authorisation                 | Follow the same operation through UI, API, jobs and cache hits. Vary actor and tenant while keeping the resource fixed.         |
| Concurrency                   | Interleave two reads and writes. Identify the atomic decision and the invariant enforced at commit.                             |
| Retries and partial failure   | Interrupt after a side effect but before acknowledgement. Replay the same request. Check idempotency, rollback and ordering.    |
| Resource lifetimes            | Trace cancellation, errors and early returns. Check release of locks, handles, subscriptions and pending work.                  |
| Data integrity                | Compare write, read and export paths. Follow missing relationships, duplicate records, stale reads and failed transitions.      |

Use controlled local probes. Prefer a deterministic schedule over hoping a race occurs. Require a supported expectation, trigger, causal mechanism and observable consequence.

For two cancellation paths that refund differently, a documented common refund rule establishes a defect in the divergent path. Conflicting policies without an authoritative rule require a product decision. Preserve both paths while that decision is open.
