# Changelog

## 1.0.5 (jelitz fork)

Hang-prevention patches. Root-cause investigation found that 6 of 18 real-world
jobs were permanently stuck in `running` because the turn-execution path has no
wall-clock timeout and nothing reconciles jobs whose worker process died.

- **Turn inactivity watchdog** (`scripts/lib/codex.mjs`): `captureTurn` now aborts
  with a clear error when no app-server activity arrives for 15 minutes
  (configurable via `CODEX_COMPANION_TURN_INACTIVITY_MS`). Previously
  `await state.completion` waited forever if the app server or broker died
  mid-turn. The watchdog also races the initial `turn/start` RPC.
- **Stale-job reconciler** (`scripts/lib/job-control.mjs`): status snapshots now
  verify the recorded worker pid is alive; dead `running`/`queued` jobs are
  transitioned to `failed` with an explanatory `errorMessage` instead of being
  reported as running forever.
- **Robust cancel** (`scripts/codex-companion.mjs`): a `terminateProcessTree`
  failure (e.g. pid already dead) no longer aborts `cancel` before the job
  record is marked `cancelled`.
- **Background by default** (`agents/codex-rescue.md`, `commands/rescue.md`):
  rescue tasks default to background execution so a stalled turn cannot block
  the calling Claude Code Bash tool indefinitely.

## 1.0.0

- Initial version of the Codex plugin for Claude Code
