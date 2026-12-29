# The engineering book

How we build software, and why: what is common to all our projects, whatever the language.
Every repository carries the same working agreement, `AGENTS.md`. It gives the rules; this
book gives the reasons, and the cases a rule does not settle.

## How to read it

- **Start with [principles](./principles.md).** Every other chapter is one of them applied.
- **A chapter stands alone.** It opens with its bottom line, then gives its rules with
  their reasons. Details come last.
- **A rule has one home.** Other chapters link to it and do not restate it.
- **A chapter holds what is true in every language.** A page beside it, named for the
  language, holds that language's form: [errors](./errors.md) and
  [errors in Go](./errors-go.md).
- **An example is marked as one**, and can be skipped.

## The chapters

### Start here

- [Principles](./principles.md): what we value above all.
- [Writing](./writing.md): what every line beside the code is held to.

### Working together

How a change travels from a branch to `main`, and who answers for what.

- [Identity and keys](./identity.md): who a contributor is, human or bot, and the key that
  proves it.
- [Coding agents as contributors](./agents.md): the workflow, the shape of a pull request,
  scope.
- [Reviewing code](./review.md): what a review establishes, and who approves what.
- [Maintaining a repository](./maintaining.md): what a maintainer knows, decides and owes.
- [Communicating](./communicating.md): where a conversation happens, and with whom.
- [Releasing](./releasing.md): a signed tag, its notes, and what must hold before one.

### Writing code

One chapter per concern, each with its language pages.

- [Errors](./errors.md): [Go](./errors-go.md).
- [Logging](./logging.md): [Go](./logging-go.md).
- [Boundaries](./boundaries.md), where a program meets what it does not control:
  [Go](./boundaries-go.md).
- [Dependencies](./dependencies.md): [Go](./dependencies-go.md).
- [Linting](./linting.md): [Go](./linting-go.md), [shell](./linting-shell.md),
  [YAML](./linting-yaml.md).
- [Testing](./testing.md), what a test is for and what a package's tests establish:
  [Go](./testing-go.md).
- What fits no concern: [Rust](./rust.md), [Homebrew](./homebrew.md).

### Platforms

- [Windows](./windows.md): what differs there, and what has bitten us.
- [Testing in a Windows VM](./vm_testing.md): the machine to reproduce on.

### Kinds of project

- [Forks](./forks.md): what is decided before the first change, and how upstream is
  followed.
- [Project websites](./web.md): what a site loads, what it claims, how it reads on a phone.

### The shared tooling

What every repository carries and runs. The tool is
[limen](https://github.com/farcloser/limen).

- [Mandatory files](./mandatory-files.md): the files every repository has, and the licences
  we allow.
- [Project tooling](./tooling.md): where a tool may come from, and how it is pinned.
- [The shared recipes](./recipes.md): the commands every repository answers to.
- [GitHub settings](./github.md): what a repository's settings must hold, and how a
  repository is created.
- [Creating and onboarding an organization](./organizations.md).

### Reference

- [Known upstream bugs](./upstream.md): bugs in what we depend on, each with its
  workaround and what lifts it.
