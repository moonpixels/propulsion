# Measure the user journey

Trace a supported interaction from input to visible completion on a representative device, network and production build. Distinguish initial load, repeated navigation and steady interaction. Use existing browser or platform profilers. Check accessibility, focus, error states and displayed content after each change.

| Symptom               | Evidence to inspect                                                                     | Experiment                                                                   |
| --------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Slow first render     | Network waterfall, critical resources, server response and **Largest Contentful Paint** | Remove serial fetches or defer non-critical work. Recheck first interaction. |
| Sluggish input        | Long tasks, event handling, render counts and **Interaction to Next Paint**             | Reduce invalidation scope or repeated derivation before adding memoisation.  |
| Layout movement       | Layout traces, late dimensions and **Cumulative Layout Shift**                          | Reserve space and batch layout reads and writes.                             |
| Heavy delivery        | Compressed transfer, duplicate modules, parse time and execution cost                   | Remove unused imports or split by actual navigation boundaries.              |
| Degradation over time | Repeated navigation, retained listeners, timers and pending requests                    | Correct lifecycle ownership and cancellation.                                |

For a deferred editor, compare both the initial journey and first edit. Moving the same stall to the first keystroke may leave the primary task slower. Distinguish local traces from field measurements and check representative slow paths before claiming a user-visible gain.
