# Intermittent failures

## Turn variation into a controlled input

Capture failures per attempt under the original conditions. Preserve a failing seed, order, schedule or workload. Compare from equivalent starting states. Vary the dimension that would distinguish the leading explanations.

| Signal                    | Technique                 | What to preserve or control                                                |
| ------------------------- | ------------------------- | -------------------------------------------------------------------------- |
| Randomised data           | **Deterministic replay**  | Seed, generator version, generated input and consumption order             |
| Suite-only failure        | **Test isolation**        | Failing order, shared globals, files, listeners, ports and teardown        |
| Expiry or deadline        | **Virtual time**          | Clock source, time zone, boundary instants and pending callbacks           |
| Lost or duplicate updates | **Controlled scheduling** | Participating writers, visibility, transaction boundaries and interleaving |
| Failure under pressure    | **Stress testing**        | Workload shape, parallelism, capacity and failure counts                   |

When a test passes alone, replay the failing order, then reduce the preceding sequence. Identify which earlier test leaves state behind and verify that the affected test actually reads it.

## Force the suspected interleaving

Use barriers or existing scheduler controls to expose the proposed race. For two workers updating different counters in one document, compare sequential completion with this schedule.

```text
A reads {a:0, b:0}       B reads {a:0, b:0}
A writes {a:1, b:0}      B writes {a:0, b:1}
Final state {a:0, b:1}
```

Both reads precede either write. Check whether the second writer replaces the whole document. Longer sleeps can reduce overlap while leaving the lost update possible. A clean race detector run can miss this logical conflict.

## Distinguish readiness from premature completion

When a test reads empty output after 50 ms, inspect the committed state at the promised completion event.

- **Output committed before the event.** If the test reads before completion, wait on that event or a bounded readiness condition.
- **Event emitted before commit.** Correct the producer's completion guarantee. Delaying the consumer masks a broken contract.

Preserve time assertions where elapsed time itself is the requirement.

## Check recurrence

A pause, trace or reduced parallelism can suppress the fault. Compare the forced schedule and the uninstrumented original workload. Report failures per attempt before and after under matched conditions. Choose repetitions in light of the baseline frequency. Ten clean runs give little assurance against a failure previously seen once in a thousand attempts.
