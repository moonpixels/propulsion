---
name: test-design
description: Design minimal behavioural tests when application behaviour changes or testing work is explicitly requested.
---

# Test design

Protect **behavioural promises** with tests whose added confidence earns their maintenance cost. Exercise the supported entry used by a person or system. Tests must survive internal refactors that preserve those promises.

## Inputs

Take the behaviour to test from confirmed requirements, acceptance criteria or documented contracts. Derive expected results independently of the implementation. Resolve missing intended behaviour before its test. Current behaviour is authority only for explicitly requested characterisation work.

## Method

1. **Decide eligibility.** Without an existing testing framework, stop silently. Add no tests, framework recommendation or testing-gap report. For each proposed test or extension, identify its promise, a plausible failure and protection from existing tests and enabled validators. Weigh the gap's impact and recurrence against test maintenance cost. Add coverage only when worthwhile. Otherwise use existing checks and direct verification. Judge risk, not edit size or the label “bug”. Cosmetic edits and behaviour-preserving maintenance acquire no new coverage unless testing work is requested.
2. **Choose the behavioural seam.** Drive the actual UI, HTTP route, CLI command, library product API, scheduled job or queue-consumer entry through real internal collaborators. An exported private helper is not a supported entry. Consult [$modular-design](../modular-design/SKILL.md) when interface ownership needs judgement. Read [test techniques](references/test-techniques.md) before writing or repairing tests and [entry examples](references/entry-examples.md) for CLI, library or automated work.
3. **Select the cases.** Use representative inputs and material outcomes for eligible promises. Keep cohesive assertions that establish one promise. Trace invalid inputs through supported runtime paths. A mock-created bad value does not prove a defence necessary or redundant. Leave production deletion decisions to the caller.
4. **Build the arrangement.** Follow repository conventions and create missing harnesses, model factories and fixtures. Missing scaffolding is work to complete, not a skip condition. Keep application-owned logic and disposable persistence real. Read [test doubles](references/test-doubles.md) for external services, time or randomness. Use **Arrange–Act–Assert**, independent expected results and observable completion. Isolate state and release resources after every test.
5. **Run TDD in vertical slices.** For behaviour changes needing added coverage, use **TDD**. Write or adapt one test and observe failure for the intended missing behaviour before implementation. An existing accurate failure supplies red. Setup, import and syntax failures do not. Implement enough to satisfy the promise, run green, then refactor while green before the next promise. Keep useful cases a shared rule already satisfies without breaking correct code to manufacture red. Test-only repairs and characterisation work require no artificial red.
6. **Challenge and verify.** Name the promise each affected retained test protects and an internal refactor it tolerates. Repair brittle tests and remove redundant tests, preserving unique protection for surviving promises. Delete obsolete tests with retired behaviour or implementation. Add no test solely to assert code stays deleted. Never weaken an expectation to accommodate incorrect behaviour. Run affected tests after final edits. The caller owns broader checks and direct verification.

## Finish

Return the coverage decision and concise verification evidence, including red and green where applicable. Distinguish direct verification from retained regression protection. Report actual execution blockers. Without a framework, return no testing message. During read-only cleanup or review, apply these rules without editing or starting an implementation cycle.

**Done only when** coverage decisions are justified, eligible behaviour changes had an intended red before green, affected retained tests protect supported promises and tolerate internal refactoring, and affected tests pass. Stop within the requested behaviour or testing scope.
