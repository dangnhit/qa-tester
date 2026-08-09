# Consuming the gate in CI

`qa-skill export --root <path> --run-id <id> --format junit|sarif --out <path>` projects a
**finalized** run's persisted release gate into a JUnit XML or a SARIF 2.1.0 file, writes a provenance
sidecar to `<out>.provenance.json`, and prints a JSON result (`format`, `outPath`, `sidecarPath`,
`projectionSha256`, `recommendation`, `reduced`, `unreadableRunnerReports`, and — for `sarif` only —
`observedResultsWithoutLocation`) to stdout.

It exits `0` on success — **including when `recommendation` is `NOT_READY`** — because exporting
itself succeeded; the verdict travels in the projection and the sidecar, never in this exit code.
Refusals exit `3`, and that includes a `--root` or `--run-id` that does not exist. The full breakdown
is in [`recovery.md`](../skills/shared/references/recovery.md#qa-skill-export).

## A minimal pipeline

```yaml
- id: qa
  continue-on-error: true
  run: |
    set -o pipefail
    ./node_modules/.bin/qa-skill workflow run --input workflow-input.json | tee qa-run.json
- if: always()
  run: |
    RUN_ID=$(jq -r .runId qa-run.json)
    ./node_modules/.bin/qa-skill export --root . --run-id "$RUN_ID" --format junit --out qa-junit.xml
    ./node_modules/.bin/qa-skill export --root . --run-id "$RUN_ID" --format sarif --out qa.sarif
- if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: qa.sarif
- if: always()
  uses: actions/upload-artifact@v4
  with:
    name: qa-run-artifacts
    path: |
      qa-run.json
      qa-junit.xml
      qa-junit.xml.provenance.json
      qa.sarif
      qa.sarif.provenance.json
- if: steps.qa.outcome == 'failure'
  run: exit 1
```

The pipeline calls `./node_modules/.bin/qa-skill` rather than `npx qa-skill` on purpose: a bare `npx`
falls back to fetching from the registry when the local install is missing, which would silently run a
QA gate on a binary nobody pinned. Install the package as a dependency and call the local bin
directly.

## The pitfall this exists to teach

`workflow run` exits `1` on `NOT_READY` (`ExitCode.NOT_READY` in `src/cli/exit-codes.ts`), the exact
outcome the gate exists to report. GitHub's own default for a step with no `if:` of its own is
`success()` — it runs only when nothing earlier failed — so a `qa` step that fails on a `NOT_READY`
gate would, by that default alone, skip every plain step after it: the export calls, the SARIF upload,
the artifact upload. The pipeline would lose its projections in precisely the case they exist for, and
lose them silently.

`if: always()` on each of those steps overrides that default and runs them regardless.
`continue-on-error: true` on the `qa` step, together with reading `steps.qa.outcome` (the result
*before* `continue-on-error` is applied) rather than `steps.qa.conclusion` (which `continue-on-error`
masks to `success`) in the final step, is the other half: it keeps that step's own failure from being
what fails the job, so one deliberate final step — placed after the artifacts already exist — is what
fails it instead.

## A second pitfall: `| tee` can swallow the first one's exit code

`cmd | tee file; echo $?` reports `tee`'s exit status, not `cmd`'s — measured locally: without
`set -o pipefail`, the sequence above reports exit `0` for a `workflow run` that actually exited `1`.
GitHub's own default shell on Linux and macOS is `bash -e {0}` (no `pipefail`) unless a step or job
sets `shell: bash` explicitly, which adds `-eo pipefail`. Relying on that default being set somewhere
else in the workflow is fragile, so the `set -o pipefail` line above is not decorative: without it,
`steps.qa.outcome` reads `success` for a `NOT_READY` run, `continue-on-error` never has anything to
catch, and the final `if: steps.qa.outcome == 'failure'` step never fires — the exact silent-green
failure this whole section exists to prevent, reintroduced one layer up.

## Reading the projection

### A bracketed provenance in a row's name is a label, not an exclusion

`qa-junit.xml` can contain a testcase named `[agent-draft] TC-1 INST-1` — `renderJUnit`
(`src/reporting/projections/junit.ts`) prefixes any attempt's name with `[<provenance>] ` whenever
that provenance does not credit coverage; the SARIF renderer has no field of its own for provenance,
so it names the row's own provenance in `message.text` instead
(`src/reporting/projections/sarif.ts`), unconditionally, whether or not that row credits coverage.

Neither renderer drops the row. This is deliberate, not an omission a future pass should "fix": a
projection is a **report**, and a report describes what the run recorded rather than what earned
credit (`src/operations/generate-qa-report.ts`) — filtering on `creditsCoverage` here would hide
exactly what the run recorded, the failure mode that decision already rules out for the JUnit/SARIF
split itself. So `[agent-draft] TC-1 INST-1` means the attempt happened and is reported, but earned no
coverage credit for whatever it targeted; it is not missing, and it is not a run that quietly
downgraded a real result.

### A non-empty `unreadableRunnerReports` means one payload degraded, not that the export failed

Each entry names one registered `runner-report` evidence bundle that did not parse as a sanitized
runner report — `payload is not valid JSON`, or `payload is not a JSON object` — by artifact id and
relative path. The export still exits `0`; only the spec locations that specific report would have
contributed are missing from lane-2 rows it covers, not the results, the gate verdict, or the run's
recorded coverage credit. The same detail is also written to stderr, not only the JSON result, so it
surfaces in a CI log even when nobody parses stdout.

### A non-zero `observedResultsWithoutLocation` means the SARIF placed none, or not all, of its failures

It counts the `observed-failure` results emitted with no `locations` — a code-scanning reader is shown
the failure with no file to open. It is a SEPARATE signal from `unreadableRunnerReports`, because the
payload behind an unplaced result may have read perfectly and the join still failed: a
`config.rootDir` the `--root` checkout does not contain (exporting a run on a different machine from
the one that produced it, or across a symlinked `/tmp` prefix), two reports disagreeing about where
one identity ran, or a path no URI can spell. The reasons are deliberately not distinguished in the
output — all of them mean "this run cannot say where".

The export still exits `0`, the gate verdict is projected in full, and a non-zero count is also
written to stderr. The field is **absent for `junit`** rather than `0`: `renderJUnit` carries no
location field at all, so a `0` there would read as "every failure was placed" when the truth is that
JUnit never places any.

## The sidecar, and what it does and does not prove

`<out>.provenance.json` is written only after its projection is written successfully, and binds a hash
of the projection's own bytes (`projectionSha256`) to the run it was projected from: the gate
artifact's id, sha256, and recommendation, every other artifact the gate was derived from (id, sha256,
type), the `reduced` flag, the producer version, and the generation timestamp. The checksum is of the
file the sidecar sits beside, not of anything the run itself produced.

**Neither file is signed, so the two alone prove consistency, not authenticity.** The sidecar is plain
JSON written by the same command into the same directory with the same permissions as the projection,
so anyone who can edit `qa-junit.xml` can recompute its sha256 and rewrite the sidecar to match.
Holding only the two files, you can detect a projection that was corrupted in transit, truncated by an
artifact store, or edited by someone who did not think to update the sidecar — and nothing more.

What makes the pair mean something is the third thing it points at: `runId`, `gate.artifactId`,
`gate.sha256` and `sourceArtifacts` name artifacts inside a run workspace whose manifest is
checksummed and re-verified on every read. Check the sidecar against that workspace —
`qa-skill validate --root <path> --run-id <id>` reopens and re-verifies it — and the claim becomes one
an editor of the two files cannot forge. Treat a projection and its sidecar arriving without the run
behind them as consistent, not as vouched for.

## A protected-environment run produces a reduced projection

When the run's release gate carries `protectedEnvironment: true`, `export` carries that through as
`reduced: true` on both the printed result and the sidecar. Identifiers, statuses, severities,
execution surfaces, counts, and any spec location a lane-2 entry joined all survive reduction
unchanged; only free-form authored or telemetry-derived text is stripped — an evidence gap's `reason`,
a shared-blocker's quoted `affectedClaim`. Check `reduced` before treating an absent explanation as a
missing one: it may be a redaction, not a gap in the run.

## SARIF locations

### A result with no `locations` is one the run has no honest file position for

A result carries a location only when it is a lane-2 (Runtime-Observed Execution) failure whose spec
file was actually joined from that execution's sanitized runner report — the only case where a real
path inside a committed spec tree exists to name. Every other result — a failing gate rule, an
open-bug or unmet-coverage finding, a lane-1 browser-driven attempt — is emitted without one, because
inventing a location from a test case name or a change diff would assert more than the run knows.

This has a real consequence for a SARIF consumer: GitHub's code scanning documentation states that a
result needs a location for GitHub to display it at all, so a location-less result uploads
successfully but does not appear as an inline annotation — the JUnit output is the projection that
shows every gate rule and every attempt regardless of whether either carries a file position.

### A location's `uri` is relative to `--root`

A Playwright report states each spec's path relative to its own `config.rootDir`, not to the
repository — under the ordinary `testDir: "./e2e"` that path is `checkout.spec.ts` for a file at
`e2e/checkout.spec.ts` — while SARIF and GitHub code scanning read `artifactLocation.uri` relative to
the repository root. `export` therefore resolves each spec against the `rootDir` its own report
recorded and re-expresses it relative to `--root`, so pass the checkout directory as `--root` (the
pipeline above passes `.`) or the URIs will not line up with the files GitHub is annotating.

A spec that resolves *outside* `--root`, or a report carrying no absolute `config.rootDir`, yields
**no** location rather than a guessed one — so does a run exported from a checkout at a different path
than the one that produced it, since the two cannot be shown to be the same directory without
resolving paths that may no longer exist. In each case the result still uploads and the gate verdict
is unaffected; only the inline annotation is missing.

## Related

- [Two execution lanes](execution-lanes.md) — what earns a location in the first place.
- [`recovery.md`](../skills/shared/references/recovery.md#qa-skill-export) — every `export` refusal.
