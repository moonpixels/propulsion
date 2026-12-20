# Interpret project measurements

Read each tool's definition, configured limits, exclusions and actual scope. Distinguish mandatory gates from advisory warnings. Start with violations, regressions and outliers in the affected module. Inspect what readers or callers must track.

| Signal                               | Meaning                                                        | Investigate                                           | Candidate technique                                         |
| ------------------------------------ | -------------------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------- |
| **Cyclomatic Complexity**            | Independent control-flow paths under the tool's counting rules | Repeated variant decisions or mixed policies          | Decompose Conditional or centralise variant data            |
| **Cognitive Complexity**             | Weighted interruptions to linear reading, including nesting    | Interleaved decisions and loops                       | Guard Clauses or Split Phase                                |
| **Maximum nesting**                  | Simultaneously enclosing control structures                    | Conditions held in mind along the success path        | Remove Control Flag or flatten early refusals               |
| **Function length**                  | Lines or statements according to the analyser                  | Unrelated responsibilities or levels of detail        | Remove Dead Code before Extract Function                    |
| **Parameter count**                  | Inputs the caller must distinguish                             | Data Clumps or repeated derivation                    | Introduce Parameter Object or Replace Parameter with Query  |
| **Duplication**                      | Repeated spans under the detector's matching rules             | One rule copied into multiple owners                  | Move Function when the rule really is shared                |
| **Change Risk Anti-Patterns (CRAP)** | Branching complexity combined with uncovered code              | Branch-heavy changes with weak behavioural protection | Simplify branching and assess regression risk independently |

## Interpret a change

Given an inactive customer takes precedence over a held account, flattening the checks keeps both decisions and their order.

```js
// Before
if (active) {
    if (held) return 'held';
    return 'offer';
}
return 'inactive';

// After
if (!active) return 'inactive';
if (held) return 'held';
return 'offer';
```

This removes nesting even if the path count stays unchanged. Extracting each check into a separate file could lower one score while making the reader chase the same decisions.

Compare like units under the same tool, configuration and scope. Account for renamed, split and removed functions. Partial or failed runs leave gaps. A missing score provides no evidence of low complexity. A path count dictates no test quota. Never add coverage just to reduce CRAP or weaken a configured check.
