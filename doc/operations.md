# Operations

Metaproject has six operations. Each is a document at the root of
the repository, written as instructions for Claude: you give Claude
the framework and say *"follow `create.md`"* (or whichever applies),
and it drives the session from there.

| You want to… | Operation | What happens |
|---|---|---|
| Start a new project | [`create.md`](../create.md) | Claude asks a few questions and builds a fresh state. |
| Bring an existing project into Metaproject | [`migrate.md`](../migrate.md) | Claude looks at what the project already has (notes, instructions, files), proposes how it maps onto the standard, and does it once you agree. May take several sessions. |
| Check that a project follows the standard | [`audit.md`](../audit.md) | Claude lists what conforms and what deviates, comparing the state with the current templates and its skills with their sources. Then, if you want, it fixes the deviations you approve, one by one, and aligns the wording where yours says the same in other words. |
| Bring a project's skills up to date | [`update.md`](../update.md) | Claude compares each skill with where it came from — Metaproject for core skills, its collection for imported ones — and asks you about every difference. |
| Move a project to a newer version of the standard | [`upgrade.md`](../upgrade.md) | Claude applies the steps between versions (`upgrade3-4.md`, `upgrade4-5.md`…) one at a time, then offers to run `update`. |
| Merge one project's chain of sessions into another's, for good | [`absorb.md`](../absorb.md) | The chain that ends closes with a handoff written to the other. The one that stays proposes what goes where, and moves it once you agree: the history whole, and only what is alive into daily use. |

## Which one, when

- **New project:** `create`.
- **A project you have been running with Claude another way** — long
  instructions, a notes file, your own handoffs: `migrate`.
- **A project created with an older Metaproject:** `upgrade`. If you
  are unsure, run `audit` first; it tells you which version the
  state is on.
- **A project already on the current version, after a maintenance
  release** (for instance v5.5): `audit`, and accept the fixes you want.
  `upgrade` proposes the same when it finds there is no hop to apply.
- **A skill collection you use has published fixes:** `update`.
- **Two projects that have become one:** `absorb`. If both go on, or if
  you only ran several sessions of one project at the same time, it is not
  this: for the second, see
  [How a session works](sessions.md).

## Things all operations respect

- **Nothing is destroyed without your say-so.** Files are renamed and
  reorganised; anything removed is removed because you decided it.
- **History is kept.** Old handoffs stay as they are, even when they
  mention files by old names.
- **Your pace.** An operation can stop between steps and continue in
  a later session.
