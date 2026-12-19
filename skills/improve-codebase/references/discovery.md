# Find opportunities across the whole scope

## Map coverage before diving in

- Trace capabilities from supported entry points through callers, stores and external effects. Include jobs, UI, tests, configuration, generators, build and delivery paths. Identify shared owners and work repeated across boundaries.
- Map each in-scope path to a capability or explain its exclusion. Inspect generated and third-party behaviour through the sources the project controls. For narrow requests, trace outside consumers for compatibility. Seek agreement before expanding edits.
- Derive intended behaviour from requirements, contracts, callers and meaningful tests. Record the checks and representative workloads that can establish preservation.
- Survey every area for maintenance burden, incorrect outcomes and wasted work. Record the evidence even where nothing changes. Mark an area examined only after following its leads through consumers and effects.

## Rank and revisit

Use **risk-based prioritisation**. Investigate credible data loss or incorrect results early. Combine reach, frequency, cost, confidence and reversibility. Use incident evidence, profiles, existing complexity tools and version history to locate hotspots. Inspect quiet paths too.

Ask where a local improvement could remove work elsewhere. A shared loader may eliminate repeated lookups in several screens. Revisit every affected screen after changing it, including screens previously cleared. Check ordering and authorisation as well as request counts.

At the final walk, reconcile the map with the current tree, including additions and removals. Trace representative success, refusal, retry and failure paths end to end. Which boundary or unchanged consumer could overturn a conclusion?
