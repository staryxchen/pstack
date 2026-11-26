# pstack in Antigravity

pstack skills use Cursor names and Cursor plugin conventions. This document covers how to install pstack as a global Antigravity plugin, adapt its manifest and subagents, map Cursor terms to Antigravity tools, and verify the installation.

## Install as a global plugin

Install pstack as a plugin bundle at `~/.gemini/config/plugins/pstack/` instead of copying loose skills into `~/.gemini/config/skills/` or `~/.agents/skills/`. A plugin keeps all skills, subagents, docs, and the logo under one toggle on Antigravity's **Customizations** page (`[pstack](customization://pstack)`).

Do not edit files inside your git checkout to add Antigravity-specific frontmatter, and do not symlink the checkout directly. Copy into `~/.gemini/config/plugins/pstack/` so the source repo stays clean and upgradable.

1. Copy the shared bundle files from your checkout (`<repo>`):

	```bash
	mkdir -p ~/.gemini/config/plugins/pstack/assets ~/.gemini/config/plugins/pstack/agents
	cp -a <repo>/skills ~/.gemini/config/plugins/pstack/
	cp -a <repo>/docs ~/.gemini/config/plugins/pstack/
	cp -a <repo>/assets/logo.png ~/.gemini/config/plugins/pstack/assets/logo.png
	cp -a <repo>/README.md ~/.gemini/config/plugins/pstack/README.md
	```

	Keep `docs/` and `README.md` in the installed plugin. `skills/poteto-help/SKILL.md` links them by relative path (`../../README.md`, `../../docs/guide/*.md`).

2. Write `~/.gemini/config/plugins/pstack/plugin.json` using only Antigravity-supported top-level fields. Antigravity silently drops unknown keys (`$schema`, `license`, `keywords`, `category`, `tags`, `skills`, `agents`).

	```json
	{
		"name": "pstack",
		"displayName": "pstack",
		"version": "0.15.48",
		"description": "if you want to go fast, go deep first. pstack helps you write less, but higher quality code. rigorous agent workflows you can parallelize with confidence.",
		"logo": "assets/logo.png",
		"author": {
			"name": "Lauren Tan"
		},
		"homepage": "https://github.com/cursor/plugins/tree/main/pstack",
		"repository": "https://github.com/cursor/plugins",
		"suggestedPrompts": [
			"/poteto-mode reproduce and fix a bug with runtime evidence",
			"/interrogate review the current diff",
			"/poteto-help which skill should I use for this task?"
		]
	}
	```

	`logo` must be a relative path to a square image at least 128x128 (`assets/logo.png` is 512x512). `suggestedPrompts` takes up to 3 entries.

3. Adapt every file under `agents/` into `~/.gemini/config/plugins/pstack/agents/`.

	Raw Cursor agent files omit `subagent`, `mainAgent`, and `tools`, and `poteto-agent.md` sets Cursor-only keys (`is_background`, `model`). In Antigravity, omitting `tools` falls back to a small read-only toolset, which breaks write-capable delegates (`poteto-agent`) and diff cleaners (`comment-sicko`, `slop-sicko`).

	Keep the markdown body of each agent, drop `model`, `is_background`, and `color`, and set these frontmatter fields:

	| Agent | Required frontmatter fields | Body adjustment |
	| --- | --- | --- |
	| `poteto-agent` | `subagent: true`, `mainAgent: false`, `tools: [read_file, edit_file, write_file, run_command, manage_task, search_web]` | Point the fallback `poteto-mode/SKILL.md` lookup to `~/.gemini/config/plugins/pstack/skills/poteto-mode/SKILL.md` instead of `~/.cursor/plugins/`. |
	| `comment-sicko` | `subagent: true`, `mainAgent: false`, `tools: [read_file, edit_file, run_command, manage_task, search_web]` | None. Omit `write_file` because it only edits existing files. |
	| `slop-sicko` | `subagent: true`, `mainAgent: false`, `tools: [read_file, edit_file, run_command, manage_task, search_web]` | None. Omit `write_file` because it only trims existing files. |

4. Leave `skills/*/SKILL.md` unchanged. Antigravity natively parses `disable-model-invocation: true` (`disableModelInvocation: true`), so only `/setup-pstack` auto-triggers from prose and all other skills stay explicit-only.

## Verify installation

Antigravity discovers `~/.gemini/config/plugins/pstack/` automatically and makes its skills available from the next turn. Verify what the Language Server loaded through its local Connect endpoint (`ANTIGRAVITY_LS_ADDRESS` defaults to `localhost:5387`, with `ANTIGRAVITY_CSRF_TOKEN` in the shell environment).

Never print `GetAllPlugins` unfiltered because it inlines the full text of every `SKILL.md`. Pipe it through `node` (or `jq` if installed):

```bash
curl -sS -X POST \
	"http://${ANTIGRAVITY_LS_ADDRESS:-localhost:5387}/exa.language_server_pb.LanguageServerService/GetAllPlugins" \
	-H "Content-Type: application/json" \
	-H "x-codeium-csrf-token: ${ANTIGRAVITY_CSRF_TOKEN}" \
	-d '{}' | node -e '
const data = JSON.parse(require("fs").readFileSync(0, "utf8"));
const p = (data.plugins || []).find(x => x.name === "pstack");
console.log(JSON.stringify({
	name: p.name,
	dir: (p.path || "").split("/").pop(),
	version: p.version,
	disabled: !!p.disabled,
	isGlobal: !!p.isGlobal,
	skillsCount: (p.skills || []).length,
	agents: (p.agents || []).map(a => ({
		name: a.agent?.name,
		subagent: a.agent?.subagent,
		mainAgent: a.agent?.mainAgent,
		tools: a.agent?.config?.agentConfig?.mixinConfig?.tools?.map(t => t.name)
	}))
}, null, 2));
'
```

Confirm:

- `disabled` is `false` and `isGlobal` is `true`.
- `skillsCount` matches the number of skill directories in `skills/` (60 at v0.15.48 with `deslop` and `reframe`).
- `poteto-agent`, `comment-sicko`, and `slop-sicko` all appear with `subagent: true`, `mainAgent: false`, and their declared `tools`.

To enable, disable, or uninstall the plugin, open `[pstack](customization://pstack)` on the **Customizations** page. Key the link on the install directory name (`pstack`), never `plugin://`. Never hand-edit `~/.gemini/config/config.json`.

## Sync after pulling updates

After pulling upstream changes or editing skills in `<repo>`, re-copy `skills/`, `docs/`, and `README.md`, update `version` in `~/.gemini/config/plugins/pstack/plugin.json`, reapply any body changes to `~/.gemini/config/plugins/pstack/agents/*.md` while keeping their Antigravity frontmatter, and rerun the verification command above.

## Tools

Map Cursor names inside pstack skills and playbooks with this table. Drop any Cursor field that has no Antigravity equivalent.

| Cursor | Antigravity |
| --- | --- |
| `Task` | `invoke_subagent` for a single delegate. Use `run_workflow` for code-orchestrated fan-out or pipelines. Do not call `swarm` unless the user explicitly invoked `/swarm`. |
| `AskQuestion` | `ask_question` |
| Open a todolist, or copy steps into the todolist tool | `update_steps` (and `update_focus` for live phase status) |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` on `~/.gemini/config/plugins/pstack/skills/<name>/SKILL.md` and follow it. |
| `Grep`, `Glob` | `run_command` with `rg`, `grep`, or `find` |
| `/loop` | `schedule` (one-shot timer via `DurationSeconds` or recurring job via `CronExpression`) |

## Subagent fields

| Cursor | Antigravity |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"` |
| `readonly: true` | `TypeName: "research"` (read-only sandbox, no network) |
| `poteto-agent`, `comment-sicko`, `slop-sicko` | Same `TypeName` once installed in `~/.gemini/config/plugins/pstack/agents/` |
| `environment: "cloud"` | `Workspace: "branch"` (isolated clone) or `Workspace: "share"` (shared repo, separate working copy) |
| `environment: "local"` | `Workspace: "inherit"` (default) |
| `cloud_base_branch: <b>` | Tell the subagent to check out `<b>` in its prompt |
| `run_in_background: true` | Omit. `invoke_subagent` always runs in the background and notifies on completion. |
| `resume` | `send_message` with the existing subagent's `conversationId` |
| `file_attachments` | List absolute file paths in `Prompt` |

## Models and `/setup-pstack`

Antigravity's `invoke_subagent` and `run_workflow` `agent(...)` accept only four `Model` tier values: `inherit`, `pro`, `flash`, and `flash_lite`. Cursor slugs (`claude-opus-5-5-xhigh-fast`, `claude-fable-5-2-high`, `gemini-4-neon-xhigh`) are rejected by the tool schema and must never be passed.

- `/setup-pstack` writes `~/.agents/pstack-models.md` without YAML frontmatter. pstack skills read this file when picking models.
- Map pstack's `inherit-parent` and `auto` aliases to `Model: "inherit"` (or omit `Model`).
- Recommended mapping under the `large` budget:
	- `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`: `inherit-parent` (or `pro`)
	- `arena runners`: `inherit-parent, pro, pro`
	- `arena cross-judge pool`: `pro` (`inherit-parent` and `auto` never act as cross-judge)
	- `swarm workers`: `flash` (or `flash_lite` for high-volume mechanical checks)
	- `interrogate reviewers`: `inherit-parent, pro, flash`

## Paths

| Cursor | Antigravity |
| --- | --- |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.gemini/config/plugins/<dir>/`, `plugin.json` |
| `~/.cursor/skills/`, `.cursor/skills/` | `~/.gemini/config/skills/`, `.agents/skills/` |
| `~/.cursor/rules/pstack-models.mdc` | `~/.agents/pstack-models.md` (read on demand by pstack skills) |
| `.cursor/rules/*.mdc` | `GEMINI.md`, `AGENTS.md`, or `.agents/rules/*.md` |
| `~/.cursor/projects/<slug>/agent-transcripts/` | `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (and `transcript_full.jsonl` when fields are truncated) |

## Cursor-only features

| Cursor | Antigravity |
| --- | --- |
| `control-ui` | Built-in `browser` subagent (`TypeName: "browser"`) |
| `control-cli` | `run_command` and `manage_task` |
| `/create-skill` | Follow the Agent Skills format (`SKILL.md` with `name` and `description`) or use `agy-customizations` |
| Cursor Automations (`benny`, routines, webhooks) | Skip with a one-line note, or use Antigravity's `automation` skill for scheduled local runs |
| Bugbot | Triage GitHub PR review comments with `gh`; skip steps that start or wait for Bugbot when no Bugbot check exists |
| Built-in PR tool | Use `gh pr create` or `origin pr create` as specified in the playbook |
