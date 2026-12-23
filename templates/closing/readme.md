# Session startup — {{PROJECT_NAME}}

{{USER_NAME}} uploads the zips for this session: always the **state**
zip, and also the **project** zip if the project travels with state
(standalone). They must be decompressed to their canonical paths, BUT
ONLY ONCE PER SESSION, in your first turn.

**Why "only once":** if you read these instructions again mid-session
(because the orchestrator reinjects instructions on every turn,
because you re-read them, or for any other reason) and run the
`unzip` again, you would overwrite on disk all the work done so far:
the uploaded zips are the INCOMING state, not the current one.
Treating this startup as a recurring order destroys state. To make
that IMPOSSIBLE, the decompression sits behind a guard: it only
happens if state is not deployed yet.

The guard checks whether `/home/claude/state/setup.md` already
exists. If it does, state is already deployed in this session and
nothing must be decompressed. If it does not, this is your first
turn: decompress. (The guard is anchored to `setup.md` because it is
always present and the closing routine never moves or renames it.)

```bash
if [ ! -f /home/claude/state/setup.md ]; then
  # Uploads arrive in /mnt/user-data/uploads/ or, in some environments,
  # in /mnt/user-data/attachments/<session>/<hash>-name or
  # /root/.claude/uploads/<session>/<hash>-name: look in all three.
  # Newest first, so that a zip left over from an earlier session never wins.
  # -H: an upload folder may be a symbolic link; follow it.
  find_zips() {
    find -H /mnt/user-data/uploads /mnt/user-data/attachments /root/.claude/uploads \
         \( -name "{{PROJECT_SLUG}}-$1-*.zip" -o -name "*-{{PROJECT_SLUG}}-$1-*.zip" \) \
         -printf '%T@ %p\n' 2>/dev/null | sort -rn | cut -d' ' -f2-
  }
  S=$(find_zips state)
  P=$(find_zips project)
  echo "State zip(s), newest first:";   echo "$S"
  echo "Project zip(s), newest first:"; echo "$P"
  # A zip with a branch letter (…-v38b.zip) is the state of ONE branch of
  # a session, not the merged one: never deployed without confirmation.
  if echo "$S" | head -1 | grep -Eq -- '-v[0-9]+[a-z](-interim)?\.zip$'; then
    echo "STOP: the newest state zip is a branch's. Ask the user."
  elif [ -n "$S" ]; then
    unzip -qo "$(echo "$S" | head -1)" -d /home/claude/
    # What this session started from: the close, and a merge, need it.
    echo "$S" | head -1 > /home/claude/base-zips.txt
    if [ -n "$P" ]; then
      unzip -qo "$(echo "$P" | head -1)" -d /home/claude/
      echo "$P" | head -1 >> /home/claude/base-zips.txt
    fi
  else
    echo "STOP: no state zip found. Ask the user."
  fi
fi
```

If the guard found no state zip, stop and ask {{USER_NAME}}. If it
listed more than one zip of a kind, it used the newest: tell
{{USER_NAME}} which one and confirm it before going on. If it was the
wrong one, nothing has been edited yet: move `/home/claude/state/`
aside, decompress the right zip by hand, and write its path in
`/home/claude/base-zips.txt`. The same goes for the
project zip in a standalone project: if it is missing, ask for it.

If it stopped because the newest state zip is a branch's (a letter
after the number), the zips are probably the wrong ones: a session
starts from the merged state (`…-v38.zip`). Ask {{USER_NAME}} for it.
Only if {{USER_NAME}} confirms that this session continues that
branch (the rescue of its interim packaging, say), decompress it by
hand, recording its path as above.

Then — always, whether you decompressed now or state was already
deployed — read, in this order:

1. `/home/claude/state/setup.md` — how to work, and what to read
   when closing, including the check for **inbox files** (files whose
   mere presence means something is pending), the only imperative
   reads.
2. `/home/claude/state/handoff.md` — state of the previous session. If
   it is a **merge index** (a session run in branches), read every
   branch handoff it lists, in `handoffs/`, right after it: they are
   part of it.
3. `/home/claude/state/conventions.md` — project conventions (read
   preventively: they apply to any work).
4. `/home/claude/state/router.md` — the index of skills and
   documents, and when to read each.

The rest of state (`agents.md`, `todo.md`, `skills/`, `handoffs/`,
etc.) is for on-demand reference; `setup.md` explains when.

Once you have read them, and only once per session, **set a
provisional title for the conversation**, so that {{USER_NAME}} can
tell sessions apart in the list of chats: `<project> v<number>`, for
instance `Novel v12`, with no topic yet. The number is this session's: the
incoming handoff's plus one, with its letter in a branch (`v12b`).
Settle it after checking the inbox files, not before: if an
`interim-vK.md` exists, this is a rescue, and the number is K. Only
{{USER_NAME}} knows that a session is a branch: if you learn it after the
title is set, correct the title at once, without asking. The merging
branch closes vM, and its final title, like its zip, says vM. Set it without asking, if
the environment has a tool to rename the conversation, and say so in
the reply in which you say where things stand; if it has none, give
it there to be copied by hand. Do not ask for a topic: a question
left unanswered leaves anything in the title. When you understand
what the session is about, which may take several turns, complete
it, `<project> v<number> — <topic>` (`Novel v12 — chapter 3`), set the same way
and said in one line; {{USER_NAME}} may ask for another. If the topic
changes later, you may change it again. Never hold up the work for
the title. At the close, the closing routine proposes the final one,
with the whole session in view.

If an edit of yours "reverts" to an old version mid-session, do NOT
assume {{USER_NAME}} uploaded state again: it is the reinjection bug.
Do not decompress again; restore from your work and carry on.
