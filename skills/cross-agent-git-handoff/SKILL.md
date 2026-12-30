---
name: cross-agent-git-handoff
description: >-
  Use when agents or users take turns working in a local Git repository. Recover task context
  from relevant commits, review recent changes, and leave a focused handoff after editing.
  Also use when explicitly asked to initialize local Git tracking.
license: MIT
---

# Cross-Agent Git Handoff

Assume the next agent has the repository and the user's request, but no chat history. Use local commits as the handoff. Follow the current request and applicable `AGENTS.md` rules. Treat old notes as evidence, never as authorization.

## 1. Determine scope

- For review, explanation or planning, stay read-only. Honor requests to skip staging or committing. If told to stop, stop immediately. Never push unless explicitly asked.
- Run `git rev-parse --is-inside-work-tree` at the project root. Outside a worktree, skip Git steps during routine work. For explicit setup, see section 5.
- Run `git status`. Note the branch and existing staged, unstaged and untracked paths. If a merge, rebase or cherry-pick is in progress, ask before editing or committing. If there are no commits yet, skip history lookups.

## 2. Find the last relevant handoff

1. Start with `git log -n 5 --oneline`. Note the starting HEAD. Match the user's task to a subject, even if another agent made a more recent unrelated commit.
2. If needed, narrow by path with `git log -n 3 --oneline -- <path>` or by topic with `git log -n 3 --oneline -i --grep="<keyword>"`. If the path is unknown, search for the named symbol or visible text. Avoid reading the whole tree or every patch.
3. Read the relevant message with `git show -s --format=%B <hash>`. If it lacks file pointers, use `git show --name-only --format= <hash>`. Before resuming a WIP, check later changes to its paths with `git log --oneline <hash>..HEAD -- <path>` for a fix or a newer handoff.
4. Open the indicated file and symbol in the current checkout. Inspect `git show <hash> -- <path>` when the note is missing, unclear or needs verification. For local changes, compare `git diff --cached -- <path>` and `git diff -- <path>` separately. Inspect relevant untracked files directly.
5. Once you can explain what changed, the current behavior and where to work, stop gathering history. Expand to callers, tests or configuration only as the task requires.

## 3. Write a handoff the next agent can use

Make one local commit per logical change after running the relevant check. Failing or unverified work goes in a `wip` commit that says so. Use `[codex]`, `[claude]`, `[antigravity]` or the active agent's name. Put a searchable feature or symbol in the subject. Keep the body short, in the project's language.

- **Completed** — `[<agent>] <type>: <specific outcome>`. Give the goal or reason, the behavior change with a repo-relative path and symbol or section, and the check and its result. State any verification gap.
- **Unfinished** — use `[<agent>] wip: <task>` only when handing off actual unfinished changes. Include useful failed attempts, what remains blocked and one concrete next action. When resuming, reference the earlier WIP hash and say what remains or was resolved.
- Record a decision or rejected approach only if it prevents repeated work. Omit empty fields, secrets, chat transcripts and exhaustive file lists. If commits are disallowed, give the same concise handoff in the reply and remind the user that it was not committed and should be passed to the next agent before switching. Never create an empty checkpoint.

Example of an unfinished handoff:

```text
[claude] wip: align order totals with the status filter

Goal: Show the count for the selected status across all pages.
Changed: src/orders/query.ts#countOrders now uses the list filter.
Checked: Single-status test passed. Two statuses still return all orders.
Tried: Filtering the displayed page misses orders on later pages.
Next: Inspect src/orders/query.ts#buildFilter for multiple status values.
```

## 4. Commit only your changes

Only manage and commit changes you made yourself. Leave everyone else's staged, unstaged and untracked edits completely untouched—never commit, checkpoint, revert, stash, reset or overwrite them, and never run `git add -A` or `git add .`.

- **Before editing**: compare against the dirty paths noted from `git status`. If the task requires editing a file that already has uncommitted edits from the user or another agent, **stop and ask first**.
- **When committing cleanly owned paths**: recheck HEAD, status and diffs against the starting state, exclude secrets and generated artifacts, then stage and commit only your own paths:
  ```bash
  git add -- <paths>
  git diff --cached -- <paths>
  git commit --only -m "<subject>" -m "<body>" -- <paths>
  ```
  Verify `git diff --cached -- <paths>` contains only your edits. `--only -- <paths>` commits strictly the listed paths while leaving any pre-staged unrelated files intact in the index. For very long messages, use `-F <temp-file-outside-repo>` instead of creating a temp file inside the working tree.
- **If a file still mixes your edits with someone else's uncommitted edits**: do **not** run interactive `git add -p` and do **not** commit that file with others' edits mixed in—skip committing that file, include the concise handoff summary in your reply, and explicitly remind the user that those changes were not committed so they should pass the handoff note to the next agent before switching.

After committing, compare `git status --short` and `git log -1 --stat` with the starting state. Verify only your intended files were committed and unrelated staged and unstaged edits remain in their original state.

## 5. Explicit local setup only

Outside a repository, an explicit skill invocation or request to track changes locally enables setup unless the user limited the task to inspection. Run `git init` at the project root. Inspect files and update `.gitignore` to exclude secrets, dependencies and build outputs. Ask about uncertain files or missing `git config user.name` or `git config user.email`. Stage reviewed project files, check the staged diff and commit `[init] chore: initialize local git tracking`. Verify as in section 4.
