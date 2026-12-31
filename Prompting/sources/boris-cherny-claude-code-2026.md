---
title: "Source: How Boris Cherny Uses Claude Code (2026-12)"
source_type: practitioner
currency: current
reviewed: 2026-12-31
---

Advice from the creator of Claude Code, posted as a 12-tip thread with replies on 2026-12-23. Accessed 2026-12-31. Only the opening post of the thread was read directly; the tips and replies come from the three write-ups below, so check the thread before quoting him.

- Thread: `x.com/bcherny/status/2135821781680509089`
- Tips and a 50-run test: `sotaaz.com/post/boris-cherny-claude-code-tips-en`
- Replies, checked against the docs: `vanja.io/boris-cherny-claude-code-setup/`
- Talk where he suggests clearing `CLAUDE.md` every six months (seen only in search summaries, page text not readable): `ycombinator.com/library/UN-boris-cherny-we-cut-80-of-claude-code-s-prompt`
- News summary: `thenextweb.com/news/claude-code-creator-boris-cherny-tips-code-changes`
- Anthropic's own version [doc]: `code.claude.com/docs/en/best-practices`

## What he advises

| Advice | Detail |
|---|---|
| State the result, not the steps | Write the request as you would for a colleague. Older models needed the steps |
| Give the AI a way to check its work | A browser, simulator or container for end-to-end tests, with the steps saved as a short `verify` skill |
| Start without instruction files | Delete them, see how the current model does, add a rule back only for a repeated mistake |
| Write principles into the repo | He is trying product, design and security notes. Without a written threat model the AI can be too cautious |
| Ask for bigger outcomes | "Fix all of them and keep them fixed" instead of one item; retry a failure in a month or two |

## Evidence

- SOTAAZ, 20 runs on fixing flaky tests (Opus 5.6 and Sonnet 5.6): goal-only and step-by-step prompts both fixed 16 of 16 causes; step-by-step cost 2.2 to 2.5 times as much. The goal-only prompt still named the finish line, the data to use and how far to go.
- SOTAAZ, 30 runs on a data import: every run was correct with or without a way to run the code, but runs that could not execute it cost 1.9 to 2.0 times as much and could not prove the result.
- One small test on two coding tasks, so treat the ratios as a direction, not a rule.

## Limits

- The advice is about code, where the AI can read most of what it needs. Preferences, data boundaries and approval rules cannot be inferred, so they stay in the file.
- Anthropic has automated review, blocking checks and fast rollback behind him. Before deleting a hard limit from a file, enforce it with a hook, permission rule or CI check.
- Anthropic's docs are milder: keep the file short, holding only what the AI cannot work out from the code.
