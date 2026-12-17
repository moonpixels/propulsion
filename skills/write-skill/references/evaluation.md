# Test the skill

Use **black-box testing**. Judge only the behaviour the skill must enforce.

## Define success before running

- Derive observable criteria from the confirmed requirements. Include the reported failure when fixing a regression.
- Cover every criterion with the fewest realistic scenarios. Use **equivalence partitioning** and exercise consequential boundaries.
- Identify the evidence needed for each criterion. Verify execution order only where required.
- For an authoring skill, define separate criteria for the quality of the generated artefact and its use. For generated skills, include requirement coverage, section choices, precise wording, relevant terminology and examples, composition, packaging and observable completion.

## Exercise each scenario

1. Start two fresh agents in parallel in separate disposable workspaces. Give both the skill directly and the same request, inputs, tools and permissions. Withhold the authoring conversation, expected answers and other runs.
2. Answer questions as the caller using the same facts in each run. Confine side effects to authorised test resources.
3. Inspect actual questions, actions, outputs and resulting state. For generated skills, inspect each complete bundle against the editorial criteria and exercise it on realistic inputs. Verify both results independently.

## Resolve discrepancies

- Accept variation outside the enforced requirements.
- Investigate each violation. Compare both runs before editing. If they disagree and the cause remains unclear, run a third independent agent under the same conditions.
- Distinguish faulty scenarios and isolated execution errors from missing, ambiguous or conflicting instructions. Change the skill only for a diagnosed defect. A majority vote cannot clear a violation.
- Correct the cause and rerun affected scenarios in pairs. Keep unresolved or unobserved requirements open.
- Summarise the evidence in the handoff. Discard temporary fixtures, scenarios and transcripts after inspection.
