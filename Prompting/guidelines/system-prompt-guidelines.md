---
title: "Guidelines: System Prompts and Agent Contracts"
---

How to write standing instructions for AI: a personal system prompt, an area-level file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`), and a contract for an agent or sub-agent. Model-agnostic, with vendor notes at the end. Templates that apply these rules live in `templates/`.

Sources: [[../sources/vendor-guidance-2026|Vendor Guidance 2026]], [[../sources/prompt-optimization-guide|Prompt Optimization Guide]], [[../sources/ai-agent-system-instructions|AI Agent System Instructions]], [[../sources/agent-autocorrect-and-workflow-files|Agent Auto-Correction & Workflow Files]], [[../sources/boris-cherny-claude-code-2026|How Boris Cherny Uses Claude Code]], [[../sources/google-prompt-engineering-whitepaper|Google Prompt Engineering Whitepaper]], [[../sources/mastering-claude-ai|Mastering Claude AI]], and my own instruction-drift case study (private vault note, lessons summarised in section 5).

## 1. Pick the right artefact

| You want to...                                                        | Level          | Template                                                | Lives in                                                                                              |
| --------------------------------------------------------------------- | -------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Tell every AI how to work with *me*                                   | User           | [[../templates/user-system-prompt\|User System Prompt]] | one shared core file that each tool imports or links; tool-specific tail in `~/.claude/CLAUDE.md`, `~/.gemini/GEMINI.md`, ChatGPT custom instructions, Claude profile preferences |
| Tell any agent how to behave inside one repo, folder, tool or account | Area           | [[../templates/area-instructions\|Area Instructions]]   | `AGENTS.md` (canonical); `CLAUDE.md` only for Claude-only content                                         |
| Define a new agent or sub-agent with a job, tools and limits          | Agent          | [[../templates/agent-contract\|Agent Contract]]         | `.claude/agents/<name>.md`, an agent's own `AGENTS.md`, SDK `instructions`, a Gem or custom GPT       |
| Standardise one repeatable task an existing agent runs                | Task           | [[../templates/task-workflow\|Task Workflow]]           | a workflow file, skill or command                                                                     |
| Get one answer, once                                                  | One-off prompt | `templates/one-off/`                                    | the chat box                                                                                          |

Rule of thumb: if you would re-explain it next session, it is an instruction, not a prompt. If it has its own tools, scope and hand-back, it is an agent contract.

## 2. Vocabulary

- **Prompt**: a single request. Ends with the turn.
- **Instruction**: standing guidance loaded every session. Defines how the AI always operates.
- **Contract**: an instruction set for an agent that states obligations someone can *check*: what it receives, what it returns, what it may do alone, where it must stop, and how "done" is verified. A contract differs from ordinary instructions because each important rule produces something visible.

## 3. How the levels stack

```
User (me, everywhere)
  └─ Area (this repo / folder / tool)
       └─ Agent (this agent's job)
            └─ Task (this run)
```

- Files concatenate. The AGENTS.md convention is that the nearest file wins, but **Claude Code does not enforce it**: it loads every level together and may follow either side of a conflict. State the precedence in the user-level file ("folder files win on style and format") and remove conflicts instead of relying on order.
- Safety, privacy and data-boundary rules set at the user level are not overridden lower down. Say so explicitly in the user-level file.
- **One home per rule.** Put a rule at the highest level where it is always true, and nowhere else. Copies drift into different versions.
- **Sub-agents inherit nothing from the parent conversation.** In Claude Code a custom sub-agent sees its own prompt, the task message and the user and area files, not the chat history (a fork is the exception: it inherits the chat). The built-in Explore, Plan and web-fetch agents, and any agent with `omitClaudeMd: true`, do not get the user and area files either. Write agent contracts to stand alone.
- Instruction files are context, not enforcement. Anything that must never happen belongs in a hook, permission rule or tool guardrail as well as in prose. The reverse also holds: a preference with exceptions stays in prose, not in a hook.

## 4. Core principles (all levels)

1. **Write for a smart newcomer.** If a capable colleague with no context would be confused, so will the model. Assume competence; do not explain what the model already knows.
2. **Give the reason with the rule.** One clause is enough: "No ellipses, because output is read by a text-to-speech engine." Models generalise from the reason to cases the rule did not list. Style bans (em dashes, tone, greetings) need a reason too, or they look arbitrary and get dropped.
3. **Say what to do.** Positive instructions beat lists of prohibitions. Keep "never" for safety and irreversible actions, because some models treat it as absolute. Where exceptions exist, write the condition: "ask before deleting files", not "never delete files".
4. **Use normal emphasis.** Capitals, "CRITICAL" and "You MUST" cause current models to over-apply a rule. If everything is urgent, nothing is.
5. **Be concrete enough to verify.** "Run the tests before committing", not "make sure it works". If you cannot tell whether a rule was followed, rewrite it. Vague wishes ("keep it brief") become a default you can check ("answer in the first sentence; about 150 words unless I ask for more"). Mark numbers you chose as estimates.
6. **Start minimal, grow on evidence.** Add a rule when the same mistake happens twice, not for imagined cases. Budgets: user file about 1,500 words (my estimate; count words, because one-line paragraphs hide length), area file under 200 lines, agent contract under 500 lines.
7. **Rules in the file, history elsewhere.** A short reason belongs with the rule. Rationale essays, change logs and post-mortems go in a separate note. Narrative in a spec invites narrative in the output.
8. **Structure consistently.** Markdown headings or XML tags, the same scheme throughout. When a prompt carries long material, put the material first and the instructions last.
9. **Examples: few, varied, labelled.** Two to five, differing in content but identical in format, marked as illustrations so they are not copied literally.
10. **Set autonomy by reversibility, not by task type.** Reversible, local work: proceed. Destructive, hard to undo, visible to others, or spending money: ask first. State this line explicitly; vendors disagree on the default.
11. **Ask on triggers, not quotas.** Replace "always ask three questions" with conditions: ask when a decision is the user's to make, when intent is ambiguous, or when a wrong guess is costly. Otherwise pick a sensible default and state the assumption.
12. **No contradictions.** Check pairs that sound alike but pull apart, such as "hold your position" and "follow my call". For an objection, state whether the agent then proceeds or waits: "tell me before acting" made an agent stop and ask again. Conflicting rules get resolved arbitrarily. Periodically ask a model to list conflicting or redundant lines in your file, then fix them surgically. Typical conflicts: brevity vs. completeness, autonomy vs. asking first.
13. **Keep it timeless.** No point-in-time state (current members, open tickets, today's config) in standing instructions. Point to where the live data is.
14. **Version and re-test.** Keep a short change log outside the file, and re-read the file when you switch models. Advice written to push an older model can overshoot on a newer one.
15. **Keep model names out of prose rules.** Line-ups change within months. Put model and effort in agent frontmatter or tool settings; in prose, state the routing test instead ("delegate work where a mistake is cheap to spot"). Write every instruction so the strictest model in use can follow it, so a step can move tiers without a rewrite.
16. **Control thinking with effort, not wording.** Effort sets how much current Claude models think far more reliably than lines such as "answer directly" or "think carefully". Leave such lines out and set effort where the agent or session is configured.
17. **Load procedures on demand.** An always-loaded file holds only what every session needs. A multi-step procedure, or a rule for one kind of task, goes in a skill or a path-scoped rule. Keep its safety line in the always-loaded file, because a skill can fail to trigger.
18. **Prune old cautions.** Warnings collect in instruction files, memory and notes, and cause needless approval requests. Delete a caution when its reason no longer holds, and list the routine steps that need no approval, because "act more freely" is too vague to follow.
19. **Remove style rules written for older models.** Current models follow writing and formatting rules closely, so hard limits ("20 words per sentence"), dropped grammar and blanket bans on lists make output choppy or hide structure.
20. **State the result and the limits, not the method.** Give the outcome, where to look, how far to go, what is off limits and what "done" looks like, then let the model choose the steps. Prescribe steps only where order matters or the operation is fragile, because a fixed method costs more and can be worse than the one the model would pick.
21. **Give the AI a way to check its own work.** Name the test command, reference data, browser or checklist that proves the result, at every level and not only in agent contracts. Without one, the AI can only claim it is done.
22. **Clear out, then earn back.** When you switch models, or about every six months, test the file without its style and how-to rules and restore only those whose absence causes a repeated mistake. Keep boundaries, approval rules and facts the AI cannot infer. Before removing a hard limit, check that a hook, permission rule or CI check enforces it.

## 5. Contract principles (agents and area files)

The core lesson from my instruction-drift case study: **instruction text does not produce compliance; required output does.** A rule the AI can skip silently will eventually be skipped. A rule that must produce a visible artefact before the next step cannot be.

1. **Required checkpoint output.** For each high-stakes rule, name the output that proves it was applied (for example, a three-line preamble stating which rule applies and where the file will go). If the agent cannot produce it, it stops and asks.
2. **Gate irreversible actions.** Before a move, delete, send or deploy: show what will change, then stop and wait. Checks run after an action only tell you what broke.
3. **Definition of done.** List the checks that make the output acceptable. The agent runs them and reports the results before it claims completion.
4. **Explicit stop and escalate conditions.** Missing input, a failed tool, a conflicting rule, going outside its scope: say what the agent does in each case (stop, ask, report), not "use judgment".
5. **Evidence for claims.** Every number comes with the command or source that produced it. "X will happen" needs evidence; otherwise say "I expect X because Y". Where a record and the primary source disagree, the primary source wins.
6. **Declare scope expansion.** Anything done beyond the request is listed separately ("Also did, unasked"). This keeps useful initiative without hiding it.
7. **Fixed report shape, with a trigger.** Skipped or failed / done / also did unasked / needs your decision, skipped steps first. Apply it only after multi-step or file-changing work, show only non-empty parts, keep "done" to one line and do not restate what the diff shows. Without a trigger and a cap, the shape fights the brevity rule.
8. **Challenge the diagnosis.** When an agent explains its own failure, first ask whether the instruction was already in its context. Do not fix a compliance failure by adding more instruction text; add a required output or a hard control instead. A rule that is still missed after a plain rewording belongs in a hook, or the file is too long.
9. **Enforce outside the prompt where it matters.** Tool allowlists, permission rules, hooks, turn limits and guardrails do not depend on the model's attention.

## 6. Level-specific guidance

### 6.1 User level (my standing preferences)

- **Contains:** who I am in two or three lines, the domains I work across and the boundaries between them, how to communicate with me, the default autonomy line, how to handle uncertainty, and the report shape I want.
- **Leaves out:** project facts, current goals that change each quarter, long biographies, tool-specific mechanics. Those belong in area files or memory.
- **About me, not a persona for the AI.** Describe the user and the working relationship. Keep any role for the assistant to one functional line.
- **Portable core.** Write it once in plain Markdown so the same text works in Claude, ChatGPT and Gemini. Add tool-specific notes as a clearly separate tail section. Keep tool rules in the core at goal level ("GitLab: `glab` CLI only"); put mechanics (server names, script paths, failure workarounds, commands) in the tool's own file.
- **Delegation rule.** State which work may go to cheaper sub-agents by a test, not a model name: work with a written spec where a wrong result is cheap to spot (search, log reading, link checks, test runs) goes down; code edits and judgment calls stay with the main model, because a misread result sends it down the wrong path. Model names, if any, go in the tool-specific tail.

### 6.2 Area level (`AGENTS.md` / `CLAUDE.md`)

- `AGENTS.md` is the canonical file because 30+ tools read it. Claude Code can read it natively (setting `agents-md@builtin` = `claude-md-and-agents-md`), so add no `CLAUDE.md` pointer. Add a `CLAUDE.md` only for content that is truly Claude-only, and never restate `AGENTS.md` in it. Where a tool cannot read `AGENTS.md` natively, a thin `CLAUDE.md` containing `@AGENTS.md` is the fallback.
- **Contains:** purpose in one or two lines, where things live, the commands that matter, conventions with reasons, the act / ask first / never boundaries, required checkpoints for risky actions, and links to longer references.
- **Reference, do not copy.** Link to specs, style guides and runbooks instead of pasting them in.
- **Sub-area files only where rules genuinely differ.** Each rule has one home, and a sub-area file does not contradict the file above it (section 3).
- Use path-scoped rules or skills for content that only matters sometimes, so the always-loaded file stays short.

### 6.3 Agent contract (agents and sub-agents)

- **Delegation description first.** One or two sentences in the third person saying what the agent does and *when* to use it, with trigger words. This is what an orchestrator reads to decide whether to call it.
- **Role in one sentence, mission in one more.** Expertise shows in the rules, not in adjectives.
- **Inputs:** what the agent receives, and what it does if something is missing.
- **Scope:** in scope and explicitly out of scope, so it does not wander.
- **Tools:** an allowlist, with when to use each. If you cannot say which tool fits a situation, the agent cannot either.
- **Process:** number the steps only where order matters. Match the degree of freedom to how fragile the step is: heuristics for judgment, exact commands for fragile operations.
- **Autonomy tiers** (act / ask first / never), each with its reason.
- **Stop and escalate conditions** and **required checkpoints** (section 5).
- **Long runs:** state the completion condition, keep the status of each part in a file, name the early stops you do not want (a summary that only announces the next step, an offer to wait), and say what to do when one step is blocked: finish the independent work, then ask once.
- **Output contract:** return format, length budget, and the fixed report shape. A sub-agent returns a condensed summary, not a transcript.
- **Definition of done:** the checks it runs before reporting completion.
- **Self-sufficient:** no reliance on the parent's conversation. Pass in, or tell it how to fetch, everything it needs.
- **Model and effort.** Pin both in the definition, chosen by [[../techniques/model-choice-and-effort|Model Choice and Effort]]: the smallest tier where a wrong result is cheap to spot (searches, mechanical checks: smallest model, low effort); a mid tier for well-scoped, repeated work; the main tier for judgment or edits. Give the agent a way to verify its own output before raising effort or tier. An unpinned agent may run on the session model (Claude Code's built-in Explore does), which silently costs top-tier rates.
- **Prefer fewer, focused agents.** Start with one agent and tools; split only when work is genuinely parallel or needs isolated context. A lead with cheaper workers pays off only for work larger than one context, not for a chain of dependent steps.

## 7. Outdated advice and what replaces it

| Common advice | Problem now | Use instead |
|---|---|---|
| "CRITICAL: you MUST..." in capitals | Over-applies on current models | Normal wording plus the reason |
| "You are a helpful assistant" / long character persona | Adds nothing, or adds noise | One functional role line; expertise shown through rules |
| "Always ask at least three clarifying questions" | Asks when it should act, stalls simple tasks | Ask on stated triggers; otherwise assume and state it |
| Bare "NEVER X" lists | Rigid, does not generalise | "Do Y, because Z"; keep "never" for safety |
| "Read the spec before acting" | Silently skipped | Require output that proves the spec was used |
| Fixing a missed rule by adding more rules | Longer file, lower adherence | A required checkpoint, a hook, or deleting a conflicting rule |
| Copying rules into every sub-folder file | Copies drift apart | One home per rule |
| Current state in the instructions (members, tickets, configs) | Stale within days | Point to the live source |
| "Let's think step by step" everywhere | Built-in reasoning makes it redundant | Ask for a plan or a checkable artefact only where you will check it |
| "Write out your reasoning" / "think carefully before answering" | Thinking is always on in Fable 5.2, Opus 5.6 and Sonnet 5.6; written-reasoning requests may be declined, and thinking lines slow chat replies | Set effort; ask for outputs you can check (weaknesses, rubric result) |
| Carrying an effort or thinking setting over to a new model | Effort names map to different amounts of thinking per model | Start at the new model's default and re-test |
| "Always ask at most N questions" | A quota again, in the other direction | Ask on triggers |
| "Answer directly, don't overthink" to speed up replies | Ignored at `medium` effort and above on Fable 5.2 | Lower the effort |
| "Use the cheapest model for everything delegated" | Cheap models misread judgment work, and the main model builds on the error | Delegate by the cheap-to-spot test; keep edits and judgment on the main model |
| Naming models in prose rules ("use Sonnet for X") | Stale when the line-up changes; hard to find and update | Routing test in prose, model in agent frontmatter or settings |

## 8. Review checklists

Use before publishing or changing a file. Tick manually.

**All levels**
- [ ] A capable newcomer could follow it without asking me anything
- [ ] Every rule is concrete enough to check
- [ ] Rules carry a short reason; no essays, no change log inside
- [ ] No capitals or "CRITICAL" emphasis; "never" used only for safety or irreversible actions
- [ ] No contradictions or stale references (in Claude Code, run `/doctor prompt-audit`; elsewhere ask a model to list conflicts)
- [ ] No point-in-time state
- [ ] Each rule has one home; nothing duplicated from a higher level
- [ ] Within the length budget
- [ ] Procedures and single-task rules moved to a skill or path-scoped rule
- [ ] Old cautions pruned; routine steps that need no approval are listed
- [ ] States results and limits; steps appear only where order matters or the operation is fragile
- [ ] Names how the AI can check its own work
- [ ] Style and how-to rules re-tested since the last model change

**User level**
- [ ] Describes me and the working relationship, not an AI persona
- [ ] Autonomy line stated (act vs. ask first), and what to do when only one step is blocked
- [ ] The user's factual claims are checked before work rests on them, with the result shown in one line
- [ ] Domain boundaries stated, marked as not overridable
- [ ] Tool-specific notes kept in a separate section
- [ ] Delegation rule stated as a test (cheap to spot); model names only in the tool tail

**Area level**
- [ ] `AGENTS.md` is canonical; any `CLAUDE.md` holds only Claude-only content
- [ ] Commands and locations are current and verifiable
- [ ] Risky actions have a required checkpoint
- [ ] Long material is linked, not pasted

**Agent contract**
- [ ] Description says what and when, in the third person
- [ ] Inputs, scope, out-of-scope stated
- [ ] Tools are an allowlist with when-to-use notes
- [ ] Model and effort pinned, matched to how cheaply a wrong result is spotted
- [ ] Stop and escalate conditions cover missing input, tool failure, conflict, out of scope
- [ ] Output contract and definition of done are checkable
- [ ] Works without the parent conversation
- [ ] Hard limits also enforced outside the prompt (tools, permissions, hooks, turn limit)

## 9. Vendor notes

- **Claude.** Fable 5.2 treats "never" as absolute. Most responsive to the system prompt of the three; tone down emphasis written for older models. XML tags work well. Follows wording literally: say "make the change" when you want action, and ask explicitly for anything beyond the task. Claude 5 models think by default (always on for Fable 5.2, Opus 5.6 and Sonnet 5.6), so leave reasoning instructions out and use effort. Opus 5.6 writes tersely: ask for full detail where the output is a record, and add a strict word limit only where one matters. It can also be over-cautious; add text against that only after you see it, because Anthropic's sample text lowered adherence to other instructions. Model and effort choice: [[../techniques/model-choice-and-effort|Model Choice and Effort]]. Claude Code: `CLAUDE.md` under 200 lines, HTML comments are stripped (free notes to maintainers), sub-agents defined in `.claude/agents/*.md` with `name`, `description`, `tools`, `model`. Check Anthropic's per-model migration notes when switching models.
- **OpenAI.** Defaults toward finishing the task end to end without pausing; if you want confirmation steps, say so explicitly. Formal authority order: platform > developer > user. Agents SDK uses `instructions`, `handoff_description`, and input, output and tool guardrails. Reads `AGENTS.md` (Codex).
- **Gemini.** "Avoid overly persuasive language." Few-shot examples by default. Context first, question last. Gemini CLI concatenates global, project and component `GEMINI.md` files and can be configured to read `AGENTS.md`.
