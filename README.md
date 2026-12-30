# agent-skills

Personal reusable agent skills for Antigravity, Codex, Claude Code, and other coding agents.

## Skills

| Skill | Description |
| --- | --- |
| [`cross-agent-git-handoff`](./skills/cross-agent-git-handoff/SKILL.md) | Help agents take turns in the same local Git repository. Each commit points to the code that changed, explains why and records what was checked. For unfinished work, it also names the blocker and the next step. The next agent starts with the relevant handoff and reads only the code needed for the task. |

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