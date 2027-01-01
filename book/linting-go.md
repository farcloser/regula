# Linting in Go

The Go form of [linting](./linting.md). golangci-lint runs on limen's baseline merged with
the project's overlay. NilAway, go-licenses and two `go vet` analyzers that golangci-lint
cannot run are lanes of their own. All of it is `just do lint go`.

## Silencing a finding

A finding is silenced by its **rule**, never by its **linter**. `//nolint:<linter>` is
golangci-lint's idiom. For a linter that is a bag of independent rules, revive, gosec,
staticcheck, it switches the whole bag off for that line: the rule the author meant, and
every rule the line grows into later.

| Linter | The form | Banned |
|---|---|---|
| revive | `//revive:disable-next-line:<rule>`, or a `//revive:disable:<rule>` … `//revive:enable:<rule>` block around a region | `//nolint:revive` |
| gosec | `// #nosec G### -- reason`, on the line itself or the line above | a bare `#nosec`, `//nolint:gosec` |
| staticcheck | `//nolint:staticcheck // ST1003: reason`, the reason naming the check | the same with no check named |
| A single-purpose linter (wrapcheck, noctx, gochecknoglobals, …) | `//nolint:<linter> // reason` | a bare `//nolint`, `//nolint:all` |

What is behind each row:

- **revive.** Its own directives are invisible to nolintlint, and stable. `//nolint:revive`
  is not: across the per-platform legs it comes and goes, and the suppression then fails as
  "unused".
- **gosec.** It does not look inside a `//nolint:` comment. A line that needs both gets two
  comment lines, the `#nosec` first and the `//nolint:<other>` second.
- **staticcheck.** golangci-lint ignores staticcheck's own `//lint:ignore`, so
  `//nolint:staticcheck` is the only form that works. Naming the check in the reason keeps
  the suppression a record of one rule.

`just do lint go` enforces the table after golangci-lint has run. nolintlint polices the
shape of a directive, not which linter it names, so the recipe searches every Go file in
the working tree, untracked ones included, for each banned form, and fails with the fix
spelled out.

### A `#nosec G115` says where the bound is

G115, an integer conversion that can overflow, is the common case. Its reason has a shape:
the bound, and where it was established. Never "safe" or "fits".

> **Example.** "readInfo bounded the nid through checkNid". "phys was checked against
> MaxInt64 >> BlkSizeBits just above". "the filter count is checked to be one to four".

Where nothing bounds the value, the finding is a bug. The answer is the check that refuses
the value with the module's sentinel, and the silence then names that check.

G115 is never answered by a file-level or a module-level exclusion, however many findings
there are. Each one is a place where an untrusted number meets a fixed width, which is
where a format reader breaks.

> **Example.** erofs answered 91 findings one by one. Answering them found four real
> truncations in a reader that had been fuzzed.

### Dead silences

- A silence for a linter that runs, and silences nothing: nolintlint reports it.
- A silence for a disabled linter, for a disabled revive rule, or a `#nosec` in a test
  file, where the baseline exempts gosec: `just do lint go` reports it.

One warning is not a verdict. golangci-lint's "Skipped 0 issues by rules", for an exclusion
that names a **formatter** (gci, gofumpt, golines, goimports on a generated file), says
only that the lint pass found nothing there: formatters report through the separate format
pass. The exclusion is live when removing it makes `just do lint go` rewrite the file. Test
by removal before calling one dead.

## Fixing a shadowed error

govet's `shadow` reports an inner declaration that hides an outer variable which is read
again. In practice that is almost always an `err`. The fix keeps the `if` and assigns
instead of declaring, so the function's own `err` carries the value:

```go
if err = f(); err != nil {           // was: if err := f(); err != nil {
if _, err = w.Write(b); err != nil { // was: if _, err := w.Write(b); err != nil {
```

One variable for one value, and the smallest diff:

- **No new names.** `closeErr`, `parseErr`, `err2`, one per site, fill a function with
  near-identical names for one value, and the reader has to check which one each test
  reads.
- **No split** into `err = f()` and a separate `if err != nil {`. It doubles the diff, and
  wsl_v5 then wants blank lines around the pair.
- **When the `if` also declares a new value** (`if ok, err := …`), that value is declared
  on the line above, and the assignment stays.
- **A new name only where writing the outer variable would itself be a bug**, typically a
  goroutine that must not write the enclosing `err`. Then one plain name, and the reason in
  the commit message.

gocritic's `sloppyReassign` reports exactly the assigning form, which is why it is off in
the baseline: the two cannot both pass.

## What golangci-lint cannot see

golangci-lint's `govet` runs the same analyzers as `go vet`, with one gap: its package
loader never hands an analyzer the package's non-Go files. Two analyzers work on exactly
those, and so report nothing through golangci-lint, whatever the configuration says:

- `asmdecl` checks an assembly function's frame and argument offsets against the Go
  declaration it implements;
- `buildtag` checks `//go:build` constraints in non-Go files.

`go test` runs a fixed subset of vet that leaves both out, so nothing else in a pipeline
observes them either.

> **Example.** A hash library's generated amd64 assembly failed `go vet` on every amd64
> build, while the lint stayed green on the amd64 legs of CI.

`just do lint go vet` closes the gap. It runs `go vet -asmdecl -buildtag`, those two
analyzers and no others, over every supported GOOS and GOARCH pair.

- **Why only those two.** `go vet` honours neither the rendered lint configuration nor
  `//nolint`. An analyzer that overlaps with golangci-lint's `govet` would report again a
  finding the project silenced on purpose, and force the exception to be written twice, in
  two syntaxes. Restricted to what golangci-lint cannot run, the step can never contradict
  a project's lint configuration.
- **Why every platform.** An assembly file is selected by its suffix, `_amd64.s`, so on an
  arm64 host it is not in the package at all. Every Go analysis step walks the whole
  GOOS and GOARCH matrix for that reason ([recipes](./recipes.md)).

A finding from it is answered by fixing the assembly or the constraint, or by generating
the file again.

## One lint baseline, per-project carve-outs: `.lint-go.yaml`

golangci-lint has no overlay — one configuration file, first found wins, no `extends`,
`include` or merge, a request upstream has parked since 2020 — so every Go repository used
to carry its own hand-edited copy, the copies drifted from the baseline and from each other,
and a change to the lint policy was never applied. The shape is one baseline, one overlay,
rendered at lint time:

- **The baseline is limen's**: `.limen/lint-go.yaml`, content-pinned like the other files
  under `.limen/`, never edited by a project, and read from the tree by `limen-lint-go`, the
  second binary of limen's release. Pinned rather than built into the driver so that a change
  to the policy is the diff of the pull request that bumps limen, where `limen fix` rewrites
  the file, the same review every other baseline gets. It carries
  the golangci-lint configuration every repository starts from, the go-licenses allowed list,
  and the oldest golangci-lint release every linter name in it exists in. Two placeholders are
  filled from the project's `go.mod` at render time: the module path (depguard's allow list)
  and its first two elements, host and owner, the sibling modules `gci` groups together.
- **The overlay is the project's**: a root `.lint-go.yaml`, seeded once as commented examples
  and never rewritten. It uses the baseline's sections and golangci's own vocabulary, so it
  reads as a fragment of the file it patches, and holds only what the project adds, changes
  or takes out. The rules, one per kind of key:

  | Overlay key | Effect on the baseline |
  |---|---|
  | `golangci.linters.disable`, `…enable` | moves the linter between the two sets (the baseline runs `default: all`, so this is golangci's own meaning too); a linter already where it is going is a note, not a carve-out |
  | `golangci.formatters.enable` | adds a formatter (golangci's schema has no `formatters.disable`) |
  | `golangci.linters.exclusions.paths`, `…rules`, `…presets`; `golangci.formatters.exclusions.paths` | append; nothing in the baseline's exclusions can be removed — if a project needs that, the baseline is wrong and it is a limen change. In `_test.go` the baseline exempts five linters (gocognit, goconst, gosec, varnamelen, wrapcheck); anything else a project tolerates in its tests is its own |
  | `golangci.linters.settings.<linter>`, `golangci.formatters.settings.<formatter>` | merge key by key: a scalar overrides, a mapping recurses, a list appends (a value the baseline already lists is a note); in a list of named mappings — revive's rules — a name the baseline has overrides that entry's keys, so a project changes one rule's arguments without restating the list, and a new name appends |
  | `golangci.formatters.settings.gci.sections` | inserted just before the baseline's `localmodule` section rather than appended after it, in the overlay's order: the baseline groups imports as standard, third party, the project's own organization (`prefix(${MODULE_PREFIX})`, derived from `go.mod`), then the module itself, so a project whose siblings live under another organization adds `prefix(<that organization>)` and those imports group beside its own instead of among third parties |
  | `licenses.allowed` | replaces the allowed list |
  | `licenses.ignore` | appends the modules go-licenses skips (typically the false positives of google/go-licenses#186); the repository's own module is skipped by the lane itself, since its license is the `license` rule's business and go-licenses has no class for the Closed-source notice |
  | `nilaway.blocking` | overrides: `false` makes NilAway's findings print without failing the lane, for a project working off a backlog |
  | `nilaway.exclude-pkgs`, `nilaway.exclude-errors-in-files` | append: package and file prefixes NilAway leaves out, its only suppression |
  | `commands.unshipped` | nothing for golangci-lint: the main packages under `cmd/` no release ships, one per entry as `./cmd/<name>`, which limen's `workflows` rule reads against `.release-go.yaml`'s builds ([releasing](./releasing.md)); the driver checks the shape and renders none of it |
  | anything else — `run`, `issues`, `output`, `severity`, `linters.default`, `exclusions.generated`, an unknown key | rejected with the key named: that is policy the baseline owns, never merged |

- **The rendered configuration is a build artifact.** `just do lint go` has `limen-lint-go`
  check the pinned golangci-lint against the baseline's floor, render the baseline with the
  overlay into `.build/golangci.yml`, and print how many carve-outs it applied; golangci-lint
  then runs with `-c` on that file, which also makes it ignore any configuration at the root.
  The licenses lane splices in the flags the driver prints for it. Nothing is committed, and
  nothing at the root invites a hand edit: a root `.golangci.yml` is a stray that `limen check`
  reports, since nothing reads it. Editor auto-discovery of a root file is deliberately given
  up — the workflow is `just lint`.
- **The user story is one command.** Edit `.lint-go.yaml`, run `just do lint go`: the render
  is the recipe's first step, and the change is live.
- **The baseline and the golangci-lint pin are checked against each other.** The baseline names
  linters; a name unknown to an older golangci-lint fails the run. The baseline moves with
  limen releases, the golangci-lint pin per repository with Renovate, so either can run ahead:
  the driver refuses to run when the pinned golangci-lint is older than the release the
  baseline declares, naming both and the recipe that moves the pin. The other direction is
  safe — a newer golangci-lint warns on a retired name rather than failing on an unknown one.

**NilAway is a lane of its own.** Uber's nil-panic analyzer is not a golangci-lint linter
and will not become one: golangci-lint declined it because its false positives are by
design, and its README labels it under active development with breaking changes. So it is
`just do lint go nilaway`, in the lane's default set, built from `.limen/tools/nilaway` (a module of
its own, pinned by pseudo-version since upstream tags no releases, moved by Renovate inside
the "go modules" group like every other digest update) and run once per supported platform.
The driver carries its flags from the baseline: `-include-pkgs` bounds the analysis to the
module, without which NilAway walks the whole dependency graph. It has no per-line
suppression, which is why the overlay carries two exclude lists and a `blocking` switch: the
baseline says blocking, and a project with a backlog declares `nilaway.blocking: false` while
it works the findings off, the findings printing all the while. `limen-lint-go mode nilaway`
is how the lane learns which. The switch excuses findings and nothing else: a run that
reaches no verdict (a package that does not compile, a process that dies) fails the lane in
either mode, named by its module, its platform and its status.

**Stale revive directives are reported.** nolintlint reads golangci's `//nolint` syntax, not
revive's, so a `//revive:disable-next-line:<rule>` naming a rule the baseline has since turned
off would silence nothing and be reported by nothing. The suppression check in the lint
recipe asks `limen-lint-go disabled revive` for the rules the rendered configuration turns off
and fails on a directive naming one: remove it, or move the finding to the linter that owns
the check now.

**Every module, from inside it.** Each Go lint lane runs on the root module, on every
command that is a module of its own (`cmd/<name>/go.mod`, the shape `build go` builds from
inside) and on every [test module](./testing-go.md#a-test-module)
(`internal/<name>/go.mod`), because golangci-lint, vet and the analyzers stop at a nested
`go.mod`: a module not entered is a module not linted. The configuration is rendered per
module, the baseline with that module's own `.lint-go.yaml` when it has one, so a
command's carve-outs are its own; the tidiness, license and NilAway lanes, the
vulnerability scan of `just security` and `just do fix go` follow the same list. The
formatters do not stop at a nested `go.mod`, they walk the directories: a module's rendered
configuration keeps them out of the modules on the list beneath it, each formatted once,
under its own. A tool module under `.limen/tools/` is not project code and is not on the
list; the test lanes run the root and the test modules, and leave a command that is a
module to the project.

**What limen enforces** (the `lintgo` rule, Go modules only): `.limen/lint-go.yaml` is
content-pinned, created when missing and overwritten when drifted; a missing root `.lint-go.yaml`
is seeded; a root golangci-lint configuration fails the check and is an advisory on fix, since
its carve-outs are a human's to move. The driver itself needs no rule: it arrives with the limen
pin, in the same archive, verified by the same checksum and signature, and limen's entry in
the manifest provides both names.

**Why a driver of our own, and why it ships with limen.** limen has zero external
dependencies (its `go.mod` requires our own modules, the Go project's `golang.org/x` where one
of them needs it, and nothing else) and so no YAML parser, and a module of its own keeps the
parser out of limen's `go.mod`; the driver owns
configuration only, never execution — each analyzer keeps its own module, built by `_go-tool`,
and the just recipes stay the one orchestrator — and it does not import golangci-lint's
packages, whose API stability upstream does not state; it reads the binary's build information
from the standard library instead. It is a second binary of limen's release rather than a tool
directive or a repository of its own because it is not an independent tool: its subcommands are
called by limen's content-pinned recipes, its baseline is limen's policy, and its overlay
contract is what limen's rule seeds. Those three move on one clock this way. It is the one
pure-Go tool beside limen itself that a repository takes prebuilt rather than compiled by the
pinned toolchain ([tooling](./tooling.md)): the release workflow builds both with the same
pinned toolchain in the same job, so the provenance argument for source builds does not apply,
and the driver loads no Go source, so the correctness argument does not either.
