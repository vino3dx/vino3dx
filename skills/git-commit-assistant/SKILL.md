---
name: git-commit-assistant
description: Review Git changes, check version consistency when relevant, and prepare accurate concise commit messages without committing unless authorized.
---

# Git Commit Assistant

## Default mode: review and prepare
1. Inspect branch and `git status`.
2. Review staged and unstaged diffs, including untracked files when relevant.
3. Identify unrelated changes, generated files, secrets or accidental artifacts.
4. Check version consistency only when version-related files or release metadata are part of the task.
5. Summarize the change accurately.
6. Propose a concise Conventional Commit message when appropriate.

## Safety
- Do not discard, reset, clean, overwrite or silently stage user changes.
- Do not stage, commit, tag, push or create a release unless the user explicitly authorizes that action.
- Never include credentials, tokens or secrets in commit messages or reports.
- Do not invent issue numbers, release versions or compatibility claims.
- Keep unrelated modifications out of the proposed commit scope.

## Commit message guidance
Use `type(scope): concise description` when it fits the repository's conventions.
Describe the actual change, not an intended or unverified outcome.
Use the project's established language and commit style.

## Report
- Branch and working-tree state.
- Relevant changed files.
- Potentially unrelated or sensitive files.
- Version consistency result, if applicable.
- Suggested commit message.
- Actions not performed.
