# Harness reference

pstack skills name actions, such as "spawn a subagent" or "ask the user", not one harness's tools. This file maps each action, path, and outside feature to the harness you run in. It is the only place in pstack that names harness-specific tools.

If you can't tell which harness you run in, check which tools you have and which folders under **Skill folders** exist. When a row has nothing for your harness, use the row's fallback. If there is none, skip the step and put one line in your reply: `Skipped: <step>. <reason>.` Then go on. Never pass a parameter or value your tool's schema rejects.

## Actions

**Spawn a subagent.** Use a general-purpose subagent unless the skill names a read-only one.

| Harness | Tool and general type |
| --- | --- |
| Cursor | `Task`, `subagent_type: generalPurpose` |
| Claude Code | `Agent`, `subagent_type: general-purpose` |
| Codex | `spawn_agent` |
| OpenCode | `task`, `subagent_type: general` |
| Antigravity | `invoke_subagent`, `TypeName: "self"`. Use `run_workflow` for code-driven fan-out. |
| No subagent tool (Pi without an extension, others) | Do each delegated step yourself, one after another. |

**Subagent options.** Drop any option your tool lacks, and keep its intent in the brief.

| Option in a skill | Cursor | Claude Code | Antigravity | Elsewhere |
| --- | --- | --- | --- | --- |
| Read-only | `readonly: true`. This also removes MCP tools, so use write mode when the subagent needs MCP. | `subagent_type: "Explore"` | `TypeName: "research"` | Say "do not edit files" in the brief, then check `git status` afterward. |
| Isolated checkout | `environment: "cloud"`, with `cloud_base_branch` for a non-default branch | `isolation: "worktree"` | `Workspace: "branch"` | Create a `git worktree` per subagent and name its path and base branch in the brief. |
| In the background | `run_in_background: true` | Default | Default | Run it however your tool allows. |
| Resume an earlier subagent | `resume` | Spawn a new one and paste the earlier result into its brief | `send_message` with its `conversationId` | Same as Claude Code. |
| Attach files | `file_attachments` | List the absolute paths in the brief | List the absolute paths in the brief | Same. |

**Model and effort.** A role's value in the settings file is `<model> [<effort>]`. Pass `<model>` as your tool's model parameter. Pass `<effort>` as its effort parameter when it has one. `inherit-parent` and `auto` mean: omit the model, so the subagent runs on the parent chat model.

| Harness | Model | Effort |
| --- | --- | --- |
| Cursor | The model slug. It already holds the effort, as in `claude-opus-5-5-xhigh`. | Inside the slug |
| Claude Code | `model`: `opus`, `sonnet`, `haiku`, and any other value the schema lists | `effort` |
| Antigravity | `Model`: `inherit`, `pro`, `flash`, or `flash_lite` | None. Drop it. |
| Elsewhere | The value your tool's model parameter accepts | Its effort or reasoning option if it has one. Otherwise drop it. |

Two models share a vendor when one provider makes them, such as two Claude models or two Gemini models. `inherit-parent` and `auto` share the parent's vendor.

**Ask the user.** Use the structured-question tool: `AskQuestion` (Cursor), `AskUserQuestion` (Claude Code, absent in `-p` mode), `question` (OpenCode), `ask_question` (Antigravity). Without one, ask in chat with numbered options.

**Todo list.** Use the harness's todo or plan tool: `TodoWrite` (Claude Code), `update_steps` (Antigravity), the todo tool in Cursor and others. Without one, keep the list in your reply and update it at each phase.

**Run another pstack skill.** Read `<skills>/<name>/SKILL.md` and follow it, with `<skills>` the folder that holds the calling skill. This works in every harness, including those that refuse to load a skill marked `disable-model-invocation`.

**Wait and check again.** Use `/loop` where it exists (Cursor, Claude Code), `schedule` in Antigravity, and otherwise a timed shell command such as `sleep 600` between checks.

## Paths

**Settings file.** `~/.agents/pstack-models.md` in every harness. `/setup-pstack` writes it. Read it at task start when it exists.

**Skill folders.**

| Harness | Project | User |
| --- | --- | --- |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.codex/skills/` |
| OpenCode | `.agents/skills/` | `~/.config/opencode/skills/` |
| Pi | `.pi/skills/` | `~/.pi/agent/skills/` |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |
| Others | `.agents/skills/` | `~/.agents/skills/` |

If the repo already keeps skills in one of these folders, use that one. Never edit a skill under a plugin cache such as `plugins/cache/`.

**Always-on rules.** `CLAUDE.md` (Claude Code), `.cursor/rules/*.mdc` (Cursor), `GEMINI.md` (Antigravity), and `AGENTS.md` everywhere else.

**Transcripts.** Each file is JSONL unless noted. Read only the active workspace's sessions. Never glob across every project's directory, because that reads private chats from unrelated projects.

- **Recent sessions** (`recall`, `automate-me`, `session-pickup`). Order candidates by real modification time (`ls -t`), never by file name.
- **This session** (`reflect`, `show-me-your-work`). Never pick it by modification time, because another chat in the same workspace can write a newer file. Use the path or session ID your harness gives you, such as the directory a system prompt names. Otherwise take a verbatim phrase that only this chat holds, such as a line from the user's latest message, and search the candidate files for it. Use the file only when exactly one matches. With no match or several, say the transcript could not be identified and work from the current chat.

| Harness | Location |
| --- | --- |
| Cursor | `~/.cursor/projects/<slug>/agent-transcripts/<uuid>/<uuid>.jsonl`, or the `agent-transcripts/` directory the system prompt names. `<slug>` is the workspace path with the leading slash dropped and each "/" turned into "-" (`/Users/you/proj` becomes `Users-you-proj`). |
| Claude Code | `~/.claude/projects/<slug>/<session-id>.jsonl`. `<slug>` is the workspace path with every character that isn't a letter or digit turned into "-" (`/Users/you/proj` becomes `-Users-you-proj`). `<session-id>/subagents/` holds subagent transcripts. |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl`, not grouped by workspace. Keep only files whose first line has `payload.cwd` equal to the workspace path. |
| OpenCode | `~/.local/share/opencode/storage/`. Sessions are JSON files under `session/<project-id>/`, with their messages under `message/` and `part/`. |
| Pi | `~/.pi/agent/sessions/--<slug>--/<timestamp>_<id>.jsonl`. `<slug>` is the workspace path with the leading slash dropped and each "/" turned into "-". |
| Antigravity | `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`, and `transcript_full.jsonl` when fields are truncated. |
| Others | The harness's session directory for this workspace. If you can't find it, say so and work from the current chat. |

## Outside tools and hosted features

pstack doesn't ship these. Use what you have.

- **Skill authoring.** Cursor's built-in `create-skill`, Anthropic's `skill-creator`, or `agy-customizations` in Antigravity. With none, follow the Agent Skills format at agentskills.io (`SKILL.md` with `name` and `description` frontmatter).
- **Driving the real app.** Use the project's `verify-*` skill first. `/create-verification-skill` makes one. Without it, use `control-ui` or `control-cli` if installed (Cursor's `cursor-team-kit`), the `browser` subagent in Antigravity, Playwright or a CDP browser for web and Electron apps, and tmux or a PTY for CLIs and TUIs.
- **Charts.** Your harness's charting tool if it has one (`/visualize` in Cursor). Otherwise a Mermaid diagram or a generated image.
- **Hosted agents.** A step that asks for a cloud agent runs as an isolated local subagent. Skip a step that needs the hosted agent itself, such as its dashboard.
- **Review bots.** Bugbot, CodeRabbit, and similar bots leave ordinary PR review threads. Triage them with the forge CLI. Skip a step that starts, waits for, or configures a bot when the PR has no check or comment from it.
- **Scheduled automations** (Cursor Automations, webhooks, routines). Skip with the one-line note, or use your harness's scheduler if it has one.
- **PR tool.** Use the forge CLI the playbook names, such as `gh pr create`. That is not a skip.
