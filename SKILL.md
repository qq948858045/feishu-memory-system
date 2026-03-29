---
name: feishu-memory-system
description: Maintain and extend the OpenClaw Feishu shared-memory stack, including the memory ingress repo, local spool/query/prompt helpers, and the main Feishu bot integration. Use when working on the shared-memory flow, multi-agent provenance, Memory Inbox/Index/Archive processing, memory-aware reply context, or when debugging/restoring the Feishu memory system.
---

# Feishu Memory System

## Overview

Use this skill to keep the Feishu shared-memory stack working end to end:

- ingest Feishu messages into the memory spool and Memory Inbox
- query local memory and memory markdown notes
- build a compact prompt block for the main bot
- integrate memory lookups into the Feishu bot reply path
- preserve multi-agent provenance and rollback safety

## Core workflow

1. **Inspect the current state first.**
   - Read `references/memory-architecture.md` for the live layout and safety rules.
   - Read `references/common-scenarios.md` for common maintenance and rollback flows.
   - Check the current repo files before editing.

2. **Keep the stack split into two layers.**
   - `feishu-memory-ingress/` owns the memory pipeline, query helpers, and prompt builders.
   - `openclaw-lark/` owns the main Feishu bot and only calls into the memory helper before normal replies.

3. **Preserve the reply path.**
   - Do not create a second Feishu long-connection bot for memory.
   - Memory must stay as an internal helper of the main bot, not a competing ingress.

4. **Protect provenance and dedupe.**
   - Keep `SourceAgentId`, `SourceAgentName`, `SourceSurface`, `Visibility`, `ContentHash`, and `CanonicalKey` on every stored item.
   - Do not inject failed records into reply context.

5. **Validate after edits.**
   - Run syntax checks on touched JS files.
   - Smoke-test `npm run query` and `npm run prompt` in `feishu-memory-ingress`.
   - If the main bot is changed, restart/reload it only after backing up the touched files.

## When to edit which repo

- **`/home/river/.openclaw/workspace/feishu-memory-ingress`**
  - memory extraction
  - local spool/query/prompt helpers
  - processor logic for Memory Index / Memory Archive

- **`/home/river/.openclaw/extensions/openclaw-lark`**
  - Feishu inbound dispatch
  - memory lookup injection before normal replies
  - bot-level runtime toggles and rollback hooks

## Safety rules

- Back up touched files before changing the main bot.
- Prefer one small memory hook over deep event-bus changes.
- If memory lookup fails, return empty context and keep the bot reply path working.
- Keep the integration optional via the memory-enabled toggle.
