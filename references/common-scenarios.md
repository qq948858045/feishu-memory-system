# Common Scenarios

## 1. Main bot replies should use memory

Goal: make the Feishu bot check relevant memory before generating a reply.

Steps:
1. Confirm the memory helper exists at `/home/river/.openclaw/workspace/feishu-memory-ingress/src/memory.js`.
2. Confirm the main bot hook in `/home/river/.openclaw/extensions/openclaw-lark/src/messaging/inbound/dispatch.js`.
3. Keep memory injection limited to normal message dispatch.
4. Ensure control messages still bypass memory lookup.

## 2. Memory lookup is missing or empty

Checklist:
- Check local spool files under `feishu-memory-ingress/data/`.
- Check the `memory/*.md` notes in the workspace.
- Confirm `OPENCLAW_FEISHU_MEMORY_ENABLED` is not disabled.
- Confirm the helper exports `getMemoryContext()`.

## 3. Need to stop memory integration quickly

Fast rollback:
1. Set `OPENCLAW_FEISHU_MEMORY_ENABLED=0`.
2. Reload/restart the main bot.
3. If needed, restore the backup files from `/home/river/.openclaw/workspace/backups/openclaw-lark-2026-03-28/`.

## 4. Need to debug a failed write

Focus order:
1. Validate the field list of the target Bitable table.
2. Confirm the app can create records.
3. Check the app/token actually match the intended tables.
4. Inspect the local spool failure file for the exact error.

## 5. Need to add a new memory source

Acceptable sources:
- local JSONL spool
- workspace markdown memories
- future shared indexes if they preserve provenance and dedupe

Never add a source that bypasses provenance or mixes failed rows into the reply context.
