# Project configuration (`qa.config.yaml`)

`qa-skill init` writes the minimal file:

```yaml
version: 1
```

That is the whole required surface. Everything below is optional, and the schema
(`shared/schemas/qa-config.schema.json`) is strict — `additionalProperties: false` at the top level,
so a typo'd key is a hard refusal rather than a silently ignored line.

`qa-skill schema show` covers artifact types only and answers `Unsupported artifact type` for
`qa-config`; read `shared/schemas/qa-config.schema.json` directly.

## Where the file is found

`loadQaConfig` (`src/config/load-config.ts`) walks **upward** from the working directory, stopping at
the first directory containing a `.git` entry. At each level it tries `qa.config.yaml`,
`qa.config.yml`, then `qa.config.json`, and takes the first hit. If nothing is found before the
repository root, the runtime proceeds with an implicit `{ version: 1 }` rather than failing.

Two consequences for a monorepo:

- A `packages/shop/qa.config.yaml` shadows the repository-root one for any command run from inside
  `packages/shop`. The nearest file wins outright; the two are not merged.
- The search never escapes the repository, so a stray `qa.config.yaml` in your home directory cannot
  reach a project.

An executable config is refused by design: `configFormat` accepts only `.json`, `.yaml`, and `.yml`,
and any other extension throws *"QA configuration must be declarative JSON or YAML; executable
TypeScript is not supported"*. This is the same rule as everywhere else in the runtime — configuration
is reviewed data, never code that runs at load time.

## `version`

```yaml
version: 1
```

Required, and `const: 1`. It is the config format version, not the package version.

## `headers`

A map of header name to value. Names must match `^[A-Za-z][A-Za-z0-9-]*$`; values are non-empty
strings.

```yaml
version: 1
headers:
  X-QA-Run: qa-skills
  authorization: ${ENV:QA_TOKEN}
```

**Be precise about what this does today.** `loadQaConfig` validates the block and surfaces it on
`config.snapshot`; `resolveSecretReferences` (`src/config/secret-resolver.ts`) resolves any
`${ENV:VARIABLE}` value from the environment at execution time. No package-owned code path — not
`workflow run`, not the Playwright driver — reads `snapshot.headers` and attaches it to a request.
It is a declarative slot for a consumer embedding the library to read and apply itself. If you set it
expecting `workflow run` to send those headers, it will not.

**Store references, never values.** Only the exact form `${ENV:VARIABLE}` is a Secret Reference
(uppercase, leading letter or underscore). The reference is what stays in the file and in the
snapshot; the resolved value lives in operation memory and is scrubbed out of errors and telemetry
afterwards. A literal token pasted here is a committed credential and nothing in the runtime will
redact it.

## `hooks`

Test Data Hooks are **pre-registered typed capabilities**. A testcase names a hook by `id` and can
supply nothing else — `TestDataHookRegistry#execute` refuses any key other than `hookId` and
`ownerRunId`, so an agent can never improvise a command or a module path. Three kinds:

```yaml
version: 1
hooks:
  - id: seed-catalog
    kind: command
    command: npm
    args: ["run", "seed:catalog"]

  - id: create-cart
    kind: api
    fixture: carts/empty

  - id: make-user
    kind: module
    modulePath: qa/hooks/make-user.js
    exportName: createUser
```

| `kind` | Required fields | Notes |
| --- | --- | --- |
| `command` | `command`, `args` | `args` must be an array of strings — a single string is refused. The pair is never shell-interpolated. |
| `api` | `fixture` | An opaque fixture identifier your `api` runner resolves. |
| `module` | `modulePath` | Relative to the config file's own directory. `exportName` is optional. |

`id` matches `^[A-Za-z0-9][A-Za-z0-9._-]*$` and must be unique — a duplicate throws
`Test data hook <id> is duplicated`.

**`modulePath` is contained twice, before and after symlink resolution.** The path must be relative
(no leading `/`, no `..` segment anywhere), must resolve to a real file, and must still sit under the
config directory *after* `realpath` — so a symlink pointing outside is refused with *"Configured
module hook symlink escapes the config directory"* rather than followed.

### Hooks declared here are not executable through `workflow run`

`runLocalWorkflow` (`src/cli/workflow.ts`) builds the registry with an empty runner map:
`TestDataHookRegistry.fromConfig(config, {})`. Descriptors are therefore parsed, path-checked, and
validated, but executing one raises `Trusted test data hook <id> has no runtime runner`. Supplying
runners is the embedding consumer's job:

```ts
import { TestDataHookRegistry } from "@gwinnguyen/qa-skills";

const registry = await TestDataHookRegistry.fromConfig(config, {
  command: async (descriptor) => runMyCommand(descriptor.command),
  api: async (descriptor) => callMyFixtureService(descriptor.fixture),
  module: async (descriptor) => (await import(descriptor.modulePath)).default(),
});
```

This is deliberate rather than an omission: the CLI has no safe general way to execute an arbitrary
command or import an arbitrary module on your behalf, so it refuses to guess one. Declare hooks in
config so they are reviewed in the repository; supply the runners in the code you own.

## Related

- [Environment and side-effect safety](../README.md#environment-and-side-effect-safety) — what a
  classification permits, and where hooks may act.
- `skills/shared/references/safety.md` — the full safety reference.
