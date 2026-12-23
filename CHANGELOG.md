# Changelog

Releases are numbered `vN.M`: `N` is the version of the standard
(the line `*Metaproject standard: vN.*` in a state's `setup.md`), and
`M` counts releases within it. A new `N` always comes with an
`upgrade(N-1)-N.md` step that brings existing states up to date.

## v5.12 — 23/12/2026

A maintenance release of standard **v5**, with no new upgrade step.
Existing states take it through `audit`.

**The `rm` of the close, in a command of its own.** Sessions joined the
close's steps in one command, with the output directory in a variable;
the environment's safety check refused the whole command for its `rm`,
and nothing in it ran, the packaging included. The routine now looks
for interim zips first, removes them only if there are any, alone, with
the path written out, and says why. From the ooSockets chain, which met
it three times.

**The number in the provisional title.** Now that it is set without
asking, the startup settles it after the inbox files: a rescue keeps
the interrupted session's number, a branch learnt late is corrected at
once, and the merging branch's final title says vM. From the LLMs chain.

**The title of the conversation, in two steps; the close waits.** A
title proposed at the start with a guessed topic, often left
unanswered, stayed as it was. Now the startup sets a provisional title,
`<project> vN`, without asking, and completes it with the topic once
the session's subject is understood. At the close, after the new
handoff is written, Claude gives a short summary of the session with
the final title and waits for the answer before packaging, so that
what comes up then can still go into the handoff; until now the
question came after the files had been delivered. Josep Maria asked
for it.

**A file moved out of `handoffs/` is not a lost handoff.** The check of
the outgoing zip listed as lost a file that the continuity check had
reported as not a handoff and that was moved out with the user's
agreement. It is now an expected exception, named in the handoff. From
the LLMs chain, applying 5.11.

## v5.11 — 21/12/2026

A maintenance release of standard **v5**, with no new upgrade step.
Existing states take it through `audit`.

**A new operation, `absorb`.** For merging one chain of sessions into
another, for good. The chain that ends closes with a handoff written to
the other, which takes over its history, its live threads and, above all,
its standing duties. It comes from a real case, and was rehearsed with two
made-up chains. Nothing changes in existing states.

**A final title at the close.** The title proposed at the start is a
guess: the session may turn out to be about something else, or about
several things. The closing routine now proposes a final one, once the
new handoff is written, with the whole session in view. Josep Maria
asked for it. In existing states it arrives through `audit`, which
compares the routine with the templates.

**Handoff v0, and an earlier numbering.** From two chains that applied
5.10. The continuity check now accepts a first handoff numbered v0. A
chain that numbered by day before 3.2 and then started again at v1 has
old handoffs whose numbers repeat the present ones, and every close
stopped: `audit` and `upgrade4-5` now recognise the case and propose
moving them to a subfolder of `handoffs/`, recorded as a closed chain,
like one absorbed from another chain; the close that moves them expects
them in the check of the outgoing zip.

**The user is one of the "others".** The rule *Deliveries to others come
first* now says so: an answer or a list the user asked for together with
some work comes before the work, and text written between tool calls,
which some environments show only as a summary, is not a delivery.

## v5.10 — 18/12/2026

A maintenance release of standard **v5**, with no new upgrade step. It
matters to projects that run sessions in parallel branches; for the
others, only the interim note changes.

From a rehearsal of a rescue and of a merge of three branches, with the
commands of the templates run as written. The rescue needed no change.

- **A merge by a rescued branch could lose work silently.** Its
  `base-zips.txt` names its own interim zips, not the base the branches
  share, so what it did before the interim packaging looked unchanged
  and the other branch's version won, with no conflict. The interim note
  now records the base (`Base:`), and the merge makes sure it has the
  real one.
- The merge says what to do with a file new in several branches, with
  one deleted by a branch and changed by another, and with more than two
  branches (one at a time).

## v5.9 — 18/12/2026

A maintenance release of standard **v5**, with no new upgrade step,
from the feedback of several projects, and tried in one of them before
publishing.

**A shorter startup.** Every session reads `setup.md` and the router
at startup, and more than half of `setup.md` was needed only at
certain moments. The closing protocol and the procedure of the
intermediate packaging (with the rescue of an interrupted session)
move, with their rules unchanged, to two documents of their own,
`closing-routine.md` and `interim-packaging.md`, read only when they
are needed. `setup.md` keeps when to close, when to propose an
intermediate packaging, and what to read for each. Its *Session
startup* section no longer repeats what `closing/readme.md` explains,
and the router no longer explains itself: how to fill it in is in
`create`, and what it is, in `doc/concepts.md`. The setup templates go
from about 16 KB to 8, and the router from 3 to 1.6.

**A title for each conversation.** Sessions start alike, so the titles
the app gives them read alike too. The startup file now has Claude
propose one, `<project> v<number> — <topic>`, and set it if you agree
and the environment allows it.

**Deliveries to others come first.** A new standard convention: when
something you say is for another party (another project, a person),
Claude recognises it however it is phrased, does it before its own
work, and confirms it with what proves it. It comes from a request
that was answered "understood" and never delivered. Messages to people
are still sent only when you ask.

**Several sessions at once.** A session can be run in branches (v38a,
v38b…), started from the same zips and merged by one of them. The
protocol, in the new `parallel-branches.md`, comes from a project that
has closed some twenty sessions this way: claims, shared chores, the
three-way merge, and a merge index that the next session reads together
with every branch's handoff. The startup stops if the newest state zip
is a branch's.

**A stronger check at close.** The startup now records which zips the
session started from (`/home/claude/base-zips.txt`), so the close no
longer takes the newest upload for the incoming state. And the check of
the outgoing zip compares the archived handoffs one by one, with their
contents, instead of counting them.

**`audit` looks for stale references**: mentions, anywhere in the
state, of sections of `setup.md` that have moved.

**If your state is already at v5**, it keeps working as it is. Run
`audit`: it reports the old layout as a single deviation and, if you
agree, moves the sections, keeping whatever your project had added to
them; it also offers the title, the new convention, the branches and
the new check. `write-handoff.md`, which now points to the new
document, comes through `update`. The startup file changes: from the
next session on, upload the `readme.md` handed over at that close.

## v5.8 — 01/11/2026

A maintenance release of standard **v5**, with no new upgrade step,
from a project's feedback.

**External covers downloaded, read-only sources.** An external
project's material was always allowed to live "in a repository, a
server, or similar", but the wording leaned on repositories: the
external template spoke of "two independent zips" and a project zip,
the documentation gave only a GitHub repository as an example, and
the close asked only for changes to be committed and pushed. A
project whose material is a zip downloaded from a fixed URL, and
whose work leaves as contribution zips that someone else integrates,
found no template that fit. Now the external template describes the
source as a repository to clone or a zip to download, which may be
read-only; its *Project setup* says how the work leaves; and both the
close and the intermediate packaging make sure it has left — pushed,
or, from a read-only source, delivered as the files *Project setup*
names, together with the state zip, under names that no startup or
close can take for a state or interim zip. `create` asks how the work
leaves; `migrate`, `upgrade4-5`, `audit` and `doc/` say the same.

**The outgoing-zip check counts `-recovered` copies.** The closing
check that the outgoing state zip keeps every archived handoff now
expects one more for each `-recovered` copy archived in the session,
as it already did for tombstones.

**If your state is already at v5**, run `audit` and accept the fixes
you want. An external project whose source is read-only gets the new
closing bullet and is asked to say in *Project setup* how its work
leaves; for one kept in a repository the change is wording only.

## v5.7 — 25/10/2026

A maintenance release of standard **v5**, with no new upgrade step,
from a project's feedback.

**`handoffs/readme.md` is dropped.** It restated the handoff mechanics
of `setup.md` (a second copy, which had already drifted once, see
v5.2); its name clashed with the startup file, `closing/readme.md`;
and, sorted by name, it came after every handoff, so the last line of
a listing of `handoffs/` was not the highest handoff. The mechanics are
now written in `setup.md` only, and `handoffs/` holds handoffs only.
`create` and `migrate` no longer copy the file, `upgrade4-5` removes
it, and `update` and `audit` offer to remove it from states that have
it. The core skills are now the only files distributed as copies.

**The continuity check has a command.** The closing protocol of the
setup templates now gives one that takes the numbers from the file
names (a listing sorted by name goes by date, and puts `v10` before
`v9` on the same day), counts tombstones and `-recovered` copies,
reports every missing or repeated number and the highest archived
one, and lists anything in `handoffs/` that is not a handoff. `audit`
uses the same command.

**`write-handoff`** no longer points to `handoffs/readme.md`.

**If your state is already at v5**, run `audit` and accept the fixes
you want: it offers to remove `handoffs/readme.md` and to bring the
continuity check's command into `setup.md`; `write-handoff.md` comes
through `update`.

## v5.6 — 24/10/2026

A maintenance release of standard **v5**, with no new upgrade step.
It changes how the next maintenance releases reach states that are
already at v5.

**`audit` can fix what it finds.** Until now `audit` only reported;
after v5.2, v5.4 and v5.5, a state already at v5 had to copy each
change from the templates by hand, following a paragraph in these
notes. Now `audit` also compares `setup.md`, `closing/readme.md` and
the standard conventions with the current templates, section by
section, and the core and imported skills with their upstreams, byte
for byte. A difference in the templates' sections is one of three
kinds: a deviation (a rule or step missing or contradicted),
*wording only* (the same said in other words), or the project's own
(an addition); only deviations are fixed, and wording can be
aligned. Then an optional *Fixing* step goes deviation
by deviation, says what it would change and applies only what the
user approves, and offers to align the wording-only sentences, so
that the next audit is quiet about them. An older version is sent to
`upgrade`, a skill or `handoffs/readme.md` that differs from its
upstream to `update`, a gap in the handoffs is never filled (a
tombstone only if the user confirms the loss), and what lives in the
Claude project instructions is left for the user to change.
Decisions and additions of the project's own can be recorded in its
conventions, and the next audit names them as known.

Tried first on a real state (a v5 state with v5.4's wording): it found what v5.5 had asked to copy by hand. The skills
check and the *wording only* kind come from that pilot's report.

**`upgrade` on a state already at the current version** no longer
just stops: it proposes `audit` with its *Fixing* step.

**If your state is already at v5**, there is nothing to copy by hand
this time: run `audit` and accept the fixes you want. From now on,
that is how a v5 state takes a maintenance release.

## v5.5 — 24/10/2026

A maintenance release of standard **v5**, with no new upgrade step.
It comes from the upgrade of eight real projects to v5 through
`upgrade.md`, all from hand-adopted v3 states; none failed, and what
each had to decide by hand is now written down.

**Delivering the closing files.** v5.4 asked Claude to judge whether
`/mnt/user-data/outputs` reaches the user; in an environment with both
that folder and a tool for sending files, that was a guess. Now the
rule is plain: when there is a tool for sending files, deliver every
file with it; package in `/mnt/user-data/outputs`, and use another
directory only if that one cannot be written. In the setup templates,
`create`, `audit`, `upgrade4-5` and `doc/troubleshooting.md`.

**`write-handoff`.** The core skill's pointer to *At the end of each
session* also covers a translated `setup.md`, so a translated state
need not edit it.

**The operations**, for states not yet at v5:

- `upgrade.md`: a state may name its version in a sentence rather
  than in the marker line; a plain `v3` marker on a state that already
  has the hand-adopted startup is the hybrid case too. A state whose
  files are in several languages keeps each file in its own.
- `upgrade4-5`: how to pick the template (a project in repositories
  that never shipped a project zip is external, whatever its old setup
  said); where project-specific startup lines go; `handoffs/readme.md`
  created when missing; an intermediate-packaging procedure moved out
  of the conventions; non-skill router rows moved to *State
  documents*; paths fixed when a skill moves to `personal/`; interim
  zips named in another language renamed, the old ones removed by hand
  at the first close.
- `update.md`: an imported skill the project extended locally: take
  the upstream copy, move the local additions to a personal skill, and
  first search the state for references into the old one.

**If your state is already at v5**, replace in `setup.md` the
paragraph that precedes the packaging commands with the template's
(or add it, if your state has not taken v5.4's), and the pointer to it
in step 3 of *Intermediate packaging*, adapting the user's name and
the language. Then run `update`: it reports `write-handoff.md` as
*Modified*; take Metaproject's copy (or ask Claude to do all of it).

## v5.4 — 23/10/2026

A maintenance release of standard **v5**, with no new upgrade step.
It comes from the first upgrade of a real project to v5 through
`upgrade.md` (from the hybrid v3 marker), which went through without
failures but left four things to be decided by hand.

- **The startup guard follows a symbolic-linked upload folder.** An upload folder may
  be a symbolic link, and `find` does not descend into a symbolic
  link given as a starting point: the guard would find no zip. The
  guard in `closing/readme.md` and the closing check in the setup
  templates now use `find -H`.
- **When `/mnt/user-data/outputs` does not reach the user.** Some
  Claude Code sessions have no such folder, or do not show its
  contents. The closing protocol in the setup templates now says to
  package in another writable directory (the scratchpad, say) and
  deliver with the environment's tool for sending files. `create`
  says the same for the first zips; `audit` checks it.
- **Rexx Skills' repository.** `update` needs an exact copy of a
  collection. `upgrade4-5` and `doc/skill-collections.md` now name
  the public repository `JosepMariaBlasco/rexx-skills` next to the
  site.
- **Repository plus backup zip.** A project kept in a repository that
  also delivers a backup zip of it at every close fitted neither
  setup template. It is external: `doc/concepts.md` explains how to
  add the backup, and `create` and `upgrade4-5` point there.

**If your state is already at v5**, change `find` to `find -H` in
your `closing/readme.md` and in the closing check of your
`setup.md`. Copy into `setup.md` the paragraph about the output
directory that now precedes the packaging commands in the setup
template, and the pointer to it in step 3 of *Intermediate
packaging*, adapting the user's name and the language to the
project (or ask Claude to do all of it).

## v5.3 — 23/10/2026

A fix to the startup of standard **v5**, with no new upgrade step.

- **Uploads in the Claude app's cloud sessions are found.** There,
  attached files arrive at
  `/mnt/user-data/attachments/<session>/<hash>-name`, a location the
  startup guard did not search: it found no state zip and stopped.
  The guard in `closing/readme.md`, the closing check in the setup
  templates and `upgrade4-5` now search three locations:
  `/mnt/user-data/uploads/`, `/mnt/user-data/attachments/` and
  `/root/.claude/uploads/`.

**If your state is already at v5**, add `/mnt/user-data/attachments`
to the `find` in your `closing/readme.md` and in the closing check of
your `setup.md` (or ask Claude to copy both from the templates). Until
then, in a session where the guard finds nothing, tell Claude where
the zip is.

## v5.2 — 21/10/2026

A maintenance release of standard **v5**, with no new upgrade step:
several files that restate the rules had drifted apart, and two
rules the documentation already assumed are now written into the
setup templates.

- **`handoffs/readme.md` is kept in step.** Projects copy it when
  they are created, and nothing refreshed it afterwards: a state
  upgraded to v5 could still say there that archiving means moving
  (or describe a per-day counter), against its own `setup.md`.
  `upgrade4-5` now replaces it, `update` offers to synchronise it
  with the core skills, and `audit` compares it.
- **A session closes only when you ask.** The documentation already
  promised it; now the closing protocol of the setup templates says
  so: a pause is not a close (an intermediate packaging before a long
  pause still is welcome). External projects kept in a repository
  also commit and push everything at close.
- Smaller fixes in `create`, `migrate`, `upgrade`, `write-handoff`
  and `doc/`.
- **For maintainers:** `CLAUDE.md` lists every rule stated in more
  than one file, with its canonical source.

**If your state is already at v5**, `upgrade` has nothing to do.
Run `update` to refresh `handoffs/readme.md`, and ask Claude to copy
the new opening paragraph of *At the end of each session* (and, in
an external project with a repository, the commit-and-push bullet)
from the setup template into your `setup.md`. `audit` reports both.

## v5.1 — 20/10/2026

First release of standard **v5**, and the first built from this
repository. It also contains standard v4, which was never released
on its own: coming from v3, `upgrade` applies `upgrade3-4.md` and
then `upgrade4-5.md`.

- **Startup that survives repeated instructions.** The startup no
  longer lives in the project instructions, which some versions of
  the Claude app re-send on every turn. It moves to a file,
  `closing/readme.md`, uploaded loose with the zips. It unpacks the
  zips only if the state is not there yet, looks for uploads in
  every known location, and uses the newest zip.
- **`conventions.md` is read at startup**, alongside setup, handoff
  and router.
- **Safer close.** The handoff is archived by copy, never by move;
  the handoff history is checked for gaps before archiving (with
  *tombstones* for handoffs confirmed lost) and in the outgoing zip.
- **Long sessions.** Intermediate packaging, with an
  `interim-vN.md` note; a session started from it is the rescue of
  the interrupted one.
- **Skills from collections.** The framework ships only its core
  skills. Domain skills come from skill collections; the router
  records the source of each, and `update` syncs every skill against
  its own source.
- **Starting conventions** in `templates/conventions.md`: big
  outputs as files, intermediate packaging, git attribution without
  links to private sessions.
- Apache License 2.0; new documentation in `doc/`.

## v4.0 — 21/06/2026 (not released separately)

Standard **v4**, released as part of v5.1.

- **The router is read at startup.** It is the index of everything
  else, so deferring it was circular.
- **Inbox files.** The startup check for `pending-tasks.md`
  generalises to a family of files whose presence means something
  is waiting.
- **`framework-feedback.md`**, a mailbox in which a project collects,
  with the user's approval, remarks about Metaproject itself.

## v3.3 — 26/04/2026

- Archiving a handoff described unambiguously. (Replaced in v5 by
  archiving by copy.)

## v3.2 — 24/04/2026

- Handoff numbers defined as a counter across the whole project
  history, not per day.

## v3.1 — 23/04/2026

First release of standard **v3**.

- **`pending-tasks.md`**: work one session leaves for the next, read
  at every startup.
- `upgrade` offers to run `update` afterwards, so that a state is up
  to date in content as well as in structure.
- Absolute paths in the router, and a *Personal* section for the
  project's own skills.

## v2.1 — 22/04/2026

First public release, standard **v2**: language-neutral templates,
skills with YAML headers, and the three layers of `skills/`.
