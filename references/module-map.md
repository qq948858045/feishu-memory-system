# Memory Ingress Module Map

Use this file when you need the skill to match the implementation layout in `feishu-memory-ingress/`.

## Entry points

- `src/index.js`
  - Feishu WS event listener
  - extracts memory entries from `im.message.receive_v1`
  - writes inbox rows and Memory Inbox records
  - appends failures on store errors

- `src/processor.js`
  - reads `data/inbox.jsonl`
  - dedupes against `data/processed.jsonl`
  - promotes preferences/decisions/high-importance items into the index table
  - archives the rest into the archive table

## Data normalization

- `src/extract.js`
  - turns raw Feishu events into normalized memory entries
  - assigns canonical keys, content hashes, scope, visibility, type, and summary

- `src/spool.js`
  - appends inbox rows
  - appends failure rows

## Feishu integration

- `src/feishu.js`
  - obtains tenant access token
  - writes to the Memory Inbox / Index / Archive tables

## Query and prompt helpers

- `src/lookup.js`
  - loads JSONL rows and `memory/*.md`
  - scores and dedupes candidates

- `src/memory.js`
  - filters failed rows out of reply context
  - builds memory hits and assistant prompt blocks

- `src/context.js`
  - CLI wrapper for prompt generation

## Shared config

- `src/config.js`
  - environment and table settings used by all modules
