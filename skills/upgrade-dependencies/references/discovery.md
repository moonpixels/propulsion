# Discover the scope

**Does this project own or explicitly declare the version?** Follow each declaration to the tool that resolves it and the environments that consume it. Respect a narrower request. Inspect dependencies outside it for compatibility without expanding edit scope.

## Find every owner

Read project guidance, automation and workspace definitions. Locate nested projects, independent lockfiles, shared catalogues and overrides. Identify the manager and version actually in use for each root. Distinguish the declared range, locked resolution, installed version and available releases. Use native inventory and outdated commands. Check for releases beyond the allowed range.

| Surface                     | Look beyond the package list                                                                                               |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Application and development | Plugins, optional and peer dependencies, extensions, local packages, version catalogues and source references              |
| Build and runtime           | Package manager pins, wrappers, toolchain files, language versions, build plugins and CI matrices                          |
| Automation                  | External actions in steps and composite actions, reusable workflows, runner images, service containers and downloaded CLIs |
| Infrastructure              | Build stages, base images, database engines, caches and deployment manifests                                               |
| Agent skills                | Project locks, installed sources, target agents, symlinks and local modifications                                          |

Trace repeated pins to their purpose. A package manager declared in a manifest and installed by CI should agree. A minimum supported version in a library and a CI job testing a newer release can deliberately differ.

## Check command scope

Inspect the actual CLI version, help, configuration and working directory. A command launched inside a repository can still affect global tools. Use explicit project or workspace targeting. Verify a preview when supported.

For project skills managed by the Skills CLI, run from the owning lockfile directory. Use the project's runner and verify the CLI supports the intended arguments. This Bun example targets one project skill named `example-skill`.

```sh
bunx skills@latest check --project
bunx skills@latest update --project example-skill
bunx skills@latest check --project
```

Use the update command only for the researched batch. Inspect check output for updates, modified files and failures. A skill name alone can match a global installation. Review source, revision, hash, changed instructions and installation links. Preserve local edits.

If an agent directory links to the repository's own source, leave that source under project control. Upgrade skills supplied by another package through its owning manager.
