# Dependencies in Go

The Go form of [dependencies](./dependencies.md): the `go` directive, `replace`, a module
that changes its path, the command-line and logging libraries a program may take, and ports
from the standard library.

## The baseline version

A module's `go` directive is `go 1.N.0`: one Go release, the same in every module of every
repository, written as that release's first version. Which release is a decision, written
in one place, the [working agreement](../AGENTS.md#code). It is set when the codebase needs
what a release brings, and it stays until the next decision. A module on an earlier version
moves up, and none requires a newer release.

The directive is the minimum a builder and every consumer must run. Each of the other
values it could take is wrong for a reason:

| Not this | Because |
|---|---|
| The earliest release upstream supports | It asks the least of a consumer, and keeps every module from what a later release brings. |
| The toolchain's release | A new Go release moves the toolchain each repository builds with as soon as it is proposed. A module does not start requiring a release because one came out. |
| A later patch, `go 1.N.8` | It refuses to build with `1.N.4` under `GOTOOLCHAIN=local`, and forces every importer up with it. Patch fixes reach a build through the toolchain the repository pins (its own `go` entry in `.hermetic/hermetic.toml`), which is kept at the latest release. |
| The bare `go 1.N` | Go orders `1.N` before the release candidates of `1.N`, so it admits a toolchain that is not a release. |

Three cases follow from it:

- **A dependency needs a later patch of the same release.** A module cannot sit below its
  dependencies: with a dependency on `go 1.N.8`, a module on `go 1.N.0` refuses to build,
  and `go mod tidy` raises it. So the directive is the higher of `1.N.0` and the highest
  any dependency requires. `go mod edit -go=1.N.0` followed by `go mod tidy` lands on it.
- **A dependency needs a newer release.** It waits: the module stays on the dependency's
  last release that supports the baseline, until the baseline moves.
- **A new module.** `go mod init` writes the patch level of the toolchain that ran it,
  which is how repositories drift. The directive is settled the same way as above.

Every module is held to the baseline, one kept apart to hold a package's tests included
([a test module](./testing-go.md#a-test-module)). The tools modules are the exception:
`.limen/tools/go.mod` and `.limen/tools/<name>/go.mod` are built only by the repository's
pinned toolchain and never imported, and their directive is left to what `go mod tidy`
raises it to.

## No replace, ever

A `replace` directive is never committed: not in `go.mod`, not in a nested module, not
through a relative path to a sibling checkout. Nor is any configuration that permits one
(`gomoddirectives`' `replace-local` or `replace-allow-list`, in a `.lint-go.yaml` or
anywhere else). There is no case where it is right.

**Why.** What is committed builds from published versions only, so that the build a
reviewer, CI or a consumer runs is the one the author ran. A replace makes the module build
from whatever sits at a path, which nobody else has and which the checksum database never
saw.

**The one use of a local replace** is working on two modules at once, on one machine, while
a change travels from one to the other. It lives in the working tree for as long as that
takes, and is gone before anything is committed.

**When the change a module needs is not tagged yet**, require the commit that carries it.
A pseudo-version (`go get <module>@<commit>`) is published like a tag: the module proxy
serves it, and the checksum database records it. The commit must already be on the owner's
default branch. One from an unmerged branch can be rewritten or vanish, and the requirement
then names code that never landed. When a tag is wanted instead, the owning session is
asked for a release.

**A module nested in a repository** follows from this:

- A tool module requires its parent's published version like any other consumer, or
  becomes part of the parent module.
- A [test module](./testing-go.md#a-test-module) does neither. It does not name its parent
  at all, and is built with it in a workspace the recipes write at run time.

The lint baseline refuses `replace` (gomoddirectives), and `exclude` with it, which is a
replace by other means.

## A module that changes its path

A module's path changes when its repository is renamed or moved to another organization,
or when the module is published under our import host. Every consumer is left requiring the
old path.

**What goes wrong.** The old repository still answers on GitHub, where the old name
redirects. A module without a tag is required at a commit, so Renovate proposes the next
commit from the repository's head, whose `go.mod` now declares the new path. Go refuses it:
`module declares its path as … but was required as …`. `go.sum` is never written, every
lane fails, and no rebase or rerun turns that pull request green.

**What to do.**

- The change that moves a module adds its old path to the shared Renovate preset, which
  then proposes nothing for it (`.limen/renovate.json`, the moved-modules rule). Renovate's
  Go manager cannot replace one module by another.
- A consumer adopts the new path by hand, the requirement and every import in one pull
  request. Until it does, its requirement stays where it was and receives no fix.

## Command lines and loggers: the standard library first

Two dependencies every program is tempted into are decided once, for every project.

**The command line.**

- The standard `flag` package is the right size for a fork and for a small tool: one
  program, a handful of flags, no tree of subcommands.
- [kong](https://github.com/alecthomas/kong), where a command tree makes sense.
- A full application, one with a process to set up (locations, logger, crash reporter,
  shutdown handlers), goes through the `app` package of
  [primordium](https://github.com/mycophonic/primordium), which runs it through `Main`.
- No cobra, no urfave/cli, no other command-line library. The baseline's `depguard` denies
  them, and a project's overlay cannot allow what the baseline denies.

**The logger.** `log/slog` is the only facility ([logging in Go](./logging-go.md)), with
[tint](https://github.com/lmittmann/tint) through primordium's `app/logger` where the
console output is read by people. Every other logger goes, in a fork as in a new program:
klog, logr, logrus, zap, zerolog, a wrapper around slog, a logger built on `log` or `fmt`.

The one exception is a structural constraint: an upstream whose public API takes a logr
sink. It is named in the fork's overlay, with the reason.

## A port from the standard library is read beside the toolchain's source when revisited

A function ported from the standard library, `os.CreateTemp` under another share mode,
`syscall.Open` with `FILE_SHARE_DELETE`, drifts as the original moves. When it is touched:

- It is read beside the source of the pinned toolchain (`go env GOROOT` names it), function
  by function.
- A difference that is kept goes in the package documentation, with the platforms or
  versions it concerns, so the next reader comparing the two does not find it again.
- A difference that is adopted gets a differential check beside the original.

The source is the reference, never memory. A difference that looks like a gap may be the
original's own doing elsewhere.

> **Example.** A review round's "upstream returns EINVAL there" read right, and was wrong
> against the file.

> **Example.** `os` adds a `\\?\` prefix to a long path on Windows. Go's runtime also sets
> the process's long-path bit on every Windows we run, so that prefix is dead code there.
> Porting it would have been sixty lines nobody could exercise.
