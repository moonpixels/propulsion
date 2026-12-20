# Decide what earns protection

## Judge the consequence, even for a one-line change

| Change                                          | Decision                                            | Evidence                                                       |
| ----------------------------------------------- | --------------------------------------------------- | -------------------------------------------------------------- |
| Change a timeout from 20 to 30 seconds          | Validate and exercise the configured client         | An assertion reading the same literal duplicates configuration |
| Restrict anonymous access through configuration | Cover a rejected anonymous request if missing       | A syntactically valid policy could expose private data         |
| Change a label or colour                        | Inspect the rendered result                         | Pinning incidental wording or styling makes routine edits fail |
| Repair keyboard access                          | Cover the affected interaction where reliable       | A visually correct control can remain unusable                 |
| Add standard required-field validation          | Reuse existing invalid-request coverage if adequate | Repeating the framework's own validator tests adds little      |
| Fix duplicate charges after retry               | Reproduce the retry and observe one charge          | A successful response alone cannot detect duplication          |
| Simplify an already covered operation           | Rerun its tests                                     | Preserving behaviour creates no new promise                    |

For a risky refactor without adequate coverage, establish the preservation contract first. Use a focused comparison or an agreed characterisation case if its continuing value justifies retention. Avoid a new coverage campaign for routine maintenance.

## Remove obsolete work completely

When an export format is retired, delete its tests, snapshots and exclusive fixtures with it. Skip assertions that the old handler, option or file is absent. If the product explicitly promises a migration warning for old clients, exercise that warning.

**Test smells** include repeated cases, internal call assertions, sprawling snapshots, excessive doubles and unused fixtures. Before deleting a brittle test, identify any real protection to transfer.

```js
// Before, asserts the routing of a write.
expect(repository.insert).toHaveBeenCalledWith(order);

// After, observe the promised result through a supported read.
expect(await orders.find(id)).toMatchObject({ total: 1500 });
```

If an existing case already observes that result after the write, delete the redundant test outright.
