# Write project instructions

- Use short, imperative sentences in plain UK English. Put the condition before the action when a rule applies selectively.
- Preserve the force of requirements and preferences. Keep exceptions beside their rule and copy commands, paths and identifiers exactly.
- Use **progressive disclosure**. Say when to follow an existing skill or consult a document. Link project files with relative paths.
- Include a reason or example only when it changes how an agent would interpret the instruction.

## Choose the simplest useful format

Keep defaults and universal instructions at the top without a heading. Group related guidance under descriptive headings as the file grows. Use subheadings for distinct responsibilities or exceptions.

| Use             | For                                               |
| --------------- | ------------------------------------------------- |
| Bullets         | Independent instructions                          |
| Numbered lists  | Steps whose order affects the outcome             |
| Tables          | Mappings, classifications and exceptions          |
| Inline examples | A choice between plausible interpretations        |
| Fenced code     | An exact pattern that prose cannot convey clearly |

## Examples

When naming conventions depend on context, show where the rule stops.

- **Vague** — Avoid redundant names.
- **Precise** — Omit the domain name when the Go package makes it clear. Prefer `accounts.Create` over `accounts.CreateAccount`. Keep the resource in `accounts.IssueToken`.

When naming depends on the component's role, show how each role maps to a file and declaration.

| Role   | Filename               | Declaration       |
| ------ | ---------------------- | ----------------- |
| Model  | `token.go`             | `Token`           |
| Policy | `token_policy.go`      | `CanIssueToken`   |
| Job    | `expire_tokens_job.go` | `ExpireTokensJob` |
