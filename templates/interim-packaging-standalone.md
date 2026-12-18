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
   session is still open.
2. Package both zips, complete, as
   `{{PROJECT_SLUG}}-state-YYYYMMDD-vM-interim.zip` and
   `{{PROJECT_SLUG}}-project-YYYYMMDD-vM-interim.zip`, after
   removing any earlier interim zips from the output directory.
3. Deliver them to the user (how to deliver, and where to package,
   as `closing-routine.md` says).

Do not archive or touch `handoff.md` during an interim packaging.

## Rescue

If a file `interim-vK.md` exists (for some number K), the zips you
were given are an **interim packaging** of session vK, which never
reached its close. Read it and tell the user. This session is the
**rescue** of vK, not a new session: it continues vK's work and
closes with vK's number — the handoff you read at startup is still
the incoming one, so `closing-routine.md` applies unchanged, with vK
as this session's number. At close, fold the content of
`interim-vK.md` into the new handoff and delete the file.
