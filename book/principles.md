# Principles

What we value above all, in every language and every project. The rest of the book is these
principles applied. Where a principle has a chapter of its own, the chapter holds the rule
and this page holds one line.

## The code

- **Correct, not "working for now".** No warning is tolerated, no abstraction is left half
  built, nothing ships on "should work". It works, and a test shows it.
- **Modern, and the standard library first.** Code is written in the idiom of the toolchain
  the project pins. Nothing is hand-rolled that the current standard library covers.
- **Simple.** Nothing is built for a hypothetical future: a thing is generic now, by design,
  or it stays simple. The simplest shape that holds wins: no state kept twice, no helper
  that only forwards, and a declaration moves when the reason it sat somewhere goes.

## How parts depend on each other

A part is a library, a tool, a service, a shipped configuration. Each has an owner, a
contract, and consumers. Four rules keep a defect, a need or a detail on the side it
belongs to.

### An interface is defined by its client

The code that uses a thing says what it needs from it. That cuts the hard dependency, and
it keeps the details of the layer below from leaking into the abstraction above.

### A consumer gets the contract, and only the contract

A consumer demands properties: that the thing behaves a certain way. The contract is all it
needs to know.

- A bug, or a violation of the contract, is the owner's to resolve, by clarifying the
  contract or by fixing the implementation.
- How the owner tests its internals is not the consumer's business.
- A comment in package A states A's guarantee, never what B does with A's output.
- A wrapper with a stated contract grows no export outside it because a caller wanted a
  home for a helper. The caller keeps its helper private, or the helper goes where its
  general meaning lives.

> **Example.** A package promises "the same as `os`, plus one difference on Windows". A
> caller needs a platform split of its own and asks for it to be exported from there. It is
> not: the split is no part of that promise.

### Knowledge flows from a provider to its consumers, never back

A provider defines a contract and knows nothing of who holds it: not their identity, not
their layout, not their reasons. What a consumer needs is offered as a property of the
contract, on the provider's own terms, usable by any consumer. Everything specific to one
consumer lives in that consumer.

The test is not whether a consumer's name appears in the provider. It is whether the
provider's correctness depends on something that exists only on a consumer's side:

- a path convention, a default value, an ordering assumption;
- a comment that explains one caller's needs;
- a test that passes only because of how one consumer calls.

If removing every consumer leaves the provider making less sense, the dependency points the
wrong way, however it is expressed and whoever proposed it.

### A defect in one of our systems is fixed where it is

No guard, retry, second reading or special case goes into one of our systems to work
around, absorb or handle a bug or a broken behaviour of another of ours. The fix goes into
the system that has the defect, on the spot.

Duct tape hides the defect from the one place that showed it, leaves every other consumer
exposed, and stays in the consumer long after anyone remembers what it was for.

One workaround is tolerated: around a hard dependency on an upstream we do not want to
fork. It is written down with what lifts it ([known upstream bugs](./upstream.md)).

> **Example.** Our own `tar` once wrote a short archive and exited 0. A build script
> started reading its archive back to catch that. The read-back was refused, and the fix
> went into `tar`.

## The principles that have a chapter

- **A test holds the code to its contract**, reaches only what a consumer reaches, and is
  never bought with a seam in production code. The contract, with its failure and security
  paths, is proven by tests: [testing](./testing.md).
- **A type admits only its valid values, and a size that comes from input is bounded**
  before anything is allocated from it: [boundaries](./boundaries.md).
- **Errors are part of the contract.** Few classes, each one a caller can act on, compared
  by identity and never by text: [errors](./errors.md).
- **A library never chooses an output of its own.** A command logs or prints, and knows
  which: [logging](./logging.md).
- **Pinned means by digest.** Every image, action and tool, in code, in examples and in
  documentation alike: [dependencies](./dependencies.md).
- **Every linter finding is judged; none is ignored.** Working code is never bent to
  satisfy a linter: [linting](./linting.md).
- **Every line beside the code states what is true, plainly.** A comment names a trap, not
  a story: [writing](./writing.md).
