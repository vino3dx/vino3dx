---
name: smart-verification
description: Choose and run the smallest meaningful verification for actual code changes; avoid redundant test runs.
---

# Smart Verification

## Workflow
1. Inspect the current diff and identify changed files and behavior.
2. Determine the narrowest relevant checks: formatter, linter, type check, unit test, build or focused runtime test.
3. Prefer the project's existing scripts and documented workflow.
4. Run checks that directly cover the change.
5. Record exact commands and actual outcomes.
6. If a check fails, inspect the first meaningful error and determine whether the change caused it.
7. Retry only after changing the cause, command, environment or inputs.

## Efficiency
- Do not run the full suite for a small isolated change unless required.
- Do not rerun successful checks when relevant code and environment are unchanged.
- Do not launch equivalent test commands.
- Avoid expensive builds when a focused static check is sufficient.
- Do not install tools or dependencies without authorization when installation changes the environment.

## Truthfulness
Distinguish passed, failed, skipped and not run. Never imply runtime validation from static inspection. State environmental blockers clearly.

## Report
List checks performed, results and important unverified areas.
