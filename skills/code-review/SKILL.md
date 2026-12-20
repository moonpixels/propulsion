---
name: code-review
description: Independently assess code against its intended behaviour and engineering standards. Use when reviewing an implementation, diff, file, module or codebase for defects or unnecessary complexity.
---

# Code review

## Overview

Give the caller one independent, evidence-backed assessment of the actual code. Leave decisions and edits to the caller.

## References

Read each reference when its condition applies.

- [Review criteria](references/review.md) only when assigned as the reviewer. Follow these directly in place of the dispatch steps.

## Rules

Apply every relevant rule.

- Work read-only. Return findings inline. Keep source, tests, dependencies, Git state and external systems unchanged.
- Review the requested scope. For a diff, include only problems introduced, worsened or made consequential by the change. For an existing module, include existing issues within scope.
- Separate missing evidence from defects. An empty diff, stale review or incomplete inspection cannot establish a clean result.

## Steps

Complete these steps in order.

1. Establish the target and comparison from the request and repository. Resolve ambiguous scope. Include relevant staged, unstaged and new files. For an empty diff, report that there is no change to review.
2. Assign one fresh reviewer without inherited conversation history. Supply this skill's location, the precise scope and base, confirmed requirements, applicable project guidance and verification evidence. Exclude author rationale, proposed findings and previous verdicts.
3. Check that the assessment covers the requested work as it stands. Return missing coverage to the reviewer. Obtain a fresh assessment after material changes.

## Output

Return the following.

- For a non-empty scope, return supported findings to the caller in order of consequence. Give the location, problem, observable consequence and suggested correction for each.
- If the complete review found no issues, say so. Identify unreviewed scope, missing requirements or verification limits explicitly.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] An empty comparison was identified, or a fresh reviewer independently assessed the current scope against the available intent and engineering standards.
- [ ] Each reported issue has supporting evidence, a consequence and a corrective direction. All material limitations are visible.
- [ ] The caller received the assessment directly. No edits or report files were made.
