# agent-skills

Personal reusable agent skills for Antigravity, Codex, Claude Code, and other coding agents.

## Skills

| Skill | Description |
| --- | --- |
| [`cross-agent-git-handoff`](./skills/cross-agent-git-handoff/SKILL.md) | Manage local Git handoffs across coding agents (`[antigravity]`, `[codex]`, `[claude]`, etc.) and users: inspect recent context before editing, preserve unrelated uncommitted edits, stage only your own files, create `[<agent>] wip:` handoff commits when blocked/incomplete, never `git push` unprompted, and initialize local Git tracking (`git init` + `.gitignore` check + `[init]` baseline commit) when explicitly invoked on a project without a Git tree. |

## Install on Other Devices

### Using `skills` CLI

```bash
npx skills add zssz666/agent-skills
```

### Manual Copy

Copy `skills/cross-agent-git-handoff/` into `~/.agents/skills/cross-agent-git-handoff/` (auto-discovered by Antigravity and Codex):

```bash
git clone https://github.com/zssz666/agent-skills.git
cp -r agent-skills/skills/cross-agent-git-handoff ~/.agents/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/zssz666/agent-skills.git
Copy-Item -Recurse .\agent-skills\skills\cross-agent-git-handoff "$env:USERPROFILE\.agents\skills\"
```

## License

MIT