# Environment and configuration

## Compare the executing systems

Use **environment parity** to narrow a discrepancy between local, CI, build and deployed runs. Match the failing input and entry point. Compare effective values at the point of use. Inspect production through authorised read-only evidence.

| Boundary                  | Compare                                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| Source to build           | Revision, generated files, ignored inputs, build flags, cache keys and build context           |
| Dependency resolution     | Lockfile, installed graph, runtime version, platform-specific packages and loaded module path  |
| Build to deployment       | Artefact identity, embedded settings, migrations, release version and running workers          |
| Configuration to consumer | Precedence, defaults, parsing, feature flags, cached values and process lifetime               |
| Runtime to host           | Working directory, file case, permissions, locale, time zone, architecture and resource limits |
| Process to service        | Endpoint selection, name resolution, proxy settings and service versions                       |

Check the identity of the actual process. A shell, test runner and long-lived worker can load different settings from the same checkout. Compare presence, provenance or redacted metadata for sensitive values.

## Isolate the difference

Preserve failing state before reinstalling, clearing caches or rebuilding. Use a disposable environment to vary one suspected difference. If a clean build works, restore the suspect input or cache entry to test why the old build failed.

When a worker ignores a changed batch limit, follow the value through its lifecycle.

```text
Deployment setting       50
Fresh command process    50
Running worker           10
```

- **Different configuration source.** A fresh worker started from the same artefact under the same launch settings also reads 10. Trace precedence and embedded defaults.
- **Stale process state.** The fresh worker reads 50. Check whether the old worker captured 10 before the change and whether reload was expected.

A restart can remove the symptom in either case if it also rebuilds configuration. Separate those changes locally before attributing the cause.
