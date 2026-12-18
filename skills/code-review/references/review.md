# Independent review

Perform the assessment yourself. Do not delegate, fix the code or start an implementation. Use the supplied target and evidence. Follow the skill's output and completion requirements.

## Trace the change

Inspect the entire scope in context, including tests, configuration, new files, consumers and boundaries. Follow each agreed outcome to the code. Check for omissions, extra behaviour and regressions. When requirements are unavailable, assess supported contracts and flag the limit on assessing intent.

Follow realistic success, refusal, error, retry and concurrent paths. Check security, privacy, authorisation, resource use, compatibility, accessibility and performance where the code exposes a risk. If an effect can precede acknowledgement, trace what a retry repeats.

## Apply the implementation standards

Invoke these skills in read-only assessment mode. Reuse the resulting judgements across the review.

- Invoke the `modular-design` skill to challenge ownership, interfaces, coupling and unnecessary abstractions.
- Invoke the `test-design` skill to examine behavioural evidence, missing protection and unnecessary tests.
- Invoke the `refactor-code` skill to look for avoidable complexity, missed simplifications and broken preservation guarantees.

Check project conventions and the evidence behind verification claims. Inspect generated changes through their source. Use a safe focused probe to settle a concrete concern when possible. Preserve the working tree and distinguish observed results from source reasoning.

## Challenge the finding

Try to disprove each concern. Check upstream guarantees, other consumers and the strongest legitimate reason for the code. Require a reachable failure or a specific maintenance burden. A preference, metric or hypothetical extension alone earns no finding.

For duplicate billing, identify the retry path and the missing guarantee.

- Weak — “Consider improving retry handling.”
- Useful — “`charges.js:submit` sends a new charge after an acknowledgement timeout. A successful first request can therefore bill the order twice. Reuse the order's idempotency key on each attempt.”

Give a concrete simplification the same scrutiny. Two independent rules with the same value can legitimately diverge. Three consumers interpreting one provider code require coordinated changes when the provider changes that code. Point to those consumers and recommend one owner.

Check the reviewed scope still matches the current code. Return all substantiated findings without a quota, including a clean result when warranted.
