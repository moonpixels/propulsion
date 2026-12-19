# Maintain recoverable state

## Checkpoint

Create one agent-only Markdown checkpoint from the template in a unique OS temporary directory outside the repository. Keep its absolute path in session state and carry it through compaction. Put disposable evidence beside it. Keep secrets, personal data and raw production records out.

Refresh the checkpoint after meaningful discoveries, decisions, experiments, reviews and commits, before interruption and on exit. Before a reversible trial record the starting revision, intended changes and recovery method. Keep the active operation, owned edits and next action current.

Condense superseded evidence. Preserve rejection reasons, unresolved questions and the basis for trusting results. Let Git retain patch detail. Keep the checkpoint out of user-facing reports.

## Resume

Read the checkpoint after compaction or interruption. Compare the recorded repository, branch, baseline, last verified commit and active operation with history, staged and unstaged changes and untracked files. Inspect actual contents before attributing edits.

- If the checkpoint is missing, reconstruct it from the request, session and Git evidence. Reopen uncertain coverage and rerun missing checks. Preserve the original budget and authorisation.
- Stop before editing if the branch or baseline cannot be reconciled or any pending change cannot be attributed to the interrupted operation. Leave all edits intact.
- If a commit landed before the checkpoint advanced, verify its contents and supporting evidence before counting it. Never repeat a completed commit.
- Resume or recover only the interrupted operation. Recheck any result affected by drift in code, data, environment or scope.

For a rejected cache experiment, a clean tree cannot tell the next session why it failed. Retain the invalidation case and revisit only if new evidence addresses it.
