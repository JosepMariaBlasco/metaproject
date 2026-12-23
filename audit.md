# audit

Checks whether a project's state structure conforms to the
Metaproject standard. It observes first: it lists what conforms
and what deviates, and changes nothing while doing so. Then, only
if the user wants, it fixes the deviations the user approves, one
by one (see *Fixing*, at the end).

## What is checked

### File structure

Verifies that all expected files exist:

```
state/
├── handoff.md
├── setup.md
├── closing-routine.md      (read only at the close)
├── interim-packaging.md    (read only for an interim packaging)
├── parallel-branches.md    (read only for a session run in branches)
├── router.md
├── agents.md
├── conventions.md
├── todo.md
├── pending-tasks.md        (inbox file: present only when work is pending)
├── framework-feedback.md   (inbox file: present only when feedback is pending)
├── interim-vN.md           (inbox file: present only in an interim packaging)
├── closing/
│   └── readme.md           (startup file)
├── handoffs/
│   └── handoff-*.md
└── skills/
    ├── core/               (distributed, metaproject's own)
    │   └── *.md
    ├── personal/           (not distributed, optional)
    │   └── *.md
    ├── *.md                (optional: imported from external collections)
    └── subdir/             (optional: imported skills with a subrouter)
        └── *.md
```

Reports missing files and unexpected files (those not part of
the standard). Note the **inbox files** (`pending-tasks.md`,
`framework-feedback.md`, `interim-vN.md`): these exist only when something is
pending, so their *absence* is normal and never a deviation.
Their *presence* is expected and must not be reported as an
unexpected file.

### Metaproject coherence (prerequisite)

Before auditing the project, verify that Metaproject (its zip or a
clone of its repository) is internally coherent about its own
version. Three sources must
agree:

- `max(M)` among the `upgradeN-M.md` files.
- The version declared in `templates/setup-standalone.md`.
- The version declared in `templates/setup-external.md`.

If any of the three diverges, **stop and report** — the
Metaproject itself is broken and there is no well-defined current
standard to audit against. Fix Metaproject before running audit.

When the three agree, that number is the **current standard** and
audit proceeds.

### Contents of setup.md

- Is the Metaproject standard version declared (line
  `*Metaproject standard: vN.*` near the top)? If absent, the
  state predates versioning and is treated as **v1**.
- Does the declared version match the current standard
  established above? If the project is on an older version,
  report it as a deviation and mention that `upgrade.md` is the
  protocol to bring it current.
- Does it have the introductory paragraph (the state zip and the
  project: two zips in standalone; in external, the state zip and a
  source elsewhere)?
- Does it have the canonical paths table (state + project)?
- Does it have the **Inbox files** section, covering the
  conditional startup reads? At v4 this section generalises the
  v3 *Pending tasks* check: it should describe a single imperative
  check over the family of inbox files, with a per-file protocol
  for at least `pending-tasks.md` (inward-facing: propose and
  execute here) and `framework-feedback.md` (outward-facing:
  report but do not empty). A setup still carrying only the v3
  *Pending tasks* section is on an older version — report it and
  point to `upgrade.md`.
  At v5 the family also includes `interim-vN.md`, with its rescue
  protocol.
- Does it have the **Session startup — reinjection-proof** section
  (v5), pointing to `closing/readme.md`?
- Does it have the state files section, and does it list
  `closing-routine.md`, `interim-packaging.md`,
  `parallel-branches.md`, `closing/readme.md` and the inbox files
  (`pending-tasks.md`, `framework-feedback.md`, `interim-vN.md`)?
- Does it have the what-to-read-on-startup section, and does it
  name four startup reads: setup, handoff, **conventions** and
  **router**? At v4 the router became a startup read; at v5 the
  conventions did too. A setup that still lists either among the
  on-demand reads is on an older version — report it and point to
  `upgrade.md`.
- Does it have the project setup section?
- Does it have the **Intermediate packaging** section (v5), saying
  when to propose one and pointing to `interim-packaging.md`?
- Does it have the **Parallel branches** section (since release 5.9),
  pointing to `parallel-branches.md`, and, among the startup reads, the
  exception for a merge index?
- Does it have the section on the end of each session? Does it say
  that a session closes only when the user asks, and that a pause is
  not a close? Does it say to read `closing-routine.md` before
  closing?
- In an external project, does *Project setup* say how the work
  leaves?
- Are the paths mentioned absolute and correct?

**The layout before release 5.9.** Until then, `setup.md` held the
whole closing protocol and the whole procedure of the intermediate
packaging, and a long *Session startup* section; the router carried
explanations of itself. A state with that layout still works, and
its rules may all be right; it only reads more than it needs at every
startup. Report it as **one** deviation ("layout before 5.9"), not as
one for each section, and run the checks below on the text where it
is, in `setup.md`. *Fixing* says how to move it.

### The closing routine, the intermediate packaging and the branches

- Does `interim-packaging.md` have the procedure and the rescue from
  an `interim-vN.md`? Does the note record the session's base in a
  `Base:` line (since release 5.10)?
- Does `parallel-branches.md` exist? A project that never runs
  sessions in parallel may do without it, on purpose. If it exists,
  does its merge make sure of the real base when the merging branch was
  rescued (since release 5.10)? Without that, a merge can lose work
  silently.
- Does `closing-routine.md` include
  the v5 elements: continuity check before archiving, archiving
  **by copy** (not by move), `mkdir -p` of the output directory,
  the check that the outgoing zip keeps every archived handoff
  (since release 5.9, comparing with the zip recorded in
  `/home/claude/base-zips.txt`),
  delivering with the environment's file-sending tool when there is
  one, and delivering `closing/readme.md` loose?
  In an external project, does it make sure at close that the
  session's work on the project has left the session — every change
  committed and pushed, in a repository; the files *Project setup*
  names delivered with the state zip, from a read-only source such as
  a download, under names that cannot be taken for a state zip or an
  interim zip?
  Once the new handoff is written, does it summarise the session,
  propose a final conversation title, and wait for the answer before
  packaging (since release 5.12; in 5.11 it proposed the title
  without waiting)? Does it remove interim zips only if there are any,
  in a command of its own, with the path written out and no shell
  variable (since release 5.12)?
  A protocol that still says "archiving means moving" is on an older
  version.

### Startup file

- Does `closing/readme.md` exist, with the project's slug in the
  `find` patterns of its guard, and does that `find` search the
  three upload folders with `find -H` (an upload folder may itself
  be a symbolic link)? Does its list of startup reads match the
  *What to read on startup* section of `setup.md`? In an external
  project, is it free of project-zip lines (a stray
  project zip must not be unpacked over the project)? Does it have a
  provisional conversation title, `<project> v<number>`, set at the
  start without asking, and completed with the topic once it is
  understood (since release 5.12; from 5.9 to 5.11 a title with its
  topic was proposed at the start)? Does it settle the number after the
  inbox files (a rescue keeps K; a branch learnt late is corrected at
  once; the merging branch says vM), since release 5.12?
  Does its guard stop at a branch's zip and record what it deployed in
  `/home/claude/base-zips.txt` (since release 5.9)?
- Ask the user whether the Claude project instructions still hold
  any startup instruction (unzipping, reading setup). If they do,
  report it: it is the reinjection hazard the startup file exists
  to remove.

### Handoffs

- Does the current `handoff.md` have the expected sections
  (what's been done, what's left)?
- Do the archived handoffs follow the naming convention
  (`handoff-YYYYMMDD-vN.md`, or `…-vNa.md`, `…-vNb.md` for the branches
  of a session)?
- Is the sequence continuous? Run the command of the continuity
  check in the closing routine template and report any
  number missing between v1 (or v0, in a chain that starts there) and
  the highest, or repeated. A gap is a lost handoff; report it, do not try to fill
  it. (A *tombstone* — a `handoff-…-vK.md` titled `# Handoff vK —
  lost` — is a gap the user has already confirmed; it is not a
  deviation.)
- Does `handoffs/` hold anything other than handoffs (and
  tombstones, and `-recovered` copies)? A `handoffs/readme.md` is a
  file the standard dropped in release 5.7: it restated the mechanics
  of the closing protocol and could drift from them, its name clashed with the
  startup file, and it sorted after the handoffs. Report it (*Fixing*
  offers to remove it). Report anything else there too, except a
  subfolder recorded in `setup.md` or in the conventions as a closed
  chain of handoffs (another chain, absorbed by this one, or this
  chain's own earlier numbering): name it as known.
- Do numbers repeat because of an **earlier numbering**? A chain that
  numbered its handoffs by day (before release 3.2 made the counter
  absolute) and then started again at v1 has old handoffs whose numbers
  repeat the present ones, all dated before the first handoff of the
  present sequence. They are not a break, but the continuity check
  reports them as `twice`, and every close would stop. Report it, and
  propose (*Fixing*) to move them, unchanged, to a subfolder of
  `handoffs/` (`handoffs/prehistory/`, say) and record it in `setup.md`
  (*State files*) as a closed chain: its folder, its range of names and
  dates, and that it is closed.

### Router

- Does every row in the router point to a skill or subrouter
  that exists in `skills/`?
- If a row points to a subrouter (an `.md` with an associated
  subdirectory), does the subdirectory exist and does it contain
  the skills the subrouter references?
- Does every row in the *Imported* section have a **Source**?
  Report rows without one (they cannot be synchronised by
  `update`).
- Are there skills in `skills/` (root or subdirectories other
  than `core/` and `personal/`) that have no row in the router
  (neither directly nor through a subrouter)?
  (Not an error — these are inactive skills — but reported for
  visibility.)
- For `skills/core/`: report which core skills are not in the
  router. Core skills are always available but, like any other
  skill, activated by being listed in the router.
- For `skills/personal/`: report which personal skills are not
  in the **Personal** section of the router. The default is that
  all personal skills are listed — they exist because the project
  uses them — so omissions are worth the user's visibility. Not
  an error: a personal skill may be intentionally unrouted (kept
  for reference, draft, superseded), but the user should confirm
  it is on purpose.
- Are the paths in the router absolute? The standard requires
  absolute paths in router tables (e.g. `/home/claude/state/skills/core/edit-todo.md`)
  so that Claude does not have to resolve anything at read time.
  Report any relative paths as deviations.

### References to moved sections

Search the whole state, outside `handoffs/`, for mentions of
`setup.md` (`grep -rn 'setup\.md'`), and report each one that points
to something that is no longer there: the closing steps, the
procedure of the intermediate packaging and the branch protocol have
their own documents since release 5.9. A state may have moved them
long ago and still hold an old reference, in the to-do for instance.

### Skills against their upstreams

Obtain exact copies of the upstreams, as the list in step 1 of
`update.md` says (never a rendered web page), and compare byte for
byte:

- each file in `skills/core/` with Metaproject's `skills/core/`;
- each imported skill with the collection named in the **Source** of
  its router row. An imported skill without a **Source** is not
  compared; *Router* reports it.

Report, among the deviations, every skill that differs from its
upstream, every one present here but not upstream, and every core
skill that is new upstream (what `update` would call *Modified*,
*Local* and *New*); a modification the conventions record is named
as known. If an upstream cannot be downloaded, ask the user to
upload it; if that is not possible either, its skills are reported
as not checked, not as conforming. `skills/personal/` is not
compared.

### Conventions

- Does it define the working language?
- Does it carry the standard conventions (v5): numeric dumps as
  files, intermediate packaging, deliveries to others first (since
  release 5.9; since 5.11, saying that the user is one of the others), and — if the project has a
  repository — git attribution without session links? Report
  missing ones for visibility; the project may have dropped one on
  purpose.
- Is the *Project-specific conventions* section present? Report
  whether it has been filled in or still holds the placeholder
  text — the section is open by design, so an unfilled placeholder
  is not an error, but it is worth the user's visibility in case
  conventions have emerged that are not yet written down.

### Comparison with the templates

The checks above name the elements the standard requires. A
maintenance release may also change wording that none of them names
(a flag in a command, a sentence in the closing protocol), so compare
the state with the current templates as well, section by section.
Skip this comparison when the state is on an older version than the
current standard: `upgrade` brings the wording in, and the report
would only fill up with what the upgrade will change anyway.

- `setup.md` with the setup template it follows:
  `templates/setup-external.md` if the project's material lives
  outside the state (a repository, a server), otherwise
  `templates/setup-standalone.md`.
- `closing-routine.md` and `interim-packaging.md` with the templates
  of the same variant as the setup's, and `parallel-branches.md` with
  its template. In a state with the layout before
  5.9, compare the corresponding sections of `setup.md` with them.
- `closing/readme.md` with `templates/closing/readme.md`. For an
  external project, compare with the template **without its
  project-zip lines**, as `create.md` says to remove them: their
  absence is not a deviation, and their presence is (see *Startup
  file* above).
- The *Standard conventions* of `conventions.md` with those of
  `templates/conventions.md`.

Sections the template leaves as placeholders (*Project setup* in
the setup, *Project-specific conventions*) are not compared, and
neither are template options that do not apply to the project (the
git convention, in a project with no repository).

The state may be in another language, name the user and the
project, and carry lines of its own. One section may hold
differences of several kinds; each difference is one of three:

- **A deviation:** a rule or a step the template has is missing, or
  something contradicts it. Say exactly what (for instance, "the
  `find` of the startup guard has no `-H`").
- **Wording only:** a sentence that says the same as the template's
  sentence, in other words. In a translated file, only a sentence
  that is not a translation of the template's current one — reworded,
  merged, split or reordered; a different but correct choice of words
  in the translation is not a difference. Not a deviation; list it
  apart (see *Report format*), so that it can be aligned. Once
  aligned, a later audit is quiet about it, and a new difference
  stands out.
- **The project's own:** what the state adds and the template does
  not have (a section of its own, project-specific lines, a clause
  added to a template sentence). Not a deviation: mention it briefly
  among what conforms, so the user sees it.

What the project's conventions record — a deviation kept on
purpose, wording kept on purpose, an addition of its own — is named
as known, not reported as news: a known addition among what
conforms, a known deviation among the deviations, marked as known.

### Project files

- Are there files in `/mnt/project/` (the Files/Knowledge
  section of the Claude project)? If so, list them — they would
  normally belong in state or project, not there.

## Report format

Present the results to the user grouped in three blocks:

1. **Conforming** — what meets the standard (briefly), including
   the project's own additions.
2. **Deviations** — what doesn't match, with enough detail for
   the user to understand what's going on, but without proposing
   fixes. A deviation may be an error or a conscious decision —
   only the user knows.
3. **Wording only** — the sentences that say the same as the
   template in other words (from *Comparison with the templates*),
   each with its section.

After presenting the report, ask the user whether they want to
address any of the deviations, or align the wording. If they do, go
on to *Fixing*.

## Fixing

**An older version comes first.** If the state is on an older
version than the current standard, do not patch it piece by piece
and fix nothing else: offer to run `upgrade.md` instead (it ends by
proposing `update`). The rest of the report will change after the
upgrade.

Otherwise, go through the deviations one at a time, in the order of
the report. For each:

1. Say what the fix would change — which file, which section, and
   what it would say afterwards — and ask the user: fix it now,
   leave it as it is, or leave it for later.
2. Apply only what the user approves. The user may approve several
   at once ("all the ones in `setup.md`"); even then, apply them one
   by one and show each.
3. A fix brings in the current wording of the template the
   comparison used (`templates/setup-*.md`,
   `templates/closing-routine-*.md`, `templates/interim-packaging-*.md`,
   `templates/parallel-branches.md`, `templates/closing/readme.md`,
   `templates/conventions.md`), in
   the language of the file being fixed, with the user's name and
   the project's slug. Change only what the deviation names — add
   the missing rule or step, replace the sentence that contradicts
   the template — and do not rewrite the rest of the section.
   Cross-references use the section names the file already uses.
4. If the user leaves a fix for later, add an entry for it to
   `/home/claude/state/pending-tasks.md` (create the file if it does
   not exist).

After the deviations, offer to align the *Wording only* sentences,
all in one question (the user may pick some). Each alignment
replaces only a sentence listed as wording only with the template's
current one (translated, in a translated file), with the user's name
and the project's slug; apply them one by one, showing each before
and after. A sentence that carries anything of the project's own (a
name, a path, a clause the template does not have) is not replaced
without showing it to the user first. Nothing else in the section
changes. Aligning is optional: wording left as it is still conforms.

Some deviations are not fixed by editing the state here:

- **The layout before release 5.9.** Ask about the move as a whole.
  With a yes: create `closing-routine.md` and `interim-packaging.md`
  from the templates of the project's variant, in the language of
  `setup.md`; move into them every line of the project's own that the
  old sections carried (an extra closing step, a backup zip),
  and show the user which ones; replace the old sections of
  `setup.md` (*Session startup*, the `interim-vN.md` inbox file,
  *Intermediate packaging*, *At the end of each session*) with the
  template's short ones; add the two documents to *State files*, to
  the on-demand list and to the router's *State documents*; offer to
  remove the router's explanations of itself (*What is a router*,
  *How to adapt this router*, the notes in italics); and point
  whatever else mentions the old sections (`closing/readme.md`, the
  conventions, personal skills) to the new place. Then check, rule by
  rule, that nothing the old sections said is missing from the new
  documents, except what the template dropped. Run `update` for
  `write-handoff.md`. If the state already moved these sections on its
  own, under these names or others, keep what it has and fix only what
  differs.
- **A startup file that records no base.** When the fix brings in the
  new guard, also write the path of the state zip this session started
  from in `/home/claude/base-zips.txt`, which the new closing check
  reads.
- **A skill that differs from its upstream.** A core skill or an
  imported skill that is not the same as its upstream: the fix is
  `update.md`, which compares them
  and asks about each difference. Offer to run it.
- **A `handoffs/readme.md`.** Propose removing it, and remove it
  only if the user agrees; if not, propose recording in the
  conventions that it is kept on purpose.
- **A gap in the handoff sequence.** Never filled. If the user
  confirms that the handoff is lost for good, write a tombstone, as
  the closing routine template describes (a file
  `handoffs/handoff-YYYYMMDD-vK.md`, with today's date, titled
  `# Handoff vK — lost`); otherwise leave the gap as it is.
- **A rule the template says to copy into the project's
  repository** (the git attribution, into its `CLAUDE.md`): fix it
  there, in the repository, and commit and push it as the closing
  protocol says.
- **What only the user can change:** the Claude project
  instructions and the files in `/mnt/project/`. Tell the user what
  to change there, and why.

When the user leaves a deviation or some wording as it is on
purpose, propose recording the decision in the *Project-specific
conventions* of `conventions.md`; propose the same for the
project's own additions the audit found. Name the section and
describe each in a line; do not copy the text there. The next audit
then names them as known, instead of judging them again. When fixing is over, write in the new handoff, at close,
what was fixed and what was left.
