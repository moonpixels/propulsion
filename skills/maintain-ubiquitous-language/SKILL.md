---
name: maintain-ubiquitous-language
description: Keep project terminology consistent in conversation and in the project glossary. Use when discussing software project concepts, naming features or describing behaviour, especially as terms emerge, change or conflict.
---

# Maintain ubiquitous language

## Overview

Apply **Ubiquitous Language** throughout the conversation. Use the project's vocabulary precisely and keep one root `GLOSSARY.md` useful to newcomers and agents.

## References

Read each reference when its condition applies.

- [Glossary conventions](references/glossary.md) before creating or updating entries.

## Rules

Apply every relevant rule.

- Test each candidate. Would omitting this term make it harder for a newcomer to understand, discuss or accurately model the domain? Include project-specific concepts, actions, states, events and relationships. Skip general vocabulary with its usual meaning.
- Use the agreed term consistently within its **bounded context**. Allow the same word to mean different things in different contexts.
- Challenge vague, misleading, inconsistent or unnecessarily technical names. Suggest a more precise term, explain the distinction and respect an informed choice.
- Correct clear misuse briefly and continue. When intent is ambiguous or disputed, explain the distinction and ask one focused question at a time.
- Keep routine maintenance silent. Surface unresolved meanings, material discrepancies and write failures. Leave code and other documentation changes to the caller.

## Steps

Complete these steps in order.

1. On the initial request and after each answer or discovery, compare affected terms with the glossary and relevant project evidence.
    - Use the glossary for established vocabulary, specifications for documented intent and code and tests for current behaviour.
    - Challenge conflicting evidence before revising a disputed meaning. Honour confirmed user intent even when implementation lags behind.
    - If the assignment itself is read-only, return material terminology discoveries to the caller and stop before writing. Continue maintenance alongside read-only skills in writable conversations.
2. As soon as a meaning is clear, update the glossary and reconcile related entries. Create the file from the [glossary template](assets/glossary-template.md) on the first resolved entry. Leave provisional or disputed meanings untouched.
3. Read back the affected entries and correct any errors before the next question or dependent work.

When a term is settled but a policy remains open, record the term immediately. If a reservation holds a seat, define it now even while its expiry is undecided. If it might instead mean a place on a waiting list, clarify first.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Read-only assignments left the glossary unchanged and returned material discoveries. Otherwise, every resolved project term was recorded and checked before the next question or dependent work.
- [ ] Affected entries follow the glossary conventions and agree within each context.
- [ ] Unresolved meanings remain unchanged and any blockers have been surfaced.
