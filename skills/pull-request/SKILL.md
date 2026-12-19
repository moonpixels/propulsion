---
name: pull-request
description: Publish a branch for review with a concise account of the change. Use when asked to open a pull request or publish further changes to an existing one.
---

# Pull request

## Overview

Publish the complete branch as one matching open pull request. Leave standalone title, description and other metadata edits to the caller without starting this workflow.

## Rules

Apply every relevant rule.

- Apply **idempotency**. Reuse the matching open PR. Update only stale or noncompliant fields. After an uncertain result, read remote state before retrying.
- Honour explicit readiness requests. Otherwise, open new PRs ready for review and preserve existing readiness.
- Read the `commit` skill for **Conventional Commits** rules even on a clean branch. Title the PR for the primary outcome of the full diff. Mark and explain any breaking change, even in a secondary part of the work.
- Write concise UK English. Explain why the change was needed, what changed and the resulting behaviour. Include trade-offs, limitations or intentional exceptions when they affect interpretation.
- Preserve relevant human context, issue links and required template fields. Use headings or lists only when they aid comprehension or the template requires them.
- Omit implementation inventories, routine check results and execution history unless required by the template. Leave reviewer comments to the caller.

When the title already describes the fix, use the description to explain the risk and the new behaviour.

```text
Title: fix(auth): invalidate sessions after a password reset

Repetitive: Invalidates sessions when a password is reset.

Useful: Anyone with a stolen session could keep using it after a password reset. Resetting a password now signs the user out on all devices.
```

## Steps

Complete these steps in order.

1. Resolve the remote repository, source branch and any matching open PR. Use the requested base, otherwise the existing PR's base, falling back to the remote default. Ask if the target remains ambiguous. Fetch the current remote refs.
2. On the default branch, stop if local and remote histories have diverged or the transfer is uncertain. Create and switch to a descriptive feature branch following local conventions. Verify it retains the original tip and outstanding work before moving the local default branch to its remote tip.
3. For outstanding changes, invoke the `commit` skill with any explicit scope. Require success before proceeding.
4. Inspect the complete diff from the merge base with the target. Reconcile the title and description against that diff and the existing PR.
5. Push the feature branch without rewriting remote history. Create or update the PR as needed.
6. Read back the PR from the host and compare it with the intended publication.

## Output

Return the following.

- The verified PR title and URL, or the blocker and remaining work.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] After a transfer, the feature branch retains every unpushed commit and the local default matches its remote.
- [ ] Exactly one matching PR is open with the intended head branch, base and readiness. Its published revision matches local HEAD.
- [ ] The title and description account for the complete change and preserve relevant context and required fields.
