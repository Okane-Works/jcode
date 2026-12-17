# Local patches

This checkout carries one local patch on top of `upstream/master`
(1jehuang/jcode). `jcode-sync prepare` rebases it onto upstream. Read this file
before resolving a rebase conflict: it records the intent of the patch, which
the diff alone does not.

## Remotes and branch model

- `upstream`: https://github.com/1jehuang/jcode, read only.
- `origin`: the fork, https://github.com/Okane-Works/jcode. Its `master` is
  org-protected (PRs only, no force-push), so the patch stack lives on
  `origin/okane`. Local `master` tracks it and is pushed with
  `--force-with-lease` after a rebase.
- `master` is always `upstream/master` plus the commits below, in this order.
- `git rerere` is enabled, so a conflict resolved once is replayed
  automatically.
- The pre-slim stack is kept at tag `backup/okane-2026-12-17`.

## Auto-update

Source builds only auto-update by fast-forwarding `master` from its tracking
branch, and skip it entirely when local commits are ahead of upstream
(`hot_exec::local_commits_ahead_of_upstream`). With `master` tracking
`origin/okane`, jcode never updates itself. The tooling is
`~/.local/bin/jcode-sync` (prepare, swap, rollback, status). Conflict reports go
to `~/.jcode/sync/conflict-report.md`.

## Resolving a conflict

1. Read the patch's intent below.
2. Keep upstream's change and re-apply the intent on top of it. Don't restore
   old code wholesale.
3. If upstream now does the same thing with a compatible contract, drop the
   patch and delete its entry.
4. Build, run the patch's tests, then `git rebase --continue`.
5. Update the entry if files or behavior changed.

## Patches

### 1. `user_prompt_submit` hook and stdin events

- Commits: `feat(hooks): add user_prompt_submit and send observers the event on
  stdin`, `docs: document user_prompt_submit, hook stdin events, and session
  file format`, and this ledger.
- Files: `crates/jcode-base/src/hooks.rs`, `hooks_tests.rs`, `config.rs`,
  `config/default_file.rs`, `config/env_overrides.rs`, `config_tests.rs`,
  `crates/jcode-config-types/src/lib.rs`,
  `crates/jcode-app-core/src/agent.rs`, `agent/turn_execution.rs`,
  `agent_tests/system_prompt_reminder.rs`, `docs/HOOKS.md`,
  `docs/SESSION_FORMAT.md`.
- Intent: a synchronous `user_prompt_submit` hook runs once per genuine user
  prompt, after the message is saved and before `turn_start`. It gets one JSON
  event on stdin and may print `hookSpecificOutput.additionalContext`, which is
  appended to the transcript as a `<system-reminder>` for the model. It fails
  open: errors, bad output, or exceeding `user_prompt_submit_timeout_ms` add
  nothing. Observer hooks also get the event JSON on stdin. Env reads go
  through `jcode_env::var`. Hindsight's
  `~/.hindsight/coding-agents/dist/jcode-hook.js` depends on these config key
  names and on the stdin and output contract.
- Integration after the December 21 upstream sync: foreground plain and JSON
  runs share `run_foreground`; the prompt hook runs there before `turn_start`
  while preserving upstream telemetry. Internal capture calls remain hook-free.
- Tests: `cargo test --profile selfdev -p jcode-base hooks`,
  `cargo test --profile selfdev -p jcode-base config_tests`,
  `cargo test --profile selfdev -p jcode-app-core system_prompt_reminder`.
- Retire when: upstream PR #2036 or equivalent merges; then drop the fork.
