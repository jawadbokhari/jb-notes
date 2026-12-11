---
categories:
  - "[[AI]]"
tags:
  - prompting
  - claude-code
  - audit
created: 2026-12-11
updated: 2026-12-11
org: JB
status: active
people: []
---

# Instruction tier map

Every file that shapes a Claude Code session on the Mac, what loads together, and where files overlap or conflict. Built on 2026-12-11 from `find` over `~/ai`, `~/work`, `~/EFAgentic` and `~/projects` (worktrees, `node_modules` and `.git` skipped). Input for the test tasks and ablation runs.

## How loading works

- Always: `~/.claude/CLAUDE.md`, which imports `~/.agents/AGENTS.md` (shared with Codex and Gemini).
- At start: every `CLAUDE.md` and `AGENTS.md` from the launch folder up to `~`. `settings.json` sets `agents-md@builtin` to `claude-md-and-agents-md`, so both files of a folder load.
- On demand: a subfolder's files load when Claude reads a file in that subfolder (I expect this from the Claude Code docs; not tested here).
- Skills: names and descriptions of every model-invocable skill load at start (user, plugin and the launch folder's `.claude/skills`); bodies load on use. `disable-model-invocation: true` keeps a skill or command out of context until typed.
- Hooks: user hooks in `~/.claude/settings.json` run in every folder; project hooks add to them.

## Tier 1: home (every session)

| File | Size | Notes |
|---|---|---|
| `~/.claude/CLAUDE.md` | 4.1 KB | Claude-only additions |
| `~/.agents/AGENTS.md` | 9.2 KB | Shared core |
| `~/.claude/settings.json` | 13.5 KB | 8 SessionStart, 3 Stop, 6 PreToolUse, 1 PostToolUse, 1 SessionEnd hook |
| `~/.agents/skills` (= `~/.claude/skills`) | 44 skills | 27 model-invocable, 17 user-only (all `gws-*` vendor skills are user-only) |
| `~/.claude/commands` | 13 commands | 9 model-invocable after the 2026-12-11 fix |
| `~/.claude/agents` | 9 agents | All pin model and effort |
| Plugins | vercel (on), design (off) | vercel adds about 45 skill descriptions to every session |

## Tier 2: the `~/ai` vault

| File | Size | Loads when |
|---|---|---|
| `~/ai/AGENTS.md` | 7.1 KB | Any session under `~/ai` |
| `~/ai/JB-Agile/AGENTS.md` | 6.7 KB | Under `JB-Agile` |
| `~/ai/Expertflow/AGENTS.md` | 2.5 KB | Under `Expertflow` |
| `~/ai/JB/AGENTS.md` | 1.9 KB | Under `JB` |
| `~/ai/Sarkar/AGENTS.md` | 3.7 KB | Under `Sarkar` |
| `~/ai/.claude/settings.json` | | 1 PreToolUse, 1 PostToolUse hook |
| `~/ai/JB/.claude` | | 9 commands, 3 skills (agentkit-docs, claude-obsidian-slides, job-apply) |
| `~/ai/System/.claude/skills` | | review-agent-md |

Tier 3 in the vault (subfolder files): `Expertflow/Expertflow_Strategy` 8.1 KB, `Expertflow/confluence-kb-restructure` 10.6 KB, `Expertflow/Diagrams_with_Draw.io`, `Expertflow/Expertflow_Context/Org Redesign 2026`, `JB-Agile/Clients/PLPA`, `JB-Agile/Ventures/Khudee`, `JB/jb-notes/Prompting`, three under `JB/Speaking`, plus an archived `_archive/Job Search (starter)` with its own skill and `CLAUDE.md`.

## Tier 2 and 3: code roots

- `~/work` (Expertflow): 15 `AGENTS.md`, 7 `CLAUDE.md`. Largest: `CIB-Yomo/sow-final` 12.7 KB.
- `~/EFAgentic` (Expertflow): 16 `AGENTS.md`, 13 `CLAUDE.md`, 3 `GEMINI.md`. Five files are 33 to 39 KB.
- `~/projects` (JB Agile and personal): 5 `AGENTS.md`, largest `personal/Experiments/OB1` 7.7 KB. No conflicts found.

## Findings

### Conflicts

1. Browser tool: `~/.agents/AGENTS.md` says the `playwright` CLI for pages that need JavaScript, clicks or a login; the `agent-browser` skill (added 2026-11-05, newer) claims the same case; `job-apply` still uses Playwright. Waiting on JB's choice.
2. Jira order: `settings.json` `autoMode` text still says "the jira MCP server first, acli as fallback", a third version next to `AGENTS.md` and `CLAUDE.md`. JB applies this edit (auto mode blocks Claude from changing its own settings).
3. `~/work/UX-Reimagined/CLAUDE.md` points to `C:\Users\LENOVO\EF-DesignSystem`, a Windows path that does not exist on this Mac.

### Double loading

4. `~/EFAgentic/EFSpecCatalog` and `~/EFAgentic/EFITAssets-gitlab-mcp`: `CLAUDE.md` is a byte-for-byte copy of `AGENTS.md` (39 KB and 36 KB), so a session there carries the same text twice. `Marketing-Presales/projects/crm` (and its `crm/crm` copy) has the same pattern at 1.4 KB.
5. About 10 folders have a `CLAUDE.md` that is only `@AGENTS.md`. With `agents-md@builtin` loading `AGENTS.md` natively, I expect these to load it twice unless Claude Code deduplicates; one test in the ablation step settles it.

### Size and noise

6. Five `EFAgentic` `AGENTS.md` files are 33 to 39 KB, far over the guideline budget of under 200 lines for an area file.
7. Project skill counts: `EFAgenticSpec` 91, `EFAgenticSpec-gitlab` 90, `UX-Reimagined` 74, `ai-native-cdp` 70, `EFSpecCatalog` 60, `Expertflow_Context` 46, `Marketing-Presales` 46, `EFITAssets-gitlab-mcp` 45 (mostly BMad installs). Each adds its descriptions to every session started there, on top of about 27 user and 45 vercel skills.
8. Duplicate clones: `EFAgenticSpec` and `EFAgenticSpec-gitlab`, `EFITAssets` and `EFITAssets-gitlab-mcp`, and `~/work/Expertflow_Context` and `~/ai/Expertflow/Expertflow_Context` (both have an `Org Redesign 2026/AGENTS.md`, 1.4 KB and 1.9 KB, so they have drifted).
9. The vercel plugin is on globally and lists about 45 skills in every session, including vault and Expertflow sessions that never deploy to Vercel.

### Hooks

10. `EFAgentic/EFITAssets` adds 7 project hooks (UserPromptSubmit, 4 PreToolUse, SessionStart, Stop) on top of the 19 user hooks; three more EFAgentic repos add a SessionStart hook each. Hook output counts toward context the same way the handoff hook did.
11. In `~/ai/JB-Agile` the handoff hook now produces 9.5 KB because it also lists 30 GitHub issues; it trims the tail of the issue list to stay under the limit.
