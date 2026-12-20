# Performance and resources

## Establish a fair baseline

Define the user-visible measure and expected threshold or known good baseline. Match input shape and size, build, environment, warm-up, cache state, concurrency and duration. Count completed work, errors and correct output. Check that the harness awaits asynchronous work and consumes lazy results.

Use repeated runs. Interleave baseline and candidate where drift matters. Compare relevant distributions, including tail latency when users report stalls. Treat differences within normal variation as inconclusive. Separate diagnostic profiling from timing runs when probes affect the result.

## Find the limiter

Apply the **USE Method** to each plausible resource. Check utilisation, saturation and errors. Trace the critical path to distinguish active work from waiting.

| Suspected cost    | Evidence to seek                                                   | Misleading shortcut                                           |
| ----------------- | ------------------------------------------------------------------ | ------------------------------------------------------------- |
| CPU               | Call stacks and invocation counts under representative load        | Equating the hottest function with the source of excess calls |
| I/O or contention | Wait traces, lock holders, blocked time and queue depth            | Inferring spare capacity from low CPU                         |
| Database          | Query counts, cardinality, actual plans and waits                  | Timing a single query in isolation                            |
| Memory            | Allocation rate and retaining paths at equivalent lifecycle points | Calling every growing heap a leak                             |
| Pool exhaustion   | Acquisition waits, occupancy, releases and timeouts                | Raising limits before checking resource ownership             |
| Throughput        | Offered load, completed work and errors at each stage              | Mistaking a saturated load generator for a service ceiling    |

## Test the link to the symptom

When an export slows down and a profile shows repeated serialisation, trace why it runs twice. If the first result is discarded, check for required effects before bypassing only that pass in a disposable run.

- **Prediction.** One serialisation, identical ordered output and lower end-to-end latency under the same load.
- **Counterevidence.** CPU work falls but latency stays within baseline noise. Investigate waiting or another limiter before attributing the slowdown to serialisation.

For suspected memory retention, repeat the same open and close cycles. Compare snapshots after equivalent collection conditions. Trace a retained object to its owner. A listener that still holds a closed panel predicts one more retained panel per cycle. A bounded cache should level off. Exclude references held by the diagnostic console itself.
