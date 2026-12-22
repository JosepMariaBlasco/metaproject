# How a session works

A session has three moments: the start, the work, and the close.
Sometimes there is a fourth, when a session runs long.

```
  ┌───────────┐     ┌──────────┐     ┌──────────┐
  │   START   │ ──► │   WORK   │ ──► │  CLOSE   │
  └───────────┘     └──────────┘     └──────────┘
   upload zips        as usual         new handoff
   + readme.md        │                new zips
   unpack once        ▼                + readme.md
   read 4 files     interim packaging
                    (long sessions)
```

## Start

You upload the state zip (and the project zip, if the project is
standalone) together with `readme.md`. Claude follows the readme:

1. **Unpack, once.** The readme unpacks the zips only if the state
   is not already there. This guard matters: some versions of the
   Claude app re-send the project instructions on every turn, and
   startup steps can get repeated; an unpack repeated in the middle
   of a session would replace the work done so far with the old zip.
   With the guard, repeating it does nothing. (That is also why the
   unpacking lives in the readme and not in the project
   instructions.)
2. **Read four files:** `setup.md`, `handoff.md`, `conventions.md`
   and `router.md`.
3. **Check the inbox files** — pending tasks, framework feedback, an
   interim note — and tell you about any of them.

Then Claude tells you where things stand, and you decide what to do.
It also gives the conversation a provisional title, such as
`Novel v12`, so that you can tell your sessions apart in the list of
chats, and completes it with the topic, `Novel v12 — chapter 3`,
once it understands what the session is about. It sets them where the
app lets it, without asking; otherwise you can copy them.

## Work

You work as you normally would. Claude looks things up in the state
when it needs them, following the router. If something comes up that
belongs to the framework rather than the project, Claude may propose
noting it in `framework-feedback.md`; it never does so on its own.

You do not need to phrase things in any special way. If something you
say in passing is for someone else — a note for another project, a
reply to a person — Claude should notice, do that first, and show you
the result. A message to a person is only sent if you ask for it.

## Close

Closing is always your decision. Saying you are taking a break is not
a close; asking Claude to close is (or saying yes when Claude
proposes it). When you ask, Claude reads the closing routine
(`closing-routine.md`, in the state) and:

1. **Checks the handoff history** for gaps. If a handoff is missing,
   it stops and asks you. If you confirm it is lost for good, it
   leaves a *tombstone* in its place — a short file that records the
   loss — so the history stays continuous.
2. **Archives the current handoff by copy**, and only then writes the
   new one, describing this session. With the whole session in view,
   it gives you a short summary and proposes a final title for the
   conversation, and waits for your answer before packaging: what you
   say then may still go into the handoff.
3. **Packages** the new state zip (and project zip, if standalone),
   and checks that no archived handoff went missing on the way.
4. **Hands you** the zips and a fresh copy of `readme.md`.

In an external project, Claude first makes sure the session's work
on the project has left: pushed to its repository, or, if the source
is read-only (a download), delivered as the files its `setup.md`
names, together with the zips.

Save all of them. They are what you upload next time.

## Long sessions: intermediate packaging

Sessions can last days, and a session that dies before closing —
the context window fills up, the environment is reclaimed — takes
everything since the last zip with it. So when enough work has piled
up to hurt, before a long pause, or when you ask about the context,
Claude proposes an **intermediate packaging**: zips named
`…-interim.zip` plus a short note, `interim-vN.md`, saying the
session is still open. Nothing is archived; the session goes on. (In
an external project whose source is read-only, Claude delivers the
files that carry the work too, as at a close.)

If the session then dies, start the next one from the interim zips.
Claude sees the note and knows this is a **rescue**: it continues the
interrupted session's work and closes with that session's number, as
if nothing had happened.

## Several sessions at once

When one session has to wait (a long computation, an answer) or there
is simply a lot to do, you can run several sessions at the same time
from the same zips. They are **branches** of one session: v38a, v38b,
v38c. To do it:

1. Start each one with the same zips and `readme.md`, and tell it which
   letter it is and which branch will merge.
2. Work with each one. They cannot see each other, so give them
   different things to do; if they share a repository, they keep there
   a table of who is working on what.
3. Close the others first. Their zips carry the letter (`…-v38b.zip`)
   and go to the **merging branch**: upload them there and ask it to
   merge and close. If the merging branch was itself rescued from an
   interim packaging, upload also the zips all the branches started from:
   the merge needs them.
4. The merging branch hands you the plain `…-v38.zip`. That is what
   starts the next session; if you upload a branch's zip by mistake, the
   startup stops and asks.

Every branch's handoff is kept as it was written, and the next session
reads them all.

## Big outputs as files

Long logs, data dumps and tables fill a conversation very fast —
numbers in particular. Attach them as files rather than pasting them,
and let Claude process them with tools. It keeps the session alive
much longer.
