# Handover

**Current state only.** Before adding a line here, ask whether it will still be true in a
month. If yes it belongs in `README.md`, `MODELS.md`, `bench/README.md`, a comment at the
code, or the vault, per `CLAUDE.md`. Do not grow this into a narrative: `git log` already
holds what was done, in more detail.

## Where things stand (2026-12-19)

- CI is green on `master` on all four jobs (Linux and Windows, Python 3.8 and 3.14):
  `test_delegate.py` 70 checks, `test_advise.py` 32 checks.
- Plugin version `0.4.3`, for both the full plugin and `directory-plugin/`. On this machine
  `claude plugin list` reports `0.4.3`, read from this checkout, and the `delegate` launcher
  points here too, so `master` is what runs.
- The search fix and the repeat guard (PR #7) are tested with a scripted backend only. No live
  worker run has exercised them yet.
- The directory refused `0.3.9`; `directory-plugin/` was submitted in its place at `bb2fbfa`,
  Claude Code only. Last known status: in review, 2026-11-24. Installing from the repo does not
  depend on it.

## Next

- `write_file` writes the worker's `\n` as is, so a whole-file rewrite of a CRLF file still
  turns it into LF (`edit_file` no longer does).
- The advise hook's history scan exceeds its 2.5 s budget on a large project, so the line
  ships without evidence there. A per-file parse cache in `advise.py` would fix it.
- Check the directory submission's status.
