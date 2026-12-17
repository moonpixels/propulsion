# Choose and write examples

## Decide whether to show one

Identify two plausible interpretations of the rule that would produce materially different results. If the rule settles the choice on its own, omit the example.

- For a **transformation**, show the same material before and after a change. Preserve everything outside the requested change.
- For a **quality standard**, compare two treatments of the same facts and identify the difference that matters.
- For a **decision boundary**, vary the condition that determines whether a technique applies. Show the correct action on each side.

## Construct the comparison

- Introduce each example with when it applies, what it demonstrates and what must stay true. A single sentence often suffices.
- Isolate one distinction. Keep inputs and surrounding detail constant. Label each alternative so the intended choice is clear.
- Use realistic, minimal material. Remove incidental names, paths and conventions an agent might copy as requirements.
- Use a phrase inline, a fenced comparison beside the rule for exact wording or code, and a reference for substantial examples or collections.
- Add another example only for a distinct unresolved interpretation.

## Quality standard

When shortening a tentative diagnosis, preserve uncertainty. Given “It is possible that the cache is stale”, prefer “The cache may be stale” over “The cache is stale”.

## Decision boundary

When simplifying a private wrapper, preserve any fallback it owns. These alternatives differ only in the fallback.

```ts
// Inline the pass-through at its callers.
const displayName = (user: User) => user.name;
```

```ts
// Keep the shared fallback in one place.
const displayName = (user: User) => user.name ?? user.nickname;
```

## Transformation in a complete skill

A copy-editing skill needs the original messages. Its example shows how to remove padding while preserving the cause, limit and recovery action. The order of the edits is immaterial.

````markdown
---
name: shorten-error-messages
description: Shorten user-facing error messages while preserving recovery instructions. Use when editing supplied error copy for brevity.
---

# Shorten error messages

## Overview

Shorten each message without changing what the user knows or can do.

## Inputs

Resolve every prerequisite before proceeding. Ask for missing inputs and report any remaining blocker.

- Original error messages from the request or linked file.

## Rules

Apply every relevant rule.

- Preserve the stated cause, limits and recovery action.
- Keep error codes and interface labels verbatim.
- Retain an already concise message if further cuts would lose meaning.

When trimming an upload error, keep the size limit and the action the user can take.

```text
Before: We were unable to upload your file because it exceeds 5 MB. Please choose a smaller file.
After: Your file exceeds 5 MB. Choose a smaller file.
```

## Output

Return the following.

- One message per input, in the original order.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Each original has one corresponding message in the same position.
- [ ] Each message retains the facts, recovery action, exact codes and labels.
- [ ] Each message is shorter or further cuts would lose a fact, code, label or instruction.
````

```yaml
# agents/openai.yaml
interface:
    display_name: 'Shorten Error Messages'
    short_description: 'Trim error copy while preserving recovery steps'
```
