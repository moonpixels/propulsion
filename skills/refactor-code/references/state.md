# State and representation

## Remove synchronisation

**Replace Derived Variable with Query** for cheap facts that must always follow the source. Keep a historical snapshot when the contract requires the earlier value.

```js
// Before, every mutation must update both fields.
this.lines = lines;
this.lineCount = lines.length;

// After, on the owning class
get lineCount() {
    return this.lines.length;
}
```

Preserve serialisation and notification behaviour. Remove redundant setters and invalidation code. Keep a cache only for an evidenced cost and a reliable invalidation rule.

Remove a **Temporary Field** by keeping per-call data local. Replace `this.total = sum(rows)` followed by `format(this.total)` with `format(sum(rows))` when nothing observes the field. This prevents concurrent calls sharing scratch state.

## Give data meaning

Use **Replace Array with Object** when positions encode unrelated facts. Use **Replace Primitive with Object** when a value has recurring validation, units or operations.

```js
// Before, callers interpret the positions.
const amount = formatMoney(row[1], row[2]);

// After, decode once at the input boundary.
const [, minorUnits, currency] = row;
const amount = formatMoney({ minorUnits, currency });
```

Keep homogeneous sequences as collections. Use **Replace Magic Number with Symbolic Constant** for a stable policy such as `maximumAttempts`. A local, obvious zero rarely deserves an alias.

## Decide who owns identity

- **Change Value to Reference** when each appearance of one customer must observe live changes. Resolve a stable identity through one owner. Avoid turning an invoice's historical address into a live customer lookup.
- **Change Reference to Value** for interchangeable immutable facts. Copy or construct values with the required equality semantics. Preserve identity when consumers observe updates by reference.
- Prefer one-way associations. **Change Bidirectional Association to Unidirectional** when one side can derive the reverse lookup cheaply. Add the reverse association only for a real traversal requirement and give one operation responsibility for both ends.
- Use **Duplicate Observed Data** only where a UI needs an editable draft separate from committed state. Establish initial copy, save, discard and conflict behaviour. Derive a read-only view directly.

## Protect mutation

Apply **Encapsulate Field** or **Self Encapsulate Field** where writes must preserve an invariant. Route internal writes through the same protection if they can bypass it. **Remove Setting Method** for facts fixed at construction. Keep simple records direct when no policy is involved.

Use **Encapsulate Collection** when exposing a live collection bypasses a rule.

```js
// Before
team.members.push(person);

// After
team.addMember(person);
```

Move the existing membership rules with the write and close bypasses. Return a read-only view or a copy as the contract allows. A shallow copy still exposes mutable elements.
