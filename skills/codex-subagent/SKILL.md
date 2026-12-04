---
name: codex-subagent
description: Delegate bounded coding, research, or code review tasks to local OpenAI Codex CLI (`codex exec`) as an async subagent. Use when the user asks to run Codex as a subagent/worker, get a Codex second opinion or review, or continue a prior Codex subagent session.
---

> **Status: Experimental / Testing.** This skill is under active testing. Whenever anything behaves unexpectedly — CLI flag errors, sandbox/network/auth failures, missing `session_id`, worktree creation/handoff/cleanup issues, timeouts, or broken output — **proactively report the anomaly to the user** with the exact command, exit code, error snippet, and suggested adjustment to this skill instead of silently working around it.

Run local OpenAI Codex CLI (`codex exec`, verified on `0.171.0`) as a bounded, asynchronous subagent while preserving Antigravity's native background completion wakeup and session continuity.

## 1. Prepare prerequisites and select mode

Complete high-privilege or networked setup in the parent agent first (installing dependencies, configuring env, fetching remote state) so Codex can focus on bounded local execution.

Pick one mode:

- **Read-only research / second opinion**:
  `codex exec -s read-only -C <repo_dir> -o <out_file> --json "<prompt>"`
- **Code review**:
  `codex exec -C <repo_dir> review --uncommitted -o <out_file> --json`
  (Use `--base <branch>` or `--commit <sha>` when reviewing against a ref; keep `-C <repo_dir>` before `review`. Do **not** append `[PROMPT]` when using `--uncommitted`, `--base`, or `--commit` — they conflict and exit with code `2`. When custom review instructions are needed, run read-only mode instead: `codex exec -s read-only -C <repo_dir> -o <out_file> --json "<prompt>"`.)
- **Code edits**:
  `codex exec -s workspace-write --worktree -C <repo_dir> -o <out_file> --json "<prompt>"`
  (`--worktree` checks out only tracked files and omits untracked local dependencies such as `node_modules` or local runtimes. When the task needs local builds/tests and `<repo_dir>` is already on a dedicated branch or worktree, omit `--worktree` to work directly in `<repo_dir>`, or prepare dependencies first. To use Codex's auto-reviewer for approvals, replace `-s workspace-write` with `--approve-for-me`. Never pass both `--sandbox` and `--approve-for-me` — they conflict.)
- **Continue a prior session**:
  `codex exec resume <session_id> -o <out_file> --json "<prompt>"`
  (`resume` inherits the original session's workspace and sandbox; do not pass `-s`, `-C`, or `-p` to `resume`.)

**Permission & sandbox guardrail**: Never pass `--dangerously-bypass-approvals-and-sandbox` or `-s danger-full-access` unless the user explicitly asks for it on that specific run. If a task genuinely needs network access or extra writable directories inside Codex, either perform that step in the parent agent or use an explicit user-approved `-p <profile>` / `--add-dir <dir>`. If verification hits Codex's inner-sandbox limits (such as macOS `EMFILE: too many open files, watch` in file-watcher tests or blocked loopback/network calls), do not loosen sandbox flags automatically — let Codex stop and report the blocker, then run that verification in the parent agent.

## 2. Write a self-contained prompt

`codex exec` runs non-interactively in a single turn with no mid-turn Q&A. Include all four elements in `<prompt>`:

1. **Goal and scope**: exact task and target files/directories.
2. **Constraints**: coding conventions, out-of-bounds files, and explicit non-goals.
3. **Verification**: exact test/lint/build command(s) Codex should run before finishing. Avoid `rm -f` style commands in verification prompts (Codex's automatic command policy rejects `rm -f`; e.g., use `go test -c -o /dev/null` instead of building a temp binary and deleting it).
4. **Blocker stop rule**: tell Codex explicitly — *"If blocked by missing requirements, permissions, or network access, stop immediately without guessing or attempting workarounds, and report the exact blocker in your final message."*
5. **Worktree path reporting (when using `--worktree`)**: ask Codex to include its exact `pwd` in the final message, because `codex exec --worktree --json` does not emit a dedicated worktree-path JSON event when edits are performed via shell commands instead of built-in patch tools.

## 3. Launch asynchronously via `run_command`

- Write the final summary to a unique `<out_file>` path (prefer `<Artifact Directory Path>/scratch/codex-<short-id>.md`, or `/tmp/codex-<short-id>.md`).
- Keep the command **prefix-matchable**: start directly with `codex exec ...` with literal arguments — no `bash -c`, `env`, `&&`, `;`, or `$(...)` — so the user can approve `codex exec` once.
- Run with `BypassSandbox: true`, because `codex exec` requires network access to OpenAI and access to `~/.codex`.
- **Limit concurrency**: run at most 2–3 parallel `codex exec` workers at once; higher fan-out (e.g., 6 parallel runs) can trigger `429 Too Many Requests` (`Reconnecting... 1/5`) and hang until timeout. If a timeout fires and `manage_task status` shows a 429 stall with no progress, kill and relaunch cleanly.
- Let Antigravity own the process lifecycle: set a short `WaitMsBeforeAsync` (e.g. `1000`) and a `NotificationTimeoutSeconds` (e.g. `180`–`300`), then stop calling tools or continue other work. Antigravity will wake you automatically when Codex exits.
- Keep the process foreground-owned by `run_command` (no `nohup`, no `&`, no manual polling loops). Use `manage_task` (`status` / `kill`) only when a timeout notification fires or the user asks to inspect/cancel.

## 4. Collect results and close out worktree

Completion criteria for every run:

1. **Read `<out_file>` first** to get the concise final message without flooding the main context with raw JSONL logs.
2. **Record `session_id`** (and worktree path/branch if `--worktree` was used) from the JSONL output or `<out_file>` so follow-ups can use `codex exec resume <session_id>`.
3. **Verify and close out `--worktree` changes**: before reporting a write task done, inspect the worktree's `git status`, `git diff`, and verification output. Merge/apply clean changes back into the target branch and remove the finished worktree, or present the diff and ask the user if the changes are risky or incomplete. Note that Codex places `--worktree` checkouts under `~/.codex/worktrees/...` (outside the workspace): Antigravity's default sandbox blocks `git -C ~/.codex/worktrees/...` (`Operation not permitted`) and causes `git worktree list` to falsely flag live Codex worktrees as `prunable`. Use `BypassSandbox: true` for `git` inspection, patch export, and `git worktree remove`.

## 5. Testing feedback & anomaly reporting

Because this skill is in active testing, immediately flag any of the following to the user in your response alongside the task result:

- CLI flag rejection, version mismatch, or unexpected exit code from `codex exec`.
- Permission, sandbox, network, or `~/.codex` auth friction (either from Antigravity or from Codex's inner sandbox).
- Missing or unparseable `session_id` / worktree path in `--json` output, or `--worktree` creation/merge/cleanup failure.
- Timeout, hang, or missing `<out_file>` after completion.

For each anomaly, include: (1) exact command run, (2) exit code and key error output, and (3) a concrete suggestion for how to update this `SKILL.md`.
