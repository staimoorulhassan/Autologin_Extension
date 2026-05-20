# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Directory Is

`~/.openclaw` is the OpenClaw data and configuration directory. OpenClaw itself is installed globally via npm at `C:\Users\Taimoor\.npm-global\node_modules\openclaw`. This directory holds config, credentials, agent workspaces, installed plugins, and runtime state — not source code.

## Starting the Gateway

```cmd
gateway.cmd
```

Or directly:
```cmd
node "C:\Users\Taimoor\.npm-global\node_modules\openclaw\dist\index.js" gateway --port 1500
```

The gateway runs locally on port 1500 with token auth (`gateway-token`), bound to LAN.

## CLI Reference

All management goes through the `openclaw` CLI:

```cmd
openclaw doctor                          # health check
openclaw skills list                     # list installed skills
openclaw skills search <query>           # search ClawHub
openclaw skills install <name>           # install a skill
openclaw skills update                   # update all skills
openclaw plugins registry --refresh      # refresh plugin registry
openclaw plugins enable/disable <id>     # toggle a plugin
```

> `plugins/installs.json` is auto-generated — never edit it directly.

## Configuration Architecture

`openclaw.json` is the master config. Key top-level sections:

| Section | Purpose |
|---|---|
| `gateway` | Server port, auth mode, bind interface, denied node commands |
| `agents` | Agent definitions — tool profiles, model assignments, workspace path |
| `models` | Provider registrations (OpenAI-compatible base URLs, API keys, model specs) |
| `plugins` | Per-plugin enabled/disabled state |
| `channels` | Channel configs (WhatsApp enabled, Discord disabled) |
| `skills` | Skill entries and npm install manager setting |
| `hooks` | Internal hook toggles (boot-md, bootstrap-extra-files, session-memory, etc.) |
| `messages` | TTS provider config and messaging behavior |

## Model Provider Setup

Models use the format `<provider-id>/<model-id>`. The active custom provider is `custom-gen-pollinations-ai`, pointing to `https://gen.pollinations.ai/v1` (OpenAI-compatible). Primary model: `gemini-fast`; fallbacks: `nova`, `mistral`.

To add or change providers, edit the `models.providers` block in `openclaw.json`. The `openai` provider block is also mapped to Pollinations for image generation (FLUX model).

## Agent Workspace

`workspace/` is loaded as bootstrap context into every agent session (via the `bootstrap-extra-files` hook). Files placed here are injected into the agent at session start:

- `TOOLS.md` — environment-specific tool notes (camera names, SSH hosts, TTS prefs)
- `HEARTBEAT.md` — heartbeat system behavior
- `USER.md` — operator profile
- `memory/` — auto-written session summaries (YYYY-MM-DD-HHMM.md)
- `skills/` — ClawHub-installed skills land here

## Plugin-Skills

`plugin-skills/<name>/SKILL.md` files are agent-facing guidance documents that control how the agent uses specific tools. Current skill guides: `browser-automation`, `acp-router`, `diffs`, `tavily`. These are loaded contextually when the relevant tool is active, not on every session.

## TTS

TTS uses a local Node script (`scripts/qwen-tts.js`) that pipes stdin text to the Pollinations qwen-tts API and returns MP3 on stdout. Voice is set to `Cherry`. To change voice, edit the `VOICE` constant in that file.

## Credentials

- `credentials/whatsapp/` — WhatsApp session credentials (auto-managed by the whatsapp plugin)
- `devices/paired.json` — paired device records

## Known PATH Issue

The `openclaw` CLI wrapper at `C:\Users\Taimoor\.local\bin\openclaw.cmd` previously pointed to a stale path (`C:\Users\Taimoor\openclaw\dist\entry.js`). It has been corrected to point to the actual install:

```
node "C:\Users\Taimoor\.npm-global\node_modules\openclaw\dist\index.js" %*
```

If `openclaw` commands fail with `Cannot find module`, re-check this file.
