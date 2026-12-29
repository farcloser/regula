# Logging

A log record is for the operator. The application alone decides where records go, at which
level and in what format; a library never chooses an output of its own. What follows holds
in every language; the Go form is [logging in Go](./logging-go.md).

## A library logs through the application's logger

A library may log, at the levels its records deserve. It does so through the one facility
the language's standard library gives, with the logger the application hands it or installs
as the default.

What a library never does is choose an output: a print to standard output or standard
error, a private logger with its own writer, a format of its own.

What a library has to say to its caller is still a returned error or a returned value. A
log record is never a substitute for either.

## A command either logs or prints, and knows which

- **A tool with diagnostics at levels** sets up one logger, once, at its entry point, from
  its flags.
- **A tool whose output to the user is messages** prints them to standard error as
  `<cmd>: <message>` and sets the exit status, with the quiet levels the tool it mirrors
  defines. No timestamps, no levels, and no logging library for three prints.

## No logger ends the process

A function returns its error; the entry point prints it and exits. A programmer error, an
invariant the code itself violated, is a panic, not a log line that happens to exit.
