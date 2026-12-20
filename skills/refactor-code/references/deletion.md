# Delete the whole obsolete path

## Prove disuse

For **Remove Dead Code**, trace imports and consumers, public contracts, framework discovery, reflection, configuration, registrations, generated sources and initialisation effects. A text search can miss a job registered by name. A public library can have consumers outside the repository.

For **Speculative Generality**, check the supported variation. If every reachable call uses final output and drafts have no other entry, simplify the entire chain.

```js
// Before
function render(invoice, draft = false) {
    return draft ? renderDraft(invoice) : renderFinal(invoice);
}
send(render(invoice));

// After
send(renderFinal(invoice));
```

Remove the unused option, renderer, templates, exclusive dependencies and fixtures. Keep the variant if an authorised CLI flag selects drafts. During migrations, remove the old API after migrating the last supported consumer.

## Delete effects only when obsolete

Discarding a result leaves the operation's effects intact. If `reserve(order)` writes stock, use **Remove Dead Assignment**.

```js
// Before
const ignored = await reserve(order);

// After
await reserve(order);
```

Delete the call itself only when no contract depends on its effects, failure or timing.

## Delete commentary that compensates for names

Use **Rename Variable** to reveal intent when a comment merely decodes an abbreviation.

```js
// Before
// Number of unresolved claims.
const n = openClaims.length;

// After
const unresolvedCount = openClaims.length;
```

Remove commented-out implementations and stale migration notes. Keep public documentation, legal notices and non-obvious reasons such as a provider's ordering constraint.
