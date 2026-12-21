# upgrade4-5

Moves a state from Metaproject standard v4 to v5.

Assumes the state is at v4. Leaves the state at v5.

**States that adopted part of v5 by hand.** Some projects adopted
the v5 startup and closing rules before v5 existed; their marker
reads `v3 + reinjection-proof startup (…)`. The orchestrator treats
them as v3 and brings them to v4 with `upgrade3-4` first. When they
reach this hop, several pieces below are already in place. Every
step therefore starts by checking: if the piece already exists,
verify it matches what is described here, adjust what differs, and
do not duplicate it.

## What changes between v4 and v5

v5 makes the session startup and close robust against the ways in
which real sessions have lost work, and separates the framework's
own skills from domain skills.

### 1. Startup moves out of the project instructions

Until v4, `create` told the user to put the startup instruction (an
`unzip` of the zips, then "read setup") in the Claude project
instructions. Some orchestrators reinject the project instructions
on **every turn**, not just the first. An `unzip -o` reinjected
mid-session overwrites the live, edited state on disk with the
incoming, older zip, and the session's work is lost silently.

v5 moves the startup instruction to a file in state,
`closing/readme.md`, which the user hands over loose, together with
the zips, at the start of each session. Its decompression sits
behind a guard anchored to `setup.md`
(`if [ ! -f /home/claude/state/setup.md ]`), which makes it
idempotent. The project instructions are left without any startup
instruction.

### 2. Uploads are looked for in three places

In some environments uploaded files do not arrive in
`/mnt/user-data/uploads/` but in
`/mnt/user-data/attachments/<session>/<hash>-name` (the Claude app,
in cloud sessions) or in `/root/.claude/uploads/<session>/<hash>-name`.
The guard looks in all three, following an upload folder that is
itself a symbolic link (`find -H`), with a pattern that admits the
hash prefix, and stops and asks the user when it finds no state zip.

### 3. The conventions become a startup read

v4 read setup, the handoff and the router at startup, and left the
conventions on-demand. That is circular: to know whether the
conventions are needed, one has to have read them. They apply to any
work, so v5 reads them at startup.

### 4. The handoff is archived by copy, and continuity is checked

v4 archived the handoff by *moving* it, which leaves an instant
with no `handoff.md`; if anything fails there, state is left
without a handoff. v5 archives by copy and overwrites only after
the copy is verified. Before archiving, the session checks that no
handoff number is missing; after packaging, it checks that the
outgoing zip keeps every archived handoff the incoming one had.
Handoffs have been lost both ways: by a single failure, and by
erosion across repackagings.

The closing protocol also says, from v5.2 on, what has always been
the practice: a session closes only when the user asks, and a pause
is not a close. And the project's `handoffs/readme.md`, which
restated the same mechanics and had never been refreshed after
`create`, is removed, with the user's agreement: since release 5.7 the standard has no such
file, and the closing protocol is the only place the mechanics are
written.

### 5. Intermediate packaging, and the interim inbox file

Long sessions can die before closing (context full, environment
reclaimed). v5 adds an intermediate packaging, proposed by Claude
and decided by the user, with an `interim-vN.md` note. The note
joins the v4 family of inbox files: if a session starts from an
interim packaging, it is the rescue of session vN and closes with
vN's number.

Since release 5.9 the closing protocol and the procedure of the
intermediate packaging live in documents of their own,
`closing-routine.md` and `interim-packaging.md`, read only when they
are needed; `setup.md` says when. The same release adds
`parallel-branches.md`, for sessions run in parallel and then merged.

### 6. Starting conventions

`templates/conventions.md` now ships four standard conventions:
numeric dumps always as files, intermediate packaging, deliveries to
others first (since release 5.9), and git
attribution without links to sessions.

### 7. Domain skills leave the framework

Until v4, Metaproject shipped example domain skills at the root of
`skills/` (ooRexx, Paged.js, RexxPub and others), copied into every
project and synchronised by `update`. Those skills are not the
framework's: they have their own upstreams and are published in
their own collections. v5 ships only `skills/core/`. A project's
skills now have three origins — **core** (from Metaproject),
**imported** (from an external collection, recorded in the router's
new **Source** column) and **personal** — and `update` synchronises
each against its own upstream.

## Procedure

Throughout, use the templates of the Metaproject version you are
upgrading to as the canonical wording: `templates/closing/readme.md`,
`templates/setup-standalone.md` or `templates/setup-external.md`
(whichever matches the project's hosting, which may not be what
the old setup said: a project whose material lives in repositories,
or is downloaded from a server when the session needs it, and that
never shipped a project zip is external, even if its setup was
written standalone-style; a project kept in a repository that
also delivers a backup zip of it at every close is external too,
with the backup kept as a project-specific step, as
`doc/concepts.md` explains), the `closing-routine-*.md` and
`interim-packaging-*.md` of the same variant,
`templates/parallel-branches.md`, `templates/conventions.md`
and `templates/router.md`. Write in the project's working language
if it is not English, keeping the substance.

### 1. Create `closing/readme.md`

Create `/home/claude/state/closing/readme.md` from
`templates/closing/readme.md`, substituting `{{PROJECT_NAME}}`,
`{{PROJECT_SLUG}}` (the prefix of the project's zips — look it up in
`setup.md`) and `{{USER_NAME}}`. For an external project, remove
everything about the project zip (the sentence about it, and every line of
the guard that handles `$P`).

Project-specific startup lines the old file had (cloning the
project's repository, a note on attaching it with push access) may
stay, after the state guard and outside it; or move to *Project
setup* in `setup.md`, where the template puts how the project is
obtained.

If the file already exists (adopted by hand), bring it in line with
the template: the guard must search the three upload locations
(with `find -H`, since an upload folder may itself be a symbolic
link), use exact name patterns, take the newest zip when there is
more than one (and say so), stop when there is none or when the
newest is a branch's, and record what it deployed in
`/home/claude/base-zips.txt`; the
startup reads must be four — setup, handoff, conventions and
router — followed by the proposal of a conversation title. Replacing
the hand-adopted file with the template is usually simplest.

Run the `find` of the guard, with the slug substituted, and check
that it finds this session's zips. Then write the path of the state
zip this session started from in `/home/claude/base-zips.txt`: the old
startup did not, and the close needs it.

### 2. Update `setup.md`, and create the on-demand documents

Copy from the setup template that matches the project's hosting,
adjusting names and wording to the project:

- **Session startup — reinjection-proof**: the whole section, right
  after *Canonical paths*.
- **Inbox files**: add the `interim-vN.md` subsection after the
  existing ones.
- **State files**: add the `closing-routine.md`,
  `interim-packaging.md`, `parallel-branches.md`, `closing/readme.md`
  and `interim-vN.md` entries.
- **What to read on startup**: four startup reads — setup, handoff,
  conventions and router — with the reasons given in the template.
  `conventions.md` leaves the on-demand list; the new documents
  join it.
- **Intermediate packaging**: the whole section, before *At the end
  of each session*, and the procedure, in
  `/home/claude/state/interim-packaging.md`, from its template. If the project already made interim zips under
  another name (a translation of `-interim`, say), adopt `-interim`,
  and at the first close remove the old interim zips from the output
  directory by hand: the template's cleanup only matches
  `*-interim.zip`.
- **Parallel branches**: the whole section, and the protocol, in
  `/home/claude/state/parallel-branches.md`, from its template. If the
  project already has a protocol of its own for branches, keep in that
  file what is the project's (where the claims are, which chores are
  shared).
- **At the end of each session**: replace the section with the
  template's, which is short (a session closes only when the user
  asks; a pause is not a close; read `closing-routine.md` before
  closing). The steps go to `/home/claude/state/closing-routine.md`,
  created from its template, which replaces the handoff and packaging
  bullets the setup had — the absolute counter, the continuity check,
  archiving by copy, the `mkdir -p`, delivering with the
  environment's file-sending tool when there is one, the check of
  handoffs in the outgoing zip, and delivering `closing/readme.md`
  loose. Remove any
  text saying that archiving means moving. In an external project,
  the template's routine also makes sure the session's work has left
  the session (committed and pushed, in a repository; from a
  read-only source, the files *Project setup* names delivered with
  the state zip), and make sure *Project setup* says how the work
  leaves. Move any project-specific
  closing steps the setup already had to `closing-routine.md`.

If the setup carries a hand-adopted *Session startup* section or
closing rules, replace them with the template's wording rather than
keeping two versions.

### 3. Remove `handoffs/readme.md`

If `/home/claude/state/handoffs/readme.md` exists, propose to the
user removing it, and remove it when the user agrees. It was a copy
of the handoff mechanics made when the project was created; nothing
refreshed it, so depending on its age it may say that archiving
means moving, or describe a per-day counter, against the closing
protocol just written into `closing-routine.md`. Since release 5.7 the
standard has no such file: its name clashed with the startup file,
and it sorted after the handoffs, so a listing's last line was not
the highest handoff. `handoffs/` holds handoffs only.

### 4. Update `conventions.md`

Add the four standard conventions from `templates/conventions.md`
(section *Standard conventions*) that the project does not already
have. Drop the git one if the project has no repository. If the
conventions carry a procedure of their own for intermediate
packaging, `interim-packaging.md` replaces it: move there whatever is
the project's own, and leave the convention as a pointer. If the
project has a repository, the git attribution rule also goes into
its `CLAUDE.md`.

### 5. Reclassify the skills at the root of `skills/`

Every skill at the root of `skills/`, or in a subdirectory other
than `core/` and `personal/`, becomes either an **imported** skill
or a **personal** one.

1. In `router.md`, rename the *Project-specific* section to
   *Imported* and add a **Source** column, as in
   `templates/router.md`. Rows in that section that are not skills
   (a register, notes, sections of the setup) move to *State
   documents*.
2. For each such skill, find its upstream collection and record it
   in **Source**. For the skills Metaproject itself used to ship:

   | Skill (v4 name) | Where it lives now |
   |---|---|
   | `oorexx`, `oorexx-run`, `ebnf2svg` | Rexx Skills, `https://rexx.epbcn.com/skills/` (exact copy: `https://github.com/JosepMariaBlasco/rexx-skills`) |
   | `apache-cgi-oorexx` | Rexx Skills (same name) |
   | `apache-cgi-rexx` | Rexx Skills, renamed to `apache-cgi-oorexx` |
   | `pagedjs-cli`, `rexxpub` (and `rexxpub/`) | No published collection at the time of writing |

   For any other skill, ask the user where it comes from.
3. Skills without a collection are local to the project. Propose
   to the user, for each one, moving it to `skills/personal/` (with
   its row to the router's *Personal* section) or removing it. Do
   nothing without the user's decision. When a skill is moved, fix
   the paths that point to it (in the router, in other skills) and
   the paths inside it (its own subfolder, skills renamed upstream).
4. Inactive skills (present in `skills/` but with no router row)
   that came from Metaproject — those named in the table above —
   are no longer distributed. Propose removing them; the user
   decides. For any other inactive skill, ask the user.

The comparison of each imported skill with its collection is done
by `update`, which the orchestrator proposes after the last hop.
For a skill renamed upstream (such as `apache-cgi-rexx`), `update`
will report the old name as *Local* and propose the new one.

### 6. If the state has `escalate-to-meta.md`

Some projects kept an `escalate-to-meta.md` for remarks addressed
to the framework. v4's `framework-feedback.md` is the standard
mailbox for exactly that. Propose to the user moving its entries
into `framework-feedback.md` (creating it if needed) and then
removing `escalate-to-meta.md` and its entry in *State files*.
Entries that record rules now standardised by v5 can be marked as
such rather than carried over as open. Do nothing without the
user's decision.

### 7. Update the version marker

Change the version marker near the top of `setup.md` from
`*Metaproject standard: v4.*` to:

```
*Metaproject standard: v5.*
```

### 8. Tell the user what changes for them

1. **Remove every startup instruction from the Claude project
   instructions** (unzipping, reading setup). They may stay empty,
   or hold only things that do no harm if repeated on every turn.
   Recommend this line, which acts only before state exists and
   lets a fresh session find the startup file by itself:

   ```
   If `/home/claude/state/setup.md` does not exist yet, look for an
   uploaded `readme.md` and follow it.
   ```
2. **From now on, at the start of each session, upload the zip(s)
   and `closing/readme.md`, loose.** Claude delivers an updated copy
   of it at the end of every session.

### 9. Verify

- `closing/readme.md` exists, with the right slug, its `find`
  finds this session's zips, and its startup reads match
  `setup.md`.
- `setup.md` has the *Session startup* section, the
  `interim-vN.md` inbox file, the new *State files* entries, four
  startup reads, and the short *Intermediate packaging* and *At the
  end of each session* sections, the latter with the
  close-only-when-asked rule.
- `closing-routine.md`, `interim-packaging.md` and
  `parallel-branches.md` exist, with the
  right slug and the project's own closing steps, if it had any (no
  "archiving means moving" left anywhere).
- `handoffs/` holds handoffs only (no `readme.md`), unless the user
  chose to keep it.
- `conventions.md` has the standard conventions that apply.
- Every skill outside `core/` and `personal/` has a router row in
  *Imported* with a **Source**, or the user has decided what to do
  with it.
- The version marker says v5.

### 10. Gaps in `handoffs/`

The v5 closing protocol stops at any gap in the handoff sequence.
States that lost handoffs before v5 will hit it at the close of this
very session. Run the continuity check now (the command in the
closing protocol just written into `closing-routine.md`), show the user any gap,
and, for each one the user confirms as lost for good, write the
tombstone described in the closing protocol. Then the close can go
ahead.

If the check reports numbers `twice`, look at their dates first. Old
handoffs whose numbers repeat the present ones, all dated before the
first handoff of the present sequence, are an earlier numbering (a
chain that numbered by day before v3.2, then started again at v1), not
a break. Propose to move them, unchanged, to a subfolder of `handoffs/`
(`handoffs/prehistory/`, say), and record it in `setup.md` (*State
files*) as a closed chain: its folder, its range of names and dates,
and that it is closed. The check then sees only the present sequence.
At this session's close, the check of the outgoing zip lists them as
lost at their old path and new in the subfolder, as the closing
routine expects.

### 11. Done

The state is now at v5. Control returns to the orchestrator. This
session already closes with the v5 protocol; it is the first time
the project does, so if anything in it does not fit the project's
`setup.md`, say so in the handoff.
