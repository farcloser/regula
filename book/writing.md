# Writing

Everything written beside the code is read by someone who was not there: a comment, a doc
line, an error or a log message, a commit message, a pull request, release text, a README,
a chapter of this book. Each line states what is true, plainly, in the fewest words that
say it, for a reader who has the repository and nothing else.

## A line states a fact

A line that does something else is removed, or replaced by the fact:

- **It restates** the code, which the reader has.
- **It narrates** how the thing came to be decided, who asked, and in what order.
- **It pads**, with a preamble, a summary of itself, a reassurance.
- **It hedges**, with "should", "probably", "I believe", where the fact was checkable and
  was not checked.
- **It claims what no reader can verify**: a measurement without its method, a behaviour
  without its source, a "faster" without a number.

## A document is built for its reader

A README, a design note and a chapter here are read by someone who wants an answer and may
stop at any line.

- **The bottom line comes first.** The reader who stops after the opening paragraph leaves
  with the answer.
- **What we value, and why, comes before the directives.** A list of rules with no reason
  is obeyed to the letter and fails at the first case it did not foresee. The reason is
  what the reader applies there.
- **A rule has one home.** It is stated once, where it belongs, and every other place links
  to it. Two statements of one rule drift apart, and then there are two rules.
- **An example is marked as one**, so that a reader can tell the rule from its
  illustration, and skip it.
- **Details come last, under their own heading.** How a thing is measured, the long form of
  a procedure, the case only one reader in ten meets.
- **A term is defined where it is first used**, or not used.

## What is written for people outside

A README, a repository's description and a website are read by people who do not work
here.

- **No word of ours.** The name of an internal tool, or a word we coined, is a word the
  reader has to look up. Say what the thing is and what it does for someone else.
- **Lead with what a reader would choose it for.** A statement earns its place when it is a
  feature, when it would appeal to the reader, or when it sets the project apart. A true
  statement that is none of the three is cut.
- **Claim only what the tree supports today.**
- **No boilerplate.** A line that tells the reader nothing the licence does not already
  say, "provided as-is, without warranty", is left out.

What a website loads and how its claims are tested is [project websites](./web.md).

## A comment names a trap, not a story

A comment says the one thing a future editor would get wrong at that spot, a constraint on
the working directory or an order that matters, and nothing else.

- What the code does, the code says.
- Why a pin is what it is, and what the pull request was about, belong in the commit
  message.
- Where a tool comes from is explained once, in this book, never at each call.
- One line beats five. None beats one when the code already says it.

A comment is read against its code every time the code is touched, since a wrong comment is
believed.

> **Example.** A package's documentation promised a function that never existed, and a
> method's said "without a syscall" over code that made one on every call. Each stood for
> months.

## The other kinds

- **A commit message is the record** of a change: the defect, the mechanism, the
  trade-off. **A pull request's description** is drawn from it, for someone who was not in
  the session ([coding agents as contributors](./agents.md)).
- **An error's text and a log line**: [errors](./errors.md), [logging](./logging.md).
- **A release's notes** are the titles of the pull requests it merged
  ([releasing](./releasing.md)).

## Who holds a change to this

The project manager reads every comment, message, commit body and release note of every
pull request, whoever reviewed the code, and sends back what fails this chapter as a round
of its own.
