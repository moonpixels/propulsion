# Choosing a design

## Compare two viable boundaries

A checkout needs a shipping quote. Both designs offer `quote(parcel, destination)` and hide the carrier's units, authentication and error codes.

| Design                                    | Where a carrier protocol change lands | Cost and benefit                                                   |
| ----------------------------------------- | ------------------------------------- | ------------------------------------------------------------------ |
| Concrete quotes module                    | Its private integration               | One place to navigate for a single current carrier                 |
| Checkout-owned port and a carrier adapter | The adapter                           | A second contract lets checkout run with distinct current carriers |

Choose the concrete module for one integration unless substitution already matters. Use **Dependency Inversion** and **Ports and Adapters** when policy must run independently of a volatile mechanism. Express the port in domain language. A mirror of the vendor SDK exposes the same protocol twice.

## Keep decisions and effects coherent

Use a **Functional Core, Imperative Shell** when deterministic rules have useful inputs and outcomes of their own. Let a renewal operation load the account, evaluate eligibility at a supplied instant and apply the result. Keep the transaction, effect order and failure recovery under one owner. A single comparison rarely needs a policy class.

## Make illegal states unrepresentable

When completion means a timestamp exists, keep one fact.

```js
// Before, these facts can disagree.
const work = { complete: false, completedAt: instant };

// After, derive completion from the timestamp.
const work = { completedAt: instant };
const complete = work.completedAt !== null;
```

If cancellation has a separate reason and permitted transitions, use **algebraic data types** or equivalent explicit variants. Derive redundant flags. Keep required wire formats at the boundary.

## Choose the dependency direction

Use **Bounded Contexts** where the same term carries different rules. Share identity between sales and support without forcing pricing tiers and ticket permissions into one customer model.

Prefer **Composition** when collaborators own distinct capabilities. Apply the **Liskov Substitution Principle** to inheritance. A read-only view cannot fulfil a contract that promises writes. Narrow the contract or delegate reads. Keep framework inheritance that honours its lifecycle.
