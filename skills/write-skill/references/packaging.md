# Package a skill

## Agree invocation policy

Allow implicit invocation by default. Omit both policy flags.

During elicitation, recommend explicit-only invocation for long-running, expensive or high-impact work and external publication. Check whether another skill needs to invoke it. Claude Code blocks model invocation of explicit-only skills. Resolve any conflict with the user.

When the user agrees to explicit-only invocation, set both flags.

```yaml
# SKILL.md frontmatter
disable-model-invocation: true
```

```yaml
# agents/openai.yaml
policy:
    allow_implicit_invocation: false
```

## Identify the task

Start `SKILL.md` with YAML frontmatter. Match `name` to the directory. Use 1–64 lowercase letters, digits and single hyphens between words. Choose the shortest recognisable name that distinguishes the task from neighbouring skills on its own.

Write the two description sentences in the template using the caller's vocabulary. Stay within 1,024 characters.

- State the outcome. Keep procedures and dependencies in the body.
- Describe the request, input or symptom that distinguishes the task, even for explicit-only skills. A caller must be able to recognise the need without knowing the skill's name.
- Express invocation policy through the flags. Reserve client-specific command syntax for user documentation.
- Add an exclusion only to prevent a likely mismatch.

For a pull request review, the identifying input distinguishes the task from reviewing a local diff. The internal handoff adds no selection information.

```yaml
# Before
description: Resolve the PR revisions and invoke code-review on the diff.

# After
description: Assess a pull request for defects. Use when the caller asks for a review by PR number or URL.
```

## Write for the skill picker

Include `agents/openai.yaml` in every bundle. Write both fields for the person choosing a skill.

- Choose a readable `display_name`. Use familiar search terms in the title and description.
- In `short_description`, describe what the person can accomplish in plain language. Address them directly where it feels natural.
- Disclose consequential side effects the person might overlook, such as committing outstanding work or publishing a branch.
- Omit internal procedures, dependencies and invocation criteria.

For a guided conversation, show the person what they can clarify.

```yaml
# Before
interface:
    display_name: 'Elicit'
    short_description: 'Uncover and confirm what the user wants'
```

```yaml
# After
interface:
    display_name: 'Elicit'
    short_description: 'Explore your ideas and clarify what you want through guided questioning'
```

## Check the bundle

- Link files relative to the containing document. Keep reusable templates and output material in `assets/`.
- Reuse existing tools. Put repeatable mechanical operations in `scripts/` when a script earns its maintenance cost. Document how to run it, expected results and side effects. Exercise valid and invalid inputs.
- Read back both YAML mappings. Check each linked resource exists, each named dependency resolves and affected callers can still use the skill. Remove obsolete resources.
