# Ownership and delegation

## Gather a scattered decision

Use **Move Function** (Move Method) and **Move Field** when a rule depends on another owner's representation. For warehouse labels and delivery quotes that require the same weight, put the calculation with the order.

```js
// Before, repeated across consumers.
const grams = order.lines.reduce(
    (sum, line) => sum + line.product.grams * line.quantity,
    0,
);

// After
const grams = order.weightGrams();
```

Keep the carrier's weight limit with delivery. A plain transfer record that carries fields without decisions can stay a record. Move the rule to its actual owner even when the language uses free functions.

Use **Combine Functions into Class** or a cohesive module for operations that share invariants. Use **Combine Functions into Transform** when several pure derivations of one input can be computed together and the result should represent a snapshot.

## Separate or reunite responsibilities

- **Extract Class** or module for an independent reason to change. Move carrier authentication, wire formats and errors out of invoicing together. Keep invoice grammar with invoicing.
- **Inline Class** if the remaining type only stores another object's internals and adds no meaningful boundary. Preserve identity, lifetime and framework registration.
- **Split Phase** when one grammar and several independent uses are interleaved. Parse into a small stable representation once. Avoid a separate service for each parsing step.

## Hide knowledge without adding forwarding layers

Use **Hide Delegate** when clients repeatedly navigate a representation that belongs to the owner.

```js
// Before
const recipient = caseFile.assignment.team.lead.email;

// After
const recipient = caseFile.escalationAddress();
```

Use **Remove Middle Man** for a pass-through when consumers already depend on the actual service. Replace `manager.send(message)` with `mailer.send(message)` if the manager adds no policy. Keep an adapter that translates protocols, enforces access or protects callers from an unstable dependency.

## Adapt an incomplete library

Check the installed version's native operation first. Use **Introduce Foreign Method** for one missing behaviour, implemented as a local function beside the consumer. Use **Introduce Local Extension** for recurring conversions that warrant a cohesive adapter.

For a provider returning minor units, map to the application's money type at the integration boundary. Avoid patching the vendor prototype or mirroring every method. If the provider now supplies the required conversion, verify rounding and errors before retiring the adapter.
