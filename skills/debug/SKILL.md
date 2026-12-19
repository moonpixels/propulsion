---
name: debug
description: Establish why software fails and how to verify a repair. Use when investigating unexpected behaviour, unexplained test or build failures, regressions, intermittent faults or performance problems.
---

# Debug

## Overview

Establish how the trigger produces the reported failure before attempting a repair. Follow the cause across module boundaries to every affected behaviour.

## References

Read each reference when its condition applies.

- [Investigation](references/investigation-and-patterns.md) when the failure is hard to identify or its origin is unclear.
- [Hypothesis testing](references/hypothesis-experiments.md) when choosing between explanations, designing an intervention or reconsidering a failed prediction.
- [Failure isolation](references/reduction-and-bisection.md) for large inputs, long sequences or regressions between known states.
- [Intermittent failures](references/nondeterministic-concurrent.md) when timing, order, randomness or shared state matters.
- [Performance and resources](references/performance-resource.md) for latency, throughput, resource use or cost.
- [Distributed systems](references/distributed-systems.md) when work crosses process, service or queue boundaries.
- [Environment and configuration](references/environment.md) when behaviour varies by environment, build, configuration or dependency.
- [Defect scope](references/scope.md) when tracing affected consumers, variants or competing owners of a rule.

## Rules

Apply every relevant rule.

- Investigate in the main conversation. Scale the work to the uncertainty. Keep observations separate from inferences. Track hypotheses, predictions, results and next steps in context. Consolidate long investigations without creating reports.
- Preserve existing work and failure evidence. Keep production and external systems read-only. Protect secrets and personal data.
- Prefer existing diagnostic tools. Diagnosis alone permits reversible local experiments within the caller's permissions. Restore probes and experimental changes after use, before handoff or on any exit.
- Invoke the `elicit` skill if intended behaviour or authority remains materially unclear. Invoke the `research` skill for material external uncertainty. Resolve each gap before relying on it.

## Steps

Complete these steps in order.

1. Establish the intended behaviour, actual result and exact conditions that distinguish this failure. Attempt safe reproduction whenever practical. Preserve the original case before reducing it.
2. Trace the wrong value, decision or effect back to the first broken invariant. Compare a working path where available. Identify plausible explanations grounded in the evidence.
3. Apply the **scientific method**. What evidence would demonstrate this mechanism, and what would prove it wrong?
    - Before each experiment, predict a distinguishing observation and its falsifier. What will this experiment tell me that I don't already know? Run the smallest safe check. Control other relevant conditions.
    - Classify the result as supporting, contradicting or inconclusive. Reject contradicted explanations. What did I learn, and how does it change the next experiment?
    - Reassess shared assumptions when predictions fail. Continue until evidence explains the trigger, mechanism and symptom and distinguishes credible alternatives. Decisive traces or code analysis can suffice when replay is impractical. If blocked, stop before repair.
4. Apply **impact analysis** and **variant analysis**. Trace consumers and search for the same mistake across modules. Confirm each occurrence against its contract. Would correcting the responsible owner prevent every known manifestation? Flag separate defects without including them in the repair.
5. Stop after diagnosis unless repair is authorised. Hand off the cause, evidence, original case, confirmed occurrences, responsible owners and predicted verification results.
    - During implementation, return directly to the active workflow. It owns the repair and verification.
    - Otherwise invoke the `implement` skill with that handoff. Require successful verification before claiming a fix. Did the correction address the cause or merely suppress the symptom?

## Output

Return the following.

- Briefly explain the cause, decisive evidence and affected scope. Include any repair, verification and remaining limitations. If blocked, distinguish what is known from what remains uncertain and identify the next discriminating check.

## Completion

Every check must pass before declaring the work complete. Verify silently unless evidence is required. Correct failures or report blocked work as incomplete.

- [ ] Evidence explains the reported failure and supports the scope of the diagnosis. Temporary changes are gone.
- [ ] Diagnosis alone left the project unchanged. An active implementation received the full diagnosis and verification criteria.
- [ ] Any repair delivered through this skill passed implementation checks. Evidence covers the mechanism and every confirmed manifestation. All verification gaps are explicit.
