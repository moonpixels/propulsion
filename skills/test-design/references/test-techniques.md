# Behavioural tests

## Use an independent oracle

Use **Arrange–Act–Assert**. Keep the action visible. Derive expected results from worked examples or externally specified predicates. For a £10 item and a £5 item the total is £15, even if production code later applies the wrong formula.

```js
// Before, repeats production's calculation.
expect(total).toBe(lines.reduce((sum, line) => sum + line.price, 0));

// After, check only the promised response fields.
expect(cart).toMatchObject({ currency: 'GBP', total: 1500 });
```

Use exact equality for an exact-format contract. For generated identifiers, retrieve the created record using the returned ID. A whole-response snapshot often couples independent fields.

## Select cases that can fail differently

Apply **equivalence partitioning** and **boundary value analysis**. For an inclusive seat limit of 1 to 5, test each boundary and its neighbour when both limits carry risk.

```js
// Before, repeats one interior partition.
test.each([2, 3, 4])('accepts %i seats', assertSeatCount);

// After, exercise both acceptance and refusal.
test.each([
    [0, 422],
    [1, 201],
    [5, 201],
    [6, 422],
])('%i seats returns %i', assertSeatResponse);
```

Use a **decision table** for interacting rules and **state transition testing** for lifecycles. Exercise retries and concurrency through reachable entries. A mock that fabricates a forbidden internal state cannot justify a defence.

## Verify absence through a real attempt

For a forbidden rename, prove both refusal and preservation. Without the action, the original name proves nothing.

```js
// Before
expect(await owner.name()).toBe('Ada');

// After
const result = await stranger.rename(owner.id, 'Changed');
expect(result.status).toBe(403);
expect(await owner.name()).toBe('Ada');
```

## Work vertically

For a new reservation rule, finish the successful booking's red, green and refactor cycle before driving refusal. Writing both tests before implementing either is **horizontal slicing**. If one rule already covers the second case, verify its independent value and run it without damaging working code.
