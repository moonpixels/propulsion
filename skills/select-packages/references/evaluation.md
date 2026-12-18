# Candidate evaluation

Apply **risk-based assessment** to every shortlisted package, including first-party and user-selected packages. Check every criterion for the intended version and use. Reject a material incompatibility regardless of strengths elsewhere. Use judgement without weighted scores or popularity thresholds.

| Criterion               | Check                                                                                                                 |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Functional fit          | Match documented behaviour, limits and failure modes to required cases.                                               |
| Compatibility           | Verify supported runtimes, platforms, framework peers, types and build constraints.                                   |
| Maintenance             | Check support policy, deprecations and responses to consequential defects and security reports.                       |
| Maturity                | Look for production use, stable APIs and tests of the behaviour relied upon.                                          |
| Security                | Verify registry identity and upstream ownership. Check relevant advisories, provenance and install scripts.           |
| Licensing               | Check terms and notice obligations against project policy and intended distribution.                                  |
| Dependency burden       | Inspect added transitive, peer and build dependencies, conflicts, size and runtime costs.                             |
| Developer experience    | Assess documentation, API clarity, configuration and adapters needed for integration.                                 |
| Total cost of ownership | Compare integration, upgrades, fees and replacement costs with the code, testing and expertise the project would own. |

Increase scrutiny with exposure, consequences of failure and uncertainty. For authentication, investigate independent audits, vulnerability response and transitive exposure. Where documentation leaves behaviour unclear, seek evidence in upstream code, tests and issue discussions. Flag claims that still require execution.

When release activity is sparse, check what remains unresolved.

- **Keep in contention.** A parser has had no releases for two years. Its supported formats are unchanged and the maintainers still triage defects.
- **Reject the affected version.** The same parser has an unresolved defect that corrupts required inputs.
