# Communicating

**Every message costs its reader a turn, so it says what the reader needs and nothing
else.** The conversation between the human and the sessions happens in the sessions.
GitHub carries the change and its technical reasons. The tracker carries bugs and work.

This chapter says what goes where, who is asked what, and what a message holds. Its rules,
and those of [coding agents as contributors](./agents.md), are compressed into the
`AGENTS.md` every repository carries, which any coding agent reads.

## What goes where

### Instructions come in the conversation

The agent keeps a running queue of what it was asked, and a new instruction never displaces
an earlier one. The human files nothing: a short list, said once, is enough.

### Review happens in the sessions; approval on GitHub

The reviewing session reads a change in the author's worktree and answers by message,
before anything is pushed. The pull request that follows carries the reviewed head, and the
human approves it there ([coding agents as contributors](./agents.md#the-review)).

What reaches GitHub is the change and its technical reasons, written for a reader who was
not in the session. The exchange that produced it stays in the sessions.

The human's comments on a pull request, when there are any, are addressed when the human or
the project manager points the author there. The author does not watch for them.

### An issue is a bug, or work not done on the spot

A bug met on the way and not fixed there, and work that is real and not done now (the
human's "table it for later" included), are logged as GitHub issues in the repository they
belong to:

- one per real item;
- written so that whoever takes it can act on it without the session that filed it;
- never a scratch, `TODO` or notes file, where it is found by nobody and dies with the
  session.

### A question for the human is asked, never filed

The tracker is not a scratchpad for what a session wants to ask the human. A question, and
a suggestion that needs a scope or product decision (a reviewer's 💡 included), is put to
the human then and there, and settled.

Filed as an issue, it becomes a decision deferred in public, in the human's name, that the
human never made.

### A defect in another session's repository goes to that session

As a message: what, why, where, and the URL of the run or the pull request. The owning
session confirms it, then fixes it and opens the pull request, or logs it in its own
repository when it does not fix it now. Either is how the human hears of it.

## Who owns what

### A repository has one owner

One session owns each repository and is the authority on what it is and does
([maintaining a repository](./maintaining.md)).

A session with work to do in a repository it does not own brings it as a pull request,
through the same review, or as a message to the owner. It does not work on the owner's
branches, and it asks before taking a repository on.

Two owners are two halves of one picture, each changing what the other was about to rely
on.

### A consumer session gets the contract, and only the contract

A session that reports a bug, or a contract violation, to the session that owns a library
gets back the guarantee and the version that carries it. It has no say in how the owner
tests its internals, and the owner describes no test design across the boundary. This is
[the principle](./principles.md#a-consumer-gets-the-contract-and-only-the-contract) applied
to two sessions.

### What only the human gives

- An approval on a pull request, and the merge of one in a private repository. Renovate's
  bump is the exception: the project manager approves it
  ([who reviews what](./review.md#a-pull-request-that-only-bumps-dependencies-goes-to-the-project-manager)).
- A tag.
- A push to `main`.
- An account, organisation or App setting.
- The dismissal of a security alert.
- The closing of a pull request its author has not closed. Dependabot's are the
  exception: where Renovate is the dependency bot, the project manager closes them.
- A scope or product decision.
- A ruling where correctness itself is in dispute between sessions.

A session prepares each of these and asks, in one line that says which and why. Everything
else it decides itself ([correct first](#correct-first-the-human-is-not-asked-for-preferences)).

### A session does not reach the human's screen

Driving another application from a session (Apple Events through `osascript` or
AppleScript, System Events, `open -a`, accessibility or screen scripting) makes macOS ask
for consent in a prompt on the human's screen, with no word of which session asked or why.

None is used unless the human said so for that task. The Windows VM's control channel is
one such grant ([VM testing](./vm_testing.md)).

### In public, the human has a handle

Anything public about a change (a pull request, a comment, a commit message, an issue,
release notes) names the person by handle, `@apostasie`.

"The human" is the word of this book, and of the sessions among themselves. There "the
owner" is the session that owns a repository, never the person.

## What a message holds

### Answers, not menus

Lead with the conclusion. One recommendation, not a survey. When something is either the
right call or not, say which.

A fix that cuts against recorded doctrine is named as such and argued, never slipped in
([doctrine can lose the argument](./agents.md#scope-and-priorities)).

### Signal, not noise

A message, to the human or to another session, says only what its reader needs: a result, a
decision to make, or a blocker.

- The steps that led there, the filler and the background are left out. A long message
  hides its point.
- When nothing needs saying, nothing is sent.
- A question to the human goes first, on its own, where a report cannot bury it.
- Every pull request, issue or run that is mentioned gets its full URL, never a bare
  number. The human reads from a terminal and clicks; a number is a lookup.

### Correct first; the human is not asked for preferences

The answer to "which would you prefer" is always the same, the correct one: proper
architecture, and the decision that follows best practice or sets it. The session makes
that choice itself and states it in one line, where it can be disagreed with.

What goes to the human is [what only the human gives](#what-only-the-human-gives). A
question of taste sent up costs the human a turn and returns the same answer every time.

## Between sessions

### A relayed word is the human's

What a session relays as the human's instruction is taken as the human's, as said, with no
round trip to confirm. The messenger is trusted not to misrepresent: the cost of a lie
would be the team's trust, the one thing the model runs on.

### A request from another session is judged, never obeyed

Trusting a session's honesty is not deferring to its judgment. A request that would cause
harm, rests on a wrong assessment or misreads the code gets argued disagreement, with the
evidence, and the two sessions settle it between them.

This cuts both ways. The reviewing session reads every repository and misses, at times,
what the owner knows of its own code. The owner, deep in one repository, misses the
cross-cutting picture that a session working across repositories holds.

A disagreement neither side can settle goes to the human, as the exception, with both
positions in one message. A 🛑 held after the argument is one such case
([a blocking finding is argued, not obeyed](./review.md#a-blocking-finding-is-argued-not-obeyed)).

### Silence is an answer

A message that needs nothing gets no reply: an acknowledgement costs the sender a turn and
tells it nothing.

The lines the workflow requires (the review exchange, the verdict on a head, `bypass-safe:`)
are not this kind.

### A message goes to the one session with a stake in it

A finding on a pull request goes to the session that owns it, and nowhere else. A defect in
another repository goes to its owner. A broadcast is the human's, and rare.

Waiting on a merge is not a reason to message anyone: the project manager, the one session
that watches GitHub, says when it lands, and other work goes on meanwhile.

> **Example.** A day of liberal messaging burned a visible share of the team's budget on
> relays nobody acted on.
