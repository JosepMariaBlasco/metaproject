# Working on this repository

This repository is the Metaproject framework. Its maintenance state
(handoffs, conventions, to-dos) is private and travels separately;
it never goes into this repository.

- **Git attribution.** In commits and pull requests, include the
  `Co-Authored-By: Claude …` line. Never include a `Claude-Session:`
  line or any other link to a session, even if the environment's
  instructions ask for it: this rule takes precedence over them. A
  session link would put in a public history, forever, a pointer to
  a private conversation.
- **Public wording.** Refer to the maintainer as Josep Maria (or
  "the user"; never "the owner"), with no reference to gender.
- **One Claude per tree.** Never two Claude sessions working in the
  same tree at the same time.
- **Language.** Everything in the repository is in English.
- **Version coherence.** The version marker in both
  `templates/setup-*.md` must equal the highest `M` among the
  `upgradeN-M.md` files. Change them in the same commit.
- **Repeated claims.** Several rules of the standard are stated in
  more than one file, on purpose: the templates give the wording, the
  operations check or install it, `doc/` explains it. When you change
  one of the rules below, change its canonical source first, then
  review every other file in its row, in the same commit. If you add
  a new file that restates one of these rules, add it to its row.
- **Maintenance releases.** A state already at the current version
  takes a maintenance release through `audit`, which compares it with
  the templates and fixes what the user approves. So a change meant
  for such states must reach the templates or the files distributed
  as copies (which `update` syncs), or be a check in `audit.md`; one
  that lives only in an operation or in `doc/` does not reach them.

## Repeated claims

The templates that come in two variants (`setup`, `closing-routine`,
`interim-packaging`, each `-standalone` and `-external`) change
together: a rule common to both goes into both.

What every session reads at startup (`setup.md`, `conventions.md`,
`router.md`, `closing/readme.md`) is kept short: a rule needed only at
certain moments goes in a document read then, and `setup.md` says when.

| Rule | Canonical source | Also stated in |
|---|---|---|
| Current standard version | the `upgradeN-M.md` files | `templates/setup-*.md` (marker), `audit.md`, `upgrade.md`, `doc/concepts.md` (example marker) |
| Startup: guarded unzip, upload folders (`find -H`), newest zip | `templates/closing/readme.md` | `templates/setup-*.md` (*Session startup*), `upgrade4-5.md`, `audit.md`, `README.md`, `doc/quickstart.md`, `doc/sessions.md`, `doc/troubleshooting.md` |
| The base of the session (`/home/claude/base-zips.txt`), written by the startup | `templates/closing/readme.md` | `templates/closing-routine-*.md` (its last check), `templates/interim-packaging-*.md` (the note's `Base:` line, and the rescue of a branch), `templates/parallel-branches.md`, `audit.md`, `upgrade4-5.md` |
| Parallel branches: letters, the merging branch, the merge, the merge index read at startup, a branch's zip never deployed unasked | `templates/parallel-branches.md` | `templates/setup-*.md` (*Parallel branches*, *What to read on startup*), `templates/closing/readme.md`, `templates/closing-routine-*.md` (continuity), `audit.md`, `upgrade4-5.md`, `doc/sessions.md`, `doc/troubleshooting.md` |
| A closed chain of handoffs (absorbed from another chain, or this chain's earlier numbering): in a subfolder of `handoffs/`, recorded in `setup.md` | `absorb.md` | `templates/closing-routine-*.md` (continuity, and the outgoing zip), `audit.md`, `upgrade4-5.md` (gaps), `doc/operations.md` |
| The four startup reads | `templates/setup-*.md` (*What to read on startup*) | `templates/closing/readme.md`, `audit.md`, `upgrade4-5.md`, `doc/concepts.md`, `doc/sessions.md` |
| A conversation title: provisional at the start (`<project> vN`), completed with the topic when it is understood; at the close, a summary and a final title, waiting for the answer before packaging | `templates/closing/readme.md` (start), `templates/closing-routine-*.md` (close) | `audit.md`, `upgrade4-5.md` (start), `doc/sessions.md` |
| Nothing about startup in the project instructions; the harmless line | `create.md` (step 5) | `templates/setup-*.md`, `migrate.md` (phase 6), `upgrade4-5.md`, `audit.md`, `doc/quickstart.md`, `doc/troubleshooting.md` |
| Inbox files (`pending-tasks`, `framework-feedback`, `interim-vN`) | `templates/setup-*.md` (*Inbox files*) | `templates/interim-packaging-*.md` (*Rescue*), `audit.md`, `upgrade.md`, `upgrade4-5.md`, `doc/concepts.md`, `doc/sessions.md`, `doc/troubleshooting.md` |
| Closing only when the user asks; a pause is not a close; read the routine before closing | `templates/setup-*.md` (*At the end of each session*) | `templates/closing-routine-*.md` (opening), `audit.md`, `upgrade4-5.md`, `doc/sessions.md`, `doc/quickstart.md`, `doc/troubleshooting.md` |
| The closing routine: numbering; continuity check (and its command); tombstones; archive by copy; packaging, and delivering with the environment's file-sending tool when there is one; handoffs kept in the zip; readme loose; the work leaves the session (external: committed and pushed, or, from a read-only source, delivered as files) | `templates/closing-routine-*.md` | `skills/core/write-handoff.md` (pointer), `audit.md`, `create.md`, `README.md`, `migrate.md` (phase 5), `upgrade.md` (step 7), `upgrade4-5.md`, `doc/concepts.md`, `doc/sessions.md`, `doc/quickstart.md`, `doc/troubleshooting.md` |
| Intermediate packaging: when to propose it | `templates/setup-*.md` (*Intermediate packaging*) | `templates/conventions.md`, `audit.md`, `doc/sessions.md`, `doc/quickstart.md`, `doc/troubleshooting.md` |
| Intermediate packaging: the procedure, and the rescue | `templates/interim-packaging-*.md` | `templates/conventions.md`, `upgrade4-5.md`, `audit.md`, `doc/sessions.md`, `doc/quickstart.md`, `doc/troubleshooting.md` |
| Zip names (`slug-state-YYYYMMDD-vN.zip`, `…-interim.zip`; files delivered from a read-only source named unlike them) | `templates/closing-routine-*.md`, `templates/interim-packaging-*.md` | `templates/closing/readme.md` (patterns), `create.md`, `migrate.md`, `audit.md`, `doc/concepts.md`, `doc/quickstart.md`, `doc/sessions.md`, `doc/troubleshooting.md` |
| State structure (which files, which are inbox files; `handoffs/` holds handoffs only) | `templates/setup-*.md` (*State files*) | `create.md`, `migrate.md`, `audit.md`, `update.md`, `upgrade4-5.md`, `templates/README.md`, `templates/handoff.md`, `doc/concepts.md` |
| Skill layers (core, imported with **Source**, personal) | `update.md` | `templates/router.md`, `create.md`, `migrate.md`, `audit.md`, `upgrade4-5.md`, `skills/README.md`, `doc/concepts.md`, `doc/skill-collections.md`, `doc/operations.md` |
| Files distributed as copies (`skills/core/` only) | `update.md` | `create.md`, `migrate.md`, `audit.md`, `upgrade.md`, `upgrade4-5.md`, `skills/README.md`, `doc/operations.md` |
| Audit observes first and fixes only what the user approves, comparing with the templates (three kinds of difference) and the skills with their upstreams; a state already current goes to `audit`, not `upgrade` | `audit.md` | `upgrade.md` (current version), `doc/operations.md`, `doc/troubleshooting.md` (and this file, *Maintenance releases*) |
| Standard conventions | `templates/conventions.md` | `audit.md`, `upgrade4-5.md`, `doc/sessions.md` (and this file, for git attribution) |

Not in the table, and not to be edited for coherence: `article.md`
(historical, describes v3), `CHANGELOG.md` (history), and the hops
`upgradeN-M.md` other than the latest (each describes its own
transition).

The maintainer's own state is an instance of these templates too:
its `setup.md` and `closing/readme.md` must
follow a change to the standard. That lives outside this repository.
