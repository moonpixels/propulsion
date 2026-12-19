# Hypothesis testing

## Choose the next experiment

Use **hypothetico-deductive reasoning**. Explain how a trigger could break an invariant. Rank credible explanations by evidence and choose a low-cost check on which their predictions differ. A single explanation still needs a way to fail.

For two invoices from one order, distinguish delivery, dispatch and persistence before changing any of them.

| Hypothesis                               | Prediction for the same order                   | Evidence against it                                              |
| ---------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------- |
| The broker redelivers the message        | Two delivery attempts each invoke one handler   | One traced delivery spans both inserts                           |
| The handler is registered twice          | One attempt dispatches to two registrations     | One dispatch reaches the insert twice within a single invocation |
| Two workers race past an existence check | Both reads observe absence before either commit | The second read follows the first visible commit                 |

Use complete, correlated evidence. Several mechanisms can interact. Redelivery may be expected and expose a missing atomic claim.

## Control the comparison

- Prefer an observation that distinguishes predictions without editing code. Otherwise use a reversible intervention in an isolated run.
- Apply **one factor at a time**. Hold the input, revision, configuration and initial state steady. For suspected interactions, compare combinations with each factor present and absent.
- Predict an intermediate observation as well as the outcome. Verify the experiment reached the relevant path and could detect the effect.
- Use an **A/B/A comparison** when a reset or warm-up could explain success. Restore the initial conditions to see whether the original failure returns.

When one delivery reaches two registrations, temporarily disable only the second in a disposable run. Predict one handler execution and one invoice. Two invoices from one handler contradict the explanation. Zero invoices because dispatch stopped make the experiment inconclusive. If the prediction holds, trace how the second registration arose.

## Challenge the premise

Apply **disconfirmation** when results conflict. Check the classifier, controls, missing observations and assumptions shared by rejected explanations before repeating an experiment.

If extending a lock and acquiring it earlier both fail to prevent lost writes, test the premise that every writer uses the same lock. Correlate writes with writer and lock identities. A writer bypassing the lock changes the investigation. Another timing adjustment tests the same unsupported premise.
