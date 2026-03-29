---
name: feishu-memory-system
description: Maintain and extend the OpenClaw Feishu shared-memory stack, including the memory ingress repo, local spool/query/prompt helpers, main Feishu bot integration, provenance handling, and skill packaging. Use when working on shared-memory flow, Memory Inbox/Index/Archive processing, memory-aware reply context, rollback/debugging, or when reorganizing this system into a reusable Agent Skill.
---

# Feishu Memory System

Use this skill to keep the Feishu memory stack healthy end to end.

## Read first

- `references/memory-architecture.md`
- `references/common-scenarios.md`
- `references/module-map.md`
- `references/maintainer-playbook.md`
- `references/validation.md`

## Operating rules

- Keep ingestion in `feishu-memory-ingress/`.
- Keep reply-time injection in the main Feishu bot only.
- Preserve provenance fields on every stored item.
- Keep memory context compact, deduped, and optional.
- Prefer one small hook over broad architecture changes.

## Edit targets

- `/home/river/.openclaw/workspace/feishu-memory-ingress`
  - extract, spool, query, prompt, processor logic
- `/home/river/.openclaw/extensions/openclaw-lark`
  - inbound dispatch, memory lookup injection, runtime toggle

## CLI quick use

From `feishu-memory-ingress/`:

- `npm run query -- "<question>"` to inspect relevant memory hits
- `npm run prompt -- "<question>"` to print a memory-aware assistant prompt
- `npm run check` to run syntax checks on the JS modules

## Validate before publishing

- Run syntax checks on touched JS files.
- Smoke-test `npm run query` and `npm run prompt` in `feishu-memory-ingress`.
- Package the skill after changes and confirm validation passes.
