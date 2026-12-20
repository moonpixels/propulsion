# Interfaces and calls

## Say what callers intend

Apply **Rename Method** or **Change Function Declaration** across equivalent operations. For senders with identical contracts, align `deliver(message)` and `send(message)` on one domain verb. Keep real differences in acknowledgement and retry semantics visible.

Use **Replace Parameter with Explicit Methods** for a flag selecting distinct operations.

```js
// Before
await send(invoice, true);
await send(invoice, false);

// After
await sendReminder(invoice);
await sendReceipt(invoice);
```

Use **Parameterise Function** in the opposite direction when operations differ only in one meaningful value. Two identical discount calculations with different rates can share `discount(total, rate)`. Avoid a mode parameter that branches throughout the function.

## Reduce caller knowledge

- **Remove Parameter** when no supported implementation needs the value. Preserve side effects in argument expressions and check callback signatures.
- **Replace Parameter with Query** when the owner already knows the answer. For a quote using its own currency, prefer `quote.total()` over `quote.total(quote.currency)`.
- **Add Parameter** or **Replace Query with Parameter** when a real caller owns the decision, such as the instant at which several policies must agree. Avoid threading unused context through unrelated layers.
- **Preserve Whole Object** when several calls depend on the same cohesive concept. Pass an order to its pricing rule. Keep the payment provider unaware of the entire order if it only needs an amount.

Use **Introduce Parameter Object** for coupled values that recur and share constraints.

```js
// Before
const slots = available(start, end, zone);
reserve(slots[0], start, end, zone);

// After
const window = bookingWindow(start, end, zone);
const slots = available(window);
reserve(slots[0], window);
```

Keep independent inputs separate. An unstructured options bag hides the same burden.

## Control effects and construction

**Separate Query from Modifier** when reading unexpectedly changes state. Give independent reads and writes explicit contracts. Retain atomic operations such as claiming a queued job where separating select and claim creates a race.

**Hide Method** when callers can violate sequencing by invoking an internal stage. Migrate public callers before narrowing access. Use **Replace Constructor with Factory Function** to hide meaningful construction choices.

```js
// Before, repeated conversion at each caller
const fee = new Money(parseMinorUnits(input), currency);

// After
const fee = Money.fromInput(input, currency);
```

Keep a direct constructor when construction is already clear. A forwarding factory adds a layer without removing a decision.
