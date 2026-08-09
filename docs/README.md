# QA Skills documentation

Start at the [project README](../README.md) for install, quickstart, and the CLI reference. These
pages hold the material that is too long to keep there.

## Guides

| Page | What it covers |
| --- | --- |
| [Configuration](configuration.md) | `qa.config.yaml` — discovery order, `headers`, and Test Data `hooks`. |
| [Consuming the gate in CI](ci-export.md) | `qa-skill export`, the JUnit/SARIF projections, the provenance sidecar, and the two CI pitfalls that silently green a failing gate. |
| [Two execution lanes](execution-lanes.md) | What earns coverage credit, every anchor refusal, the observed-execution pause/resume flow, and what lane 2 does not prove. |
| [Compatibility](compatibility.md) | What v1.0 freezes, what stays an implementation detail, and how `runtime-incompatible` manifests behave. |

## Authoring and operating references

These ship inside the package and are installed alongside every Skill Bundle, so an agent reads the
same copy you do.

| Reference | What it covers |
| --- | --- |
| [`artifact-authoring.md`](../skills/shared/references/artifact-authoring.md) | Minimal valid draft for each agent-authored artifact type, and the fields the runtime derives for you. |
| [`artifact-contracts.md`](../skills/shared/references/artifact-contracts.md) | The versioned artifact contracts and their relationships. |
| [`recovery.md`](../skills/shared/references/recovery.md) | Every refusal, pause, and blocker, with how to clear it. |
| [`observed-execution.md`](../skills/shared/references/observed-execution.md) | The lane-2 adapter document. |
| [`safety.md`](../skills/shared/references/safety.md) | Environment classification, side-effect rules, and permits. |
| [`agent-browser-adapters.md`](../skills/shared/references/agent-browser-adapters.md) | Embedding the runtime behind your own browser adapter. |

## Decisions

Architecture Decision Records live in [`adr/`](adr/):

| ADR | Decision |
| --- | --- |
| [0001](adr/0001-runtime-centric-portable-skills.md) | Runtime-centric portable skills |
| [0002](adr/0002-playwright-as-the-runtime-browser-driver.md) | Playwright as the runtime browser driver |
| [0003](adr/0003-immutable-linked-qa-runs.md) | Immutable, linked QA runs |
| [0004](adr/0004-production-is-read-only-and-opt-in.md) | Production is read-only and opt-in |
| [0005](adr/0005-json-schema-governs-artifact-contracts.md) | JSON Schema governs artifact contracts |
| [0006](adr/0006-one-skill-bundle-for-all-supported-agents.md) | One Skill Bundle for all supported agents |
| [0007](adr/0007-deterministic-release-gates.md) | Deterministic release gates |
| [0008](adr/0008-structured-dsl-for-runtime-browser-execution.md) | Structured DSL for runtime browser execution |
| [0009](adr/0009-redact-before-persisting-evidence.md) | Redact before persisting evidence |
| [0010](adr/0010-two-lane-execution-with-git-anchored-observation.md) | Two-lane execution with git-anchored observation |
| [0011](adr/0011-per-agent-discovery-shims.md) | Per-agent discovery shims |

## Project

- [CHANGELOG](../CHANGELOG.md)
- [CONTRIBUTING](../CONTRIBUTING.md)
- [SECURITY](../SECURITY.md)
- [Issue tracker](https://github.com/dangnhit/qa-tester/issues)
