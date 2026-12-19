# Targets and sequencing

## Choose the destination

**What specifically prevents this project from using the latest stable release?**

- Prefer supported stable releases. For runtimes and infrastructure, prefer the newest compatible **Long-Term Support (LTS)** release where available. Exclude previews, withdrawn releases and unsupported targets by default.
- Check support policies, platform and runtime requirements, native extensions, peer ranges, plugins, consumers and deployment constraints. Use resolver diagnostics and dry runs to identify the actual blocker.
- Distinguish an old range from a deliberate restriction. A declaration of `^2.0.0` alone permits investigating a migration to 4. A documented requirement for a version 2 plugin calls for checking compatible plugin upgrades before changing the framework.
- Investigate vulnerabilities, compromised releases, deprecations and abandoned dependencies. Prefer a supported remediation in the existing dependency. If a transitive package is vulnerable, trace which direct dependency brings it in and test whether a supported update resolves it.

## Decide who can authorise the change

**Would this change how the project is built, hosted, deployed or operated outside the repository?** Check consequences independently of version numbering.

| Change                                                                                                           | Default |
| ---------------------------------------------------------------------------------------------------------------- | ------- |
| Application package, framework, action, skill or development tool major within existing operating constraints    | Proceed |
| Major package manager, language runtime, database, infrastructure service or operating system base image upgrade | Ask     |
| Routine environment patch within supported constraints                                                           | Proceed |
| Any release requiring a new hosting capability or dropping support for a platform                                | Ask     |

For example, a framework major compatible with the deployed PHP version can proceed. If it requires newer PHP, explain the runtime change and the best supported framework release on the existing environment. Leave the environment unchanged if declined.

## Plan the route

Use **risk-based batching**. Could a regression be isolated and reversed without disturbing verified work?

- Resolve blockers first. Keep a framework, renderer, plugins and types together where their versions must agree. Separate independent majors. Group compatible low-risk updates.
- Follow the official migration order and ecosystem versioning rules, including pre-1.0 releases. Apply prerequisite patches or deprecation releases where required.
- Default to one major at a time. Skip intermediate installations only where official guidance supports the jump. Review intervening changes either way.
- Recalculate downstream targets when constraints change. Hold back only what remains blocked and retain the specific reason.
