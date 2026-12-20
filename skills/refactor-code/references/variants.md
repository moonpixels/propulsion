# Variants and inheritance

Use these techniques only where the language and domain have the corresponding form of variation.

## Start with the simplest representation

Use **Replace Type Code with Class** or a validated enumeration when many consumers decode the same opaque values. Preserve unknown-value handling at the boundary. Prefer a single exhaustive conditional for one local decision.

Use **Replace Subclass with Fields** when variants differ only by data. For fixed service times, preserve the fallback for unknown tiers.

```js
// Before
class Express {
    days() {
        return 1;
    }
}
class Standard {
    days() {
        return 3;
    }
}
const tiers = new Map([
    ['express', new Express()],
    ['standard', new Standard()],
]);
const tier = tiers.get(code);
return tier ? tier.days() : 7;

// After
const days = new Map([
    ['express', 1],
    ['standard', 3],
]);
return days.get(code) ?? 7;
```

Check whether subtype identity, initialisation or other methods still matter. Use **Collapse Hierarchy** when parent and child no longer represent different contracts.

## Move real variation

Use **Replace Conditional with Polymorphism** when the same variants repeatedly govern different behaviours. Keep selection at one boundary.

```js
// Before, parsing and printing each select the same format.
const rows = csv ? readCsv(input) : readJson(input);
return csv ? writeCsv(clean(rows)) : writeJson(clean(rows));

// After, select a paired reader and writer once.
const format = csv ? csvFormat : jsonFormat;
return format.write(clean(format.read(input)));
```

- **Replace Type Code with State or Strategy** when the behaviour changes over time or can be selected independently. Prefer a function for one operation. Use explicit transitions for lifecycle rules.
- **Replace Type Code with Subclasses** or **Extract Subclass** for stable, mutually exclusive variants sharing a real base contract. Avoid an inheritance tree to express a simple mapping.
- For **Parallel Inheritance Hierarchies**, move paired behaviour to the variant or compose the capabilities independently. An added format should require one cohesive addition.

## Move commonality in either direction

- **Pull Up Field**, **Pull Up Method** or **Pull Up Constructor Body** for genuinely shared state, behaviour or initialisation. Preserve constructor order and subclass invariants.
- **Push Down Field** or **Push Down Method** when only a subset needs it. Remove unused state and unsupported operations from the base contract.
- **Extract Superclass** for a shared lifecycle and substitutable implementations. **Extract Interface** for the narrower contract a real consumer needs. Keep a single concrete type when it already isolates the dependency.
- **Form Template Method** when variants share a required algorithm and differ in specific steps. Preserve the sequence and error handling. Use a simple callback where a single step varies.

## Prefer composition for partial reuse

Use **Replace Inheritance with Delegation** when inheriting a broader API exposes invalid operations.

```js
// Before, the read-only view inherits writes.
class Archive extends Store {
    save() {
        throw new Error('Read only');
    }
}

// After, callers depend only on reads.
class Archive {
    constructor(store) {
        this.store = store;
    }
    find(id) {
        return this.store.find(id);
    }
}
```

Check every consumer's expectations before removing a public method. **Replace Delegation with Inheritance** only when the entire inherited contract holds and an established framework lifecycle makes the hierarchy simpler.
