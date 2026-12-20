---
name: research
description: Answer questions with verified evidence and cited findings. Use when asked to research a subject or when an uncertain or potentially outdated fact could materially change an answer, recommendation or implementation. Leave routine lookups to the caller.
---

# Research

## Overview

Resolve material questions through read-only **desk research**. Keep source gathering outside the calling conversation.

## References

Read each reference when its condition applies.

- [Investigation](references/investigation.md) only when assigned as the investigator. Follow it directly in place of the Steps below.

## Rules

Apply every relevant rule.

- Return findings in the conversation. Leave documents, decisions and external changes to the caller.
- If missing user knowledge would change the investigation materially, ask through the caller before continuing dependent work.

## Steps

Complete these steps in order.

1. Assign the investigation to a fresh subagent without inherited conversation history. Give it this skill's path and a self-contained brief covering the question, relevant context, constraints and authorised sources. Frame hypotheses as claims to test.
2. Wait for verified findings before relying on them. Send any overlooked questions or unsupported conclusions back to the investigator.

## Output

Return the following.

- Lead with the answer. Scale supporting detail to the question.
- Cite material factual claims inline with direct links to the evidence. Distinguish inference from established facts.
- Explain material disagreements, limitations and unresolved questions only where they affect the answer or confidence in it.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] A fresh investigator gathered and verified the evidence without changing files or external state.
- [ ] Every material question has a supported answer or an explicit finding explaining what remains unknown and why.
- [ ] The handoff preserves the evidence, qualifications and uncertainty behind each conclusion.
