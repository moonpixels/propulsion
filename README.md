![Propulsion](assets/banner.png)

# Propulsion

Propulsion is a collection of agent skills for software development, from exploring an idea to maintaining the software you ship.

The skills draw on tried and tested engineering practices. You decide how the software should behave. The agent uses its judgement to keep the implementation simple, test what matters and get an independent review.

## Installation

### Skills CLI

Run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) from your project directory to install all the skills.

```sh
bunx skills@latest add moonpixels/propulsion --skill '*'
```

Choose your coding agents when prompted. Add `--global` to use the skills across projects.

### Local symlinks

If your agent reads `~/.agents/skills`, run this from the root of your Propulsion clone. You can then edit the skills without reinstalling them.

```sh
mkdir -p "$HOME/.agents/skills"
for skill_path in "$PWD"/skills/*; do
    ln -s "$skill_path" "$HOME/.agents/skills/"
done
```

## Example workflow

Suppose you want people to be able to share a reading list in **Shelf**, a book tracking app. Use `elicit` to explore the idea with your coding agent.

```text
How should people share their reading lists in Shelf?
```

Can anyone with the link see the list? Can they add books? The agent explores one question at a time, then summarises what you've agreed.

Once you've confirmed the summary, use `implement` in the same conversation. The agent works out where the change belongs, tests the behaviour, simplifies the affected code and asks another agent to review the result.

When you're happy with the change, use `commit`. Once you're ready to publish the branch, use `pull-request`.

If you already know what needs to change and how to check it, go straight to `implement`. If a book appears twice after you add it, start with `debug`.

Your agent harness can select most skills automatically. You'll need to call `define-product`, `improve-codebase` and `upgrade-dependencies` explicitly.

## Skills

| Area            | Skill                                                                        | What it does                                                                                                   |
| --------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Planning**    | [define-product](skills/define-product/SKILL.md)                             | Defines the product's users, scope and features in `PRODUCT.md`.                                               |
|                 | [elicit](skills/elicit/SKILL.md)                                             | Explores an idea with you and confirms the decisions.                                                          |
|                 | [research](skills/research/SKILL.md)                                         | Answers a question with sources and flags uncertainty.                                                         |
| **Development** | [implement](skills/implement/SKILL.md)                                       | Builds and verifies a change, then gets an independent review.                                                 |
|                 | [select-packages](skills/select-packages/SKILL.md)                           | Recommends a suitable package if you need one.                                                                 |
|                 | [modular-design](skills/modular-design/SKILL.md)                             | Groups related code behind simple interfaces.                                                                  |
|                 | [test-design](skills/test-design/SKILL.md)                                   | Chooses tests that catch meaningful regressions.                                                               |
|                 | [refactor-code](skills/refactor-code/SKILL.md)                               | Simplifies code while preserving behaviour.                                                                    |
|                 | [code-review](skills/code-review/SKILL.md)                                   | Gives you an independent assessment of a change.                                                               |
|                 | [debug](skills/debug/SKILL.md)                                               | Finds the cause of a failure and verifies any requested fix.                                                   |
| **Delivery**    | [commit](skills/commit/SKILL.md)                                             | Groups all outstanding changes into focused Conventional Commits.                                              |
|                 | [pull-request](skills/pull-request/SKILL.md)                                 | Commits remaining changes, pushes the branch and opens or updates a pull request.                              |
| **Maintenance** | [improve-codebase](skills/improve-codebase/SKILL.md)                         | Needs a clean working tree. Records each simplification, bug fix or performance improvement in a local commit. |
|                 | [upgrade-dependencies](skills/upgrade-dependencies/SKILL.md)                 | Updates dependencies and tooling, then modernises the code that uses them.                                     |
|                 | [maintain-agents](skills/maintain-agents/SKILL.md)                           | Creates or updates `AGENTS.md` at your request.                                                                |
|                 | [maintain-ubiquitous-language](skills/maintain-ubiquitous-language/SKILL.md) | Clarifies project terminology and keeps `GLOSSARY.md` current.                                                 |
| **Writing**     | [write-prose](skills/write-prose/SKILL.md)                                   | Writes and edits in your voice for the intended audience.                                                      |
|                 | [write-skill](skills/write-skill/SKILL.md)                                   | Creates, reviews and tests agent skills.                                                                       |

## Acknowledgements

Propulsion draws on [obra/superpowers](https://github.com/obra/superpowers), [mattpocock/skills](https://github.com/mattpocock/skills), [PStack](https://github.com/cursor/plugins/tree/main/pstack) and [Refactoring Guru](https://refactoring.guru/).
