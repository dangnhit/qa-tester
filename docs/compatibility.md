# What v1.0 freezes

Starting at v1.0, this package's public contract is exactly two surfaces.

## 1. The named exports re-exported from `.`

`@gwinnguyen/qa-skills` — every value and type `src/orchestration/qa-tester.ts` re-exports: 6 runtime
values plus the type names alongside them.

| Export | What it is |
| --- | --- |
| `createQaTester` | Builds a workflow runner from the adapters you supply. |
| `qaTester` | A pre-built runner over default adapters. |
| `TestDataHookRegistry` | Resolves declared Test Data Hooks against runners you provide. |
| `ExternalPermitRegistry` | Holds scoped, expiring External Effect Permits. |
| `selectRegressionCases` | The regression selector, over the five mapping arrays. |
| `regressionMappingSources` | The names of those arrays. |

```ts
import { createQaTester } from "@gwinnguyen/qa-skills";

const run = createQaTester({
  browserManagers: { "local-browser": { browser } },
  evidencePolicies: {
    "local-evidence": {
      safety: { screenshot: "on-failure", trace: "on-failure", console: "always", logs: "always", network: "always" },
    },
  },
});

const result = await run(workflowInput);
```

A name importable only through a deep or transitive import — one this module does not itself
re-export — is not part of the contract, even if it happens to resolve today.

## 2. The CLI contract

Every command in the [CLI reference](../README.md#cli-reference) table, its documented flags, and the
exit code table that follows it.

## Everything else is an implementation detail

`dist/` file layout, internal module boundaries, helper function names, and any artifact JSON shape
beyond its published JSON Schema may change in a minor release without notice.

## `./cli` is not an export surface

`@gwinnguyen/qa-skills/cli` is **not** part of the export contract in that sense: it is the `qa-skill`
bin script (`package.json`'s `bin.qa-skill` points at the same compiled file), and importing it **runs
the CLI as a side effect**. It exports nothing for a consumer to read. The subpath exists so its
`.d.ts`/`.js` resolve for tooling that needs to confirm the bin script is present and typed, not to be
imported for values.

## One consequence of freezing the CLI contract

`qa-skill skills verify` — and `skills uninstall`/`skills update`, which share its detection — no
longer treats a skill manifest whose own `runtimeRange` differs from the range this build verifies as
corrupt (for example, one written by a pre-1.0 install, which recorded `>=0.1.0 <1.0.0`). Such a
manifest is well-formed.

`verify` reports it with `status: "runtime-incompatible"` and a `reason` stating both the manifest's
own range and the range this build verifies — as facts, not as "older"/"newer", since the same check
also catches a manifest naming a range newer than this build knows about.

Run `skills update --force` to rewrite the manifest onto the range this build verifies; that moves the
install to whichever range the binary currently running the CLI supports, which is a **downgrade**
rather than a repair if that binary is older than the one that wrote the manifest. `skills install`
does not help here — it refuses to overwrite files an existing install already wrote.

## Related

- [CHANGELOG.md](../CHANGELOG.md) — what changed in each release.
- [CLI reference](../README.md#cli-reference) — the frozen command surface.
