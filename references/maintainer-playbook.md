# Maintainer Playbook

## Goal

Keep the Feishu shared-memory stack working without adding a competing reply path.

## Routine change flow

1. Inspect the live state before editing.
2. Keep memory ingestion in `feishu-memory-ingress/`.
3. Keep reply-time memory injection in the main Feishu bot only.
4. Preserve provenance on every stored item.
5. Validate and smoke-test before shipping.

## Repo split

- `feishu-memory-ingress/`: extract, spool, query, prompt, process.
- `openclaw-lark/`: dispatch, reply integration, runtime toggle.

## Rules

- Do not create a second bot for memory.
- Do not inject failed rows into reply context.
- Keep the memory block small and deduped.
- Treat memory lookup as optional; on failure, return empty context.

## Rollback

1. Set `OPENCLAW_FEISHU_MEMORY_ENABLED=0`.
2. Reload or restart the main bot.
3. Restore backups from `/home/river/.openclaw/workspace/backups/openclaw-lark-2026-03-28/` if needed.
