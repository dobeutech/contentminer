# Copilot Instructions

> Automatically given to GitHub Copilot for every task in this repository.
> Keep it short, factual, and current. Replace the bracketed placeholders.

## What this project is

[One or two sentences: what the app/service does and who uses it.]

- **Primary language(s):** [e.g. Python]
- **Framework(s):** [e.g. FastAPI]
- **Package manager:** [e.g. uv, poetry, pip]

## How to build, test, and lint

```bash
[install]    # e.g. pip install -r requirements.txt
[test]       # e.g. pytest
[lint]       # e.g. ruff check .
```

A change is not done until tests and lint pass.

## Coding standards

- Follow the existing style in the file you are editing.
- [Add 2-4 conventions that matter here.]
- Keep public APIs documented; update docs when behavior changes.

## Things to avoid

- Do not commit secrets, tokens, or `.env` files.
- Do not edit generated files or lockfiles unless that's the task.
- Do not add dependencies without justification in the PR description.

## Pull request expectations

- Small, focused PRs. Describe what changed, why, and how it was tested.
