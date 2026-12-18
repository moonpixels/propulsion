# Functions and algorithms

## Choose the direction

Use **Extract Function** (Extract Method) when a name can hide a complete calculation. Preserve rounding at the basket level.

```js
// Before
const due = Math.round(lines.reduce((n, line) => n + line.net, 0) * rate);
sendReceipt(due);

// After
function taxOnBasket(lines, rate) {
    const net = lines.reduce((sum, line) => sum + line.net, 0);
    return Math.round(net * rate);
}
sendReceipt(taxOnBasket(lines, rate));
```

Use **Inline Function** (Inline Method) when the reader must open a wrapper to discover it adds nothing. Replace `receiptAmount(lines, rate)` with `taxOnBasket(lines, rate)` if that is its whole contract. Retain a boundary that fixes a policy, translates errors or supports independent callers.

## Clarify intermediate values

Use **Split Temporary Variable** when a name changes meaning. Use **Remove Assignments to Parameters** to separate the input from the result.

```js
// Before
amount = amount - discount;
amount = amount + tax(amount);
return amount;

// After
const discounted = amount - discount;
return discounted + tax(discounted);
```

- **Extract Variable** to name a domain fact inside a compound condition. **Inline Variable** (Inline Temp) for an alias like `const rows = items` that adds no meaning.
- **Replace Temp with Query** when several operations need an inexpensive, pure fact. Keep a snapshot when its value must survive mutation. **Replace Query with Temp** for expensive repeated work when the inputs stay fixed.
- **Replace Function with Command** (Replace Method with Method Object) when a complex calculation needs several cooperating steps sharing per-run state. Create one instance per operation. **Replace Command with Function** when the object carries only arguments to one call.

## Split work only at meaningful boundaries

Use **Split Phase** when one traversal mixes validation with constructing a persistence batch. Preserve the first error and zero writes on invalid input. Here the batch only appends parsed invoices to a dense array.

```js
// Before
const batch = new Batch();
for (const row of rows) batch.append(parseInvoice(row));
await batch.commit();

// After
const invoices = rows.map((row) => parseInvoice(row));
await commitBatch(invoices);

async function commitBatch(invoices) {
    const batch = new Batch();
    for (const invoice of invoices) batch.append(invoice);
    await batch.commit();
}
```

Keep the original if batch construction has observable effects before parsing, or separation adds no useful boundary. For **Split Loop**, prove the traversals are independent. Keep a single pass for a consumable stream, interleaved effects or a measured throughput requirement.

Use **Replace Loop with Pipeline** for a clear transformation on a bounded collection. Prefer a direct loop when a pipeline obscures early exit or creates large intermediates.

## Substitute Algorithm

For string IDs in first-seen order, reuse the language's collection semantics.

```js
// Before
const unique = [];
for (const id of ids) {
    if (!unique.includes(id)) unique.push(id);
}

// After
const unique = [...new Set(ids)];
```

Check equality, order, memory, duplicates and laziness. A set of records compares identity in JavaScript. A requirement to deduplicate by a record's key needs a different operation.
