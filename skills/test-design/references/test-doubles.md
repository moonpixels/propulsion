# Fixtures and test doubles

Use the framework's own factories, fake services, request clients and database isolation first. Reuse established fixtures. Create only the missing arrangement needed for an eligible promise. Keep valid defaults in factories and relevant overrides in the test.

## Keep the application real

For checkout, exercise routing, pricing, persistence and the provider adapter. Intercept the external request using a contract-faithful response. A cast cannot establish fixture fidelity.

```js
// Before, bypasses pricing and the adapter.
pricing.total = mockReturning(1500);
await checkoutInternal(cart);
expect(pricing.total).toHaveBeenCalled();

// After, seed a real cart and fake only the external provider.
const cart = await carts.create({ total: 1500 });
payments.respondWith(acceptedCharge);
await client.post('/checkout', { cartId: cart.id });
expect(await orders.status(cart.id)).toBe('paid');
expect(payments.charges()).toEqual([{ amount: 1500, currency: 'GBP' }]);
```

Assert payload, order or count only when required by the external contract. Use a recording fake for email delivery, an isolated disk for file effects and a real disposable database for transactions. Avoid production interfaces created solely for mocking.

## Control uncertainty

- Use a controlled clock at the actual boundary for expiry. Advance scheduled callbacks when they drive the transition.
- Seed randomness or check a contractual property when exact values are incidental.
- Coordinate concurrent actions with observable barriers. A sleep cannot establish the intended interleaving.
- Isolate records, files and ports. Restore patched globals and release resources even after failure.
