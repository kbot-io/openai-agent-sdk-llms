# OpenAI Agents SDK — llms.txt pack

This repository is a small “llms.txt system” for the **OpenAI Agents SDK** (Python + TypeScript): a set of **retrieval-optimized, link-first `.txt` files** you can use as a compact knowledge pack (for RAG, internal docs, or as a reading guide).

The content is intentionally conservative:
- **No invented APIs or behaviors**
- **Every claim should be traceable** to the canonical sources below
- Topics with gaps are marked `NEEDS_VERIFICATION`

## Canonical sources (only)
- Python docs: `https://openai.github.io/openai-agents-python/`
- TypeScript docs: `https://openai.github.io/openai-agents-js/`
- Platform guide: `https://platform.openai.com/docs/guides/agents-sdk`
- Python repo: `https://github.com/openai/openai-agents-python`
- TypeScript repo: `https://github.com/openai/openai-agents-js`

## What’s in this repo
- `llms.txt`: concise index + recommended reading order (1–2 screens).
- `llms-full.txt`: expanded TOC + per-file abstracts.
- `llms/*.txt`: one topic per file (each starts with “CANONICAL LINKS”).
- `llms/99-changelog.txt`: generation notes, pinned upstream commits, discovered pages, and verification gaps.

## How to use
### Reading guide
Start with `llms.txt`, then open the topic files under `llms/` in the suggested order.

### Retrieval / RAG ingestion
- Ingest `llms/*.txt` as separate documents (topic-sized chunks).
- Use `llms.txt` (or `llms-full.txt`) as your “table of contents” document.

## Updating (repeatable checklist)
1. Refresh upstream canonical sources (docs + repos).
2. For each `llms/*.txt`:
   - Verify “CANONICAL LINKS” still work.
   - Re-check API/class/function names against the docs/TypeDoc pages linked in that file.
3. Update `llms.txt` and `llms-full.txt` if files were added/removed/renamed.
4. Update `llms/99-changelog.txt`:
   - Timestamp (UTC + local)
   - Upstream commit hashes used for example links
   - New/removed docs pages
   - Any `NEEDS_VERIFICATION` items

### URL allowlist sanity check
All URLs in `llms.txt`, `llms-full.txt`, and `llms/*.txt` should start with one of the canonical prefixes above.

To review all URLs quickly:
```sh
rg -n \"https?://\" llms.txt llms-full.txt llms/*.txt
```

## Contributing rules (for edits under `llms/`)
- Keep files as **plain text** (no Markdown code fences); inline backticks are OK.
- Keep topic files **link-first** and **source-traceable**.
- Don’t renumber existing `llms/*.txt`; insert new numbers if adding topics.
- If you change the topic set, update `llms.txt`, `llms-full.txt`, and `llms/99-changelog.txt`.

## License / attribution
This repo contains derived, link-first notes; upstream sources carry their own licenses in their respective repositories.
