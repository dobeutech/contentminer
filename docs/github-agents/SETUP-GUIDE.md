# GitHub Cloud Agents - Setup & Best Practices

Three agent types, security-first defaults.

## Files
- `.github/copilot-instructions.md` - steers GitHub Copilot
- `.github/workflows/copilot-setup-steps.yml` - pre-installs deps for Copilot's agent env
- `.github/workflows/claude.yml` - interactive @claude agent
- `.github/workflows/claude-code-review.yml` - automatic Claude PR review
- `.github/workflows/agent-issue-triage.yml` - event-driven CI agent: auto-labels new issues
- `CLAUDE.md` - project guide for Claude Code

## Activate (owner-only)
1. Add repo secret `ANTHROPIC_API_KEY` (or run `/install-github-app` from Claude Code). Until then the Claude workflows safely no-op.
2. Copilot coding agent: requires a qualifying Copilot plan; enable in Settings > Copilot > Coding agent.
3. Fill the bracketed placeholders with this repo's real stack and commands.

## Security defaults
Least-privilege permissions per workflow, concurrency + timeouts, fork-secret safety, pinned actions. Keep branch protection + CODEOWNERS.
