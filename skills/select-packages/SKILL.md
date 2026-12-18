---
name: select-packages
description: Choose a suitable package or establish why no new dependency is needed. Use when recommending, comparing, validating or replacing packages or when a common problem would require substantial custom code to build or maintain. Exclude routine dependency upgrades.
---

# Select packages

## Overview

Choose the established solution that meets the project's needs with the least ongoing maintenance burden.

## References

Read each reference when its condition applies.

- [Candidate evaluation](references/evaluation.md) before requesting evidence for any package.

## Rules

Apply every relevant rule.

- Work read-only. Leave installation, integration and behavioural verification to the caller.
- Prefer existing capabilities, then first-party framework or platform packages, then established third-party packages, then bespoke code. Explore alternatives when they could materially improve the outcome.
- For trivial helpers and project-specific rules, prefer a simple local solution over adding a dependency.
- If the user has chosen a package, validate it first. Reopen selection only if a material concern emerges.

## Steps

Complete these steps in order.

1. Establish required behaviour and decisive edge cases. Inspect project guidance, code, manifests and lockfiles for constraints and existing solutions. Check the runtime and framework. Stop if an existing or simple local solution suffices and no explicit package request remains.
2. Invoke the `research` skill to discover credible candidates or investigate a specified choice. Supply the requirements, constraints and evaluation criteria. Request current, version-specific evidence for each shortlisted package.
3. Evaluate each candidate yourself against the project. Invoke the `research` skill again to close material evidence gaps or find alternatives when validation fails. Stop when further investigation is unlikely to change the decision.
4. Resolve technical trade-offs independently. If the choice hinges on an unknown user preference with materially different consequences, explain the viable options, recommend one where justified and ask the user to decide before proceeding.

## Output

Return the following.

- Give the package name, canonical link, requirement-specific reason and any material version constraint or caveat. Include multiple packages only for complementary needs.
- If no new dependency is justified, briefly explain why.
- If evidence remains insufficient, identify the exact gap and the decision it blocks. An incomplete search cannot rule out suitable packages.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] The choice accounts for existing capabilities and the cost of owning the alternative.
- [ ] Every shortlisted package was assessed against every criterion. No material incompatibility, evidence gap or unresolved user decision undermines the recommendation.
- [ ] The caller received a concise, supported decision without changes to files, dependencies or external state.
