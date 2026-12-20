# Defect scope

## Find the authoritative owner

State the violated rule, trigger and erroneous operation independently of the reported screen or file. Apply **root cause analysis** to locate the decision that should enforce the rule. A caller can expose bad state created much earlier.

## Trace impact and variants

- Use **impact analysis** to trace the owner forwards. Follow direct and indirect consumers through registrations, scheduled work, events, shared data and generated outputs. Check which paths can reach the trigger.
- Use **variant analysis** to search for other implementations of the same mistake. Search by domain operation, data shape, equivalent expressions and alternate entry points. Include copies outside the original module.
- Confirm the intended rule, reachability and mechanism for each candidate. Group affected paths by the correction and verification they need. Explain any uninspectable paths.
- Prefer a **single source of truth** where the same rule has drifted. Respect distinct contracts. Check whether changing a shared owner would break callers that rely on different behaviour.

## Decide what belongs in the repair

Suppose orders sometimes lose a penny because a tax calculation truncates fractional pennies where the contract requires rounding to the nearest penny.

| Finding                                                           | Decision                                                                        |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Invoices call the same faulty calculation                         | Correct the shared calculation and verify orders and invoices.                  |
| Refunds independently copy the truncation under the same tax rule | Include this variant. Restore the same rule and verify refunds.                 |
| Reward points deliberately discard fractions                      | Preserve this distinct contract and check it still holds if the helper changes. |
| An invoice also uses the wrong postal address                     | Flag separately. The rounding defect cannot explain it.                         |

Check a value that distinguishes truncation from rounding and a nearby unaffected control through each consumer. Formatting the order total alone would leave both stored amounts and other consumers wrong. Identify any historical data impact separately. Changing existing records requires its own authority.
