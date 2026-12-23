# Intermediate packaging — {{PROJECT_NAME}}

Read this when the user has agreed to an interim packaging, or when
the startup found an `interim-vN.md` (see *Rescue*, at the end).

## Packaging

When to propose one is in `setup.md` (*Intermediate packaging*); the
user decides.

Let vM be the number this session will close with (see *Session
numbers* in `closing-routine.md`).

1. Write or update `/home/claude/state/interim-vM.md`: a short note —
   not a handoff — with what has been done so far, stating that the
   session is still open. Give it a line `Base:` with the names of the
   zips this session started from (`/home/claude/base-zips.txt`),
   without the folder or any prefix the upload added. In a rescue, keep
   the line the note already has: it names the base of the interrupted
   session, which is still this one's.
2. Package the state zip, complete, as
   `{{PROJECT_SLUG}}-state-YYYYMMDD-vM-interim.zip`, after removing
   any earlier interim zip from the output directory (look first, and
   remove in a command of its own, with the path written out, as
   `closing-routine.md` explains). Work on the
   project itself leaves as *Project setup* in `setup.md` says: for a
   repository, committed and pushed; from a read-only source, the
   files it names packaged and delivered together with the interim
   zip, under the names they will have at the close, so that the
   close replaces them.
3. Deliver it to the user (how to deliver, and where to package,
   as `closing-routine.md` says).

Do not archive or touch `handoff.md` during an interim packaging.

## Rescue

If a file `interim-vK.md` exists (for some number K), the state zip
you were given is an **interim packaging** of session vK, which never
reached its close. Read it and tell the user. This session is the
**rescue** of vK, not a new session: it continues vK's work and
closes with vK's number — the handoff you read at startup is still
the incoming one, so `closing-routine.md` applies unchanged, with vK
as this session's number. At close, fold the content of
`interim-vK.md` into the new handoff and delete the file.

In the rescue of a **branch**, the zips you were given are not the base
the branches share: that is the one in the note's `Base:` line. A merge
needs it (`parallel-branches.md`, *Merging*); `base-zips.txt` still
names the interim zips, which is what the close compares with.
