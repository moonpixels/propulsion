# Maintain recoverable state

## Checkpoint

Create one agent-only Markdown checkpoint from the template in a unique OS temporary directory outside the repository. Keep its absolute path in session state and carry it through compaction. Put disposable evidence beside it. Keep secrets, personal data and raw production records out.

Record the initial branch and revision before the baseline commit. Refresh the checkpoint after meaningful discoveries, decisions, experiments, reviews and commits, before interruption and on exit. Before a reversible trial record the starting revision, existing edits, intended changes and recovery method. Keep the active operation and next action current.

Condense superseded evidence. Preserve rejection reasons, unresolved questions and the basis for trusting results. Let Git retain patch detail. Keep the checkpoint out of user-facing reports.

## Resume

Read the checkpoint after compaction or interruption. Compare the recorded repository, branch, baseline, last verified commit and active operation with history, staged and unstaged changes and untracked files. Inspect actual contents before attributing edits.

- If a commit landed before the checkpoint advanced, verify its contents and supporting evidence before counting it. Never repeat a completed commit.
- If a trial was interrupted, identify its edits and recover or resume only that trial. Preserve later work by others. Recheck any result affected by drift in code, data, environment or scope.
- If the checkpoint is missing, reconstruct from the request, session and Git evidence. Reopen uncertain coverage and rerun missing checks. Resolve uncertain ownership or baseline before editing. Preserve the original budget and authorisation.

For a rejected cache experiment, a clean tree cannot tell the next session why it failed. Retain the invalidation case and revisit only if new evidence addresses it.
