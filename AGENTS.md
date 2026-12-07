# go-version-auto-configure — AGENTS.md

## Project Identity

- **Type:** Single-module Go CLI + BuildFlow provider (the "auto-configure" family: golangci-lint, oxlint, dependabot, and now the Go version surface)
- **Purpose:** Detect Go toolchain version-surface drift (patch components in `go` directives, `go.work` below the workspace floor, Nix/CI pins trailing the module floor) and auto-fix the mechanically safe part
- **Repo:** `github.com/larsartmann/go-version-auto-configure`
- **Version:** v0.2.8 (latest tag, 2026-11-28, staged `go.mod` gate: a gated rewrite is judged on a staged copy and the live file is written once). v0.2.7 shipped the CI-pin auto-fix graduation; v0.2.6 the testdata exclusion; v0.2.5 the patch-floor policy (`--respect-patch-floor`) and the release-authority first pass; v0.2.4 the at-parity `who-forces` + wire goldens. The 2026-10-17 backlog pass (T15 cause golden, T16 test depth + flake FOD guard, doc refresh) shipped in v0.2.7.
- **Toolchain floor:** the module `go` directive is `go 1.27` (minor-only), `tidy` is stable, `check` exits clean. Every dependency carries a minor-form floor (`go 1.27`: go-finding v1.16.0, toolsdk v1.16.0, linter-autoconfigure-sdk v0.9.0, go-atomic-write v0.6.x, go-output v0.38.5). Poisoner history and the registry live in [docs/POISONERS.md](docs/POISONERS.md) — the single source of truth.

## Build & Run

Inside `nix develop` the toolchain is pinned (`GOTOOLCHAIN=go1.27.1`, `GOEXPERIMENT=jsonv2`, `GOWORK` cleared so `go work edit` finds the workspace) — plain commands work:

```bash
go build ./...
go test ./...
go build -o /tmp/gvac ./cmd/go-version-auto-configure
/tmp/gvac check ~/projects/<repo>    # exit 1 = drift found
/tmp/gvac fix  ~/projects/<repo>
/tmp/gvac who-forces ~/projects/<repo>   # which deps force each go directive
```

Outside nix, prefix every command with `GOTOOLCHAIN=go1.27.1 GOEXPERIMENT=jsonv2` (go1.27.1 is cached in the module cache).

All commands accept multiple roots (parallel, sorted output) and `--json` (stable machine contract). `fix` skips clean repos entirely, so fleet sweeps scale with drifted repos, not repo count.

Standing docs gate (T16-⑭): `nix run .#docs-gate` — lychee link check over README/CHANGELOG/docs, TODO_LIST checked-box hygiene, stale-report probe (21d). Wire new docs through it; the script is `scripts/docs-gate.sh`.

`GOEXPERIMENT=jsonv2` is required by the go-finding dependency (as in linter-autoconfigure-sdk and the other auto-configurers).

- `buildflow` (via `nix develop -c buildflow` here; `--dry-run --verbose` first) is the
  canonical gate; never overlap two full BuildFlow runs (SQLITE_BUSY on every checkpoint).

## Architecture (4 pkg packages + cmd/)

- `pkg/surface` — the **mini SDK**: `Discover(root) → Surface` (walks go.mod/go.work/toolchain directives/flake.nix/.github/workflows, skips vendor/node_modules/.git/result) + `Analyze(Surface) → []Issue`. Pure: reads files, writes nothing. `ParseDirective` is the single go.mod/go.work parsing entry point shared by discovery AND fix verification, so a fix is checked with exactly the code that detected it; `ParseCIPins` carries the same single-entry-point contract for CI `go-version:` pins. Domain strings are named types (`Rule`, `GoVersion`, `ModulePath`, `FilePath`) — the branching-flow gate enforces this on pkg/ structs and params, matching go-finding's branded-type convention.
- `pkg/fix` — applies `Issue.Fix` entries (go.mod rewrites are byte-preserving text surgery guarded by a non-mutating `go mod tidy -diff` dependency-floor gate that judges a STAGED copy of the rewrite, `pkg/fix/stage.go`: candidate go.mod + go.sum in a private temp dir, read through `go -modfile`, so the live go.mod is written exactly once, only after every gate approves, with a commit verified against a concurrent writer (BuildFlow#124, 2026-11-28); go.work rewrites go through `go work edit`, which needs workspace discovery; CI go-version raises are byte-preserving single-line surgery with quoting preserved and NO gate — a workflow pin is inert YAML for module resolution, so verification is re-parsing the rewritten content with `ParseCIPins`). Rejected go.mod downgrades are classified dep-forced; the floor and its carriers resolve from three authorities, tried in order (2026-09-26, pkg/fix/floor.go): `go list -m` (highest dependency go line; `-e` fallback on untidy trees; `vendor/modules.txt` `## explicit; go X` annotations when a skewed vendor tree refuses both listings), then the tidy diff itself — a `+go X` raise that no listed module carries is forced by a replace target, a vendored module, or the standard library (json/v2 toolchain-patch floor) and is named in `DepForced.Cause` (additive `cause` field on fix --json depForced entries; schema stays 2). `CanonicalizeGoMod` (canonicalize.go) is the fleet-policy normalizer BuildFlow's `go-mod-normalize` calls: it derives the changes itself (patch-form go line, optional `toolchain` strip behind `StripToolchain`) and carries an installed-toolchain guard. `CanonicalizeOptions.ExtraGate` runs a caller gate on the same staged copy before the commit (BuildFlow's `go vet`, as `go vet -modfile=<staged>` with GOWORK=off: Go refuses -modfile in workspace mode); a rejection is reported as `HeldBackByExtraGate`, and a live go.mod rewritten while the gates ran is a `Skipped` result, never clobbered. `SyncGoWorkDirectives` (workspace.go) applies only the go.work directive fixes for workspace-arbiter consumers. `Options.DryRun` holds fixes back. `AnalyzeFloors` (who.go) is the read-only poisoner matrix behind `who-forces` and shares the vendor fallback. `ExplainHeldStrips` (held.go, 2026-11-17) is its finding-facing cut: which patch-form go.mod strips tidy would revert and which dependencies hold the floor, reduced read-only from the same matrix.
- `pkg/provider` — BuildFlow wiring: `linter-autoconfigure-sdk.ProviderFromSpec` → `toolsdk.Register`, package-level `var Provider` (blank-import contract, same as oxlint's). Detect annotates tidy-held patch-form findings with the dep-forced explanation (2026-11-17, via `fix.ExplainHeldStrips`): the message names the carriers holding the floor and the suggestion swaps the withheld rewrite for the supply-side remediation, so BuildFlow's "could not auto-fix" view explains itself; the module graph is listed only when a patch-form finding exists (clean repos pay nothing) and listing failures degrade to the plain finding. go.work patch-form findings never annotate: a dep-forced module floor suppresses their strip offer instead of holding it.
- `pkg/version` — fleet version-stamp kit (copied from file-and-image-renamer): `Version` resolves `ldflags injection > toolchain VCS stamp > "dev"`. The `version` command prints it; plain `go build` binaries self-identify as `<7-char-shortrev>[-dirty]`. Fleet standard + adoption guide: `../file-and-image-renamer/docs/FLEET-STANDARD-VERSION-STAMPS.md`.
- `cmd/go-version-auto-configure` — thin CLI shell on `github.com/larsartmann/cmdguard/v5` (shared flags via embedded **exported** structs — cmdguard silently skips unexported embedded types): multi-root worker pools, human/JSON rendering (json.go owns the wire DTOs; pkg types carry the camelCase JSON tags for who-forces). Exit contract: 0 clean — `fix` also exits 0 when every finding was dep-forced (the state is forced by a dependency floor, remediation is supply-side; owner decision 2026-09-25); 1 findings (`check`) / failed fixes or unparseable discovery (`fix`) / poisoned (`who-forces`); 2 hard errors.

## Policy decisions encoded here (do not regress)

1. **Form fixes and CI-pin raises are mechanical; other alignment fixes are suggest-only.** `go 1.26.7 → go 1.26` is unambiguous. A CI `go-version` pin below the module floor is also mechanical since 2026-11-01: the rule only fires below the floor, so the rewrite is always a raise (never a downgrade, F16-safe), and a below-floor pin already lies — under `GOTOOLCHAIN=auto` (the default) the go command switches above the pin anyway, so CI builds with the floor toolchain regardless. The raise-to-floor is byte-preserving single-line surgery with quoting preserved, verified with the same parser discovery used (pkg/fix/ci.go). Moving a flake pin, moving a CI patch-form pin, or downgrading a minor is a maintainer decision (suggest-only).
2. **go.work target respects the FULL module floor (patch included).** The patch-form strip of a go.work directive is only offered when the stripped minor form still covers `Surface.FullModuleFloor()`; when a dep-forced module floor requires the patch, no strip is offered (that state is correct, not a violation). A go.work directive below the full floor is the `go-work-below-floor` rule with the always-safe raise-to-floor fix (T0, 2026-09-22; the go-finding/BuildFlow gotcha-#169 outage class). Rewriting go.work below the highest module floor leaves the workspace unable to resolve its own modules (found the hard way in go-finding: go.work 1.26.7 + root 1.27).
3. **`GOWORK=off` for `go mod edit` AND `go list -m` (module-scoped commands); never for `go work edit`.** Additionally, module-scoped commands get `GOTOOLCHAIN=auto` appended when the parent shell pins `local` (or nothing), so `go list -m` reflects the analyzed module's own floor instead of failing on an older local toolchain (WP-I, 2026-09-22); an explicit non-local parent pin is inherited untouched. `go work edit` REQUIRES workspace discovery — with GOWORK=off it fails "no go.work file found". Runner dispatches on `args[0]` (`moduleScoped` in fix.go). Without GOWORK=off, `go list` resolves a module's graph through an enclosing workspace — wrong per-module floors in `who-forces`.
4. **Unparseable go.mod files become findings, not errors** — one broken fixture must not hide drift in a hundred real modules. Same for go.work since 2026-09-22 (`go-work-unparseable`; before that a bad go.work vanished silently).
5. **Vendor/node_modules/.git/result are skipped**; vendored trees don't declare this repo's floor.
6. **`toolchain` directives are modeled, not stripped (default).** A toolchain below the same file's `go` directive is provably ignored by the go command → `toolchain-below-directive`, suggest-only (`go mod edit -toolchain=none`). A toolchain naming a newer minor than every go floor RAISES the effective floor for Nix/CI pin alignment (builds would switch toolchains). Toolchain pinning a patch within the go floor's minor is the normal post-`go get` shape and stays silent. EXCEPTION: `fix.CanonicalizeGoMod` accepts `StripToolchain: true` for consumers whose fleet policy bans toolchain lines outright (BuildFlow's go-mod-normalize passes it, per its GOTOOLCHAIN=local rationale); the provider and CLI keep the conservative default.

## The floor-poisoning root cause (fleet-critical)

`go mod tidy` lifts a consumer's `go` directive to the highest dependency floor. Before 2026-09-22 the published floors were patch-form (`go-finding@v1.10.0` at `go 1.26.7`, `go-atomic-write@v0.5.x` at `go 1.27.1`), so every consumer tidy re-poisoned its directive and per-repo fixes reverted.

The supply-side campaign has now shipped (2026-09-22): go-atomic-write v0.6.0, go-error-family 7-tag v0.10.2 family, go-output (its v0.38.2 later regressed to patch-form — fixed by v0.38.3 on 2026-10-02, see the toolchain-floor bullet), go-branded-id v0.6.0, linter-autoconfigure-sdk v0.3.0, go-finding v1.13.0, and the three sibling autoconfigurers (v0.8.2 / v0.6.4 / v0.2.1). Floors settle at minor form except the accepted poisoners and any new ones — the single source of truth for active and resolved poisoners is [docs/POISONERS.md](docs/POISONERS.md) (x/text `1.26.0`, std json/v2, and the 2026-09-25 go-health v0.4.0→v0.4.1 incident all live there).

What remains is the consumer campaign: repos still requiring the OLD tags keep re-poisoning until they bump. Baseline and progress live in the ADR appendix (`docs/adr/0001-fleet-go-minor.md`). This tool fixes form; tidy reverts form only while a consumer's graph still holds a poisoner.

Owner decisions recorded 2026-09-22: go-output v0.38.1 is NOT retracted (documented-only — the retraction question stays closed; the later v0.38.2 regression was resolved by a v0.38.3 re-tag, not retraction — full incident record in [docs/POISONERS.md](docs/POISONERS.md)), and `master` stays UNPROTECTED with informational CI (the auto-commit daemon's direct pushes win over required status checks).

## Environment reality

- **Primary toolchain: the repo's own `flake.nix` devShell** (`nix develop`, go1.27.1 pinned) — see Build & Run. Outside nix, prefix with `GOTOOLCHAIN=go1.27.1 GOEXPERIMENT=jsonv2`; the shell's go1.26.7 + `GOTOOLCHAIN=local` cannot load this module (`go.mod requires go >= 1.27`). BuildFlow gates must run inside the devShell (`nix develop -c buildflow ...`) for the same reason.
- The auto-commit daemon commits changes in fleet repos quickly (heuristic messages). Verify with `git log`, don't assume.
- `reports/` (coverage output) and `.crush/` (session DB) are gitignored local artifacts — expected to be dirty, nothing to commit.

## Known limitations

- [docs/DEDUPLICATION.md](docs/DEDUPLICATION.md) is the accepted-duplication baseline; diff future art-dupl reports against it instead of re-litigating the intentional groups.

- `check` counts discovery issues (unparseable go.mod) as plain findings; they are never auto-fixable.
- CI YAML parsing is line-oriented (regex on `go-version:` keys); matrix expressions (`${{ }}`) and ranges (`1.26.x`) are intentionally skipped as non-comparable.
- `flake.lock` pins are not parsed (flake.nix only) — blocked by design: the lock records a nixpkgs rev, not the Go version it packages; resolving it needs an impure `nix eval`, but `Discover` must stay pure. Right home would be a separate opt-in command or BuildFlow step (TODO_LIST T9).

## Known-tool-bug notes (do not "fix" what these report)

- **CI's erraudit step fails until `github.com/larsartmann/erraudit` is anonymously installable** (repo private since 2026-01-23, never published to the module proxy; step added 2026-10-03 in c811e7c). `go install .../erraudit/cmd/erraudit@latest` cannot resolve a private module from CI, so every master CI run has been red at exactly this step since the step landed (first red 2026-10-15 in the visible window) — informational only (master is unprotected per policy), and the Release workflow has no erraudit step, so tag builds stay green. Do not remove or rework the step while erraudit is unpublished (it is being actively developed in a parallel session); revisit when it goes public or lands in the proxy.
- **dependabot-auto-configure "no update groups" false positive — RESOLVED.** Root cause was dependabot-auto-configure#3 (custom group names decoded into the canonical-only `Groups` struct as nil/nil); the issue closed 2026-10-02 and the fix is in the installed BuildFlow binary (re-verified 2026-11-24, M20). No suppression exists or is needed.
- **cqrs-lint non-consumer false positives — RESOLVED.** go-cqrs-lite#42 (toolspec path lacked the CLI's none-import guard) closed 2026-10-03; the `skip_steps: [cqrs-lint]` suppression was removed 2026-11-24 (M20) and a single-step run reports 0 findings on this zero-import repo.
- **BuildFlow `skip_steps` WARN "matches no registered tool" appears in `-s <tool>` single-step runs only.** Cosmetic: in full pipeline runs both entries skip correctly ("skipped via skip_steps config", confirmed 2026-09-22). The names `go-mod-update` / `go-structure-linter` are registered and correct; do not "fix" them.
- **branching-flow INDEX_OUT_OF_RANGE on the worker-pool pattern — RESOLVED.** branching-flow#1 (panic analyzer lacked the `make(T, len(x))` ↔ `range x` tracking relation for `results[i] = ...` inside `range` + `wg.Go`) closed 2026-10-09; the cmd/go-version-auto-configure worker pool no longer flags (verified 2026-11-24, M20). The rule still reports ~12 warning-severity findings at arithmetic-index sites (`start - 1` slicing in discover/ci/canonicalize) — a DIFFERENT pattern class the #1 fix never covered; each site is locally reasoned and the gate passes at `--fail-on=error`.
- **branching-flow flags string fields/params without domain types in pkg/ code** ("should use phantom type"). This is fleet policy, not noise — go-finding models everything as named types (`RuleName`, `FilePath`, ...). This repo complies via `surface.Rule`/`GoVersion`/`ModulePath`/`FilePath` and `fix.FailureCause`. Wire DTOs in cmd/ (main package) are exempt.
- **license-check (go-licenses) fails intermittently on std packages without module info** ("Package net/mail does not have module info. Non go modules projects are no longer supported", google/go-licenses#128; also errors on sync/atomic, maps, log/slog, encoding/xml). Surfaced 2026-09-26 on three consecutive runs, then green again (~10% historical fail rate); `net/mail` entered the dep graph via a cmdguard/v5 bump. The BuildFlow-side durable handling LANDED 2026-10-07: BuildFlow auto-defers this failure class (visible no-op + INFO finding), so recurrences no longer red the pipeline. The M15 isolation harness (scripts/license-check-isolation.sh, 2026-11-25) ran 5/5 clean — the class did not reproduce, and no environmental factor surfaced; keep the deferral, re-run the harness on the next live occurrence.

## Testing policy

- **testify stays** (owner decision 2026-09-22): assertions across the five packages are table-driven testify style, consistent with the fleet. `.go-auto-upgrade.json` excludes `testifyassert` so go-auto-upgrade does not nag about stdlib migration.
- Future consideration, not scheduled: ginkgo/gomega BDD style per the fleet's bdd-testing conventions for new behavior-spec suites (go-auto-upgrade and golangci-lint-auto-configure already use Ginkgo). Do not mix styles within this repo's existing packages.
- **Wire goldens live in `cmd/.../contract_test.go` and `depth_test.go`**: every `--json` field name/presence is locked, both the dep-forced cause-absent shape (real gate) and the cause-present shape (emission, since it is not deterministically reachable offline).

### Performance & coverage baseline (re-measured 2026-10-17, TODO_LIST T16)

The v0.2.3 who-forces hot-path reshape (`accumulateFloor`/`finalizeFloors`) went unmeasured until this pass. Numbers are one machine (AMD Ryzen AI MAX+ 395, 32 threads); compare like-for-like, never across machines:

| Benchmark                                                                            | Result                             |
| ------------------------------------------------------------------------------------ | ---------------------------------- |
| `BenchmarkAnalyzeFloors` (new; 200-dep synthetic graph, faked runner)                | ~70µs/op, 124KB/op, 2398 allocs/op |
| `BenchmarkApplyAll_CleanFastPath` (new; 32 clean repos)                              | ~17-29µs/op, 69 allocs/op          |
| `BenchmarkAnalyzeAll` (T11 fixture, 8 repos)                                         | ~130µs/op                          |
| `BenchmarkDiscover` / `BenchmarkAnalyze` / `BenchmarkParseDirective` (`pkg/surface`) | ~80µs / ~5µs / ~1.6µs per op       |

Per-package coverage (all above the 80% bar): pkg/fix 92.3%, cmd 87.7%, surface 87.6%, provider 85.5%, version 96.2%. Remaining sub-80% entries are error-branch functions in otherwise well-covered packages (accepted since T11).

## References

- [TODO_LIST.md](TODO_LIST.md) — actionable work (T-numbers are cited across the fleet)
- [ROADMAP.md](ROADMAP.md) — long-term themes and non-goals
- [docs/DOMAIN_LANGUAGE.md](docs/DOMAIN_LANGUAGE.md) — vocabulary (surface, floor, poisoner, dep-forced)
- [docs/status/](docs/status/) — historical session snapshots (harvest source)
- **Library utilization review (2026-11-23, write-once):** [docs/review/libs/index.html](docs/review/libs/index.html) + per-lib `.md` reports — verdicts: go-finding UNDERUSED-mild (v1.15.1→v1.16.0 opportunistic bump), toolsdk ADOPTED at parity, linter-autoconfigure-sdk UNDERUSED-moderate (bridge Metadata/Repair passthroughs are the upstream asks), go-policy-dsl/go-dag-app/go-linter-sdk/go-compliance correctly NOT adopted (each report carries its RECONSIDER-WHEN). Actionable outcomes live in TODO_LIST T17; citation gate for the reports is `python3 scripts/citation-sweep.py`. Re-review = re-run the library-deep-dive fleet runbook (sequential groups, Z.AI-only subagents, glm-5.3-flash for simple groups).
