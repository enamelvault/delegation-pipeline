# Handover

**Current state only.** Before adding a line here, ask whether it will still be true in a
month. If yes it belongs in `README.md`, `MODELS.md`, `bench/README.md`, a comment at the
code, or the vault, per `CLAUDE.md`. Do not grow this into a narrative: `git log` already
holds what was done, in more detail.

## Where things stand (2026-12-27)

- CI is green on `master` on all four jobs (Linux and Windows, Python 3.8 and 3.14):
  `test_delegate.py` 71 checks, `test_advise.py` 37 checks.
- Plugin version `0.4.5`, for both the full plugin and `directory-plugin/`. On this machine
  `claude plugin list` reads it from this checkout, and the `delegate` launcher
  points here too, so `master` is what runs.
- The search fix and the repeat guard (PR #7) are tested with a scripted backend. Live worker
  runs have used that code since, but the ledger does not record whether either path was hit.
- The advisor recommends Opus 5.6 (PR #10). There is almost no 5.6 history yet, so its evidence
  is thin and the effort levels are carried over from 5.5.
- The directory refused `0.3.9`; `directory-plugin/` was submitted in its place at `bb2fbfa`,
  Claude Code only. Last known status: in review, 2026-11-24. Installing from the repo does not
  depend on it.

## Next

- Check the directory submission's status.
- Decide whether `CLAUDE_PRICE_PER_MTOK` (15.0, behind the README's Opus-equivalent value)
  is too high: Opus 5.6 is $4 in and $20 out. It changes a public claim, so Aayush decides.
- Recheck the advisor's effort levels once 5.6 sessions have built up.
