# Boundaries

A boundary is where a program meets what it does not control: its input, the process it
runs in, the platform, the other processes it shares a file with. The rule at every one is
the same: decide there, once, and let the rest of the program take the result as a fact.
What follows holds in every language; the Go form is [boundaries in Go](./boundaries-go.md).

## Values

### A type admits only its valid values

A value that must not exist is removed by the type: sealed, unexported, returned by a
function. It is not guarded at every call site, and it is not given a meaning by default.
Nothing exported is mutable package state.

### Input is validated where it enters, once

A path, a name or a number the user hands the program is checked in the layer that parses
it. The rest of the program takes the validated value as a fact.

Validation that wanders into a library meets inputs that are not the host's to judge:

- a path for another system is never checked with the host's rules;
- a path that is only read is not checked at all: a failed open says so itself.

### A size that comes from input is bounded before anything is allocated from it

A dimension, a count or a length read from a file is checked against a named limit, and
refused with an error that names it, before the first allocation it drives. A test runs at
the limit.

An unbounded size is a crash the input chooses.

> **Example.** A WebP header misread by a library once asked for hundreds of millions of
> points a side.

## The process

### A precondition the program must meet at startup panics when missed

A package whose every call needs something set first fails at the first call made without
it, and names what is missing. It never degrades to a default that looks like it works.

### Process-wide state is changed once, by a function named for it

Never as the side effect of a read. The package says what the child processes inherit.

### A process identifier is liveness, never identity

The kernel hands identifiers out again. A holder recorded by its identifier alone is
impersonated by whatever process gets the number next, and every peer waits on the
impostor.

A holder is its identifier and its start time. A start that cannot be read counts as the
holder's own, so the failure runs toward holding, never toward takeover.

## What processes share

### A file other processes map is extended, never shrunk, and rebuilt in place

Shrinking it faults every peer past the new end. Renaming another file over it is refused
where the mapping lives. A word the peers wait on inside the mapping is never written by a
rebuild.

### A truncated hash is a hint, never an identity

A key cut from a digest collides, eventually. A record carries a second slice of the same
digest as its confirmation. A mismatch is a miss, and an invalidation never removes another
identifier's record.

## Details

### Reading a holder's start time

The start time sits beside the identifier, as the platform reports it:

| Platform | Source |
|---|---|
| macOS | `sysctl kern.proc.pid` |
| Linux | field 22 of `/proc/<pid>/stat`, counted after the last `)` |
| Windows | `GetProcessTimes` |

A holder is alive when its identifier is and, where a start was recorded, when the process
with that identifier started then. A zero start means liveness by identifier alone.

The order of the writes keeps a checker from pairing one process's identifier with
another's start. A start beside an identifier is zero or that identifier's own, and zero is
always safe:

- freeing writes the start first, then the word;
- putting a dead word back writes the word first, then its own start;
- a lost takeover leaves the start zero.

The start is read once per process and compared on the slow path only.

In a test, the live process that is not the test's own is its parent, never process 1.
The start of process 1 is unreadable to another user on some Linux hosts, an unreadable
start counts as the holder's own, and the test hangs instead of taking over.

### Rebuilding a mapped file

Truncating to zero under a peer's mapping is `SIGBUS` past the end on POSIX, and is refused
outright on Windows. Renaming a rebuilt sibling over the file is refused on Windows while
any peer maps it: the rename that replaces an open file
([Windows](./windows.md#replacing-a-file-that-is-open)) does not reach a mapped one.

So the rebuild happens inside the mapping every holder already has, in this order:

1. extend the file if its writer never sized it, and never shrink it;
2. clear and refill the table, in the rebuilder's own mapping;
3. write the header's counts last;
4. sync;
5. remove the journal.

The lock word sits inside every holder's mapping and is never written by the rebuild. The
holders wait on it, and find the new capacity when the lock is theirs. A rebuild that fails
puts the dead writer's word back, so the next taker tries again and nobody reads the table
it died in.

One rebuild serves both the peer that takes a dead writer's lock and a fresh open. Two
paths for one job left the fresh open failing on Windows exactly when a peer was alive to
map the file.

### Confirming a truncated key

An index keyed by the first 64 bits of a 256-bit digest will, in time, see two identifiers
share a key. A record that says nothing about which identifier wrote it then serves one's
content to the other.

The record carries the next 64 bits of the same digest. A record under the key whose
confirmation is another's, or that cannot be read, is no record: a miss and a refetch,
never the wrong content.

A wider record is a change on disk. A store opened over an index of the old width discards
it with a warning and fetches each identifier again, once. What is addressed by content
stays.
