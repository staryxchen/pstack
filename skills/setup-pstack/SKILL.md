---
name: setup-pstack
description: Configure which models pstack uses per role and at what reasoning budget, in any harness. Detects the models your subagent tool accepts and writes ~/.agents/pstack-models.md, which overrides the skill defaults. Use for /setup-pstack, "configure pstack models", "pstack budget", or changing pstack's model choices.
---

# Setup pstack

Write pstack's model settings to `~/.agents/pstack-models.md`, one line per role. Every harness uses this one file, and pstack skills read it at task start. Look up your harness's subagent tool, its model and effort options, and its question tool in `../poteto-mode/references/harness.md`.

Without this file, every role runs on the parent chat model at the efforts in step 5. That is a complete setup. Run this skill to put roles on other models, to mix vendors in the review panels, or to change the budget.

## Steps

### 1. Detect available models

List the values your subagent tool's model option accepts in this session. Its schema is the dependable source, and the error a bad value returns often lists the valid ones. If your harness has a command that lists models (`opencode models`, `pi --list-models`), use it too. Note how the tool takes effort: as its own option, inside the model name, or not at all. If you can't detect any models, ask the user to paste the names they can use. Never write a model you have not confirmed. `inherit-parent` and `auto` are always valid.

### 2. Load current state

If `~/.agents/pstack-models.md` exists, read its `# budget` line and role lines as the current choices. Otherwise start from the defaults in step 5. If that file is missing but an older setup left `~/.cursor/rules/pstack-models.mdc` or `~/.claude/rules/pstack-models.md`, read that file's role lines as the current choices, and tell the user they can delete it after this run. Drop any line whose role is not in step 5 and tell the user.

### 3. Budget, map, and confirm

**(a) Ask for a budget.** Ask with your structured-question tool, or with numbered options in chat. Offer these three options with these exact labels, and name the current budget when the file records one. With no file, say that `large` matches the defaults.

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) Apply it.** Each role has a target effort, which is its default effort moved by the budget. `large` keeps it, `medium` lowers it one step, and `small` lowers it two steps, on the ladder `xhigh` > `high` > `medium` > `low`. No role runs above `xhigh`, and `low` stays `low`. Set every entry in the role to that target, panel entries included. Keep any model, list, or alias the user chose on an earlier run. Where the effort sits inside the model name, change that part of the name. If the result is not a detected model, use the same model's highest detected effort at or below the target, else mark the role as needing a choice. Where the tool can't set effort, the model stays bare.

**(c) Show the roles and confirm.** Show every role with its value, mark any model not in the detected set as needing a choice, and list each line step 2 dropped. Ask whether to accept as-is or change specific roles. Offer the detected models plus `inherit-parent` and `auto`, which both run the role on the parent chat model.

- Panel roles (`arena runners`, `interrogate reviewers`) take a list. One subagent runs per entry, aliases included, so the list length sets the count. A panel catches more when its entries come from different vendors, so suggest a mix when the detected models allow it.
- `arena cross-judge pool` is an ordered list. Arena runs one judge, the first entry from a vendor other than the parent's. An alias never judges. With no pool, Arena skips the judge.
- `swarm workers` is the model for every worker, unless a race assigns one per arm. Verification runs on it too.

### 4. Validate

Every model written is in the detected set, and every effort is `xhigh` or below. `inherit-parent` and `auto` always pass. If a chosen model is not available, ask again.

### 5. Write the file

Overwrite `~/.agents/pstack-models.md` whole, so re-runs stay idempotent. Write no frontmatter. Write each value as your subagent tool takes it:

- `<model> <effort>` when effort is its own option, such as `opus xhigh`.
- The bare model name when the effort is inside the name or the tool can't set it, such as `claude-opus-5-5-xhigh` or `pro`.
- `inherit-parent <effort>` to run on the parent chat model at an effort.

The defaults, with the `large` budget:

```
# pstack model configuration. One line per role. Delete a line to fall back to the default.
# Value: `<model> [<effort>]`. <model> is what your subagent tool accepts, or `inherit-parent` / `auto` for the parent chat model.
# Effort: low < medium < high < xhigh. Leave it off when your tool can't set it.
# budget: large (xhigh)
feature, refactoring: inherit-parent xhigh
bug-fix: inherit-parent xhigh
perf-issue: inherit-parent xhigh
hillclimb: inherit-parent xhigh
judgment and prose: inherit-parent xhigh
arena runners: inherit-parent high, inherit-parent high, inherit-parent high
swarm workers: inherit-parent high
interrogate reviewers: inherit-parent high, inherit-parent high, inherit-parent high
```

Add `arena cross-judge pool: <model>, ...` only when the user picks at least one model from a vendor other than the parent's.

### 6. Confirm

Tell the user the path you wrote. pstack skills read it each time they pick a model, so it applies from the next subagent spawn. Re-running this skill updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /create-verification-skill." On yes, run the **create-verification-skill** skill at `../create-verification-skill/SKILL.md`. On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /create-formal-verification-skill." On yes, run the **create-formal-verification-skill** skill at `../create-formal-verification-skill/SKILL.md`. On no, move on without pushing.
