---
name: smart-verification
description: Choose and run the smallest meaningful verification for the actual code changes; avoid redundant test runs.
---

# Smart Verification

## Workflow
1. Inspect the current diff and identify changed files and behavior.
2. Determine the narrowest relevant checks: formatter, linter, type check, unit test, build, or focused runtime test.
3. Prefer the project's existing scripts and documented workflow.
4. Run checks that directly cover the change.
5. Record the exact command and its actual outcome.
6. If a check fails, inspect the first meaningful error and determine whether it is caused by the change.
7. Retry only after changing the cause, command, environment or relevant inputs.

## Efficiency rules
- Do not run the full test suite for a small isolated change unless the project requires it.
- Do not rerun a successful check when the relevant code and environment have not changed.
- Do not launch multiple equivalent test commands.
- Avoid expensive builds when a focused static check is sufficient.
- Do not install tools or dependencies without authorization when installation changes the environment.

## Truthfulness
- Distinguish passed, failed, skipped and not run.
- Never imply runtime validation from static inspection.
- State environmental blockers clearly.
- Do not claim complete coverage when only targeted checks ran.

## Report
List the checks performed, their results, and important unverified areas.
