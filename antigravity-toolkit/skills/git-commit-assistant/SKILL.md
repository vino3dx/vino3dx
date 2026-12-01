---
name: git-commit-assistant
description: Review Git changes, check version consistency when relevant, and prepare concise commit messages without committing unless authorized.
---

# Git Commit Assistant

## Default mode: review and prepare
1. Inspect branch and `git status`.
2. Review staged and unstaged diffs, including relevant untracked files.
3. Identify unrelated changes, generated files, secrets or accidental artifacts.
4. Check version consistency only when version files or release metadata are part of the task.
5. Summarize the change accurately.
6. Propose a concise Conventional Commit message when appropriate.

## Safety
- Do not discard, reset, clean, overwrite or silently stage user changes.
- Do not stage, commit, tag, push or create a release unless explicitly authorized.
- Never include credentials, tokens or secrets in commit messages or reports.
- Do not invent issue numbers, release versions or compatibility claims.
- Keep unrelated modifications out of the proposed commit scope.

## Commit message guidance
Use `type(scope): concise description` when it fits repository conventions. Describe the actual change, not an intended or unverified outcome.

## Report
Branch and working-tree state, relevant changed files, unrelated/sensitive files, version consistency if applicable, suggested commit message and actions not performed.
