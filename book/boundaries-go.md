# Boundaries in Go

The Go form of [boundaries](./boundaries.md): how a path is validated, how a startup
precondition fails, and how a library handles the process umask. What holders, mapped files
and truncated hashes owe is the same in every language, and is in that chapter.

## Paths are validated where they enter

A path the user hands the program, a flag, an argument, a volume source, a cache or a log
location, is made absolute and validated in the command layer that parses it, and nowhere
deeper.

| What comes in | The check |
|---|---|
| A path | `filepath.Abs`, then primordium's `pathcheck.Validate` |
| A bare name that becomes a directory, such as an instance id | `pathcheck.ValidateComponent` |
| A socket path | `pathcheck.ValidateSocket`, on the final absolute string |

The socket check runs at the one place that assembles the path. The `sun_path` limit, 104
bytes on macOS and 108 on Linux, binds the whole path, and only that place has it.

A flag shared by several commands carries its check once, as a `Validate` hook on a type
the commands embed by name. An anonymous embedding promotes the method and runs it twice.

Two kinds of path are left alone, on purpose:

- **A path that is only read.** The rules are the filesystem's for what can be created.
- **A path that belongs to another system**: a guest's working directory, a container's
  mount destination, anything the host never resolves. macOS limits applied to a Linux
  guest's path refuse valid input and catch nothing the guest would refuse.

> **Example.** ossein's first version checked the guest's working directory with macOS
> rules, inside the library, and the cache tests ended up asserting path checks. It was
> rebuilt as three checks in the command, plus the socket check where the path is joined,
> each with its own test.

## A precondition the program must meet at startup panics when missed

A package whose every call needs something set first, an application name before any
directory, a configuration before any client, panics at the first call made without it and
names what is missing. No empty-string default, no zero value standing for "unset" that
the code then builds a path or a connection on.

This is [a type admits only its valid values](./boundaries.md#a-type-admits-only-its-valid-values)
at the one place a type cannot reach: the order of calls at startup.

The test is a run of the test binary in a process of its own, where the call under test
comes first. The same shape checks a value the setter refuses.

> **Example.** primordium's `dirs`, with no application name set, handed out the user's
> whole base directory, `~/.cache` or `~/Library/Application Support`, as the application's
> own: created it private, and returned it for every caller to fill and clean. The degraded
> path looked like it worked, and nobody read it until it had done damage.

## The umask

The umask is process-wide state. The kernel strips its bits from the mode of every file and
directory the process creates, so code asking for `0o644` gets `0o600` under an operator's
`0o077`, and never learns.

A library that wants the mode asked for to be the mode the file gets zeroes the umask once,
at startup:

- **Through a function named for the write**, `Disable`. Never as the side effect of a
  read: a `Get` that zeroes on its first call is the trap the package exists to remove.
  A `Set` has no place beside a `Disable`.
- **`Get` returns the mask found**, the operator's, and panics before `Disable`, since a
  umask cannot be read without being set.
- **The package says that every child process inherits the zeroed umask.** A tool that
  follows the `0o666`-less-umask convention then creates world-writable files. Giving the
  mask back is the child's, `sh -c 'umask 077; exec "$@"'`, never a toggle around the
  spawn, which would strip what every other goroutine creates meanwhile.
- **A drop-in for `os.WriteFile` honours the umask as `os.WriteFile` does**, by creating
  with `perm`, never by re-applying a captured mask afterwards.

> **Example.** A `WriteFile` zeroed the umask on its first call, as a side effect. Every
> program that called it without the library's initializer relied on that without knowing.
> The fix broke eight callers across four repositories, each of which now says what it
> wants.
