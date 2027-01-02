# Testing in a Windows VM

**CI must never be the first place a Windows failure is seen.** On a Mac, the local
reproduction is a Windows 11 arm64 virtual machine with the repository shared into the
guest, so the guest builds and lints the exact working tree, not a copy of it.

In short:

1. **Build the machine once:** UTM, a Windows 11 arm64 guest, the guest support tools, and
   the parent of the repository shared into the guest ([the machine](#the-machine)).
2. **Run a task in it** by one of three loops, depending on where the caller stands
   ([running a task](#running-a-task)): a recipe from a terminal, three commands by hand
   from a terminal, or one command at a time from a sandboxed session.
3. **Trust the share for the working tree, and for little else**
   ([the share](#the-share)).

The guest is arm64, like the windows-11-arm leg. What differs only on the x64 leg is not
reproduced here. What is true of Windows itself is in [Windows](./windows.md).

The examples name the VM `Windows`, and write `$REPO` for the repository's path on the
host.

## The machine

### Host: UTM and an installer image

Both from Homebrew:

```sh
brew install --cask utm crystalfetch
```

- **UTM** is the hypervisor: QEMU under a native UI, with guest-agent and
  directory-sharing support built in.
- **CrystalFetch** builds a Windows 11 arm64 installer ISO from Microsoft's servers, which
  offer no direct arm64 ISO download.

Create the VM in UTM from that ISO. The Windows wizard provisions the TPM and the EFI
variables Windows 11 requires. Two settings matter:

- **Network: `Shared` mode.** The guest lands on UTM's vmnet subnet, reachable from the
  host. Its MAC is visible in `arp -a`, which is how to match the VM with an address before
  the guest agent is available.
- **Directory sharing: `WebDAV` mode, read-write, pointing at the parent of the
  repository.** The guest then sees the repository at `Z:\<basename>`, and log and marker
  files land at the share root (`Z:\`), outside the working tree. UTM serves WebDAV itself
  over SPICE, with nothing to configure on the host, but it needs a client inside the
  guest: until the support tools are installed, the share is configured and mounted
  nowhere.

### Guest: the support tools

A fresh Windows guest has neither the QEMU guest agent nor the SPICE WebDAV client.
`utmctl exec`, `ip-address` and `file` fail with "The QEMU guest agent is not running or
not installed on the guest", and the shared directory appears nowhere.

Install the **UTM guest support tools** inside Windows: UTM offers the ISO as a mounted CD,
and the installer is run from Explorer. The one installer provides:

- the QEMU guest agent (`utmctl exec`, `file pull`, `file push`, `ip-address`);
- the SPICE WebDAV service (the share as `Z:`);
- the virtio drivers.

### Guest: git trusts the share

The share is a UNC path to git (`//localhost@9843/DavWWWRoot/...`), so git's
dubious-ownership protection fails every recipe that touches git. Set `safe.directory = *`
in the global gitconfig of the guest account. The blanket wildcard is acceptable there: it
is a test VM's driver account.

## Driving the VM: `utmctl`

`utmctl` is UTM's command line. It is an Apple Events client, and that is where its traps
are.

- **`utmctl` hardcodes `/Applications/UTM.app`**, with no environment override. A cask
  installed anywhere else (the user's own Applications directory) makes every `utmctl` fail
  with "Application not found". Fix once:

  ```sh
  ln -s "$(readlink -f "$(which utmctl)" | sed 's|/Contents/MacOS/utmctl||')" /Applications/UTM.app
  ```

- **Apple Events need Automation consent.** The first scripting call from a host
  application triggers the "… would like to control UTM" prompt, per calling application: a
  grant to one terminal does not cover another, or an IDE. A denied or unreachable channel
  shows as `utmctl` dying with SIGABRT and no output, or as AppleScript's
  `Application isn't running. (-600)` while UTM is plainly running.
- **`exec` is fire-and-forget.** It relays neither the guest's stdout nor its exit code,
  and may return before a long command ends. `utmctl` itself exits 0 on some errors. So a
  guest command is observed by writing its output to a file and reading that file back, and
  a result is matched on output, never on an exit code.
- **`file pull` and `file push` are plain streams**, to stdout and from stdin. `file pull`
  fails with "being used by another process" while a `cmd.exe` `>>` still holds the file
  open; try again.

A person at a terminal has a second channel, AppleScript, which can name the application by
path and so sidesteps the hardcoded one:

```sh
osascript -e 'tell application "/path/to/UTM.app" to get name of every virtual machine'
```

A session does not use it: driving an application is the human's to grant, task by task,
and the grant for this purpose covers `utmctl`
([communicating](./communicating.md#a-session-does-not-reach-the-humans-screen)).

### What the guest agent runs as

Everything the guest agent runs is `SYSTEM` in session 0
([sessions](./windows.md#sessions)), under an x86-64 agent: no winget, which is a per-user
application, no interactive user's `PATH`, and a `powershell.exe` started from it is x64
under emulation on an arm64 guest
([architecture](./windows.md#architecture-on-windows-11-arm)).

A native parent, or a logged-on user's session, needs a scheduled task:

- a principal of `-UserId SYSTEM -LogonType ServiceAccount` runs at once. Task Scheduler is
  native, so its children are.
- `-LogonType Interactive` registers, but waits for that user to log on at the UTM console.

### Shell code is never threaded through the layers

Argument boundaries between the host, PowerShell, bash and native programs mangle content:
MSYS glob-expands a bare `*` headed to a native program, and PowerShell's quoting of native
arguments eats backslash escapes ([three kinds of program](./windows.md#three-kinds-of-program)).

So bash is handed a script file and nothing else: a file on the share under a name it has
not had before, or one pushed with `utmctl file push`.

## Running a task

### `just vm`, from a terminal

limen's own repository wraps the loop in one recipe. `just vm <task>` runs any `just` task
inside the VM against the same working tree, and streams the guest's log back.

```sh
just vm lint          # `just lint` in the guest
just vm do lint go    # any task path works
```

- **It requires the share above:** the guest sees the repository at `Z:\<basename>`, and
  the log and the exit marker land at the share root.
- **The guest writes a log and an exit marker**, since `exec` relays neither. The recipe
  polls for the marker, then exits with the guest's own status.
- **Task arguments travel as argv end to end**, never parsed again by a shell in between.
- **No environment variable is passed.** The guest agent's `exec` replaces the guest
  environment wholesale, which would strip `APPDATA`.
- **Two settings, both the machine's:** `VM_NAME` (default `Windows`) and `VM_TIMEOUT`, in
  seconds (default `1800`). The recipe reads them from its environment, and they reach it
  only when the machine's own hermetic configuration passes them: the repository's does
  not, so `VM_NAME=x just vm lint` runs against the default without a word.

The recipe presupposes macOS, UTM and a provisioned VM, so it lives in that repository's
root `.justfile` and not in the shared recipes. Another repository that wants it copies it.

### By hand, from a terminal

The loop that does not depend on the share, since both `file` verbs are plain streams:

```sh
utmctl file push Windows 'C:\Windows\Temp\script.ps1' < script.ps1
utmctl exec Windows --cmd cmd.exe /c \
  "powershell.exe -ExecutionPolicy Bypass -NoProfile -File C:\Windows\Temp\script.ps1 > C:\Windows\Temp\out.txt 2>&1"
utmctl file pull Windows 'C:\Windows\Temp\out.txt'
```

For a single command whose output is short, the share is enough. The redirect is safe as
one stream written by cmd:

```sh
utmctl exec Windows --cmd cmd.exe /c "some-command > Z:\out.txt 2>&1"
cat "$(dirname "$REPO")/out.txt"
```

### From a sandboxed session

A coding agent's sandbox blocks the Mach and XPC lookups Apple Events ride on, with the
same symptoms as a consent denial: SIGABRT, `-600`, or "Connection Invalid error for
service com.apple.hiservices-xpcservice". A session reaches `utmctl` only through an
exclusion the human grants, which names the binary by its absolute path,
`/Applications/UTM.app/Contents/MacOS/utmctl`
([the bot's sandbox](./identity.md#the-bots-sandbox)), with Apple Events allowed.

**`utmctl` must then be the whole command**, typed by that path. A pipe, a redirection,
`&&`, `$(…)` or a wrapper script around it aborts the call with exit 134 before anything
runs. So from a session:

- neither `utmctl file push … < script` nor `utmctl file pull … > out` is available, nor is
  a recipe that calls `utmctl`;
- each `utmctl` is its own call;
- `file pull` prints the file to stdout, and that output is what the session reads.

The loop that works without the share and without redirection:

1. **Encode the script** as PowerShell's `-EncodedCommand`, the UTF-16LE base64 of the
   script: `iconv -f UTF-8 -t UTF-16LE script.ps1 | base64 | tr -d '\n'`, run on its own.
2. **Put the encoded text on the command line**, literally. Each encoded argument stays
   under about 8 KB; a larger one aborts the same way. A longer file is split into
   single-quoted here-string chunks written with `Set-Content` and `Add-Content`.
3. **Have the script write its results to a guest file** that ends in a `DONE` marker.
   Anything long is detached with `Start-Process -WindowStyle Hidden`.
4. **`file pull` that file.**

```sh
/Applications/UTM.app/Contents/MacOS/utmctl exec Windows --cmd powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -EncodedCommand <the encoded text>
/Applications/UTM.app/Contents/MacOS/utmctl file pull Windows 'C:\Windows\Temp\out.txt'
```

Claude Code reads its settings files again when they change: a new exclusion, a write-list
entry or an `env` variable reaches every running session at its next command. Two things
wait for a restart: a variable removed from `env` stays set in running sessions, and `PATH`
is frozen in the session's shell snapshot, taken once at session start.

## The share

The share is how the guest sees the working tree, and it is right for that. It does three
things wrong.

- **A phantom directory breaks the root.** The SPICE WebDAV server injects a virtual
  `.spice-clipboard` directory into the share root: it backs clipboard sharing and does not
  exist on the host. It serves invalid timestamps, and Windows' WebDAV redirector chokes on
  them while enumerating the root. `dir Z:\` aborts with "The parameter is incorrect", and
  Explorer blames a *neighbouring* entry that is in fact fine ("… is not accessible. The
  directory name is invalid"). Do not browse the share root in Explorer; work from a shell
  in the guest (`cd /d Z:\<project>`). Subdirectories are unaffected.
- **It serves stale content.** The redirector caches file content, so an edited script run
  again in the guest may execute its previous content. When iterating from the host, write
  each revision under a fresh file name, or wait out the cache.
- **It can stall under repeated appends.** A guest process that opens and appends a file on
  the share again and again (progress logging in the style of PowerShell's `Add-Content`)
  can stall after the first write. After that even reading a script off the share hangs,
  with no error anywhere, and the share may not come back. Anything chatty goes to a guest
  file and is read with `utmctl file pull`.

## Verifying the loop end to end

One round trip proves the chain: the agent alive, the share mounted, read-write, and
*which* directory is shared. The marker lands at the share root, the repository's parent on
the host:

```sh
utmctl exec Windows --cmd cmd.exe /c "echo proof > Z:\proof.txt"
cat "$(dirname "$REPO")/proof.txt"
rm "$(dirname "$REPO")/proof.txt"
```

From here the guest runs the repository's own `just …` against the live working tree under
git-bash: the local reproduction of the windows-11-arm leg.
