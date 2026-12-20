# Locate and measure avoidable cost

## Start with the workload

Choose a representative operation, input distribution, scale and concurrency. Define the relevant unit per completed result. Check output, side effects and error rate. Which part of the user's wait or the system's cost could actually change?

Use existing profilers, traces and benchmarks first. Build temporary local probes or representative datasets where evidence is missing. Require agreement before adding permanent measurement infrastructure or dependencies.

## Follow the critical path

| Signal          | Investigation                                                                                      | Candidate improvement                                                        |
| --------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| CPU time        | Sample stacks and count calls. Vary input size to expose growth.                                   | Eliminate repeated parsing, nested searches or sorting of unused results.    |
| Waiting         | Correlate spans with I/O, queue depth and lock duration.                                           | Batch round trips, shorten contention or overlap genuinely independent work. |
| Memory          | Compare allocation profiles, peak usage and retained objects after equivalent cycles.              | Bound buffering, stream results or release retained state.                   |
| Throughput      | Increase offered load and track completed work, errors and tail latency. Check the load generator. | Address the saturated resource before increasing concurrency.                |
| Builds and jobs | Trace repeated tasks, invalidations, transfers and serial dependencies.                            | Skip redundant work while preserving inputs, outputs and reproducibility.    |

## Compare like with like

Use **controlled benchmarking**. Keep input, environment, build settings and concurrency comparable. Separate cold and warm paths. Await completion and consume lazy results. Measure separately from intrusive profiling.

Repeat runs, interleave baseline and candidate where drift matters and compare distributions. Include tail latency for stalls. Treat changes inside normal variation as inconclusive. Recheck the original workload and adjacent costs on the delivered revision.

When batching requests cuts network calls but increases queueing, compare end-to-end latency and peak memory under realistic concurrency. A faster isolated function cannot establish a faster request.
