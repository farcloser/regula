# Identity and keys

**One identity per contributor, human or bot, and one hardware-bound key each, for
authentication and for signing. Nothing is shared, and no key is a file that can be
copied.** What a contributor can do is bounded by what its identity is granted; what it did
is known from what its key signed.

The rules, each with its reasons below:

- **A person's key lives on a hardware token**, with a passphrase and a touch.
- **A key is retired, never deleted**, so what it signed keeps verifying.
- **The bot is an account of its own.** Its access is one team; its commits are its own.
- **The bot's key lives in the enclave and asks for no touch.** What stops the bot is the
  rulesets, not a prompt.
- **The bot's sandbox lets it sign and never lets it read a key**, and nothing a session
  writes is ever run outside the sandbox.
- **What leaves the sandbox is a fixed binary the human owns, named by its absolute path.**
- **A change to the rig is tried in one session before it reaches them all.**
- **Breakage is reported, not routed around**, and a limit of the sandbox never shapes a
  design.

"The rig" is the whole setup a session works in: the tools limen pins, the installer that
puts them on a machine ([limen-install](https://github.com/farcloser/limen-install)), and
the sandbox's configuration.

## The human's key: one hardware-bound SSH key, for both uses

**One `sk-` key, on a hardware token, for authentication and for signing.** A person's key
is generated on a FIDO2 token (a YubiKey), with a passphrase, and registered on GitHub twice:
as an authentication key and as a signing key. One identity to reason about, one thing to
register, one thing to revoke.

```bash
ssh-keygen -o -a 100 -t ed25519-sk -f ~/.ssh/id_ed25519_sk -C "you@farcloser.world"
```

- **The private key cannot be copied.** It never leaves the token: a stolen laptop, a leaked
  backup, a compromised process yield nothing. The whole model rests on this, and it is why
  a key file, however well protected, is not acceptable for a person.
- **The passphrase is a second factor against the token itself.** A stolen token is a
  physical event its holder notices; until then, using it needs the passphrase too. It is
  asked once per plug-in, and again when the agent's cache expires.
- **Touch is presence.** Every use needs a touch, so malware on the machine cannot sign or
  push in the background: each signature is one deliberate gesture. A person's touch is
  rare and means something; [the bot's key](#the-bots-key) makes the opposite choice, for
  the opposite reason.
- **`-o -a 100`** is the OpenSSH key format with a slow KDF on the passphrase (the format is
  implied for ed25519; the rounds are not).

**Git signs every commit with it**, through `gpg.format ssh` and `commit.gpgsign`
([CONTRIBUTING.md](https://github.com/farcloser/.github/blob/main/.github/CONTRIBUTING.md)).
The public key goes into each repository's `.lint-signers` with the first contribution, so
`git log --show-signature` and `git tag -v` resolve offline. Signing and the DCO sign-off
are different things, and both are required
([GIT.md](https://github.com/farcloser/.github/blob/main/.github/GIT.md)).

### A key is retired, never deleted

Every entry in `.lint-signers` carries the window its key signs in. `limen signers add`
lists a new key from a time on. `limen signers retire` ends an old key's window: what it
signed before that time keeps verifying, and anything it signs later is refused. A deleted
line could not say that; it would fail the old commits with the new ones.

A time is UTC and ends in `Z`. Without the `Z`, `ssh-keygen` reads the time in the zone of
whoever verifies
([ALLOWED SIGNERS](https://man.openbsd.org/ssh-keygen.1#ALLOWED_SIGNERS)), and one file
would mean two windows on two machines, so the commands refuse it.

### A lost or stolen token

1. **Revoke the key on GitHub at once, as an authentication key and as a signing key.** The
   two registrations are independent, and either one left behind is a door.
2. **Retire it in every repository, by pull request.** The file is each repository's own, so
   a key that must stop signing has as many files to edit as there are repositories.
   `limen github signers rollout` makes the retire edit in every repository of an
   organization that lists the key, one pull request each. It merges nothing: review is the
   normal flow, and the window ends at the time given, not at the merge. The commit is
   signed by whoever runs the command and is pushed only when the repository's own file
   accepts that signature. So a key whose window has ended cannot sign its own retirement,
   and someone the repository does not list cannot make it.
3. **Generate a new key on a new token**, register it, and add it with `limen signers add`,
   in each repository's own time.

Commits the old key signed keep their badge on GitHub, which records a verification at push
time and never evaluates it again
([persistent commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#persistent-commit-signature-verification)).
Only a commit signed with the removed key and pushed after the removal shows as unverified.

### Details

- **The agent that serves the key.** macOS's system `ssh-agent` does not support `sk-`
  keys, so a machine runs OpenSSH's agent as a user launch agent
  ([farcloser/ssh-agent](https://github.com/farcloser/ssh-agent)), on its own socket. The
  system agent is disabled, not killed: the only lever System Integrity Protection leaves.
  A cached passphrase lives in that agent and dies with it.
- **Changing the passphrase** rewrites the key file's protection, not the key:
  `ssh-keygen -p -f ~/.ssh/id_ed25519_sk`.
- **The key is not resident.** The key handle lives in `~/.ssh`, the secret in the token,
  and a FIDO PIN does not apply. Resident keys and PIV are the alternatives when a key must
  move between machines with the token alone; neither is in use.
- **Ed25519**, because it is the better algorithm, and a token implements it. The enclave
  that holds the bot's key does not.

## The bot's identity

**A machine-user account of its own, never a key on the human's account.** An SSH key on a
personal account is account-wide: everything the human can push to, the agent could too,
and every commit the agent made would be indistinguishable from the human's. A dedicated
account fixes both.

- **What it can reach is exactly what one team is granted.** The bot is a member of the
  organization whose only access comes through the `agents` team, in an organization whose
  members' base permission is read. Every repository grants that team write
  ([GitHub settings](./github.md#what-the-baseline-asserts)). Revoking the bot is removing
  one team membership.
- **What it did is attributed to it.** The bot signs its commits, and is their author
  unless the work is the human's own
  ([signed as the bot](./agents.md#signed-as-the-bot)). A `Co-Authored-By:` trailer naming
  the model is the whole of the attribution. Nothing points at the tooling: a session URL
  is a leak of the human's private session, and a vendor link or a "generated with" banner
  is advertising on someone else's repository. Harness defaults ask for exactly these, so
  `AGENTS.md` states the rule and the agent greps for them before it pushes.

**Not chosen:**

| Alternative | Why not |
|---|---|
| A key on the human's account | Full access, and no honest attribution. |
| A deploy key per repository | It cannot be a signing key, so every commit shows as unverified and the ruleset on `main` refuses the merge. |
| A GitHub App | The tightest scoping on paper, but its private key is a file on disk, the thing to avoid. |

## The bot's key

**Hardware-bound, not exportable, and no touch.** The bot's key lives in the Secure
Enclave, served by [taciturn](https://github.com/forkcloser/taciturn)'s agent. It cannot
leak. It can only be used, by a process that reaches the agent's socket, on that one
machine.

**Touch ID is off, deliberately.** A gate the human taps by reflex, dozens of times a day,
is theater, and worse than no gate, because it feels like control.

**The veto is the rulesets.** `main` requires a pull request, signed commits and one
approving review, and GitHub does not let an author approve their own pull request. So the
bot can push branches and open pull requests, and can land nothing on `main`
([pull requests always](./github.md#mainline-doctrine-pull-requests-always)).

**The key answers while the screen is locked.** It is created to sign from the human's
first unlock after boot until the next boot (`taciturn key create … --use locked`), since
a locked screen is exactly when an agent works unattended. So a signing or a push failure
that follows earlier successes in a session is a defect: the agent gone, its socket
closed, the key's policy refusing the caller. It is reported as broken tooling
([below](#breakage-is-reported-not-routed-around)), never waited out.

One exception: a machine still on [Secretive](https://github.com/maxgoedjen/secretive),
whose keys stop answering once the screen locks. There the human is away and the rig is
not broken. The agent finishes the work in its worktree, green, its commit message
written, and leaves it ready for the human's return.

**The key is ECDSA P-256** because that is the only curve the Secure Enclave implements.
Ed25519 is the better algorithm. P-256 in hardware, with a random number generator the
enclave controls, is an acceptable trade for a bot whose damage is bounded by rulesets and
revocable in a click.

## The bot's sandbox

A session's commands run in a sandbox the installer configures
([limen-install](https://github.com/farcloser/limen-install#letting-a-coding-agent-contribute-limen-install-agent)
is the manual: every file it writes and every setting it makes). What the configuration is
held to:

- **A session signs, and reads no key.** The sandbox denies `~/.ssh` and every unix socket
  it was not told about. The one socket opened is the signing agent's. The agent can ask
  the enclave for a signature and can never read a key, and the agent's own key store is
  denied to it too. The key itself answers only the programs it names as its peers: the
  ssh and the ssh-keygen the installer puts on the machine.
- **No trust on first use.** `~/.ssh/known_hosts` is unreadable, so GitHub's host keys are
  pinned from GitHub's published list into a file a session can read, and ssh checks
  against it strictly.
- **Nothing is bypassed on the way out.** Every connection leaves through the sandbox's
  proxy, and the proxy's list of allowed hosts applies to ssh as to everything else.
- **A session's git never reads the human's configuration.** It has one configuration
  file of its own, written whole by the installer: the bot's identity, its signing, its
  ssh. The human's `~/.gitconfig` need not be readable to a session, and a shell the human
  opens never sees the bot.
- **Nothing a session writes is run outside the sandbox.** Everything a session installs
  or caches lives under one root of its own: its tools, its Go and cargo caches. The
  human's tool roots and caches are not writable to it, and neither are the human's
  per-user temporary and cache directories, which the human's installers and apps extract
  into and read back from. A file a session could plant there is a file waiting for the
  next process.

### Inside a session, git is plain `git`

The configuration above is what makes `git fetch`, `git push` and `git pull` work as they
are. A session adds no option of its own to make a network command work: one that fails is
broken tooling ([git is plain `git`](./agents.md#git-is-plain-git)), and an added option
breaks the one shape a force push may have
([the one force push](./agents.md#the-one-force-push)).

### What runs outside the sandbox

**An excluded command names a fixed binary the human owns, by its absolute path, or it is
not excluded.** An exclusion is matched on the text of the command, but what then runs
unsandboxed is whatever that text resolves to. A recipe is repository content a session
edits. A name on `PATH` resolves into the sessions' own root, which sessions write. A
binary a session just built is the session's. Each would be an escape with a prompt in
front of it, and the prompt shows the name, not the contents.

So a request for an exclusion is weighed this way: a recipe or a name on `PATH` is refused
on sight; a binary the human owns and a session cannot replace, by its absolute path, may
be weighed. The grant is the human's. Three have been granted:

| Excluded | Why no sandboxed command can do it |
|---|---|
| UTM's `utmctl` | It drives the Windows VM through Apple Events, which the sandbox blocks ([testing in a Windows VM](./vm_testing.md)). |
| Xcode's `stapler validate` | It looks a notarization ticket up through Apple's URL loading, which honours the system proxy only; the sandbox reaches the network through its own. The command is read-only, and it names the binary, not the `xcrun` launcher, which resolves through `xcode-select`. |
| `farclauder`, the installer's own script, for three calls | Removing a worktree, which `git worktree remove` cannot finish in the sandbox ([known upstream bugs](./upstream.md#claude-codes-sandbox-refuses-git-worktree-remove)), and copying one file into or out of a UTM guest. It lives where no session writes and runs no git, since an unsandboxed git would honour a configuration or a hook a session can write. |

A VM boot is not among them. The sandbox hides the hardware's virtualization support
([known upstream bugs](./upstream.md#claude-codes-sandbox-denies-kernhv_support-so-virtualizationframework-reports-no-hardware)),
and every command that boots one resolves into something a session can write, so a boot is
a step the human runs.

**An excluded command is typed alone, as the whole command, by that path.** Wrapped in a
pipe, a `$(…)`, an `&&` chain, a redirection or an environment prefix, or written with `~`,
it no longer matches: it runs sandboxed, and the capability is simply absent. Run it on its
own and read its result. Never report a build or a boot that was not watched to its end.

**Bypass mode is the human's break-glass.** The harness honours a refusal of bypass mode
in managed settings only, not in the user's, so nothing in the rig prevents a session from
being switched to it, and in it the exclusions run unprompted. It is left the moment the
emergency is over, and no VM tool is run from a session in it.

### What sessions share

- **Every write names its tree by an absolute path.** Where the harness lets a `cd`
  persist between calls, the sandbox's writable `.` moves with it: what the session may
  write changes, and a relative path lands in whichever tree the shell was left in. An
  amend meant for one worktree then rewrites the branch of another. A `cd` that persisted
  is state, not an address: `git -C <tree>`, or a subshell.
- **The shared build cache is never cleared while a session builds.** The Go build cache
  under the sessions' root is every session's at once. `go clean -cache`, with another
  session's lane under way, removes entries that lane has just written and is about to
  read, and Go reports the miss as something else: a package of the standard library "is
  not in std". Nor does the cache need clearing: the installer bounds its size, and Go
  trims what no build has used for five days. A run that must start from an empty cache
  points `GOCACHE` at a directory of its own.

### What a session meets

Some things fail in the sandbox and nowhere else. Each is diagnosed once, in
[known upstream bugs](./upstream.md), with what to do instead:

| What fails | Entry |
|---|---|
| `git clone` under the session's root; `git push -u`, `git remote add` and `git config` with "could not lock config file"; a checkout of a repository that tracks a `.zshrc` or a `.gitmodules`; `git submodule update` | [a fixed list of paths is never writable](./upstream.md#claude-codes-sandbox-never-lets-a-fixed-list-of-paths-be-written) |
| `git worktree remove` and `git worktree prune` | [`git worktree remove`](./upstream.md#claude-codes-sandbox-refuses-git-worktree-remove) |
| A VM boot: "Virtualization is not available on this hardware" | [`kern.hv_support`](./upstream.md#claude-codes-sandbox-denies-kernhv_support-so-virtualizationframework-reports-no-hardware) |
| A bare `mktemp -d` | [`mktemp` ignores `TMPDIR`](./upstream.md#apples-mktemp-ignores-tmpdir) |
| Tracked files of a clone in `$TMPDIR` shown as deleted, some days after it was made | [`$TMPDIR` is swept](./upstream.md#macos-deletes-what-nothing-touched-for-three-days-in-tmp) |
| A harmless command refused in auto mode under the label of the refusal before it | [the classifier](./upstream.md#claude-codes-auto-mode-classifier-judges-a-command-by-the-denial-before-it) |

### Changing the rig

A settings edit applies to every running session at once, and the harness itself runs
through the rig: each Bash call starts as `env`, resolved on the harness's own `PATH`. A
tool root that is empty or sick stops every shell before any command runs, and the repair
then has to be made from outside.

- **A change is tried in one session before it reaches them all.** A throwaway project
  with its own `.claude/settings.local.json`, and one fresh session, shows the fault before
  anyone else is affected. Populate before pointing at it, add before removing, and restart
  for what only a restart applies.
- **An installer that pins a path proves the path exists first.** A default that moves (a
  socket's path, say) is tried on a machine that has the new thing before the installer
  learns it. A dead path pinned into every session's signing stops them all.
- **A deny rule does more than its name says.** Three things to know before writing one:

  | The rule | What it also does |
  |---|---|
  | A `Read`, `Edit` or `Write` deny, written for the file tools | Binds every Bash command too, even inside a directory the sandbox's write list allows. Name the paths one by one, never with a pattern that covers a directory sessions write through the shell. |
  | A `Read` deny on a directory | Follows every symlink into it. The sandbox resolves the link and judges the target, so a `~/.gitconfig` linked into a denied directory takes git down in every session. List the home's symlinks and their targets first. |
  | A `Read` deny on the keychain | Blinds every keychain client. `gh` keeps its token there, and every `gh` call fails with 401, as if the token had expired. Deny the stores a session must never read; the keychain is one it uses. |

### Breakage is reported, not routed around

An agent that finds the rig not working (ssh refused, signing unable to reach the agent, a
recipe failing) says so first and stops there. A private workaround that keeps the work
moving hides the defect from the one person who can fix it. A workaround is used only
after the human has agreed to it, and is named as one each time.

**Nor is a limit of the sandbox an input to a design.** A repository takes a submodule, a
hook or a tool when that is the right design, judged on its merits alone. What the sandbox
cannot do is said to the human, who lifts the limit or agrees a workaround, and the
workaround is recorded with what lifts it ([known upstream bugs](./upstream.md)). A design
bent around today's sandbox outlives the limit and carries the bend for ever.

## What stays manual

Three things, each deliberately the human's:

1. **Creating the bot's GitHub account**, inviting it to the organization and adding it to
   the `agents` team. Once per bot, and the invitation and the team again for each new
   organization.
2. **Creating its key** in taciturn, and registering the public key on the account twice,
   as an authentication key and as a signing key. Once per machine.
3. **Running `limen-install-agent`**, which does everything else and verifies it. Once per
   machine, and again when the organizations it names or the pinned ssh change.

A new organization's other steps are in
[creating and onboarding an organization](./organizations.md).

The working agreement itself needs no machine step. It travels with every repository as
`AGENTS.md`, one of the [mandatory files](./mandatory-files.md#canonical-agentsmd), so it
loads whichever repository a session starts in.

## Per repository

The bot's public key belongs in the repository's `.lint-signers`, beside the human's.
`just lint`'s commit check then verifies the bot's signatures exactly as it does the
human's, and fails a commit neither key signed. The installer prints the line, and
`limen signers add` writes it.
