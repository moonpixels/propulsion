# Write instructions for agents

## Direct the action

- Use plain UK English and short, complete imperative sentences. Use fragments for labels and checklist items when the meaning is clear.
- Give each rule one job. Put the condition before the action and keep consequential exceptions beside it.
- Prefer the action the agent should take. For a dialogue, “Ask one question at a time” specifies how to proceed.
- Reserve explicit prohibitions for limits on authority, consequential failure modes or recurring mistakes that persist despite clear positive guidance.
- Name only concepts that change execution. Remove incidental tools, domains and failure modes that could steer the agent elsewhere.

## Use established practice

- Use the recognised name of a method in **bold** when it replaces an explanation or sharpens a decision. Use direct instructions when no familiar term fits.
- Specify the agreed interpretation where competent practitioners could differ. Leave routine choices to the agent.
- Explain a reason only when it helps the agent decide an unfamiliar case.

For a dialogue that must cover every material choice, the method names the approach. The second sentence defines when to stop.

```markdown
Traverse the **decision tree**. Continue until every material choice is resolved, delegated or excluded by agreement.
```

## Edit for precision

- Replace subjective qualities with observable actions or evidence.
- Preserve the required force, coverage and timing. Check what changes if you cut a word such as “only”, “every”, “before” or “until”.
- Remove setup prose, repeated instructions and explanations of familiar techniques. Restore any condition or relationship lost through compression.

When checking a revision for omissions, the direction of the comparison matters.

```text
Before: Carefully review the finished skill to make sure it is complete.
After: Locate the instruction or resource that enforces each agreed requirement.
```
