---
name: commit
description: Record local changes as atomic Conventional Commits. Use when the user or a publishing workflow asks to commit work.
---

# Commit

## Overview

Commit all outstanding changes on the current branch, including work from earlier sessions. Narrow the scope only on explicit instruction. Stop at local commits.

## Rules

Apply every relevant rule.

- Make **atomic commits** by intent. Keep each change with its supporting tests, documentation and refactoring. Separate independent outcomes, even within a file. Leave each revision working and independently revertible.
- Follow **Conventional Commits** and explicit repository requirements. Use `type: description` or `type(scope): description` when a scope clarifies the outcome.
- Choose the type by purpose. Use `feat` for new functionality, `fix` for defects, `refactor` for restructuring without behaviour changes, `perf` for performance, `docs` for documentation, `test` for tests, `style` for formatting, `build` for builds and dependencies, `ci` for continuous integration, `revert` for reversions and `chore` for other maintenance.
- Write a short imperative description. Start lowercase unless a proper noun requires capitals. Omit trailing punctuation.
- For breaking changes, put `!` before the colon and explain the impact in the body. Otherwise, add a body only for non-obvious reasoning or a repository requirement.

## Steps

Complete these steps in order.

1. Inspect staged and unstaged diffs and untracked files under normal Git ignore rules. Identify every intent before staging.
2. Stage and review each exact patch, then commit it. Preserve existing history and excluded work. On failure, stop and report it to the caller.
3. Inspect the recorded commits and remaining status against the original changes.

## Output

Return the following.

- Each new commit's hash and title, or confirmation that there was nothing to commit.
- Any failure and the work left outstanding.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Each new commit contains one coherent change and has a matching Conventional Commit message.
- [ ] All in-scope work is recorded locally. Only explicitly excluded changes remain, intact.
