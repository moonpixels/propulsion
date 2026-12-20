# Write technical material

- Keep precise domain terms and use one name for each concept.
- Apply **progressive disclosure**. Establish prerequisites before relying on them. Introduce unfamiliar terms alongside the behaviour they describe.
- For an explanation, show how the mechanism produces the result. For a reference, state the exact behaviour, conditions and relevant limits.
- For instructions, put conditions before the actions they govern. Use direct commands and exact interface labels. Include the expected result and any known recovery action the reader needs.
- Prefer **active voice** when responsibility matters. Use the passive when the actor is unknown or irrelevant.
- Keep evidence beside the claim it supports. Distinguish measured results from expected effects. Explain how a limitation affects the conclusion.

When explaining an atomic transfer, vary the starting point with the reader's knowledge. Both readers need to know what happens if either update fails.

```text
Developer: Both balance updates run in one transaction. If either fails, the database rolls back the transaction.

Newcomer: Imagine moving £100 between two accounts. If the bank can't add the £100 to the second account, it must undo the deduction from the first. The database groups both changes into a transaction so either both take effect or neither does.
```

When only one action depends on a condition, put the condition next to that action. Here the preview is always available.

```text
Ambiguous: Preview and publish the page if the checks pass.
Clear: Preview the page. If the checks pass, select Publish.
```
