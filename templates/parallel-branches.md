# Parallel branches and merging — {{PROJECT_NAME}}

Read this when {{USER_NAME}} runs this session as a branch, when this
session merges branches, or when the incoming `handoff.md` is a merge
index. Session numbers (vN, vM) are defined in `closing-routine.md`.

{{USER_NAME}} may run several sessions at the same time, all started
from the same zips. Each one is a **branch** of session vM: `vMa`,
`vMb`, `vMc`… One of them, the one {{USER_NAME}} names, is the
**merging branch**: it puts the others' work together and closes vM.
If you have not been told your letter, or which branch merges, ask.

## Working as a branch

A branch works as any session does, with these additions.

- **Know the base.** The base is the zips every branch started from,
  recorded in `/home/claude/base-zips.txt`. All the branches must have
  the same one: say in your first reply which it is. In the rescue of a
  branch that file names the interim zips instead, and the base is in
  the `Base:` line of the interim note.
- **Claim before working.** The branches cannot see each other. If they
  share a place they can all write to (a repository), keep a table
  there (`claims.md`): branch, piece of work, files it will change,
  since when. Read it again before *proposing* work, not only before
  starting it; add your row, and publish it, before you start; remove
  it when the work is finished. If there is no such place, tell
  {{USER_NAME}} what you are about to change, and ask what the others
  are doing.
- **An overlap** (another branch has claimed the same work, or a file
  you need): stop and tell {{USER_NAME}}. If it is accepted, say so in
  your row and leave the other branch a note of what you changed, and
  where. In a repository, bring in the others' work before changing a
  shared file, and again before pushing. If it is the user who commits
  your files, compare the version you started from with the
  repository's latest before handing them over.
- **Lessons.** What you learn that the others need (a trap, a fix to
  something they also use) goes in the shared place, under *Lessons*,
  when you learn it, not at the close.
- **Shared chores** (reading a mailbox, periodic reviews, a register
  kept for everyone) are the merging branch's. The others leave them
  alone unless {{USER_NAME}} says otherwise.
- **Handing work over.** A branch that passes work to another writes a
  brief with what the other's state does not have: what to build on,
  what has been decided, results to compare with. Check that the brief
  has really been published.
- **Names.** Every file handed to {{USER_NAME}} carries the piece of
  work it belongs to, so that two branches never deliver two files with
  the same name.
- **Additions to shared lists** (the to-do, a register) are marked with
  your branch (`(vMb)`), and nobody rewrites a shared file wholesale:
  that makes the merge a manual job.

## Closing a branch that does not merge

Follow `closing-routine.md`, with these differences:

- The handoff is titled with the branch (`# Handoff — DD/MM/YYYY
  (vMb)`), says which session it branched from, and has a section *For
  the merge*: which files of the state, and of the project, it changed.
- The zips carry the branch (`{{PROJECT_SLUG}}-state-YYYYMMDD-vMb.zip`).
  They go to the **merging branch**, not to the next session: say so
  when you deliver them.
- No claim of yours is left, except for work left unfinished: then the
  row stays and says what is pending, and so does the handoff.

An interim packaging is named after the branch too (`interim-vMb.md`,
`…-vMb-interim.zip`), and its rescue continues that branch.

## Merging

Propose an interim packaging of your own branch first: the merge comes
last, when the context is fullest. Then do a three-way merge, as git
does, against the base.

**Make sure you have the real base.** It is the closed zips every branch
started from, normally the previous session's (`…-v(M-1).zip`): never
a zip of vM, so never one with a branch letter or `-interim`. If your
own branch was rescued, `base-zips.txt` names its interim zips: take the
base from the `Base:` line of the interim note, and if you do not have
those zips, ask {{USER_NAME}} for them. Merging against an interim zip
silently loses what your branch did before it, and no conflict shows.

1. **Unpack** the base and each of the other branches' zips into
   separate scratch folders, never over `/home/claude/state/` or the
   project. If a branch is missing, ask for it; do not merge without it
   unless {{USER_NAME}} says so.
2. **Compare** each branch with the base (`diff -rq`):
   - changed by one branch only: take that version;
   - changed by several in the same way (they all archive the incoming
     handoff): check that the copies are identical;
   - changed by several in different ways: `diff3 -m mine base theirs`,
     and resolve every conflict by hand, keeping what each branch
     added. With more than two branches, merge them one at a time:
     `mine` is the result of the previous merge, the base is always the
     same. For a file that one branch rewrote wholesale, re-apply by
     hand what the others added, which their `diff` against the base
     shows;
   - new in several branches under the same name: if they differ, there
     is no base to compare with. Use `/dev/null` as the base, or, if they
     are two different things, keep both under different names;
   - deleted (or renamed) by one branch and changed by another: `diff3`
     cannot help. Ask {{USER_NAME}} which of the two stands.
3. **The project**: if it travels in a zip, the same way (it is usually
   a union). If it lives in a repository, the branches' work is already
   there: check that everything each handoff says is pushed is there.
4. **The handoffs.** Archive the incoming one once, as always. Write
   your own branch handoff, and archive it and the other branches'
   ones, unchanged, as `handoffs/handoff-YYYYMMDD-vMx.md`. Then write
   `handoff.md` as the **merge index** of vM. It opens, in bold, by
   telling the next session to read every branch handoff first, and
   lists them. After that it says only what shows when they are put
   together: files touched by several branches, conflicts and how they
   were resolved, work that passed from one to another, claims left
   open. It does not summarise the branch handoffs.
5. **Check, before packaging:** no conflict markers; every line each
   branch added, your own included, is in the result, or was left out on
   purpose and the index says so; every claim left is explained in a
   branch handoff; no interim note (`interim-v*.md`) in the state.
6. **Package** as `closing-routine.md` says, with the plain number
   (`…-vM.zip`). Its last check must list, as new, the incoming handoff
   and one handoff for each branch. Tell {{USER_NAME}} that only these
   zips start the next session; the branches' ones are kept as
   backups.

## After a merge

The next session is v(M+1). It reads the index and, right after it,
every branch handoff it lists: they are part of the incoming handoff.
At its close it archives the index as `handoff-YYYYMMDD-vM.md`, beside
the branches' ones. `vMa`, `vMb`… do not count in the continuity check:
the number vM is the index's.
