---
name: minimal-code-fix
description: Fix localized software bugs with the smallest safe change while preserving existing architecture and conventions.
---

# Minimal Code Fix

## Goal
Fix the reported problem without broad refactoring or unrelated changes.

## Workflow
1. Inspect repository status before touching files.
2. Reproduce or localize the issue with the smallest useful inspection.
3. Identify the root cause; distinguish evidence from assumptions.
4. Read the relevant implementation and only necessary dependencies.
5. Make the smallest change that addresses the root cause.
6. Preserve naming, architecture, formatting and compatibility conventions.
7. Avoid new dependencies, abstractions and defensive code unless necessary.
8. Inspect the final diff for accidental or unrelated changes.
9. Run the smallest relevant verification.

## Safety
- Preserve pre-existing user changes; never overwrite or discard them.
- Do not use destructive Git commands.
- Do not commit or push unless explicitly requested.
- If a broader design change is required, explain why and ask before expanding scope.
- If the root cause is uncertain, gather evidence instead of guessing.

## Completion report
Root cause, files changed, fix description, verification command/results and remaining risks.
