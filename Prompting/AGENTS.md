# Prompting Project

This file provides guidance to any AI coding tool (Claude Code, Codex, Gemini CLI, etc.) for working in this repository.

## Purpose
A learning + practice workspace for prompt engineering with Claude (and LLMs generally). Source material (books, articles, courses) gets read here, distilled into techniques and reusable templates, and, once polished, published into the public jb-notes site.

## How this folder relates to `content/`
This repo is a Quartz site. Only files under `content/` get published. This `Prompting/` folder (repo root, sibling to `content/`) is a **staging area**:

- `Prompting/`: working notes, source extractions, drafts, template library (not published)
- `content/prompting/`: polished, finished notes ready for the public site (create as topics mature)

Workflow: read source → extract into `sources/` → distill into `techniques/` and `templates/` → once a note is solid, move/adapt it into `content/prompting/` with the same frontmatter conventions as the rest of the vault (see `content/ai-fundamentals/*.md` for style reference: `---\ntitle: X\n---`, terse notes, tables, Obsidian wikilinks `[[slug|Label]]`).

## Structure
- `guidelines/`: rules for writing standing instructions (user, area, agent level); templates must follow them
- `sources/`: condensed extractions from books/courses/articles/vendor docs, one file per source, with chapter/section or URL references so claims are traceable back to origin
- `techniques/`: synthesised technique notes across sources: `foundational`, `advanced`, `model-choice-and-effort`, and `retired` for techniques that no longer pay off
- `prompt-and-skill-libraries.md`: public prompt and skill collections; add new library links here, not in source notes
- `templates/`: standing-instruction templates (user system prompt, area instructions, agent contract, task workflow) at the top level; one-off prompt templates in `templates/one-off/`

When guidance changes, update `guidelines/system-prompt-guidelines.md` first, then the templates that implement it. This repo is public: keep personal, employer and client details out; filled-in prompts live in the private vault (`JB/Prompt-Library/`).

## Conventions
- Keep notes terse and scannable (bullets, tables): match the existing vault's style, not the source book's prose.
- Every technique/template note should cite its source (book + chapter) so provenance isn't lost.
- When multiple sources cover the same technique, merge into one note and list all sources rather than duplicating.
- Source notes carry `source_type`, `currency` (current, partly-dated, dated) and `reviewed` frontmatter. When a new source or model release contradicts a technique, move it to `techniques/retired.md` with the reason and the replacement, and update the source's currency line.

## Sources
One note per source in `sources/`. Add a note there when you log a new source; keep no list here.
