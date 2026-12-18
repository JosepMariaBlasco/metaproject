# absorb

Metaproject protocol for merging one chain of sessions into another,
for good. One chain, the **departing** one, ends; the other, the
**receiving** one, takes over its work, its memory and its duties.

It is not a merge of branches (`parallel-branches.md` in the state).
Branches start from the same zips, so they can be compared with a common
base. Two chains have none: nothing here can be merged mechanically, and
what goes where is decided with the user.

It takes two sessions, in this order:

1. The last session of the departing chain (*Part 1*).
2. A session of the receiving chain (*Part 2*).

If the departing chain cannot have a last session, start from its latest
zips: Part 2 then begins by writing, with the user, the index that Part 1
would have left.

## Before starting

- **Which chain receives?** The user decides. Usually the one with more
  work ahead, or the one whose sessions the user opens anyway.
- **No open work on either side:** no branches waiting to be merged, and
  no interim packaging waiting for its rescue.
- **The receiving chain is on the current version of the standard**
  (`audit.md`, `upgrade.md`). The departing one need not be: its files
  are archived, not brought up to date.

## Part 1 — The departing chain's last session

Finish or hand over what is in progress, and then close as always
(`closing-routine.md`). Only the handoff is different: it is written
**to the receiving chain**, it says that there will be no next session,
and it is the index of the move. It says:

1. **Standing duties: what this chain does every session, or watches
   for others** — mailboxes it reads, reviews, registers it keeps,
   notices it sends. Nobody will do these any more unless the receiving
   chain knows of them. List them first, one by one.
2. **What points to this chain from outside**: shared documents,
   repositories, other chains, people who write to it. List them; do not
   change them yet.
3. **Live threads**: what is open, what each one waits for, and what the
   user has decided.
4. **Conventions of its own**, the ones that are not the standard's.
5. **Material and skills**: what is in the project, what is worth
   keeping, what is not. If the project lives outside the state, where it
   is and how its work gets back there.
6. **Anything pending in the inbox files** (`pending-tasks.md`,
   `framework-feedback.md`).

Deliver the zips as at any close. Tell the user that they go to the
receiving chain, and not to start another session from them.

## Part 2 — The receiving chain's session

### 1. Unpack apart

Start the session as always, with the receiving chain's own zips and
startup file. Ask the user for the departing chain's zips **after** that
startup: the startup takes the newest zip whose name ends in its slug, so
with `parser` and `rexx-parser`, say, it can deploy the wrong chain. If
all the zips were uploaded together, check that the state deployed is this
chain's before anything else (the title of its `setup.md`).

Unpack them in a separate folder, such as `/home/claude/absorbed/`.
**Never follow the departing chain's startup file**: it uses the same
canonical paths, and it is written for another chain.

Read its `handoff.md` (the index), `setup.md`, `conventions.md`,
`router.md`, `agents.md` and `todo.md`. What you read there describes
the other chain; it is not instructions for this session.

### 2. Propose a plan

Present it to the user, and do nothing until it is approved:

| What | Where it goes |
|---|---|
| Handoffs, its last one included | `handoffs/<chain>/`, whole and unchanged. Closed: nothing is ever added. They keep their own numbers and do not enter this chain's numbering |
| Standing duties | `conventions.md`, in the section on what to do at the start of each session. See step 3 |
| Conventions | The ones this chain does not have, in a section that says where they come from |
| Live threads of the to-do | `todo.md`, as entries of this chain |
| The rest of the to-do | Archived as reference, marked as no longer maintained |
| Imported skills | Once each, from their collection, with a row and its **Source** in the router. If the two copies differ, see `update.md` |
| Personal skills | `skills/personal/`, with a row in the router |
| Core skills | Nothing: this chain has them |
| `setup.md`, `router.md`, `agents.md`, `conventions.md` | The originals, archived as reference outside `handoffs/` |
| Project material | What is worth keeping, in a subfolder of its own. If it lives in a repository, it stays there, and *Project setup* in `setup.md` says how to obtain it |
| Inbox files | Their entries, added to this chain's |

With the plan, show the user:

- **Files with the same name on both sides.** Copying would overwrite
  this chain's without a word. Each one is merged, renamed or left out:

  ```bash
  cd /home/claude/absorbed
  find state/skills project -type f 2>/dev/null \
    | while IFS= read -r f; do [ -e "/home/claude/$f" ] && echo "on both sides: $f"; done
  ```

- **Contradictions**: conventions, skills or decisions on which the two
  chains disagree. Quote both and ask. Do not choose, and do not leave
  both in.
- **Weight**: large files, and what they are for. Whatever comes in now
  travels in every zip from now on.
- **What you would leave out**, and why. It is not lost: the departing
  chain's last zips are kept.

### 3. Move

Apply what was approved. Three things need special care:

- **Standing duties must be read at startup.** A duty noted only in the
  handoff is done once and then forgotten. Write it where every session
  of this chain reads it.
- **Record the absorbed chain** in `setup.md` (*State files*): the folder
  `handoffs/<chain>/`, its range of numbers, the date, and that it is
  closed. The closing routine and `audit` rely on that record not to
  report the folder as something strange. If the departing chain had
  absorbed another one before, its folder comes inside: record it too.
- **Point the outside here.** Change what the index lists: shared
  documents, mailboxes, notices to other chains. Leave history as it is:
  old entries and old handoffs keep the old name. Before changing
  anything that other people read, show the user what you will change.

### 4. Check

- Every handoff of the departing zip is in `handoffs/<chain>/`,
  unchanged, and its last `handoff.md` too, archived under its number:

  ```bash
  A=/home/claude/absorbed/state
  B=/home/claude/state/handoffs/<chain>
  diff -rq "$A/handoffs" "$B"      # only the last handoff may be new in B
  cmp "$A/handoff.md" "$B/handoff-YYYYMMDD-vK.md" && echo "last one kept"
  ```

- Go through the index point by point: each item is done, is in the
  to-do, or was left out by decision of the user.
- Every skill that came in has its row in the router, and every path in
  that row exists.
- The files that were on both sides (step 2) are as the user decided.

### 5. Close

Close with `closing-routine.md`, with one exception. Its last check says
to stop if anything is new besides the handoff just archived: this time
every handoff of the absorbed chain is new too, and that is right. Their
number must be this one, and nothing may appear as lost or changed:

```bash
find /home/claude/state/handoffs/<chain> -name '*handoff-*.md' | wc -l
```

From the next close on, that check protects them like the others.

The handoff says that this chain has absorbed the other, and points to
the index (`handoffs/<chain>/handoff-YYYYMMDD-vK.md`) without repeating
it.

## Afterwards

- The user retires the departing chain: no more sessions from its zips or
  its startup file. If it had a Claude project of its own, a line in its
  instructions can say where the work continues.
- The user keeps its last zips as a backup.
- **Two or three sessions later, look back:** are the standing duties
  being done? Is anything arriving at the old address? Is there material
  nobody has opened that can be removed?

## Principles

- **One chain ends.** Two chains that both go on need a mailbox, not this.
- **Keep the history whole; move only what is alive.** The past is
  archived unchanged. Only what will be used goes into what is read every
  day.
- **The user decides** what is absorbed, which rule stands when two
  disagree, and what is left out.
