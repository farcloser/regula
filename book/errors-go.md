# Errors in Go

The Go form of [errors](./errors.md). A module exports three to five `Err*` sentinels, every
error it creates wraps one with `%w`, and a caller compares with `errors.Is` or `errors.As`.
The lint baseline holds that floor (err113, errorlint, wrapcheck). What the sentinels mean
is the module's to decide, and is what this page is about.

## The sentinels

Three to five exported `Err*` a module, each documented by what a caller should do on it.
A sentinel is a package-level `var`, since Go has no constant of that type; nothing assigns
to one.

> **Example: the model.** xz exports `ErrCorrupt`, `ErrUnsupported` and `ErrClosed`, its
> `lzma` package the first two, and every diagnostic of the decoder matches one of them.

> **Example: one class for everything.** erofs reported every malformed image and every bad
> argument as `fs.ErrInvalid`. A caller could not tell a corrupt image from a misspelled
> path, until `ErrCorrupt` was added.

> **Example: no class at all.** go-graphviz's generated binding returned
> `errors.New("… is not loaded")` and `fmt.Errorf("cannot find lookup function …")`,
> matchable only by text. They became `ErrNotLoaded`, `ErrMemoryAccess` and
> `ErrNotRegistered`.

## Wrapping

The plain form is `fmt.Errorf("nid %d is out of range: %w", nid, ErrCorrupt)`. The
sentinel's text is then a noun phrase that reads at the end of a message: "corrupt image",
not "an error occurred".

Where that text would be noise on every line, the error is a kind type: `Error()` returns
the message, `Unwrap()` returns the sentinel, and a one-line constructor builds it
(`corruptf` in xz). Both forms match with `errors.Is`, and neither needs the caller to
parse.

An error built with `errors.Join` prints its causes on the lines that follow. A log filtered
to one line shows the outer sentinel and never the cause: read the lines after it.

## A transport error

An error from the `io.Reader` or `io.ReaderAt` underneath the module is returned wrapped or
as it is, and matches none of the module's sentinels. A short read at a place the format
says has bytes is `io.ErrUnexpectedEOF`.

Every module with a reader carries the test for it, and it is cheap: a `ReaderAt` that
fails with an error of its own, and `Open` returning that error and nothing of the
module's.

## One layer over another

> **Example.** A caller of xz sees `xz.ErrCorrupt` whether the fault was in the container
> or in the LZMA2 payload. `classify` wraps `lzma.ErrCorrupt` in a value whose
> `Unwrap() []error` returns both the new sentinel and the original chain: the lower
> sentinel stays reachable, and the message stays the decoder's.

## A new sentinel under an old one

`ErrCorrupt` in erofs unwraps to `ErrInvalid`, which it was carved out of. Every
`errors.Is(err, ErrInvalid)` a consumer wrote keeps its answer, so the change does not
carry the `breaking` label.

## A limit

A path over 4096 bytes, or `ReadFile` on a file over the cap, reports the bad-argument
sentinel. The package documentation lists the limits and the sentinel each reports.

## A chaining API

`g.SetLabel(…).SetShape(…)` has nowhere to return an error, and two of the three ways out
are wrong:

- **Panicking** turns a failed allocation deep in a library into a crash the caller never
  asked for.
- **Dropping the error** means the value silently does not hold what the program set, and
  every drop is an errcheck finding carved out of the lint baseline.
- **Recording it** is the rule. The receiver keeps the first error it meets, `Err()`
  returns it, and the terminal operation returns it wrapped before doing anything.

A caller that never reads `Err()` still cannot proceed on a half-built value. The chaining
signature stays, and the errcheck carve-out goes.

> **Example.** go-graphviz dropped the error of 210 setters. The error is now kept on the
> root object, so a node's or an edge's failure is the graph's, and `Layout`, and so every
> render, returns it. Closing the root forgets it.

## Where the linters do not look

The rule holds where no linter reports its breach.

- **Generated files.** golangci-lint skips them, so a bare `fmt.Errorf` there is never
  reported. The fix goes into the template or the generator, and the file is generated
  again.
- **A nested module the lint lane does not enter**
  ([linting in Go](./linting-go.md#one-lint-baseline-per-project-carve-outs-lint-goyaml)).
  It gets the same sentinels by hand.
- **A test fixture** is the one place a dynamic error is right: the error is the fake's
  own, and is compared by identity. err113 stays on in tests in the baseline; a project
  that wants that carve-out states it in its own `.lint-go.yaml`.

## A constructor is not an error received

wrapcheck asks that an error received from another package gets context before it leaves.
It takes every call into another package that returns an error for a received one, a
constructor's included, and exempts the constructors it knows by signature (`errors.New`,
`.Errorf`, `.Wrap`).

A library's typed-error constructor is the same thing: nothing was received. Such an
exemption is a property of the library, true in every repository that imports it and inert
in the others. So it is raised with limen and listed once in the baseline (wrapcheck's
`extra-ignore-sigs`), never restated in each project's `.lint-go.yaml`.

The exemption is by signature, and that has a cost: an error that was received, and that
leaves through a listed builder, is no finding either.

> **Example.** Connect's `NewError`, with `WithCause` and `WithDetail` chained on it, makes
> the coded error a handler returns, and the baseline lists the three. It does not list
> `WithRemote`, which marks an error a peer sent: that one was received.
