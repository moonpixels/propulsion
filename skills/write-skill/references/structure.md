# Choose the sections

Keep the template's order, headings, list styles and fixed introductory sentences. Replace the placeholders. Always include Overview and Completion. Omit every optional section that has no job.

## Overview

Command the agent to achieve one outcome. State the scope or invariant that distinguishes success. Leave the procedure to the sections that govern it.

## Inputs

- Include only values or artefacts whose absence blocks the task. Omit Inputs when none are required.
- Name each prerequisite and where the agent can resolve it independently before asking the user.

For a PR review, the PR number or URL identifies the required target. “Read the request” supplies no prerequisite. “Inspect the diff” describes an action.

## References

- Use **progressive disclosure** to separate specialised knowledge or organise a cohesive set of rules, techniques or examples. Omit References when the skill needs no supporting documents.
- Keep references one level deep. List each document once in `SKILL.md` with a condition the agent can recognise before opening it. For mandatory reading, name the stage by which it must be read.
- Keep common decisions in the root. Put each specialised rule in its reference. Link assets and scripts at the point of use.

## Rules

List constraints, decision criteria and defaults that hold regardless of execution order. Omit Rules when the other sections fully determine the behaviour.

## Steps

Number actions only when changing their order could change the result or violate a prerequisite. Omit Steps when the agent can choose the sequence.

For a review, preserving the source is a rule. Resolving the revision before comparing it with the base is a sequence.

## Output

Specify what the caller receives, including any required destination, format or evidence. Omit Output when the resulting state fully satisfies the request and no separate handoff is required.

## Completion

Ask how the work could look complete while violating a requirement. Turn each material failure into a check of the actual result, action or state. Combine checks that share the same evidence.

For a rewrite, “All messages reviewed” can pass after a message disappears. “Each source message has one corresponding rewrite in the original order” exposes the omission.
