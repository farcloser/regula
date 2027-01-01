# Logging in Go

The Go form of [logging](./logging.md). `log/slog` is the only facility, and a command sets
it up once, in `main`. No other logger is taken, in a fork as in a new program: not klog,
logr, logrus, zap or zerolog, and not a wrapper around slog
([the standard library first](./dependencies-go.md#command-lines-and-loggers-the-standard-library-first)
gives the one exception).

## A library

A library package logs through `log/slog` and through nothing else: the default logger, or
a `*slog.Logger` the caller injects.

- **Levels.** Debug for the trace a maintainer wants, and nothing louder for what is not
  the operator's business.
- **Never an output of its own.** No `fmt.Printf` to standard output or standard error, no
  standard `log` package, no package of the library's own with its writer and its format.
- **Never the setup.** The application installs the handler, the level and the destination,
  once.

A library that prints its own trace is what a fork removes first. A trace worth keeping
becomes a `slog.Debug` record, which the application's handler shows or drops.

> **Example.** xz's readers printed headers and chunk headers under `-vv` through a logging
> package upstream had written for itself, and the format's `String` methods existed only
> to feed it. The package, the dumps and the methods were deleted.

## A command

- **A tool with diagnostics at levels**, a linter, a server, anything a `--log-level` flag
  makes sense for, uses `log/slog`. The handler and the level are set once in `main`, from
  the flags. No logger is set up by a library on import.
- **Where the console output is read by people**, the handler comes from primordium's
  `app/logger`: tint on a terminal, slog's JSON handler when standard error is redirected.
  It is still slog, set once.
- **A tool whose output is messages**, a compressor or a renderer saying "file exists" or
  "format not recognized", has nothing to log. It prints each message to standard error as
  `<cmd>: <message>` and sets the exit status, with the quiet levels the tool it mirrors
  defines: for xz, `-q` hides warnings and `-qq` hides errors too. No logging package for
  three `Fprintf` calls.

## No `Fatal`, no `Panic`

`Fatal` and `Panic` entry points are what a home-grown logger grows, and they turn every
helper that reports into one that exits. A function returns its error; `main` prints it and
exits. A real programmer error is a `panic` with its message.
