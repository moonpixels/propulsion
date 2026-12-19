# Decide whether to keep a change

## Design a discriminating experiment

Apply the **scientific method**. State the mechanism, predicted improvement and observation that would disprove it. Decide what must stay true and what would justify the cost before seeing the result.

| Claim             | Evidence that earns implementation                                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Simpler           | A concrete responsibility, decision or maintenance cost disappears. Supported outcomes, errors and effects survive.                                   |
| Correct           | An authoritative expectation and diagnosis explain a reachable failure. Carry the original case and confirmed variants into verification.             |
| Faster or cheaper | Equivalent work produces a repeatable gain outside normal variation, or a deterministic reduction in the resource claimed. Check for displaced costs. |

Use the least invasive decisive evidence. A consumer trace can establish disuse. A local replay can demonstrate a defect. For measurements, vary one cause at a time and use representative inputs plus a contrasting case. Check correctness separately from speed.

Keep probes, datasets and instrumentation disposable. Use isolated local data. Remove probes and trial edits before delivery. Carry the evidence into implementation so eligible regression tests can fail against the original code. Verify the delivered result against the prediction.

## Account for the trade-off

Exhaust simpler options first. Would the demonstrated benefit justify maintaining this extra complexity? Include failure modes, storage, write load, memory, invalidation and operational cost. Reject negligible gains that require lasting machinery.

For a list of 100 orders, replacing 101 queries with two establishes fewer queries if the ordered results and access rules match. Claim lower latency only when equivalent timing runs demonstrate it.

## Learn from failure

Invoke the `debug` skill for unexplained failures. If a trial or delivery fails, undo only that attempt's edits, including generated files. Confirm the previous behaviour and working state. Preserve concurrent work. If recovery is uncertain, stop before further changes.

Record what contradicted the prediction. What new evidence makes another attempt worthwhile? Retire disproved or disproportionate approaches. Keep promising but untestable changes open with the missing evidence. Never commit an unsuccessful experiment to clear the tree.
