---
title: "Talking to Claude: Use Its Built-in Dictation"
created: 2026-07-23
updated: 2026-12-16
tags:
  - claude-code
  - voice-input
  - ai-workflows
---

> *Update, December 2026: I no longer use or recommend OpenSuperWhisper. Claude's own dictation now handles long, technical sentences with very few errors, so use it instead of a third-party app.*

In July I recommended a local dictation app, OpenSuperWhisper, because Claude Code's voice input dropped clauses and mangled technical terms on anything longer than a short command. That gap has closed. Claude's built-in dictation now gets full, multi-sentence prompts right, so I have retired the extra tool.

## In Claude Code

1. Run `/voice` once to turn dictation on. `/voice tap` and `/voice hold` pick the mode; `/voice off` turns it off.
2. In hold mode (the default), hold `Space`, speak, and release. In tap mode, tap to start and tap again to finish.
3. On a Mac, allow microphone access for your terminal in System Settings, Privacy & Security, Microphone.

It works in the Claude Code CLI and the VS Code extension. It needs a claude.ai sign-in (not an API key, Bedrock or Vertex) and a local microphone, so it does not run in cloud or SSH sessions. Set the `language` setting if you dictate in something other than English; 21 languages are supported. Transcription does not use your messages or tokens. Details: [Claude Code voice dictation](https://code.claude.com/docs/en/voice-dictation).

## In the Claude app

In the Claude desktop app, use the microphone button in the message box: speak, then send.

On iOS and Android, tap the microphone icon to the right of the message box, speak, then tap the arrow to send. It is available on every plan, including Free. Details: [Use dictation on Claude mobile](https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile).

## What changes from the old setup

- **No install.** Nothing to download, no 1.5 GB Whisper model, and it works on Intel Macs, Windows and Linux, not only Apple Silicon.
- **Audio goes to Anthropic.** OpenSuperWhisper ran fully on your machine. Claude's dictation sends audio to Anthropic for transcription. If you dictate something you would not type into Claude anyway, keep that in mind.

## Previously recommended

[OpenSuperWhisper](https://github.com/starmel/OpenSuperWhisper) is still a good free, local option if you need dictation that never leaves your Mac, or system-wide dictation outside Claude. For prompting Claude, use the built-in feature.
