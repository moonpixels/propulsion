---
name: write-skill
description: Create, review or revise reusable agent skills. Use when capturing a recurring workflow, assessing an existing skill or improving its behaviour.
---

# Write skill

## Overview

Write a concise skill that a fresh agent can follow without the authoring conversation.

## References

Read each reference when its condition applies.

- [Packaging](references/packaging.md) before reviewing a skill or agreeing its invocation policy.
- [Structure](references/structure.md), [writing](references/writing.md) and [examples](references/examples.md) before drafting or reviewing a skill.
- [Behavioural testing](references/evaluation.md) before designing scenarios.

## Rules

Apply every relevant rule.

- Apply the **Single Responsibility Principle**. Keep related decisions together around one outcome. Separate independently useful capabilities with their own triggers and outcomes.
- Apply **DRY**. Give each instruction one authoritative home. Leave another skill's procedure to that skill.
- Invoke a skill in the rule or step that needs it. Use an explicit verb and its exact frontmatter name in backticks. Supply caller-specific inputs and constraints. Require success before dependent work.
- For review alone, inspect the bundle and its callers read-only. Follow only step 3 and run paired scenarios only on explicit request. Leave revisions to the caller.
- For revisions, bring the entire bundle up to the current standard. Preserve agreed behaviour, including unaffected behaviour. Freely rewrite, consolidate or delete existing material.

## Steps

Complete these steps in order.

1. Invoke the `elicit` skill for every creation or revision. Obtain agreement on the whole before drafting or editing.
    - For revisions, inspect the bundle and its callers. Establish what must change and what must survive.
    - Propose established practices that fit the request and agree any variations.
    - Confirm purpose, scope, triggers, invocation policy, prerequisites, behaviour, sequence, dependencies, outputs and observable completion conditions.
2. Build the bundle using the [skill template](assets/skill-template.md).
3. Review the entire bundle against the structure, writing, example and packaging standards. Apply **bidirectional requirements traceability** internally.
    - Trace every agreed requirement to the instruction, resource or delegated skill that enforces it. Preserve its meaning, strength, scope and exceptions without relying on chat history.
    - Trace each section, instruction, example and resource back to its requirement. Apply the **deletion test**. Keep it only if removing it would lose necessary knowledge, change required behaviour or weaken verification.
4. Resolve all editorial findings before testing. Exercise the skill with fresh agents. After corrections, repeat the affected review and tests.
5. Run applicable repository checks.

## Output

Return the following.

- The skill location, evidence-backed findings and recommendations or changes made, and concise evidence from any scenarios.
- Any unresolved requirement and the work it blocks.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Editorial review covered requirements, the deletion test, metadata, links and dependencies.
- [ ] For review alone, the bundle is unchanged and findings identify any evidence gaps.
- [ ] For creation or revision, the user confirmed the intended behaviour before drafting or editing. Every requirement has an authoritative home and all editorial findings were resolved before testing.
- [ ] For new or revised skills, paired scenarios demonstrate every enforced behaviour with no unresolved failure. Applicable repository checks pass on the final changes.
