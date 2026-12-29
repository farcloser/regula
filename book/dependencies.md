# Dependencies

What a project depends on is named by content, decided once, and published before anything
relies on it. What follows holds in every language; the Go form is
[dependencies in Go](./dependencies-go.md).

## Pinned means by digest

Every image, action and tool is pinned to content, in code, in examples and in
documentation alike, because examples are what gets copied. How a tool is sourced and
pinned is [project tooling](./tooling.md).

A runner's package manager pins nothing, so no CI job installs from one
([the runner's package manager](./tooling.md#not-a-rung-the-runners-package-manager)).

## The language baseline is one release, decided, the same in every module

It is the release the code is written against: neither the earliest one upstream still
supports, nor the newest one out. A module states the minimum that a builder and every
consumer must run. Patch fixes reach a build through the toolchain the repository pins, not
through that statement.

## The standard library first

Nothing is hand-rolled that the current standard library covers
([principles](./principles.md#the-code)). The dependencies every program is tempted into,
a command-line parser and a logger, are decided the same way, once, for every project.

## Nothing committed builds from a path

A local override exists while two modules are worked on together, on one machine, and is
gone before anything is committed. What ships requires a published version: a tag, or the
commit that carries the change, once that commit is on the owner's default branch.

## A port is read beside the current source when it is touched

A piece ported from the platform or from the standard library drifts as its original moves.
When it is touched, it is read beside the current source, function by function. Each
difference is adopted, or named in the package documentation with the platforms it
concerns. The source is the reference, never memory.
