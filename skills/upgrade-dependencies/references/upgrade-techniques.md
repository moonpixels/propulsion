# Migration and modernisation

## Assemble the evidence

Give the investigator the batch, resolved starting versions, proposed targets, relevant usage and constraints. Ask for concise findings per dependency with direct source links. Cover every intervening release, including minor and patch updates.

- **What must change to remain compatible?** Check official changelogs, release notes, upgrade guides and current API documentation for migration order, codemods, breaking changes, deprecations, new defaults, support requirements and security advisories.
- **What can we now simplify, improve or remove?** Identify first-party alternatives, newly supported use cases, recommended patterns and obsolete workarounds.
- If guidance is incomplete, seek official source comparisons, merged changes and maintainer discussions. Return unresolved material questions to the investigator. Mark the upgrade incomplete while a consequential gap remains.
- Investigate transitive changes when security, compatibility, behaviour or verification raises a concern. If resolution introduces an unresearched direct version, cover the missing interval before accepting it.

## Apply the supported migration

Prefer the official migration CLI and codemods, then suitable project upgrade scripts, then the owning package manager. Confirm command semantics, target versions and side effects before execution.

- Preserve the package manager, workspace, dependency group and range or pin convention. For a major outside an existing range, use a targeted command that updates the declaration and resolution.
- Edit a hand-maintained version declaration directly only when the tooling cannot express the change. Always regenerate lockfiles and other derived artefacts through their owning tools.
- Align linked pins. For actions and reusable workflows, verify the upstream release commit and preserve full SHA pins and version comments. For images, match tags and digests to the intended platform set and variant. Refresh pinned checksums from trusted release evidence.
- Inspect generated changes. Complete manual steps and search for missed consumers, configuration, tests and deprecated usage.

## Modernise the affected code

**If we implemented this today with the upgraded dependency, would we still write it this way?**

Apply **change impact analysis** across all uses of the changed capability. Adopt supported improvements that demonstrably reduce maintenance or improve correctness, performance or clarity. Preserve errors, defaults and edge cases. Remove redundant wrappers, dependencies, configuration and obsolete tests once their responsibilities are covered. Check remaining consumers before removal.

For example, suppose a client adds bounded retries. Compare the existing helper's contract with the new policy.

- **Equivalent behaviour.** Both retry only transient failures on idempotent operations with the same limits and backoff. Use the native policy and remove the redundant helper.
- **Different behaviour.** The default also retries writes. Configure the safe subset or retain the missing protection. A shorter call that can duplicate a payment is a regression.

A newly recommended project layout alone does not justify restructuring a working application.
