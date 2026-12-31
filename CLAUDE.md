# CLAUDE.md

> Project guide for Claude Code. Keep it lean; replace the placeholders.

## Project overview

[One or two sentences. contentminer = automated content pipeline (n8n + Firecrawl + GPT).]

- **Stack:** [languages, frameworks]
- **Entry points:** [e.g. main.py]

## Commands

```bash
[install]
[test]
[lint]
```

**Definition of done:** tests + lint pass before committing.

## Guardrails

- Never commit secrets or `.env` files.
- Don't edit generated files or lockfiles unless that's the task.
- Keep PRs small; explain what changed, why, and how it was verified.
