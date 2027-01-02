# Reviewing code

**A review judges a change against this book first and against itself second, and states
only what it checked.** A correct implementation of a mechanism the book rejects is a wrong
change. A statement the reviewer did not verify at the time of writing is marked as
unverified, or left out.

The review is local. The reviewing session reads the change in the author's worktree,
`git diff <base>..<head>`, before anything is pushed, and answers by message. GitHub sees
one reviewed pull request and the human's approval. The author's side of the same workflow
is [coding agents as contributors](./agents.md#the-review).

## The order of the questions

1. **Does the mechanism belong?** Before reading the implementation, name the pattern the
   change introduces or relies on and check it against the doctrine: pinned by digest,
   nothing at `latest`, no `replace`, the consumer gets the contract, tests black-box. The
   review says so at the mechanism, not at the lines.
2. **Is it right?** The implementation: what it claims, verified
   ([verify live](#verify-live-never-from-memory)).
3. **Is it clean?** One commit per thing, trailers, comments that name a trap, a commit
   message and a description a reader outside the session can follow, no scratchpads, no
   tooling links.

A finding at step 1 outranks a clean pass at steps 2 and 3. When the mechanism belongs to
the shared tooling, the finding is raised with the tooling's owner.

A one-tool exception to a rule that should hold for every tool is the usual shape of a miss
at step 1: the exception is right, and the rule it patches is wrong.

## Reading the change

- **Try to break it.** Every guard, check and claim is attacked before it is believed: the
  input that bypasses it, the caller that never reaches it, the platform it behaves
  differently on. A check with a known bypass, or a document that contradicts the rule it
  ships with, is blocking whatever its size. The review lists what was tried, not what was
  read.
- **A test that passes before and after proves nothing about the change.** A claim that a
  behaviour is kept is verified by an assertion on the behaviour, both ways where the
  change names two outputs apart, and the pull request says which test.
- **A binary in the diff is blocking, and the fix is the ignore.** `go build` in a
  repository whose root is a `main` package leaves the executable beside the sources, and
  `git add -A` sweeps it into the next commit. The repository ignores its own binary name
  from its first commit, or builds into `.build/`. A review of the file list, not only the
  diff, catches it.
- **Follow the value to its consumer.** A changed value, error or path is traced to where
  it is used, in this repository and in the ones that import it.
- **A new push is a new change.** After a redesign the whole change is read again as if
  for the first time: what can now go, and why each piece is where it is. A design question
  is judged against the [principles](./principles.md), not against the previous round.
- **Shape blocks before the first release.** A flaw in an exported API (mutable state, a
  value the type should not admit, state kept twice) is a decision or a blocking finding
  until it ships, never a suggestion. A suggestion repeated across rounds was a decision in
  the first one.
- **Fix the type before the call sites.** When a value should not exist, the
  recommendation is the type that cannot hold it; a guard is the fallback.

> **Example.** A format test that checked only the `digraph` prefix stayed green while
> `-Tdot` started emitting another format's drawing operations. The review that caught it
> built the binary and counted the lines.

## Verify live, never from memory

Every statement in a review was checked at the time of writing, against the source of
truth, and the review says where.

| What | Checked against |
|---|---|
| A pinned checksum or digest | What upstream publishes: the release asset digest, `sum.golang.org` for a Go module, the publisher's checksum file. A match establishes identity, not fitness. |
| A pseudo-version | The owner's default branch: the commit is on it, and the timestamp in the version is the commit's. |
| A content-pinned file | The canonical copy, byte for byte, at the version the repository pins: the release, not the tooling's `main`. |
| A hand-made dependency bump | What the automated path produced elsewhere: the resulting module set, line for line. |
| The head under review | The worktree: the sha the author named is the one the diff was read at, and the `reviewed:` line carries that sha and no other. |
| The state of a pull request (merged, closed, head, checks) | GitHub, read again before it is reported, never carried over from an earlier look. |

- **A local clone is a source of truth once it has been fetched, and the fetch
  succeeded.** A fetch whose error went to `/dev/null` has audited the past. Use
  `git fetch` or the API, and say which.
- **What could not be verified is stated as unverified**, not inferred.
- **A search that found nothing has verified the search, not the tree**, until the same
  search finds something known to be there. A negative result is V with its positive
  control named, or it is U.

> **Example.** `git grep -E` with `\b` matches nothing on macOS, whose extended regular
> expressions have no word boundary. A claim that no file consumed a type two files switch
> on went out marked V.

## The shape of a review

A review is a message to the author, read from a terminal, often on a phone, by someone who
already knows the change. It is short, and it says the verdict first. Every section opens
with the same marker every time, so the eye finds it without reading.

| Marker | Section | Rule |
|---|---|---|
| ✅ / ❌ | **Verdict**, the first line | `✅ Ready` or `❌ Not ready`, the head it was read at, and the one-line reason. Nothing above it. An open 🛑 or ⚠️ makes it ❌ until fixed or decided; ✅ is what the `reviewed:` line to the project manager follows. |
| 🛑 | **Blocking** | What must change before merge: the defect, the evidence, the fix. One bullet per item. |
| ⚠️ | **Decision** | Not a defect: a call the owner or the human has to make, with the options and the recommendation. |
| 💡 | **Non-blocking** | A suggestion or a follow-up. Never requests a change on its own. One that needs a scope or product decision is a ⚠️, decided now, never an issue filed to decide later; follow-up work that needs no decision and is not done in the change is an issue. |
| 📝 | **Note** | A fact the reader should know and nothing to do about it here. |
| 🔍 | **Verified** | What was checked and where, one line each, last. Not the diff restated, not the reasoning narrated. |

- **A section with nothing in it is left out**, and a marker is never used for anything
  else. A review that is only `✅ Ready` plus 🔍 is complete.
- **One screen is the budget.** A review that needs more is two findings that should have
  been one, or a design discussion that belongs in the conversation with the owner, raised
  here as one ⚠️ and settled there.
- **A finding names the defect, the evidence and the owner.**
- **Full URLs** for every pull request, run, commit or advisory.
- **Nothing the author already knows:** a constraint shared by everyone, a rule the commit
  message states, a repeat of an earlier round.
- **The same finding in several repositories is one review**, to the owner of what they
  share.

## Who reviews what

**Which session reads a change goes by the impact of a mistake in it and the cost of
verifying it, never by its label.**

- **The project manager takes a change when either is small:** its correctness is easy to
  check, or a mistake in it would cost little. Documentation whose instructions it checks
  against the tree, a small mechanical change, comments, a dependency bump. It reads it to
  the same bar, in the same exchange, and logs its own `reviewed:` line.
- **The reviewing session's read is the deep one and the scarce one.** It is kept for what
  is both hard to establish and costly when wrong: deep code, an optimization, an API
  change with wide ramifications.

So a change that is hard to establish but would cost little when wrong is the project
manager's, and so is one that would be costly but is easy to check.

The examples are not the bar, and neither is "trivial": the project manager judges a change
that is not trivial whenever it can verify it. The author and the project manager decide
where a change goes by weighing those two costs.

A line that states a fact about an artifact or a mechanism (a release, a signature, a
command's behaviour) is a claim the project manager verifies. One it cannot verify itself
goes to the reviewing session.

Routed by label, the deep read is spent on changes any careful reader could settle, and is
late for the ones that need it.

### What a review leaves on GitHub

One line: the project manager's comment, `Reviewed at <head sha>`
([one session keeps the queue](./agents.md#one-session-keeps-the-queue)). The verdict
itself is a line in the project manager's ledger, and the reviewing session leaves on a
session's pull request:

- **No comment.** The discussion was in the sessions.
- **No approval.** Every session acts as one account, and GitHub refuses an account's
  approval of its own pull request. No review needs to say so.
- **No arming.** That is the project manager's.

The project manager also reads every line of prose in every pull request, whoever reviewed
the code ([writing](./writing.md#who-holds-a-change-to-this)).

A review that needs something
[only the human gives](./communicating.md#what-only-the-human-gives) says which and why, in
one line, and ends.

### A pull request that only bumps dependencies goes to the project manager

Renovate's or a session's, and what the review asks is in
[dependency bumps](#dependency-bumps).

- **A session's bump** is logged and put in the human's queue like any change the project
  manager reviews itself.
- **Renovate's bump** is the one review on GitHub. Its author is a bot, so the shared
  account can approve it: the project manager approves it there, and arms it.

Renovate arms GitHub's auto-merge itself on every pull request it opens, and again after
each rebase. So what holds a bump is the approval:

- The preset rebases a bump on every `main` commit, and each rebase drops the approval. The
  project manager gives it again at the rebased head.
- GitHub does not always re-evaluate an armed merge when the approval lands. An approved,
  green, armed pull request that sits is disarmed and armed again by the project manager.

### A blocking finding is argued, not obeyed

The reviewer reads every repository and may miss what the owner knows of its own code: a
guard in another file, a setting the rule keeps elsewhere, a constraint the platform
imposes.

The owner who disagrees says so, with the evidence: the file and line, the measurement, the
document. The reviewer answers in kind. The finding is withdrawn, as a miss named as such,
or held with the reason the evidence does not cover. Most rounds end there, and a withdrawn
finding costs the reviewer nothing.

The round that does not end goes to the human, from either side, with both positions in one
message. A review that reaches that point says so instead of repeating itself.

## Dependency bumps

**A green run and a pin that matches upstream are a bump's preconditions, not its review.**
CI is the merge gate, and a digest compared with the release the bot read it from checks
the source against itself. Neither says whether the new version is right for this consumer.

A bump, bot-made or hand-made, is approved on evidence about that, and the approval names
it:

- **What changed upstream between the two versions:** release notes, changelog, the
  advisories the bump claims to fix and the ones it does not, new platform or toolchain
  requirements. A bump that leaves a published advisory open says so.
- **What the bump touches that CI does not exercise**, and how that was covered. Where CI
  cannot run it (a kernel build, a formula no lane builds, a binary that boots a VM), the
  approval waits for the owning session's result on the pull request.
- **Where the dependency lands:** shipped code, a test, a generator, a tool module. The
  depth of the check follows the exposure, and the approval says which it is.

A routine patch bump of a tool module, with nothing in its upstream changes, is approved in
one line that says so. A bump nobody has evidence for is not approved.

A red bump is the owning session's to unblock, never the project manager's to fix: it reads
the failing log and forwards what it found.

## What the checks do not say

### Red by construction is a defect of the shared tooling

A bump that cannot be green without a hand edit the bot will never make is one finding, to
the tooling's owner, with the URL of every repository it reddens. Two shapes: a workflow
copied from the tooling that calls a recipe the project does not define, and a managed file
that the bot and a workflow both rewrite.

### A branch that moves while its base does not is a question

Count force pushes and workflow runs over time. A head that differs at each look, on a base
that has not moved, is two automations disagreeing about the same file, and every round
costs a full CI run.

### Two green pull requests are not a green `main`

Each was green on a base without the other. What the second one's checks never saw is the
first one's merge.

So an approval on a change that touches a file another open pull request also touches says
which merges first. The second waits unopened where it can. One already open is brought up
to `main` and run again after that merge, before it is approved.

> **Example.** A hand pull request made a workflow identical to the tooling's copy, while a
> tooling bump, green on the base before it, left that copy alone. Each was green, and
> `main` was red on every leg once both merged.

## Reviewing a package

A package review is the owner's whole read of one package, on the human's ask, and ends in
pull requests.

The questions, in this order: is it useful, is it well designed, is the code correct, are
the comments lean and meaningful, is the testing appropriate. Design and surface first;
tests are where discipline slips, not where quality comes from.

### The review comes before the first release candidate

Never after it. A candidate offers the package as final, and every finding fixed after one
is another candidate. The tag and the ask are both the human's: a session that prepares a
first candidate for a package that has had no review says so before the tag.

> **Example.** A package tagged first and reviewed after merged thirteen pull requests in a
> day, four of them breaking, for its second candidate. Two speed regressions found later
> still made a third and a fourth.

### The steps

Each is done, or named as skipped with its reason. "Done" with an unnamed gap is not done.

1. **Read all of it.** Every production file, every test, the package doc, the
   subpackages.
2. **Consumers.** Every exported symbol searched for in every repository that could import
   it. An unused export, gratuitous surface and a shape that makes callers awkward are
   findings; a consumer gets the contract, and only the contract.
3. **Dependencies.** Each third-party module pinned, maintained and needed, or the standard
   library would do; said per module.
4. **Correctness.** Every edge reasoned about. A suspected defect is reproduced with a
   throwaway probe under `_scratch/` before it is fixed. A package that mirrors another is
   compared with it, call for call.
5. **Comments.** Each names a trap, not a story; a doc comment states the contract
   ([writing](./writing.md#a-comment-names-a-trap-not-a-story)).
6. **Tests.** The full pass of
   [what a package's tests establish](./testing.md#what-a-packages-tests-establish).
7. **Performance**, where the package exists for speed
   ([below](#the-last-release-is-measured-beside-the-head)).
8. **Findings are decided** before any is fixed
   ([below](#a-finding-is-a-decision-not-a-fix)).
9. **Fixes.** One commit per thing, one pull request per topic, through the local review.
10. **Doctrine.** A lesson that holds beyond the package is a book change of its own, with
    its evidence. Whether there is one is decided per package, and said.
11. **The report.** What changed; what was found and left as is, named; what was verified
    and how; which steps were skipped and why.

### A finding is a decision, not a fix

Each design finding is decided (keep, accept or fix) before any fix is written. A lock
order that reads as a hazard may be the fix for a race, and a panic on an invalid root may
be the design.

- **The owner decides** where the answer is a matter of correctness, and says what it
  decided and why ([maintaining a repository](./maintaining.md#what-a-maintainer-decides)).
- **The human decides** where the finding changes the public surface, the scope, or what
  the package is for. Those are walked one at a time, each with the options and a
  recommendation.

> **Example.** Of sixteen findings in one sweep, four were kept as designed, two accepted
> and ten fixed.

### The last release is measured beside the head

A benchmark kept as a guard is read for the regression a green suite does not show. The
last release is also measured beside the head, in one table: every public operation, at
small sizes and at large, on each code path the package has (each kernel, the portable
code, each architecture).

The review states a bound before it measures, and a ratio over it is a finding.

A benchmark written with a change holds only what that change was about, which is why the
whole table is measured.

> **Example.** A key derivation from 64 bytes was 1.8 times slower than the release before
> it, for a buffer grown to serve large inputs, where no benchmark derived a key. Writes of
> 1 MiB had a benchmark and were 1.18 times slower under one kernel, on a grain tuned under
> another, and 1.9 times at 256 KiB, which had none. Both sat under a green suite, and both
> were found by running the previous release beside `main`.
