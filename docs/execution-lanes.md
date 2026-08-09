# Two execution lanes

A test result satisfies a **Coverage Obligation** only when the QA Runtime observed the run that
produced it.

- **Lane 1** — the runtime drives the browser over a bounded Test DSL and registers one `test-result`
  per attempt.
- **Lane 2** — `qa-skill execute playwright` starts your own committed Playwright suite, captures its
  exit status and JSON report, and registers one `test-result-batch` anchored to the commit and a
  checksum of the committed spec tree.

A result file handed to the runtime by any other route stays an **Agent Draft**: reportable, never
coverage-crediting.

## How lane 2 identifies a spec

By a tag in its `test(...)` title — `[qa:<testCaseId>/<revisionId>/<instanceId>@<surface>]` — which
lives inside the spec tree, so the batch's own `specTreeSha256` covers it and whoever merged the spec
reviewed it.

The surface may be `api`, `unit`, `integration`, `performance` or `security`.
**`browser` is refused**, with a message pointing back at lane 1: a browser result must record the
engine and viewport it ran at, and a Playwright JSON report exposes neither. A spec with no tag, or
one naming a test case the run never registered, is excluded and listed rather than silently dropped.

## The anchor, and every refusal it raises

The anchor is resolved **before** the runner starts, and a refusal from it means no process starts.

| Condition | Exit |
| --- | --- |
| Spec directory dirty relative to its commit, including untracked and **gitignored** files | `2` |
| Sparse checkout, or an `--assume-unchanged` entry | `3` |
| A submodule or tracked symlink inside the spec directory | `3` |
| A spec directory with no tracked files | `3` |
| A spec file in the runner's report living outside `--spec-dir` | `4` |
| The spec tree changed between start and exit | `4` |

The first two both hide working-tree edits from the dirty check while their bytes would still enter
the digest. In a real project a repository-root `--spec-dir` essentially always refuses, because
`node_modules/` is ignored and therefore listed; point it at the directory holding your specs.

The "outside `--spec-dir`" refusal exists because a `--config` after `--`, or a `playwright.config`
whose `testDir` is broader, would otherwise credit coverage from files the spec-tree checksum never
hashed; one spec outside refuses the whole run and the offenders are named.

The second anchor resolution means a spec tree the run itself changed — a `globalTeardown` or an exit
hook writing into it — refuses rather than being recorded under an anchor describing bytes that are no
longer there. That also means your spec directory must hold spec sources only: the runtime forces its
own artifact directory and JSON report outside the repository, but it cannot move a path your own
config or `globalSetup` writes to, and such a path now fails the run that wrote it instead of only the
next one.

## What lane 2 proves, and what it does not

The runtime picks the runner binary, pins the reporter, starts the process, captures its exit status
and re-checks the anchor afterwards — that is the `runtime-observed` claim.

The per-spec results are then read out of the JSON report that same process wrote, and the runtime
applies no integrity check to that file, because the code that writes it is loaded inside the process
being observed. Your `playwright.config`, a `--config` after `--`, `globalSetup`/`globalTeardown`,
fixtures and every helper they import run with the runtime's trust, and nothing requires any of them
to live under `--spec-dir`; an ordinary project's config sits at the repository root, outside it and
absent from `specTreeSha256`. The digest covers **every tracked file** under `--spec-dir`, not only
`*.spec.*` — so a `specs/fixtures.ts` you do keep there is anchored and reviewed like any spec, while
the config that loads it is not. A config that installs an exit hook over the report file can author
what gets recorded.

So a batch binds a committed, human-merged spec tree — proven to have still been standing when the
runner exited — to an execution this runtime started and whose exit it saw. It does not certify that
those bytes, and only those, produced each recorded status: none of the code that could author it has
to be committed at all. **Lane 2 is an anchoring and provenance mechanism, not a sandbox.**

## What gets registered

A **sanitized projection** of the reporter's output, never the report file the runner wrote: that file
carries `config.argv` and, for an ordinary web project, `config.webServer.env`. The payload states its
own removals, and the trade is explicit — the artifact records which spec ran and how it ended, not
why it failed.

The command prints `runnerWorkingDir`, the temporary directory holding the runner's verbatim report
and artifacts, so the failure text is still reachable while the run is being diagnosed.

`skills/shared/references/observed-execution.md` is the full adapter document.

---

# Filtered runs over both lanes

In `regression` mode, the cases a change scope selects are driven by whichever lane covers them: a
selected case a Runtime-Observed Execution already covered is not driven again by lane 1, and — the
other half of the same filter — a selected case covered by **neither** lane leaves the run's
checkpoint unable to validate (`src/core/inspect-workspace-state.ts`) rather than letting the run
complete silently short of it.

`workflow scaffold` carries the whole flow with two options added for it, `--observed-execution` and
`--resume-run-id`, so nothing here needs a hand-edited input file:

```bash
qa-skill workflow scaffold --root . --mode regression \
  --source-root . --source-run-id "$PLAN_RUN" \
  --change-scope-file scope.json --observed-execution \
  --output regression.json
qa-skill workflow run --input regression.json > paused.json   # exit 2, AWAITING_OBSERVED_EXECUTION
RID=$(jq -r .runId < paused.json)
qa-skill execute playwright --root . --run-id "$RID" --spec-dir specs -- --workers=1
qa-skill workflow scaffold --root . --mode regression \
  --source-root . --source-run-id "$PLAN_RUN" \
  --change-scope-file scope.json --observed-execution \
  --resume-run-id "$RID" --output resume.json
qa-skill workflow run --input resume.json                     # exit 0
```

Run end to end against a real project, this pauses a `regression` run in front of
`execute-browser-test`, credits one `test-result-batch` from a real `qa-skill execute playwright` run,
and resumes to drive only the residual — the selected case that batch did not cover. The selection
names both cases; exactly one `test-result` is registered (the driven one); and `qa-skill validate`
reports `{ "valid": true, "diagnostics": [] }`.

## `workflow run` exits `2` while it waits, and the run is not finished

A CI step that treats that exit code as a failure to report loses the run; one that treats it as
success reports a gate that was never written. Read `outcome` (`"AWAITING_OBSERVED_EXECUTION"`) and
`pendingObservedExecution` from the JSON body, not the exit code alone — see
[`AWAITING_OBSERVED_EXECUTION`](../skills/shared/references/recovery.md#awaiting_observed_execution)
in the recovery reference.

## `--observed-execution` must be passed again when scaffolding the resume input

Even though the run already knows it is waiting for one. The field sits inside the input's own
checksum (`workflowInputChecksum` in `src/operations/run-workflow.ts`), so a resume that silently
drops it no longer matches what the paused run's `workflow-checkpoint` recorded, and `workflow run`
refuses it — `"Resume input does not match its durable workflow checkpoint"`, exit `3` — rather than
quietly resuming without the pause it needs.

## A suite whose tagged specs were all skipped re-pauses instead of completing

`execute playwright` still succeeds and still registers a batch — a Playwright `skipped` result is a
real, valid entry, not an error — but a skipped test observed nothing, so it credits no case identity:
`observedCaseIdentities` (`src/core/observed-coverage.ts`) credits an entry only when its status is
`PASSED` or `FAILED`. Resuming a run whose only observed batch skipped every tagged spec reaches the
identical `AWAITING_OBSERVED_EXECUTION` pause again — not a hang — and it clears only once an observed
execution actually executes the tagged spec.

Lane 2 is never told what to run beyond `--spec-dir`. Only a spec whose `test(...)` title carries
`[qa:<testCaseId>/<revisionId>/<instanceId>@<surface>]` is observed at all; every other spec in the
suite is excluded and named in the command's own output.

## `changeScope.provenance.kind` is a label, not evidence

`changeScope` is authored by `--change-scope-file`, and its `provenance.kind` — `"declared-change"`
above, or `"git-diff"`/`"user-change"` — is a caller-asserted label. Two things are true of it and
neither is the one people assume.

It IS immutable once recorded: `registerChangeScope` folds the label into the change scope's
`inputChecksum`, and `changeScopeRule` (`src/core/semantic-rules.ts`) recomputes that checksum on
every read, so nobody can edit it afterwards.

It is NOT verified: no code compares `"git-diff"` against an actual diff, or `"declared-change"`
against an approval. It also earns nothing — `selectRegressionCases` (`src/regression/selector.ts`)
reads only the five mapping arrays, never the label, so every selection decision comes from the
declared arrays whatever the label claims. Read it as a durable record of what the caller said, not as
evidence that anything was inspected.

## `retest` does not participate in this filter

And `workflow scaffold` refuses `--observed-execution` for it.

What is true of `retest` is that it never consults the observed set at all: its own handling of
`execute-browser-test` (`src/operations/run-workflow.ts`) reads no batch, so no observed entry can
change what it drives. That is not the same as driving "unconditionally" — the same mode filters out
every selected case whose identity is one of the source bug's reproduction scenarios, and when that
empties the list it drives ZERO cases and rehydrates the reproduction attempts instead. A
`retest-result` binds each scenario to a specific `sourceAttemptArtifactId` and `attemptId`, and a
lane-2 batch entry carries neither, so a retest's reproduction — and its regression tail — are lane-1
by construction.

The pause predicate itself is mode-agnostic (`pendingObservedExecution` in
`src/operations/observed-pause.ts` gates on the operation, not the mode, and clears only on a credited
identity as described above), which is exactly why the flag is refused at the edge instead: armed on a
`retest` run it really would fire, it cannot be dropped on resume because it is inside
`workflowInputChecksum`, and it clears only from an observed execution the run cannot use.

## Related

- [Consuming the gate in CI](ci-export.md) — how lane-2 spec locations reach a SARIF annotation.
- [`recovery.md`](../skills/shared/references/recovery.md) — every refusal and how to clear it.
- `skills/shared/references/observed-execution.md` — the lane-2 adapter document.
