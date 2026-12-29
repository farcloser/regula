# Errors

An error is part of a module's contract. It tells the caller which kind of fault happened,
in a form the caller can act on without reading a message. What follows holds in every
language; the Go form is [errors in Go](./errors-go.md).

## A module has few fault classes, and names each

A caller acts on the class of a fault, not on its message. A module has few classes:

- the input is not valid: reject it;
- the caller's argument is wrong: fix the call;
- the transport underneath failed: retry, or report it as the transport's own;
- the format is valid, and the module does not implement it.

Each class has one sentinel, a named error value the module exports, documented by what a
caller should do on it. The sentinel carries the class. The message carries the specifics:
which field, which offset.

A module whose every fault is one class has told its caller nothing. So has a module whose
faults are bare text.

## Every error the module creates wraps a sentinel

A caller compares by identity, never by text. The chain of an error carries its class
without carrying the class's words: where repeating the sentinel's text on every line would
be noise, the error is a value of its own kind that unwraps to the sentinel.

## A transport error stays the transport's

An error from the reader or the connection underneath a module is returned as what it is,
with or without context added, and matches none of the module's sentinels. The caller that
owns the transport is the one that can act on it.

A short read, where the format promises bytes, is an unexpected end of input. It is not
corruption.

## A layer speaks its own vocabulary

A layer maps the errors of the layer below into its own classes at the boundary, and keeps
the lower sentinel reachable through the chain. A caller matches either, and the message
stays the lower layer's.

Re-exporting the lower module's sentinels instead leaks the layering into the API.

## A limit is the caller's argument

A refusal that protects the caller from itself, a path that is too long, a file over the
size the module reads, reports the wrong-argument class, even when the value came off disk.
The module's documentation lists its limits and the class each reports
([a size that comes from input is bounded](./boundaries.md)).

## A new class is added under an old one

A new sentinel that names a subset of what an old one matched unwraps to the old one. Every
comparison a consumer wrote keeps its answer, and the change breaks nobody. Moving faults
out from under a sentinel that consumers test does break them.

## A chaining API carries its first error

A setter that returns its receiver, so that calls chain, has nowhere to report a failure.
The receiver records the first error it meets, and the terminal operation, the one that
consumes what the setters built, returns it. Dropping the error instead means a value that
silently does not hold what was set.

## No error is logged and returned

An error travels up once. Whoever stops it reports it ([logging](./logging.md)).
