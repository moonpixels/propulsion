# Optimise the database workload

## Trace requests to plans

- Capture query counts, repeated shapes, bindings, returned rows and time per operation. Check lazy loads, loops, pagination, oversized projections and repeated writes.
- Use **execution plan analysis** on representative local data. Compare estimated and actual cardinality, rows examined, loops, access paths, sorts, spills and join order. Check statistics and data skew. Remember that analysing a plan can execute the statement.
- Separate time spent executing from pool waits, locks and transaction duration. Trace contention under concurrent access. Preserve isolation, consistency and retry semantics.

## Test the cheapest correction

Remove redundant calls before tuning individual queries. For **N+1 queries**, test batching or eager loading against row multiplication, memory and tenant boundaries. Preserve ordering, duplicates, null handling and pagination.

Check **sargability** before adding an index. For a day filter on an indexed timestamp, compare the plan for a function on the column with a range on the original value.

```sql
-- Before
WHERE DATE(created_at) = :day

-- After
WHERE created_at >= :start AND created_at < :next_start
```

Derive both boundaries using the original calendar and time zone. Verify exact boundaries and clock changes. Keep the rewrite only if results match and the target engine demonstrates a benefit.

## Justify schema changes

Inspect existing keys, overlapping indexes, predicate selectivity, column order and sort requirements. A sequential scan can be cheaper for a small table or a broad predicate. Compare plans and timings across typical and skewed values.

For a justified non-destructive change, use project migrations. Rehearse application and recovery on a disposable local database. Measure read gains alongside write amplification, storage, build time and locking. Check other queries sharing the table.

Require agreement before dropping an index, changing data semantics or incurring material operational risk. Without representative evidence, report the hypothesis and missing workload. Leave the schema unchanged.
