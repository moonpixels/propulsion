# From smells to techniques

Treat a smell as a question. Follow the family's entry in the skill only where source evidence supports the concern. Check the inverse transformation too.

| Smell                                             | What would make it a problem?                                          | Family and first technique                          |
| ------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| **Dead Code**                                     | No supported consumer, registration or required effect remains         | Deletion · Remove Dead Code                         |
| **Speculative Generality**                        | An option exists for a hypothetical caller                             | Deletion · Remove Parameter                         |
| **Comments**                                      | Narration compensates for unclear code                                 | Deletion · Rename Variable                          |
| **Long Method**                                   | Different levels of detail obscure the operation                       | Functions · Extract Function                        |
| **Switch Statements**                             | The same variants drive decisions in several places                    | Variants · Replace Conditional with Polymorphism    |
| **Temporary Field**                               | State exists only for one operation                                    | State · narrow its lifetime                         |
| **Primitive Obsession**                           | Callers repeatedly parse units or enforce the same value rules         | State · Replace Primitive with Object               |
| **Data Clumps**                                   | The same coupled values travel and change together                     | Interfaces · Introduce Parameter Object             |
| **Long Parameter List**                           | Callers reconstruct facts the callee can derive                        | Interfaces · Replace Parameter with Query           |
| **Large Class**                                   | Several capabilities share a home but little knowledge                 | Ownership · Extract Class                           |
| **Divergent Change**                              | Independent policies repeatedly disturb the same module                | Ownership · Move Function                           |
| **Shotgun Surgery**                               | One rule change requires edits across many callers                     | Ownership · gather the rule                         |
| **Duplicate Code**                                | The same decision is maintained independently                          | Ownership · Move Function                           |
| **Feature Envy**                                  | A calculation needs another owner's internals                          | Ownership · Move Method                             |
| **Data Class**                                    | Consumers reconstruct rules from raw fields                            | Ownership · move behaviour to the data              |
| **Inappropriate Intimacy**                        | Two modules reach into each other's state                              | Ownership · Move Field                              |
| **Message Chains**                                | Consumers depend on the path to a fact                                 | Ownership · Hide Delegate                           |
| **Middle Man**                                    | A layer only forwards calls                                            | Ownership · Remove Middle Man                       |
| **Lazy Class**                                    | A separate type hides no meaningful knowledge                          | Ownership · Inline Class                            |
| **Incomplete Library Class**                      | The same missing adaptation is repeated                                | Ownership · Introduce Foreign Method                |
| **Alternative Classes with Different Interfaces** | Equivalent providers force caller-specific handling                    | Interfaces · Change Function Declaration            |
| **Refused Bequest**                               | A subtype cannot honour inherited behaviour                            | Variants · Replace Inheritance with Delegation      |
| **Parallel Inheritance Hierarchies**              | Each variant forces a matching hierarchy elsewhere                     | Variants · consolidate variation                    |
| Nested decisions or repeated outcomes             | Readers reconstruct precedence across several branches                 | Control flow · Guard Clauses                        |
| Repeated checks or swallowed errors               | An established guarantee is checked again or genuine failure is hidden | Validation and failures · remove redundant handling |

The catalogue draws on [Refactoring.Guru's smells](https://refactoring.guru/refactoring/smells), its [refactoring catalogue](https://refactoring.guru/refactoring/catalog) and [Martin Fowler's catalogue](https://refactoring.com/catalog/). Choose transformations by the burden they remove. An independent policy, a plain transport record and a single exhaustive switch can each be the simplest design.
