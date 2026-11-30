# pstack (slim, harness-neutral)

A folder of plain [Agent Skills](https://agentskills.io) for rigorous agent work: less code, higher quality, verified results. Based on [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan ([poteto](https://x.com/poteto)), MIT.

This fork keeps only the skills. It drops the plugin packaging, docs, automations, and test corpora. No skill names one harness's tools. Each skill names an action, such as "spawn a subagent" or "ask the user", and [`skills/poteto-mode/references/harness.md`](./skills/poteto-mode/references/harness.md) maps it to Cursor, Claude Code, Codex, OpenCode, Pi, Antigravity, or a fallback.

## Install

Copy or link the folders under `skills/` into your harness's user skill folder, side by side. Skills find each other by relative path (`../<name>/SKILL.md`).

| Harness | User skill folder |
| --- | --- |
| Cursor | `~/.cursor/skills/` |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Pi | `~/.pi/agent/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| Others | `~/.agents/skills/` |

```bash
git clone https://github.com/staryxchen/pstack ~/src/pstack
mkdir -p ~/.claude/skills
ln -s ~/src/pstack/skills/* ~/.claude/skills/
```

## Get started

1. Optional: run `/setup-pstack` to put roles on specific models and set a reasoning budget. It writes `~/.agents/pstack-models.md`, which pstack reads in every harness. Without it, subagents run on your chat model.
2. Start rigorous work with `/poteto-mode <task>`. It picks one of 22 playbooks (bug fix, feature, refactoring, perf, investigation, shipping, and more) and runs the other skills as the steps need them.

## Skills

**Entry point**

- `poteto-mode`: routing, autonomy rules, subagent defaults, the principles index, the playbooks, `worker.md` for every spawned agent, and `references/harness.md`.
- `principle-*` (24 skills): one engineering principle each. `poteto-mode` loads them by name.

**Routed by poteto-mode**

`architect`, `arena`, `swarm`, `interrogate`, `unslop`, `technical-writing`, `deslop`, `no-comments`, `benchmark-checklist`, `show-me-your-work`, `figure-it-out`, `tdd`, `why`, `ketchup`, `setup-pstack`.

**Standalone**

`how`, `teach`, `bro`, `in-your-own-words`, `blast-radius`, `sharpen`, `reframe`, `recall`, `reflect`, `correct`, `automate-me`, `typescript-best-practices`, `statechart`, `create-verification-skill`, `maintain-verification-skill`, `create-formal-verification-skill`, `maintain-formal-verification-skill`.

## Dependencies between skills

Install these together:

| Skill | Also install |
| --- | --- |
| `poteto-mode` | all `principle-*` skills and every skill under **Routed by poteto-mode** |
| Any skill that spawns subagents or reads transcripts | `poteto-mode`, for `references/harness.md` and its Subagents section |
| `teach` | `how`, `why` |
| `technical-writing` | `unslop` |
| `architect` | `arena` |
| `interrogate` | `arena`, `in-your-own-words` |
| `blast-radius` | `arena`, `how`, `why`, `unslop` |
| `ketchup` | `bro` |
| `create-verification-skill` | `maintain-verification-skill` |
| `create-formal-verification-skill` | `maintain-formal-verification-skill`, `statechart` |

## Runtime tools

- `poteto-mode/scripts/watch-pr/watch-pr`: the PR watcher for the Babysit and Shipping playbooks. Needs [Bun](https://bun.sh) and `gh`.
- `statechart/scripts/statechart`: checks a TLA+ model with TLC. Needs a runtime that runs TypeScript (Node 22.18+ or Bun). The first run installs Java and TLC with `mise`.
