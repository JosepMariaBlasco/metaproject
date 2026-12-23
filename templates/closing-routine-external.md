# Closing routine — {{PROJECT_NAME}}

Read this, whole, when the user has asked for the close or confirmed
it, and only then (see *At the end of each session* in `setup.md`: a
pause is not a close). Follow the steps in order. If this session is
a branch, or merges branches, read `parallel-branches.md` too.

* Update `/home/claude/state/agents.md` if the project's structure has changed.

* Make sure the session's work on the project has left the session,
  as *Project setup* in `setup.md` says: in a repository, every
  change committed and pushed; from a read-only source, the files it
  names packaged and delivered together with the state zip. Work left only in this
  session's copy of the project is lost with the session. Name those
  files so that nothing takes them for zips of the state: never
  matching `{{PROJECT_SLUG}}-state-*` or `*-{{PROJECT_SLUG}}-state-*`
  (the startup and the check below would take them for the state
  zip), and never ending in `-interim.zip` (the close removes those).

* **Session numbers.** Sessions are numbered with an absolute
  counter: a monotonic number that increments once per session
  across the whole project history, not a per-day counter. In this
  document, **vN** is the number of the *incoming* handoff — the
  `handoff.md` you read at startup, written by the previous session
  — and **vM** is *this* session's number: vM = v(N+1), except in a
  rescue session, where vM is the number of the interrupted session
  (see the `interim-vN.md` inbox file). Each handoff is archived
  under the number and date of the session that wrote it.

* **Verify handoff continuity before archiving.** Take the numbers
  from the file names, not from the order of a listing: sorted by
  name, the archive goes by date, and on the same day `v10` comes
  before `v9`.

  ```bash
  H=/home/claude/state/handoffs
  mkdir -p "$H"
  ls "$H" \
    | sed -n 's/^handoff-[0-9]\{8\}-v\(0\|[1-9][0-9]*\)\.md$/\1/p' \
    | sort -n \
    | awk 'function gap(a, b) { print "missing: v" a (a < b ? " to v" b : "") }
           NR == 1 && $1 > 1    { gap(1, $1 - 1) }
           NR > 1 && $1 == p    { print "twice: v" p }
           NR > 1 && $1 > p + 1 { gap(p + 1, $1 - 1) }
           { p = $1 }
           END { print (NR ? "highest archived: v" p : "no archived handoff") }'
  ls -A "$H" | grep -v -E '^handoff-[0-9]{8}-v(0|[1-9][0-9]*)([a-z]|-recovered)?\.md$' \
    || echo "nothing else in handoffs/"
  ```

  The first part reports every missing number, any number that two
  handoffs share, and the highest archived. A tombstone counts as
  its number; a `-recovered` copy counts only beside its tombstone,
  so it is not counted twice, and the handoffs of a session run in
  branches (`vNa`, `vNb`…) only beside their index, `vN`. Confirm that nothing is missing or
  repeated and that the incoming handoff's number vN is exactly the
  highest archived plus one (v1, if there is no archived handoff). A
  chain whose first handoff is v0 is counted from there.
  If you find a gap or any other break in the sequence, **stop**: do
  not archive, do not package, do not close. Tell the user exactly
  what you found and wait for their explicit decision.

  The second part lists anything in `handoffs/` that is not a
  handoff; the folder holds handoffs only. Tell the user about
  anything it lists, except a subfolder that the conventions or
  `setup.md` record as a closed chain of handoffs: another chain,
  absorbed by this one, or this chain's own earlier numbering, kept
  apart because its numbers repeat the present ones. A `readme.md` there was left by a state older than release
  5.7: it can be removed with the user's agreement (`audit`
  offers it).

  If the user confirms that a missing handoff is lost for good,
  write a **tombstone** in its place, so that the sequence is
  continuous again and the loss is recorded where it happened: a
  file `handoffs/handoff-YYYYMMDD-vK.md` (K the missing number; the
  date, today's) containing only a title `# Handoff vK — lost` and a
  line saying when the loss was confirmed and what is known about
  it. A tombstone is never replaced, even if the handoff turns up
  later — the recovered handoff is archived next to it with a
  `-recovered` suffix.

* **Archive the handoff by copy, never by move,** so that state is
  never left without a `handoff.md`, not even for an instant:

  1. Copy `/home/claude/state/handoff.md` to
     `/home/claude/state/handoffs/handoff-YYYYMMDD-vN.md` (date and
     number of the incoming handoff). Verify the copy exists.
  2. Only then overwrite `/home/claude/state/handoff.md` with the
     new handoff, reflecting what was done in this session (whose
     number is vM). If an `interim-vM.md` exists, fold its content
     into the new handoff and delete it.

* **Summarise the session, propose its final title, and wait.** With
  the new handoff written, the whole session is in view. Give
  {{USER_NAME}} a short summary of it, as the handoff tells it (what
  was done, what is left open), and propose a final title, of the form
  `<project> v<number> — <topic>`, with this session's number, vM
  (with its letter in a branch that does not merge), and as its topic what the session
  actually did: its main result, or the two or three that matter,
  short enough to read in the list of chats. If the current title
  already says that, say so. Then **wait for the answer before
  packaging**: what follows may bring something for the handoff (a
  correction, something left out, a decision). Add it to the new
  handoff, and only then package. With a yes to the title, set it,
  if the environment has a tool to rename the conversation; if it has
  none, the proposed title is there to be copied by hand.

* Package the complete state zip (all files in
  `/home/claude/state/`, not just the ones that changed). Name:
  `{{PROJECT_SLUG}}-state-YYYYMMDD-vM.zip` (this session's number,
  vM). Make sure the output directory exists and holds no interim
  zips of this session any more, and always package
  from `/home/claude/` so that the zip contains `state/` as its root
  directory.

  How the files reach {{USER_NAME}}: if the environment gives you a
  tool for sending files to the user, deliver every file with it,
  the loose `closing/readme.md` included, even when
  `/mnt/user-data/outputs` is also shown (at worst a file arrives
  twice). Package in `/mnt/user-data/outputs` as below; only if it
  cannot be written, use another writable directory (the session's
  scratchpad, say), written out in full in every command of this
  document and of `interim-packaging.md`.

  Remove this session's interim zips first, if there are any, in a
  command of its own and with the path written out, never through a
  shell variable: the environment's safety check refuses a whole
  command whose `rm` target is a variable (were it empty, the target
  would be `/`), and then nothing else in that command runs, the
  packaging included. Look first:

  ```bash
  ls /mnt/user-data/outputs/*-interim.zip 2>/dev/null
  ```

  Only if that lists any, alone:

  ```bash
  rm -f /mnt/user-data/outputs/*-interim.zip
  ```

  Then package:

  ```bash
  mkdir -p /mnt/user-data/outputs
  cd /home/claude && zip -r /mnt/user-data/outputs/{{PROJECT_SLUG}}-state-YYYYMMDD-vM.zip state/
  ```

* **Verify that the outgoing state zip keeps every archived
  handoff** the incoming one had, unchanged. Handoffs have been lost
  before by erosion between repackagings, not only by a single
  failure. The incoming state zip is the one this session started
  from, which the startup recorded in `/home/claude/base-zips.txt`,
  first line (if that file does not exist, write the path there
  yourself; the newest upload may not be it):

  ```bash
  IN=$(head -1 /home/claude/base-zips.txt)
  OUT=/mnt/user-data/outputs/{{PROJECT_SLUG}}-state-YYYYMMDD-vM.zip
  handoffs() {
    unzip -v "$1" | awk '$8 ~ /^state\/handoffs\/.*handoff-.*\.md$/ { print $8, $7 }' | LC_ALL=C sort
  }
  if [ -f "$IN" ] && [ -f "$OUT" ]; then
    echo "Incoming: $IN ($(handoffs "$IN" | wc -l) archived handoffs)"
    echo "Lost or changed:"; LC_ALL=C comm -23 <(handoffs "$IN") <(handoffs "$OUT")
    echo "New:";             LC_ALL=C comm -13 <(handoffs "$IN") <(handoffs "$OUT")
  else
    echo "STOP: incoming or outgoing zip not found"
  fi
  ```

  Nothing may be lost or changed, and the new ones must be exactly the
  handoff just archived, plus the tombstones and `-recovered` copies
  archived this session (and, in a merge, one for each branch).
  There are two exceptions, and the handoff names both. In the close
  of the session that moved a closed chain into a subfolder of
  `handoffs/` (see the second part of the continuity check), each of
  its handoffs appears as lost at its old path and new in the
  subfolder, with the same CRC: check that they pair up one to one.
  And a file that the continuity check listed as not a handoff, and
  that was moved out of `handoffs/` with the user's agreement, appears
  as lost.
  Otherwise, stop and tell the user. If there is no incoming state zip
  (the first close of a project just created or migrated), skip this
  check.

* Deliver the state zip, and deliver `/home/claude/state/closing/readme.md`
  **loose**, as a file of its own outside the zip, so that
  {{USER_NAME}} has it at hand before anything is decompressed next
  session. It cannot be read from inside the state zip without
  first decompressing — the very thing it explains how to do — so it
  travels both ways: inside the zip (canonical copy) and loose at
  every close.
