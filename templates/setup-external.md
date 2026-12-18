# Setup — {{PROJECT_NAME}}

*Metaproject standard: v5.*

The **state zip** contains cross-session continuity: handoffs,
conventions, pending tasks, project map and reference skills. You
receive it at the start of every session. The **project** is the
project's own material — whatever the project is made of. Unlike in
a standalone project, it is not shipped with state: it lives at a
source hosted elsewhere (a repository to clone, a zip to download
from a server, or similar), and is obtained only when the session
needs it. The source may take the session's work back (a repository
you push to), or be read-only (a download), and then the work
leaves in some other way, such as contribution zips delivered to
the user. The project setup section below says how to obtain the
project and how the work leaves.

## Canonical paths

| What | Fixed path |
|---|---|
| State zip | → `/home/claude/state/` |
| Project | → `/home/claude/project/` |

## Session startup — reinjection-proof

The startup instruction (unzipping the state zip) lives in
`closing/readme.md`, which {{USER_NAME}} hands over, loose, at the
start of each session, and never in the project instructions: some
orchestrators reinject those on every turn. Its decompression sits
behind a guard anchored to this file, so never move or rename
`setup.md`. If state ever appears to "revert" to an older version
mid-session, do **not** decompress again: restore from your working
copy and continue.

## Inbox files

Some files in state exist only when there is something pending;
their mere presence is the signal. Before anything else in this
session, check whether any of them exist, and for each one that
does, follow its protocol below. These are the only imperative
reads in the startup flow — everything else is on-demand.

### `pending-tasks.md`

If this file exists, read it and propose each entry to the user
before proceeding with the regular startup flow. Each entry is
something a previous session decided needed to happen but could
not or preferred not to do at the time.

For each entry, ask the user whether to execute it now. If they
say yes, do it conversationally and remove the entry from the
file — and if that was the last entry, delete the file itself.
If they say no, leave the entry where it is; it will come up
again next session.

### `framework-feedback.md`

If this file exists, it holds feedback this project has recorded
*about the framework itself* (a friction in the protocol, a
suggestion, a correction), waiting to be collected. Mention to the
user that there is uncollected framework feedback and show the
entries. Do not act on them as if they were tasks for this project,
and do not clear it on your own: an entry is removed only when the
user confirms it has been carried back to the framework, and with the
last entry the file itself is deleted.

Entries get *into* this file during the session: when something
comes up that is feedback for the framework rather than work for
this project, propose recording it ("this looks like a suggestion
for the framework — shall I note it in the feedback mailbox?") and,
only with the user's approval, append it here. Never record it
unprompted.

### `interim-vN.md`

If a file `interim-vK.md` exists (for some number K), session vK
never reached its close, and this session is its **rescue**, not a
new session: it closes with vK's number. Read that file, tell the
user, and follow `/home/claude/state/interim-packaging.md`
(*Rescue*).

## State files

- `setup.md` — this file.
- `conventions.md` — working conventions, terminology.
- `todo.md` — to-do list ordered by priority.
- `agents.md` — map of the project's material.
- `handoffs/` — handoff history: handoffs, tombstones and
  `-recovered` copies, nothing else. No handoff is ever deleted —
  they constitute the project's memory.
- `skills/` — skill collection. See the router for the structure
  and what is active.
- `router.md` — skill router pointing to the correct documents.
- `closing-routine.md` — how to close a session. Read it when the
  user asks for the close.
- `interim-packaging.md` — how to make an interim packaging, and how
  to rescue a session from one. Read it for either.
- `parallel-branches.md` — how to work in branches, and how to merge
  them. Read it only for that.
- `closing/readme.md` — the startup file {{USER_NAME}} hands over
  at the start of each session. See *Session startup* above.
- `pending-tasks.md` — present only when a previous session left
  something to be picked up. See the Inbox files section above.
- `framework-feedback.md` — present only when this project has
  recorded feedback about the framework, waiting to be collected
  by the maintainer. See the Inbox files section above.
- `interim-vN.md` — present only in an interim packaging of a
  session that has not closed yet. Not a handoff. See the Inbox
  files section above.

## What to read on startup

Read four files at startup: this file, the handoff, the
conventions and the router. The conventions (`conventions.md`) are
read preventively because they apply to any work in the project;
deciding whether they are needed would require knowing what they
say. The router (`router.md`) is not content but the index of
content — the map of which skills and documents exist and when to
read them — so deferring it would mean not knowing what you might
need. Do not read anything else from state preventively — the rest
is for on-demand reference:

- `/home/claude/state/agents.md`
- `/home/claude/state/todo.md`
- `/home/claude/state/skills/`
- `/home/claude/state/handoffs/`
- `/home/claude/state/closing-routine.md`
- `/home/claude/state/interim-packaging.md`
- `/home/claude/state/parallel-branches.md`

Look things up when you need them: the project map when you're
about to modify the project, the to-do list if the session has no
clear goal from the start.

One exception: if `handoff.md` is a **merge index** (the previous
session ran in branches), read every branch handoff it lists, in
`handoffs/`, right after it. They are part of the incoming handoff,
and the index does not summarise them.

## Project setup

*Pending configuration. Document here the operations the project may
need during a session: obtaining the project (clone a repository,
download a zip, etc.), how the session's work leaves (pushed to the
repository; or, from a read-only source, the files to deliver and
their names, as `closing-routine.md` says), running tests, building
outputs, or whatever applies.
Structure this as independent blocks, each with its own prerequisites
if any, executed only when the session requires them. A session that
only touches state does not need to run any of these; one that needs
to read or modify the project runs the block that obtains it; one that
runs tests runs that block too, and so on. The goal is that nothing
is installed or downloaded speculatively.*

## Intermediate packaging

Long sessions can die before they close, and the work done since the
last packaging dies with them. When enough work has accumulated that
losing it would hurt (a milestone, new files, substantial
decisions), before a long pause, or when the user asks about the
context, **propose** an interim packaging; the user decides. With a
yes, read `/home/claude/state/interim-packaging.md` and follow it.

## Parallel branches

The user may run several sessions at the same time from the same zips
(branches: `v38a`, `v38b`…), and have one of them merge the others. The
protocol is in `/home/claude/state/parallel-branches.md`: read it when
the user says this session is a branch, or that it merges branches, and
when the incoming `handoff.md` is a merge index.

## At the end of each session

A session closes only when the user asks for it, or confirms it
when you propose it. A pause is not a close: if the user says they
are taking a break, going for lunch or carrying on later, do not
archive the handoff or package the closing zips. (Proposing an
intermediate packaging before a long pause is a different thing:
see *Intermediate packaging*.) When the work seems to have reached a
natural end, or the context is getting heavy, propose closing (or an
intermediate packaging) and wait for the answer.

When the user asks for the close, or confirms it, read
`/home/claude/state/closing-routine.md` **before doing anything
else**, and follow it step by step. Never close from memory: the
routine holds the checks that keep handoffs from being lost.
