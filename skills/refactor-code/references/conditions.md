# Control flow

## Flatten the successful path

Use **Replace Nested Conditional with Guard Clauses** for early refusal. Preserve the first applicable reason and resource cleanup.

```js
// Before
if (member) {
    if (expired) return renew();
    return enter();
}
return signIn();

// After
if (!member) return signIn();
if (expired) return renew();
return enter();
```

Keep a shared cleanup path when an early return would bypass it. Separate predicates with effects from pure decisions.

## Consolidate and decompose

**Consolidate Conditional Expression** when checks lead to the same outcome. Preserve short-circuiting. **Decompose Conditional** when the remaining expression expresses a named rule.

```js
// Before
if (pass.revoked) return deny();
if (pass.endsAt <= now) return deny();
return admit();

// After
const expiredOrRevoked = pass.revoked || pass.endsAt <= now;
return expiredOrRevoked ? deny() : admit();
```

Keep distinct refusal branches for distinct errors. Extract a shared predicate only where the policy warrants an owner.

**Consolidate Duplicate Conditional Fragments** when an effect follows every successful branch at the same point.

```js
// Before
if (express) {
    addRushFee();
    printLabel();
} else {
    addStandardFee();
    printLabel();
}

// After
if (express) addRushFee();
else addStandardFee();
printLabel();
```

Keep the call inside the branch if another branch exits silently.

## Remove Control Flag

For an ordinary dense array with pure reads, stop when a match settles the question.

```js
// Before
let allowed = false;
for (const role of roles) {
    if (role.canPublish) allowed = true;
}
return allowed;

// After
return roles.some((role) => role.canPublish);
```

Retain full iteration when each element requires processing. A persistent lifecycle state is distinct from a loop flag.

## Introduce Special Case

Use **Introduce Null Object** when absence consistently supplies the same legitimate behaviour. For an anonymous visitor, a single immutable guest policy can replace repeated checks.

```js
// Before
const limit = plan == null ? guest.limit : plan.limit;
const price = plan == null ? guest.price : plan.price;

// After
const effective = plan ?? guest;
const { limit, price } = effective;
```

Keep absence explicit if it signals a failed lookup, a different permission or a missing required plan.
