# Feishu Memory System Reference

## Live layout

### Memory ingress repo
- Path: `/home/river/.openclaw/workspace/feishu-memory-ingress`
- Purpose: ingest messages, write spool files, write Memory Inbox, process into Memory Index / Archive, expose local query/prompt helpers.

### Main Feishu bot repo
- Path: `/home/river/.openclaw/extensions/openclaw-lark`
- Purpose: inbound Feishu event handling and reply dispatch.
- Memory hook location: `src/messaging/inbound/dispatch.js`
- Memory bridge: `src/memory-integration.js`

## Memory helpers

### Query and prompt APIs
- `getRelevantMemory(question, limit)`
- `getMemoryContext(question, limit)`
- `buildAssistantPrompt(question, options)`
- `buildMemoryPromptBlock(question, limit)`

### CLI
- `npm run query -- "..."`
- `npm run prompt -- "..."`

## Data sources searched by the helper

- `data/inbox.jsonl`
- `data/processed.jsonl`
- `data/inbox-failed.jsonl`
- `data/processor-failed.jsonl`
- `memory/*.md`

## Current integration rule

- Only inject memory for normal message dispatch.
- Do not inject memory into system commands, doctor/auth/help commands, or other control flows.
- Keep the prompt block small and deduped.

## Provenance fields to preserve

- `SourceAgentId`
- `SourceAgentName`
- `SourceSurface`
- `Visibility`
- `ContentHash`
- `CanonicalKey`

## Rollback and toggle

- Backups are stored under `/home/river/.openclaw/workspace/backups/openclaw-lark-2026-03-28/`.
- Memory integration can be disabled with `OPENCLAW_FEISHU_MEMORY_ENABLED=0`.
