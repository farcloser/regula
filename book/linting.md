# Linting

A linter serves the code. Every repository lints against the same baseline, every finding
is judged by the contributor, and a silence is the record of one finding that was read and
overruled. Working code is never bent to satisfy a linter. What follows holds in every
language; the forms are [Go](./linting-go.md), [shell](./linting-shell.md) and
[YAML](./linting-yaml.md).

## One baseline, the same in every repository

Every linter's configuration is limen's, carried byte for byte by every repository under
`.limen/`. A change to the policy is the diff of a limen bump, and lands everywhere in one
review. A project changes nothing in those files.

What a project needs differently is said in the project's own terms, where the tool gives a
place for it:

- **An overlay**, a file of the project's own named for the lane (`.lint-go.yaml`,
  `.lint-links.toml`), in the tool's own vocabulary, which the recipe merges with the
  baseline at lint time. It holds what the project adds, changes or turns off.
- **An inline directive**, where the tool has no overlay: shell.
- **Nothing**, where the tool is a formatter with one right answer: YAML.

An overlay cannot remove what the baseline excludes, nor allow what the baseline denies. A
project that needs either has found a bug in the baseline, and that is a change to limen.

## Judging a finding

A linter reports a pattern. Whether the pattern is wrong here is a judgment, and the
judgment is the contributor's. Every finding gets one of three answers.

- **Fix it**, when the change the linter asks for makes the code better on its own terms:
  clearer, safer, more correct. An unchecked error, a leaked file, a test that cannot fail,
  a magic number with a name waiting for it are what the baseline exists to catch.
- **Silence it inline**, when the code is right as it is, by its rule and with the reason:
  a linear boot sequence, a hot path measured in a benchmark, an API inherited from
  upstream, a format's own field names.
- **Raise the rule**, when it is wrong for a whole class of code: with limen for the
  baseline, or in the project's overlay for what is the project's own. It comes with the
  evidence: the findings, and why they are noise. The baseline is a proposal the
  repositories converge on, and it changes when the evidence says so.

### Never restructure working code to get under a linter

A function split into helpers that carry its state in a new type, a linear sequence broken
at arbitrary seams, an idiomatic name lengthened, a literal hoisted into a constant that
means nothing: each makes the count go down and the code worse, and the next reader pays
for it.

A split is right when its parts have a name and a meaning of their own. If the only reason
for it is the threshold, the answer is the inline silence.

The fixes a linter proposes mechanically (`just do fix …`) are held to the same bar: only
the fixers that cannot change behaviour run.

## Silencing a finding

- **By its rule, never by its linter.** A linter that is a bag of rules is switched off for
  one line by the rule the author meant. The rest of the bag stays armed, and a directive
  that names the wrong rule still fails. Each linter has its own form, and the lane rejects
  the bare ones ([silencing a finding in Go](./linting-go.md#silencing-a-finding)).
- **A dead silence fails.** A directive that silences nothing, because its rule is off or
  its linter no longer runs, is reported.
- **So a class-wide answer is decided before anything in that class is silenced.** An
  inline silence written first, and an exemption added afterwards in the baseline or the
  overlay, leaves every one of those silences dead.
