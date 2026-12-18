# Product document

Use the template's order. Omit empty or irrelevant sections. Give each requirement one home. Use consistent product terminology, descriptive headings and internal links where they help navigation. Cite evidence inline and explain significant decisions where they apply.

## Establish the purpose

- **Overview** — State what the product does, for whom and what makes it useful.
- **Problem** — Describe the current alternatives and where they fall short.
- **Users** — Describe each group's circumstances, motivations and needs.
- **Goals** — Pair intended outcomes with observable indicators of success. Preserve the distinction between targets and measured results.

## Describe the experience

- **User journeys** — Tell each end-to-end story from the user's perspective. Include material alternative paths and recovery. Show how capabilities work together.
- **Features** — Give each feature a heading, one sentence of purpose and unordered bullets stating specific, independently verifiable behaviour. Group related features under subheadings as the product grows.
- **Shared requirements** — Group guarantees spanning multiple features by concern. Keep feature-specific rules with their feature.
- Use **specification by example** where plausible readings produce different outcomes. Illustrate the agreed rule without adding requirements.

For a reading list, the journey shows the reader's goal. The feature owns the rule. The example distinguishes another copy from another edition.

```markdown
## User journeys

### Saving a recommendation

A friend recommends a book. The reader scans it to save it for later. If it's already on the list, they can add the friend's note to the entry they find there.

## Features

### Reading list

Readers keep a private list of books they want to read.

- Scanning a new edition adds it to the reader's list.
- Scanning an edition already on the list opens its existing entry.
- Readers can add a recommendation note to any entry.

For example, if only the paperback is saved, scanning another copy opens that entry. Scanning the hardback adds a separate entry.
```

## Bound the commitment

- **Out of scope** — Record deliberate exclusions and material reasons.
- **Future considerations** — Keep only ideas the user wants to revisit without committing to them.
- **Assumptions and risks** — Identify accepted uncertainties, their consequences and how to validate them. Distinguish agreed intent from observed behaviour and unproven demand.
