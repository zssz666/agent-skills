---
name: cross-agent-git-handoff
description: >-
  Manage local Git handoffs across coding agents (Antigravity, Codex, Claude, etc.) and users.
  Use when working in a Git repository, reviewing recent edits, committing local handoff checkpoints,
  or when explicitly invoked by the user to check for and initialize local Git tracking in a project
  without a Git tree.
license: MIT
---

# Cross-Agent Git Handoff

Portable workflow for keeping local Git history clean and resumable when multiple coding agents or users share a project. Never `git push` unless the user explicitly asks.

## 1. Git Tree Check & On-Demand Initialization

Run `git rev-parse --is-inside-work-tree` at the project root.

- **When explicitly invoked by the user** (e.g., `/cross-agent-git-handoff`, `$cross-agent-git-handoff`, or asking to track changes in local Git):
  If the project is **not** inside a Git repository, initialize one locally:
  1. Run `git init` at the project root.
  2. Before committing, inspect the directory for secrets (`.env`, API keys, credentials, private keys) and common generated/dependency directories (`node_modules/`, `dist/`, `build/`, `.venv/`, `__pycache__/`, `target/`, etc.). Create or update `.gitignore` to exclude them. If uncertain whether a file is sensitive or a large generated artifact, stop and ask the user.
  3. Verify `git config user.name` and `git config user.email` are set. If either is missing, stop and ask the user before committing.
  4. Stage the clean project files and create an initial baseline commit:
     `git commit -m "[init] chore: initialize local git tracking"`
     so subsequent diffs and agent handoffs start from a clean baseline.
- **When triggered automatically during routine tasks**:
  If the project is **not** inside a Git repository, do **not** run `git init` unprompted—simply skip Git handoff steps.

## 2. Before Editing (Inspect Context, Preserve Others' Work)

1. Run:
   - `git status`
   - `git log -n 5 --stat` (shows full commit bodies—including WIP handoff notes—and touched files)
   - `git diff HEAD` (shows uncommitted changes only)
   to understand what the user or another agent changed recently and avoid repeating failed attempts.
2. For any recent commit relevant to the current task, run `git show <hash>` to inspect its actual diff.
3. Follow any project-level `AGENTS.md` as the shared source of truth for durable project rules.
4. If a merge, rebase, or cherry-pick is in progress, stop and ask before editing or committing.
5. **Track pre-existing dirty files**: note every staged, unstaged, or untracked path shown by `git status`. If the task requires editing a file that is already dirty, **stop and ask the user first** so user edits and agent edits are not mixed into one commit.
6. **Never touch unrelated work**: do not revert, overwrite, reset, stash, or auto-commit existing uncommitted edits made by the user or another agent.

## 3. After Editing (Stage Only Your Files & Local Commit)

Pick the commit prefix matching the active agent:

- Antigravity: `[antigravity]`
- Codex: `[codex]`
- Claude Code: `[claude]`
- Any other agent: `[<agent-name>]`

Rules:

1. **Stage and commit ONLY the files you created or modified** (so pre-staged unrelated files are never swept into your commit):
   ```bash
   git add -- <file1> <file2> ...
   git commit --only -m "<subject>" -m "<body>" -- <file1> <file2> ...
   ```
   Passing `--only -- <files>` commits strictly the listed paths (including new files staged with `git add --`) while leaving any pre-staged unrelated files intact in the index. For very long messages, use `-F <temp-file-outside-repo>` instead of creating a temp file inside the working tree. Never run `git add -A` or `git add .` when unrelated uncommitted edits exist. Never stage secrets or large generated files.
2. **Completed & verified work**:
   Commit locally as `[<agent>] <type>: <what and why>` (e.g., `fix`, `feat`, `refactor`, `docs`, `chore`), with a concise body summarizing what changed, why, and how it was verified.
3. **Incomplete or blocked work (WIP handoff)**:
   Still commit only your own changed files locally as `[<agent>] wip: <summary>`. In the commit body, record:
   - what was tried,
   - how it was checked,
   - what still fails or blocks completion,
   so the next agent can pick up directly from `git log`.
4. **Never `git push`** unless explicitly requested by the user.

## 4. Verification

After committing, run:

- `git status --short`
- `git log -n 1 --stat`

Confirm that only your intended files are included in the commit, any pre-existing staged or unstaged unrelated edits remain untouched in their original state, and nothing was pushed to a remote.
