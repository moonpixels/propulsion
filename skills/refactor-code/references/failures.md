# Validation and failures

## Establish the actual guarantee

Apply **Design by Contract**. Through which supported execution path can this condition actually occur? Trace construction, alternate entries and mutations. A failing mock, static annotation or type assertion alone proves no runtime path.

Use **Parse, Don't Validate** to convert untrusted input into a usable representation at the boundary. **Make Illegal States Unrepresentable** where the language allows. Apply **Fail Fast** to invalid input before dependent effects. Keep external payload, persisted data, environment and provider checks where trust changes.

If every entry already parses a finite timeout and the value stays immutable, trust it internally.

```js
// Before, inside the private operation.
if (typeof timeout !== 'number' || !Number.isFinite(timeout)) {
    throw new Error('Invalid timeout');
}
return wait(timeout);

// After
return wait(timeout);
```

Keep boundary validation if any path can bypass parsing. At a JavaScript boundary, `Number.isFinite` already rejects non-numbers. The global `isFinite` coerces values. Verify the actual predicate, type narrowing, getters and evaluation count before deleting a guard.

Use **Introduce Assertion** to express a consequential internal invariant at its owner when a violation needs immediate diagnosis. Avoid repeating a proof already guaranteed by construction.

## Propagate unexpected failures

What can this code meaningfully do about the failure that existing error handling cannot? Rely on **centralised error handling** and **exception propagation** when no local recovery is required.

```js
// Before
try {
    return await provider.submit(order);
} catch (error) {
    throw error;
}

// After
return await provider.submit(order);
```

Preserve required cleanup, cancellation, translation, reporting and asynchronous ordering. Dropping `await` can change when `finally` runs.

Challenge optional chaining and defaults. If every order has a total, use `order.total`. Retain the fallback for genuinely optional input. Changing an observable fallback, swallowed exception or error code requires an agreed behaviour change.

## Choose the error channel deliberately

- **Replace Error Code with Exception** for an unexpected failure the caller cannot handle locally when the framework supports propagation. Migrate all callers and preserve the external error contract. Keep idiomatic result types where required.
- **Replace Exception with Test** for expected outcomes with a reliable predicate, such as a declined payment. Use the provider's actual result. A preflight balance check cannot predict a later charge.

## Keep credible protection

A second check earns its place when the fact can change. Recheck authorisation, current state or file ownership at the point of effect when stale decisions can cause harm. Preserve transactions, uniqueness guarantees, idempotency and compensation where credible interleavings risk data loss or repeated effects.

For a deletion job, the user may have reselected a file since enqueueing. Removing the current-path check can delete a live file. Monitoring after deletion cannot restore it.
