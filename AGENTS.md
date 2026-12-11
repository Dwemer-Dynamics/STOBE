# Stobe agent entry point

This repository builds the x64 Kenshi client. The PHP backend is [StobeServer](https://github.com/Dwemer-Dynamics/StobeServer).

Read the canonical [agent instructions](mod/docs/Stobe/AGENTS.md), [architecture and diagnostics](mod/docs/Stobe/agent-guide.md), and [build guide](mod/docs/Stobe/building.md). These files live in `mod/` so the same guidance ships with the installed plugin; edit them there instead of maintaining duplicate copies.

Confirm the remote, branch, working tree, and requested base before editing. Preserve unrelated changes and use an isolated worktree when needed. Keep binaries, personal configuration, logs, caches, and release archives out of source PRs. Use focused draft PRs unless explicitly asked otherwise; deployment, version changes, merging, and releases require their own authorization, except the release that follows a push or merge to `dev` or `stobe` (see Releases).

## Releases

- Every push or merge to `dev` publishes a beta GitHub pre-release. Every push or merge to `stobe` publishes a normal release. That push or merge authorizes its release.
- Assets are drop-in mod-manager ZIPs with one `STOBE/` top folder and a `.sha256`: `STOBE_X.Y.Z_BETA.zip` for betas, `STOBE.zip` for releases.
- Release notes list only player-facing changes. Dwemer maintainers follow the `dwemer-plugin-release` skill.

## Testing budget and shared test resources

These rules keep one change from blocking every other change on the same machine.

- **Targeted checks while working.** Lint the changed files and run only the tests for the
  code you touched, plus the quick smoke checks. Do not run the full test suite for each
  change on a development machine; the full suite runs in CI on the pull request.
- **Time budget.** No test or build command runs longer than 10 minutes. Wrap long runs in
  `timeout` (for example `timeout 10m <command>`), run them in the background, and stop and
  report if they run over. Never wait on an overrun because someone said to let it finish.
- **No full base-versus-branch comparisons.** If a test fails, rerun only the failing tests
  on the base branch to see whether the failure is new.
- **Own test database.** Use a test database only your run uses, created for the run and
  dropped afterwards. Never test against the live database or the live PostgreSQL port.
- **Shared locks have a lease.** When a shared test lock cannot be avoided, take it only for
  the command that needs it, cap that command with `timeout` (at most 15 minutes), and never
  hold it while idle, reviewing or waiting for something else.
- **Clean up before handing off.** Stop every server, worker or watcher you started, drop
  your test databases, release locks, and say so in the report.
- **Keep the suite small.** Add a test only for a real regression or high-risk behaviour that
  cannot be checked another way. Prefer removing duplicate or implementation-detail tests to
  adding more. Mark slow tests and leave them out of the default run.
