# llms.txt system for OpenAI Agents SDK

This folder contains retrieval-optimized, link-first `.txt` files describing the OpenAI Agents SDK (Python + TypeScript) using only the canonical sources below.

Canonical sources (ONLY):
- Python docs: https://openai.github.io/openai-agents-python/
- TypeScript docs: https://openai.github.io/openai-agents-js/
- Platform guide: https://platform.openai.com/docs/guides/agents-sdk
- Python repo: https://github.com/openai/openai-agents-python
- TypeScript repo: https://github.com/openai/openai-agents-js

## What’s in here
- `../llms.txt`: concise index + reading order (1–2 screens).
- `../llms-full.txt`: expanded TOC + abstracts.
- `./*.txt`: feature-specific retrieval notes, each with canonical links up top.
- `./99-changelog.txt`: generation log, sources, discovered pages, and verification gaps.

## Style rules (non-negotiable)
- Do not invent pages, APIs, or behaviors.
- Every claim must be traceable to the canonical sources above (prefer linking to the exact docs page where the term/API appears).
- In `.txt` files: plain text only; no Markdown code fences. (Inline backticks are OK.)
- Put “CANONICAL LINKS” near the top and include only canonical URLs.
- If a topic is likely relevant but no canonical page exists, write `NEEDS_VERIFICATION` and record where you searched.

## Naming and numbering rules
- Files are ordered by numeric prefix for stable retrieval.
- If you add new feature files, insert new numbers (e.g., `24-*`, `25-*`) without renumbering existing files.
- If you add/remove/rename files, update:
  - `../llms.txt`
  - `../llms-full.txt`
  - `./99-changelog.txt` (record the deviation and why)

## How to update (repeatable workflow)
1. Refresh sources:
   - Re-clone or `git pull`:
     - `https://github.com/openai/openai-agents-python`
     - `https://github.com/openai/openai-agents-js`
   - Re-scan docs nav from:
     - `https://openai.github.io/openai-agents-python/`
     - `https://openai.github.io/openai-agents-js/`
2. For each feature file:
   - Verify canonical links are still valid.
   - Re-check “KEY APIS / CLASSES / FUNCTIONS” names against docs/TypeDoc.
   - Update examples pointers to match current repo structure (prefer linking to folders or specific example scripts).
3. Run a strict URL allowlist check:
   - Every URL in `llms.txt`, `llms-full.txt`, and `llms/*.txt` must start with one of:
     - `https://openai.github.io/openai-agents-python/`
     - `https://openai.github.io/openai-agents-js/`
     - `https://platform.openai.com/docs/guides/agents-sdk`
     - `https://github.com/openai/openai-agents-python`
     - `https://github.com/openai/openai-agents-js`
4. Update `./99-changelog.txt`:
   - New timestamp (UTC + local)
   - New repo commit hashes
   - Any new/removed docs pages
   - Any `NEEDS_VERIFICATION` items

## Why some platform links are intentionally omitted
The upstream docs reference other platform pages (models, structured outputs, API references). To keep this repository compliant with the “canonical sources only” rule, these llms files do not include those URLs unless they are under `https://platform.openai.com/docs/guides/agents-sdk`.
