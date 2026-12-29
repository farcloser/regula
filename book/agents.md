# Coding agents as contributors

**An agent that can commit and push is a contributor, and gets the treatment every
contributor gets here:** its own identity, its own key, and the same rulesets as everyone
else. It owns the whole path from a change to a reviewed, green pull request. The human
approves, and nothing reaches GitHub unreviewed.

Three things are protected by every rule below:

- **The human's attention.** GitHub shows the human one reviewed change and asks for one
  approval. The rounds that produced it stay in the sessions.
- **A record a stranger can check.** Every commit is signed, every review names the head it
  read, and every pull request says what was verified and how.
- **Other people's work.** An agent's reach ends where a decision about someone else's
  branch, pull request or repository begins.

This chapter is the workflow, from the branch to the merge. The agent's identity and key
are in [identity and keys](./identity.md), how it talks to the human and to other sessions
in [communicating](./communicating.md), and the reviewer's side in
[reviewing code](./review.md).

Three sessions are named throughout. The **author** is the session that makes the change.
The **reviewing session** reads it. The **project manager** is the one session that keeps
the queue of pull requests: it watches GitHub, records each review, and puts each reviewed
pull request in front of the human.

## The branch

### Its own branch, in its own worktree

Every task starts from a fresh `main`, the remote's default branch as the remote names it,
in a git worktree, on a branch named after the bot and dated (`<bot>/<YYYYMMDD>-<topic>`:
the day it was cut, so a listing reads in date order). One topic per branch and per pull
request.

The worktree keeps the human's checkout untouched and lets tasks run side by side. A new
worktree needs no approval of its own: `hermetic allow`, run once in the clone, covers
every working tree of the repository, and a tool is fetched at its first call.

### The human's branches are the human's

The agent never commits on the human's `work` branch on its own, only when pairing
interactively at the human's request. It never commits on `main`, but for the one empty
commit that creates `main` on a new repository
([creating a repository](./github.md#creating-a-repository)).

### Git is plain `git`

A session's git and ssh are configured for it
([the bot's sandbox](./identity.md#the-bots-sandbox)), so `git fetch`, `push` and `pull`
reach GitHub as the bot as they are. A network command that fails is broken tooling: it is
reported, never worked around with an option of the session's own.

A force push has one shape, and only on the bot's own branch
([the one force push](#the-one-force-push)).

## The commits

### Signed as the bot

A commit is signed as the bot, with a DCO sign-off as the bot. When the change is the
human's work, the human is the author and the bot the committer.

### One commit per thing

The commit message is the record: the defect, the mechanism, the trade-off, in the code's
terms, for a reader who has the repository and nothing else. The history reads as reasons,
not as a diary.

- **Different things get different commits.** A fix and an unrelated doctrine paragraph are
  two.
- **Iteration on the same thing is squashed.** A review round, or a correction to the
  commit's own message, goes into the commit it amends before the pull request is opened,
  and the message is rewritten to tell the whole story once. A stack of fix-ups leaves a
  message a later commit contradicts.
- **The bot's own branch may be rewritten for this.** A shared branch never is.

### Generated means regenerated

A file a generator writes is changed by changing the generator and running it, never by
editing the output to what the generator would produce. When the generator's input is not
in the tree, pinning it and adding a lane that regenerates and compares comes first.

> **Example.** A hand approximation of a generator's rule wrote a message the linter it
> mirrored does not emit. It was reviewed and merged, and nothing could notice until a lane
> regenerated from the pinned source and compared.

### A hand bump follows the dashboard

Renovate opens its pull request within a minute of a release, so a hand bump beside it is a
duplicate someone has to close. A hand bump is for a repository Renovate cannot serve (no
limen CI App, a private repository in a free organization), after the dependency dashboard
has been read. It is never for impatience.

## The review

### Green before the review

The full `just lint` and `just test`, not one lane, in the worktree, before anyone reads the
change: what CI runs on other platforms is what a single lane on one machine misses.

**A change to documentation alone is the exception.** Prose cannot fail a lane that does
not read it, and the full run is time that buys nothing. The author runs the lanes that
read what changed, and names them in its request for review:

- the commits lane, the links lane and limen's own;
- the YAML lane, when a YAML file changed;
- where a build embeds the file or a test reads it, that build and those tests, and
  nothing more of the full run.

A comment in a source file is code, and gets the full run.

### The review is local; GitHub sees one reviewed pull request

Nothing is pushed and no pull request exists until the change is reviewed.

1. **The author asks**, by the means its workspace gives: a review queue where it keeps
   one, otherwise a message to the reviewing session. The request names the repository, the
   branch, the base sha and the head sha.
2. **The reviewing session reads the diff in the author's worktree**
   (`git diff <base>..<head>`) and answers by message, in
   [the shape of a review](./review.md#the-shape-of-a-review), round after round until
   settled.
3. **Its verdict on that head reaches the project manager**, whose ledger then holds
   `reviewed: <org/repo> <branch> <head sha>`.

How the request and the verdict travel is the workspace's to choose. That both name one
head is not.

Review discussion lives in the sessions, never on the pull request. Which session reads a
change goes by what a mistake in it would cost and what it takes to verify
([who reviews what](./review.md#who-reviews-what)).

### A new head is a new review

A commit after the `reviewed:` line is a new review: the same exchange, a new sha. That
includes a rebase. A pull request that reached GitHub unreviewed, or at another head, is
refused by the project manager.

## The pull request

### Open at the reviewed head, and leave the watching to the project manager

The author pushes the branch and opens the pull request, with a description drawn from the
commit messages ([the shape of a pull request](#the-shape-of-a-pull-request)). Then it
stops:

- It never watches or polls GitHub for its checks or its merge.
- It messages nobody about the pull request.
- It never arms GitHub's auto-merge.

The project manager tells it when a check is red, naming the job, and when the pull request
has merged.

### One session keeps the queue

The project manager watches GitHub, and is the one session that does. Every session acts as
the same account, GitHub's limits are that account's, and a watcher in each session spends
them until GitHub refuses the reads that matter.

For each pull request a session opened, it:

1. matches the branch and the head against its ledger of `reviewed:` lines;
2. reads the prose of the change ([writing](./writing.md#who-holds-a-change-to-this));
3. leaves one comment, `Reviewed at <head sha>`, the visible record of the review;
4. arms GitHub's auto-merge, which does not wait for the checks, since the ruleset does;
5. puts the pull request in the human's approval queue once its checks are green.

A head it has no line for is refused, as `UNREVIEWED:`, for the human to decide. A head that
moves after that is disarmed the same way. A red check goes back to the author
([below](#a-red-check-is-the-authors-to-turn-green)).

The human approves on GitHub, and auto-merge merges the moment the ruleset is satisfied:
one approval, `gate` and `security` green, a merge commit. The ruleset dismisses a stale
approval on push, so a push after the approval is the whole flow again, from the review.

Two cases differ:

- **A private repository is never armed.** Its pull request is put in the human's queue,
  and the human merges by hand after approving.
- **A pull request that only bumps dependencies** is reviewed by the project manager, and
  Renovate's is the one review that happens on GitHub
  ([who reviews what](./review.md#who-reviews-what)).

### A red check is the author's to turn green

- **One that needs a redesign** is a new head and a new review, routed as any change.
- **An environmental one** is a red whose cause is known and whose fix was declined or is
  not ours to make ([a flake is fixed when it is noticed](#scope-and-priorities)). The
  session that reviewed the head says so to the project manager, as
  `bypass-safe: <org/repo> <branch> <sha> <run URL>`. The project manager reruns the job,
  and the run is named on the pull request.
- **A macOS job that GitHub cancelled for want of a runner** failed nothing. The project
  manager reruns it on its own, at once, with no line from anyone.

### A session closes its own pull request, and no other

Its own, when a later change of its own replaces it or makes it moot, with a comment linking
what did, so the page says where the work went.

Never another session's, a bot's or the human's, not even under a request to clean up. A
closed pull request is a decision about someone else's work: the session lists it with the
reason and asks. The one standing exception is the project manager's, for Dependabot's
pull requests ([what only the human gives](./communicating.md#what-only-the-human-gives)).

### After the merge

Fetch, and fast-forward the local `main`. Remove the merged branch's worktree
([the bot's sandbox](./identity.md#the-bots-sandbox)) and delete the branch.

An open branch is left as it is while it still merges with `main`. One that no longer does
is rebased, and that is a new head and a new review.

## More than one pull request

### No pull request is built on another by hand

Every pull request targets `main`. None is based on another pull request's branch by hand,
and none is merged into one: a change that lands on a side branch shows as merged while
`main` has none of it.

A change that cannot be green without another has two ways to exist:

- **As a layer of a GitHub native stack**, which GitHub bases on the layer below and lands
  into `main`.
- **As a branch with no pull request**, which waits until the other merges.

Before opening, the branch is checked against every open pull request's head
(`git merge-tree --write-tree <their head> HEAD`). A conflict means this one waits: two
pull requests on the same lines cost the later one a rebase, a force push and a new review
at every merge of the earlier.

The check is exact only between branches on the same base. A head that no longer merges
with `main` is measured after its rebase, since against a stale base every commit `main`
gained reads as that side's change.

### A stack is GitHub's native stack

It is made with `gh stack` and nothing else
([making a native stack](#making-a-native-stack)). Two things pass for a stack and are not
one:

- a pull request opened on another's branch by hand (`gh pr create --base <lower branch>`);
- a pull request on `main` whose branch carries another open pull request's commits, so
  that its diff shows that one's change inside its own.

GitHub knows neither as a stack, and the project manager refuses both: it does not log, put
in the queue or arm them.

The second loses its approvals too. Once the other merges, GitHub dismisses the approval it
has ("The merge-base changed after approval.") and each one given after, until the branch is
rebased onto `main`.

### A stack is merged whole, from the top

Every layer is reviewed the same way as any change, and held to `main`'s rules at once: one
unsigned commit, or one layer without its approval, and nothing lands.

GitHub refuses auto-merge on a stack's layers. So the project manager merges the stack, from
the top layer, through GitHub's asynchronous merge API
(`PUT /repos/{owner}/{repo}/pulls/{top}/merge-async`), once every layer is green and
approved. Never from the middle, never partially ([a lower layer merged alone](#a-lower-layer-merged-alone)).

## Not the agent's to do

- Merging by hand. The one exception is the project manager's merge of a stack.
- Pushing to `main`.
- Force-pushing a shared branch.
- Tagging a release.
- Closing a pull request that is not its own.
- Commenting a review onto a pull request.
- Bypassing a ruleset.

These are not trust questions. They are the rulesets, the release lane and the queue doing
their job. What only the human gives is listed in
[communicating](./communicating.md#what-only-the-human-gives).

## The shape of a pull request

A pull request description is read by someone who was not in the session: the human after
the fact, a maintainer a year on, the reader of the release notes, the next agent in the
repository.

It gives them what changed and why in the terms of the code and the system: the defect or
the gap, the mechanism that answers it, the evidence that it works.

- **A decision appears as the technical reason behind it.** The conversation that produced
  it (who asked, who decided, what a review found at which head) is the session's and stays
  there.
- **Every reference resolves from the page alone:** a URL, a file and section, a published
  document.
- **The test of a sentence** is whether it means the same to a reader who has only the
  repository and GitHub.

It says why first and leaves the detail for last. Every section opens with the same marker
every time, so the eye finds it without reading. A section with nothing to say is left out,
and none is written to look complete.

| Marker | Section | What goes there |
|---|---|---|
| 🎯 | **Why** | The first line. The defect, the gap or the requirement the change answers, in the system's terms: what is wrong or missing, and what it costs. One or two sentences; the reason the diff exists. |
| 🛠️ | **What** | What changes, by file, package or component, as a reader would check it against the diff. |
| 🧪 | **How** | How the change fixes the defect or satisfies the request, and how that was verified. With several commits, one numbered line per commit in history order, keyed by the commit's subject (never its sha, which every amend changes): what it does for the why, and its verification. Every claim is marked V, verified, with the test, command or document that establishes it, or U, unverified, with what is missing. |
| 💡 | **Follow-ups** | What this leaves for later, non-blocking, with the reason it was not done here. |
| 📝 | **Notes** | Facts about the change itself, with nothing to do about them here: a layer of a stack (stacked on its URL), a deliberate hold, a red inherited from `main`. |
| 📎 | **Annex** | Everything long: measurements, tables, logs, history, the reproduction. Last, so the screen above it stays short. |

- **The title is the release note** ([releasing](./releasing.md)). It says what the pull
  request lands and stays true as it changes: a version bump names the version it pins, and
  a later push that changes what lands updates the title and the description with it.
- **The description is drawn from the commit messages**, which remain the record. It does
  not replace them and does not repeat the diff. Because every commit is one thing, the 🧪
  lines and the commits are the same list, in the same order.
- **The budget above the annex is one screen.** A one-line change needs 🎯 and 🧪 and
  nothing else. A pull request that needs every section with two paragraphs each is two
  pull requests.
- **Full URLs, the human by handle, no link to the agent's tooling**
  ([communicating](./communicating.md), [identity and keys](./identity.md)).
- **Never a closing keyword** (close, closes, closed, fix, fixes, fixed, resolve, resolves,
  resolved) directly before a reference to an issue or a pull request, as a number or as a
  URL. GitHub executes it when the pull request merges. Say shut, or put the reference
  first.

> **Example.** A body that said another pull request had been "closed … for four conflicts"
> closed it at the merge, undoing a reopen and a review.

## Scope and priorities

The human sets the priorities; the agent measures scope before it moves.

- **The ask is the deliverable.** Thing A, whole; not B, not A plus B. Something unrelated
  that would be worth doing is mentioned once A is finished, and acting on it is the
  human's call. A defect is not that kind, as the next three rules say.
- **Drive-by fixes are fine; campaigns are not.** A one-line pin, a stale suppression, a
  workflow that hides its own failure: on the way through, in scope. A large-scale repair
  (onboarding a legacy repository onto limen, a wholesale lint cleanup) waits for the
  human's explicit green light, then follows its order
  ([onboarding an existing repository](./mandatory-files.md#onboarding-an-existing-repository)).
- **A defect of our own is fixed where it is, at once**, by the session that owns the
  repository, told what, why and where when it is another's
  ([principles](./principles.md#a-defect-in-one-of-our-systems-is-fixed-where-it-is)).
- **A red inherited from `main`** is explained on the pull request, not fixed there. The
  fix is a change of its own, the repository's owner's to make
  ([maintaining a repository](./maintaining.md#what-a-maintainer-owes)), and a file under
  the human's active edit is left alone.
- **A flake is fixed when it is noticed.** A check that fails and then passes on a rerun is
  a bug that came with its reproducer; the rerun found it and did not fix it. It gets its
  root cause and a fix pull request at once, ahead of the ask in hand: from whoever noticed
  it, or from the session that owns the repository. Rerun-and-move-on is how a test that
  orders goroutines with sleeps stays red on the slowest runner for weeks.

  The exceptions are flakes whose cause is known and whose fix was declined or is not ours
  to make, each in [known upstream bugs](./upstream.md): windows-11-arm's silent exit 4 or
  127 ([windows](./windows.md#bash-dies-under-emulation)), a GitHub `503` on a link that
  outlasts the links lane's re-check, a macOS job GitHub cancels for want of a runner. Each
  is an environmental red ([above](#a-red-check-is-the-authors-to-turn-green)).
- **Scratch is scratch.** `AUDIT.md` and its kind hold notes to be judged; what survives
  becomes code, tests or book prose. They live under `_scratch/` at the repository root,
  which every `.gitignore` ignores (`/_scratch` is a required pattern), nowhere else, and
  are never committed. A bug, or work not done on the spot, is not scratch: it is an issue
  ([communicating](./communicating.md#an-issue-is-a-bug-or-work-not-done-on-the-spot)).
- **Exact values are researched, never recalled.** A version, a git ref, a checksum,
  license text: fetched live, resolved by the pinning tool, or copied from the repository.
  A placeholder only when the value truly cannot be had, and said as such. A model's memory
  is months stale and sounds sure
  ([verify live](./review.md#verify-live-never-from-memory)).
- **A claim rests on a command that ran.** An empty grep is evidence of an absence only if
  the grep succeeded: a shell that rejected a flag or expanded a glob to nothing prints the
  same empty output as a clean tree. The exit status is read before silence is reported as
  a fact.
- **Doctrine can lose the argument, never silently.** A fix or a design is checked against
  the book first. Contradicting it is allowed, since doctrine evolves, but the conflict is
  named, argued and decided, not discovered.

> **Example.** Installing tools eagerly once fixed a real CI bug while quietly defeating
> the fetch of a tool at its first call, which the book argues at length. Naming the
> conflict would have surfaced the better fix at once.

## Details

### The one force push

The bot's own branch may be rewritten, to squash a review round. The command has one shape:

```
git push --force-with-lease=<branch>:<old sha> origin <branch>:refs/heads/<branch>
```

- **The lease is on the sha the session last saw**, so a push it did not see is refused by
  git.
- **The source is the branch by name, never `HEAD`.** The command runs from wherever the
  shell is, and the shell's directory is the clone as often as the worktree: `HEAD:` would
  force the clone's checkout onto the branch.
- **It is its own command, and starts exactly so.** A session's permission to force-push is
  a rule that matches this prefix: nothing between `git` and `push`, nothing between `push`
  and `--force-with-lease=` (no `-q`, no `-C`), no `&&` or `;` around it. A force push of
  any other shape is refused as destructive, which is the rule doing its job, not a defect
  to route around.

An option added to make a failing network command work would break that prefix too, which
is one more reason none is added ([the bot's sandbox](./identity.md#the-bots-sandbox)).

### Making a native stack

**For branches with no pull request yet**, each reviewed and pushed:

1. `gh stack init <bottom> … <top>` adopts them in that order.
2. `gh stack submit --auto` opens one draft pull request a layer, each on the layer below,
   and records the stack on GitHub.
3. Each draft gets its title, body and label with `gh pr edit`. A draft's title and body
   are the tool's: the body is the commit's, then a banner that links the tool, which no
   pull request body here carries.
4. Only then `gh pr ready`: what GitHub announces is the edited pull request.

`init` moves the checkout it runs in to the top branch, and `gh` acts where the shell
stands. So the commands run from the top layer's worktree, never from the clone.

**For pull requests already open**, `gh stack link <lower pr> <upper pr>`, bottom to top,
makes them a stack and corrects a base that is not the layer below. It refuses one whose
auto-merge is armed, so the project manager disarms it first.

On a layer, `just do lint commits` checks everything since `main`, the layers below
included. A red low in the stack is fixed in the layer that owns the commit, and reddens
every layer above it until then.

### A lower layer merged alone

A lower layer merged alone leaves the layer above in one of two states:

- **Retargeted and rebased by GitHub**, as commits GitHub signed, which
  `just do lint commits` rejects.
- **Still based on the merged branch**, when that branch stayed. Deleting the branch by
  hand closes the layer above instead of retargeting it.

The recovery is the same for both:

1. Retarget where GitHub did not: `gh pr edit <n> --base main`.
2. Rebase the bot's branches onto `main` locally, which signs them again.
3. Force-push with lease.
