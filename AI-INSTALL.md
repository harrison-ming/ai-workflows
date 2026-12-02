# Installing ai-workflows (instructions for AI assistants)

You are an AI assistant helping a user install or adopt ai-workflows. Follow these steps in order.
Do not skip the checks. Stop and ask the user whenever a step says ASK.

Repository: https://github.com/harrison-ming/ai-workflows

## What this is

ai-workflows is not software. It is a set of rules and templates for AI-assisted development. "Installing" it means adopting the workflow in `claude-codex-workflow/` into the user's current project: one AI is the commander (plans, dispatches one small task at a time, verifies, records progress), another AI is the worker (implements one task from a handoff form), and a different model is the reviewer (read-only, reports problems at the end of each stage).

What it changes in the user's project:

- A marked rules section appended to the rules file of each AI tool involved (for example `CLAUDE.md`, `AGENTS.md`, or a tool's custom instructions).
- `docs/plan.md` (plan file) and `docs/handoff.md` (handoff form), filled with the user's real project information.

Nothing is installed system-wide. No code is run.

You do not need to clone the repository. Fetch files from these raw URLs:

| File | Raw URL |
|---|---|
| Method overview (Chinese) | https://raw.githubusercontent.com/harrison-ming/ai-workflows/main/claude-codex-workflow/README.md |
| Commander and worker rule blocks (Chinese and English) | https://raw.githubusercontent.com/harrison-ming/ai-workflows/main/claude-codex-workflow/commander-rules.md |
| Plan file template | https://raw.githubusercontent.com/harrison-ming/ai-workflows/main/claude-codex-workflow/templates/plan-template.md |
| Handoff form template | https://raw.githubusercontent.com/harrison-ming/ai-workflows/main/claude-codex-workflow/templates/handoff-form.md |
| Review request template | https://raw.githubusercontent.com/harrison-ming/ai-workflows/main/claude-codex-workflow/templates/review-request.md |
| Guide: Claude Code as commander, Codex as worker | https://raw.githubusercontent.com/harrison-ming/ai-workflows/main/claude-codex-workflow/guides/claude-code-with-codex.md |
| Guide: any tools, including Chinese domestic models | https://raw.githubusercontent.com/harrison-ming/ai-workflows/main/claude-codex-workflow/guides/domestic-models.md |

The templates and guides are written in Chinese. The rule blocks exist in Chinese and English.

## Decide the path first

| User's situation | What to do |
|---|---|
| (a) Has both Claude Code and Codex CLI | Follow `guides/claude-code-with-codex.md`: Claude Code is the commander, Codex is the worker. It requires the bridge https://github.com/harrison-ming/claude-codex-bridge; install it by following that repository's `AI-INSTALL.md` (raw: https://raw.githubusercontent.com/harrison-ming/claude-codex-bridge/main/AI-INSTALL.md), then come back here for sections 2 to 4 |
| (b) Anything else (Cursor, CodeBuddy, Chinese domestic models, only one tool, a web chat) | Follow `guides/domestic-models.md` with whatever tools the user has. One tool is enough to start: two separate sessions (commander and worker) plus a different model as reviewer |
| (c) Just wants to read or understand the method | Make no changes. Summarize the three roles, the three practices from the method overview (explicit plan, verify each step, a review round per stage) and the file list above, and stop |

## 1. Check prerequisites

All checks are read-only.

| Check | Command / action | Expected | If it fails |
|---|---|---|---|
| Which AI tools the user uses | ASK the user | A list, for example "Claude Code and Codex" or "Cursor only" | Cannot continue without it |
| Which rules file each tool reads | Map known tools: Claude Code reads `CLAUDE.md` in the project root; Codex reads `AGENTS.md` in the project root. For any other tool, ASK the user where its custom instructions or project rules go | Each tool has a known rules location | If the user does not know, suggest they check the tool's documentation; do not guess a file name |
| Current directory is the user's project root | `pwd` (on Windows PowerShell: `Get-Location`), then ASK the user to confirm | The user confirms this is the project root | Ask the user for the right directory and work there |
| Git repository (recommended) | `git rev-parse --show-toplevel` | Prints the same directory as above | Not required. Recommend git so the user can review and undo changes; do not run `git init` unless the user asks |
| Existing files | `ls CLAUDE.md AGENTS.md docs/plan.md docs/handoff.md` (on Windows PowerShell: `Test-Path` for each) | Shows which of these already exist. "No such file" errors for missing ones are normal | Missing files are fine; they will be created |
| For path (a) only: bridge installed | `claude mcp list` (note: it briefly starts each configured server to health-check it) | An entry whose command ends in `claude-codex-bridge/dist/index.js` (or `claude-codex-bridge\dist\index.js` on Windows) is listed as connected. The server name may be anything; match on the path and note the name for section 3. A project-scoped entry may show "Pending approval" until the user starts `claude` in the project and accepts it | Install the bridge first via its `AI-INSTALL.md` |

## 2. ASK the user before changing anything

- **Roles.** Which tool (and which session) is the commander, which is the worker, and which model is the reviewer? The reviewer must be a different model from the worker. For path (a) the default is: Claude Code = commander, Codex = worker, a third model = reviewer.
- **Language.** Use the Chinese or the English rule block? Both have the same content. Also ask in which language `docs/plan.md` and `docs/handoff.md` should be written.
- **Existing files.** For each of `CLAUDE.md`, `AGENTS.md` (or the other tools' rules files), `docs/plan.md` and `docs/handoff.md` that already exists: merge (append a clearly marked section, see section 3) or skip? Never overwrite.
- **Paths.** The rules assume `docs/plan.md` and `docs/handoff.md`. If the user wants other paths, use them and update the paths inside the copied rule blocks to match.
- **Project facts for the plan.** Ask the user for: a one-line description of the project, target platforms, tech stack, UI languages (e.g. Chinese and English), design source (design files or prototype, if any), the stages and the small tasks in each stage with checkable acceptance criteria, decisions already made, and approaches already rejected. Do not invent any of this; leave a clearly marked `TODO (ask the user)` where the user has no answer yet.
- **First task.** Which task should the first handoff form describe? Minimum before you can count step 5 of section 3 (the handoff form) as done: the first task's handoff fields 目标 (goal), 本次任务范围 (scope), 允许改动的文件 (files allowed), 不许做的 (out of scope) and 验收标准 (acceptance criteria) are complete. If the user cannot answer some of them now, mark them `TODO (ask the user)` and tell the user the commander will ask for them before dispatching.
- **Project with no code yet.** If the project directory has no code, ASK whether the first task may create the project skeleton, and in which directories. The answer fills 允许改动的文件 (files allowed) for the first task. Framework scaffolds (e.g. `flutter create`, React Native, Xcode templates) also create platform folders and config files (`ios/`, `android/`, lockfiles, analysis config), and platform permissions (e.g. microphone or camera usage descriptions) live in those folders: tell the user, and ASK whether to allow them; if undecided, record it under 未决问题 (open questions).

Show the user the full list of files you will create or change, and for each one whether you will create it or append to it. Wait for confirmation.

## 3. Install

1. **Fetch the rule blocks** from the `commander-rules.md` raw URL. It contains a commander block and a worker block, each in Chinese and English. Use the language chosen in section 2.

2. **Commander block into the commander's rules file.** Wrap it in markers and append it to the end of the file (create the file if it does not exist):

   ```markdown
   <!-- ai-workflows: commander rules (begin) -->
   ...commander block, with file paths adjusted if the user chose other paths...
   <!-- ai-workflows: commander rules (end) -->
   ```

   For path (a) (`CLAUDE.md`), also add one line inside the markers, as the guide asks, naming the real server. Read the bridge's actual MCP server name `<name>` from `claude mcp list` (the entry whose command ends in `claude-codex-bridge/dist/index.js`, or `claude-codex-bridge\dist\index.js` on Windows) and write, for example: "Dispatch all work to Codex through the `codex_execute` tool of the MCP server `<name>` (use `codex_analyze` for read-only analysis)." Chinese: "派活一律通过 MCP 服务 `<name>` 的 `codex_execute` 交给 Codex (只读分析用 `codex_analyze`)."

3. **Worker block into the worker's rules file**, with the same kind of markers (`ai-workflows: worker rules (begin)` / `(end)`). For path (a) this is `AGENTS.md`.

   Never put the commander block into the worker's rules file. In particular, if Codex is the worker, never put the commander block into `AGENTS.md`: Codex may then act as the commander and refuse to write code.

   If the commander and the worker are two sessions of the same tool reading the same rules file, put both blocks in that file; each block's first line states which role it applies to. If a tool has no rules file (for example a web chat), give the user the block to paste into that tool's custom instructions instead of writing a file.

4. **Create `docs/plan.md`** from the plan template. The template is filled with a fictional example app; keep only its structure (project overview with current stage and next task, stages with checkbox tasks and acceptance criteria, "Decided", "Rejected approaches", progress log) and fill it with the answers from section 2. Remove all of the example app's content. If the user chose English, translate the headings; the English commander block refers to the sections as "Decided" and "Rejected approaches".

5. **Create `docs/handoff.md`** from the blank form in the handoff template (the part under its blank-template heading, not the filled example), and fill it in for the first task the user chose. Every field must come from the user or from `docs/plan.md`; mark unknowns as `TODO (ask the user)`. This file must exist before the first commander session, because the commander rules start by reading it.

6. **Review request template.** Do not create a file for it. Tell the user it is used at the end of each stage, and give them the raw URL. Remind them at the same time: send the reviewer only the minimal diff, strip secrets and real user data, and first confirm the reviewer service is allowed to receive the project's code. If they prefer a local copy, ASK where to put it (for example `docs/review-request.md`).

7. If a file already existed and the user chose merge, append the marked section at the end and leave every existing line unchanged.

## 4. Verify

| Step | Command / action | Expected |
|---|---|---|
| 1 | Search each rules file for the markers, for example `grep -n "ai-workflows:" CLAUDE.md AGENTS.md` | The commander markers appear only in the commander's file, the worker markers only in the worker's file (or both in one shared file, if that was the setup) |
| 2 | Check the worker's file does not contain the commander block, for example `grep -nE "^# (Commander Rules|总指挥规则)" AGENTS.md` when Codex is the worker | No match. The worker block mentions the commander rules in its first sentence, which is fine; a match on the heading line means the commander block was copied there |
| 3 | `ls docs/plan.md docs/handoff.md` | Both exist, and neither contains the fictional example app from the templates |
| 4 (end-to-end) | Start a NEW session of the commander tool in the project and send: "Read docs/plan.md and docs/handoff.md and restate the current state in 3 sentences." If the commander is Claude Code, you can run this yourself non-interactively from the project root: `claude -p "Read docs/plan.md and docs/handoff.md and restate the current state in 3 sentences. Do not change any files." < /dev/null`. For other tools, ask the user to do it | It restates the current stage, the next task and the rejected approaches correctly, and does not start coding or dispatching before the user confirms. Extra lines coming from the user's own user-level instruction files are normal |
| 5 (optional, worker role) | In a new worker session, ask: "Which role do your project rules assign to you? Answer in one sentence and do not change any files." If the worker is Codex, you can run it non-interactively from the project root: `codex exec -s read-only "Which role do your project rules assign to you? Answer in one sentence and do not change any files." < /dev/null` | It answers that it is the worker and follows the handoff form |

## 5. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| The worker refuses to write code, or tries to dispatch tasks | The commander block ended up in the worker's rules file (for example in `AGENTS.md` when Codex is the worker) | Remove the commander block from the worker's file; keep only the worker block there |
| The commander starts writing feature code itself | The commander block is missing from the file that tool reads, or the user asked it to code | Check the commander block is in the right file for that tool and the session was started after the change; the rules allow the commander to code only when the human explicitly asks |
| A new session does not read the plan or handoff file | The tool did not load the rules file (wrong file name or location, or session started before the change), or the paths in the rules differ from the real files | Confirm the rules file location for that tool, start a new session, and make the paths in the rule block match `docs/plan.md` and `docs/handoff.md` |
| The commander stops at the start saying the handoff file is missing | `docs/handoff.md` was not created | Create it from the blank handoff form and fill in the first task |
| The AI redoes an approach the user already rejected | It is not written under "Rejected approaches" in `docs/plan.md` | Add it with the reason; the rules forbid re-introducing rejected approaches |
| The worker changes files outside the task | The handoff form has no "files allowed" / "out of scope" list, or the task is too large | Fill those fields and split the task smaller |
| A role answer looks wrong even though the project rules files are correct | User-level instruction files (global rules that the tool loads for every project, for example a user-level `CLAUDE.md` or `AGENTS.md` in the tool's own config folder) also load and can add to or override the project rules | ASK the user to check their user-level instruction files for conflicting role or workflow rules; do not edit them yourself |
| The reviewer edits code | The reviewer has write access | Set the reviewer tool to read-only if it supports it; otherwise send only the diff and state "find problems only, do not edit" |

## 6. Safety rules for the assistant

- Do not commit, push or publish anything on the user's behalf.
- Do not read, print or move the user's credentials, tokens or API keys.
- Do not change global configuration. Write rules into project files, not into the user's global rules files, unless the user explicitly asks.
- Do not delete or overwrite existing user files without explicit confirmation. Only append marked sections.
- Do not invent project facts in `docs/plan.md` or `docs/handoff.md`; ask the user or leave `TODO (ask the user)`.
- Before sending code to an external reviewer (especially a web chat), remind the user to confirm that service may receive the project's code, to send only the necessary diff, and to remove secrets and real user data.

## 7. Uninstall

1. In each rules file you changed, delete everything from `<!-- ai-workflows: ... (begin) -->` to the matching `(end)` marker, inclusive. If you created the file and it now contains nothing else, ASK the user whether to delete it.
2. Delete `docs/plan.md` and `docs/handoff.md` if you created them (ASK first; the user may want to keep the plan). If a local copy of the review request template was created, delete it too.
3. For path (a), uninstalling the bridge is described in the bridge repository's `AI-INSTALL.md`, section 7.
