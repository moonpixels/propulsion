# Propulsion glossary

## Shared

**Fresh agent** — An agent that starts without the previous conversation. It works from the brief and the resources available to it.

**Material decision** — A choice where two plausible answers would lead to meaningfully different outcomes within the agreed scope.

## Skill invocation

**Canonical skill name** — The value of `name` in `SKILL.md`. In the Codex prompt `$implement`, the name is `implement`.

**Explicit invocation** — The user selects a skill by name.

**Explicit-only skill** — A skill that requires an explicit request by name from the user.

**Implicit invocation** — The agent selects a skill because its description matches the task. Propulsion allows this by default.

**Skill composition** — One skill calls another to handle part of a task. For example, `implement` calls `code-review` for an independent assessment.

## Skill authoring

**Completion gate** — The checks in the Completion section that must all pass before the agent can declare the work complete.

**Deletion test** — A way to judge whether an instruction earns its place. Would removing it lose essential information, change required behaviour or weaken verification?

**Inputs** — Values or files the agent must have before the skill can proceed.

**Reference** — A supporting document linked directly from `SKILL.md` with a condition that tells the agent when to read it.

**Rules** — Constraints that apply regardless of the order in which the agent works.

**Short description** — The text in `agents/openai.yaml` that tells people browsing the skill picker what they can achieve and flags any significant side effects they might miss.

**Skill bundle** — The directory containing `SKILL.md`, `agents/openai.yaml` and any supporting resources for one skill.

**Skill description** — The text in `SKILL.md` that tells the agent what the skill does and when to use it.

**Steps** — Actions whose order affects the result or ensures a prerequisite is met.

## Elicitation

**Confirmed synthesis** — A summary of the intended outcome, scope and decisions that the user has explicitly agreed to as a whole.

**Theoretical saturation** — The point at which reviewing the whole outcome raises no new material questions and reopens no earlier decisions.

## Software delivery

**Active implementation** — An `implement` workflow already in progress. Skills it calls return to that workflow so the same agent remains responsible for the change.

**Deletion test** — A design check that asks whether removing an abstraction would eliminate complexity or pass it on to callers.

**Independent review** — A read-only assessment by a fresh agent. The reviewer sees the requirements and verification evidence without the author's reasoning or previous verdicts.

**Promise** — An observable behaviour a caller can rely on. For example, retrying a payment leaves the customer with a single charge.

**Requirements sufficiency** — The point at which the agent can tell what to change, what to preserve and how to verify the result without guessing at a material decision.

## Codebase improvement

**Checkpoint** — A temporary record outside the repository that lets the agent resume an improvement run. It captures the last verified state, rejected ideas and work still to do.

**Improvement commit** — A local commit for one verified, independently reviewed change that can be reverted on its own. Any initial commit of outstanding work is separate.

**Theoretical saturation** — The point at which the combined result passes verification and the whole scope has been examined. Both the agent and the independent reviewer find no worthwhile improvements left to pursue.

## Dependency upgrades

**Checkpoint** — The project state preserved before an upgrade batch so the agent can undo that batch while keeping earlier upgrades and user edits.
