---
name: efficient-agent
description: Minimize AI usage, context consumption, unnecessary tool calls and redundant code analysis during software development.
---

# Efficient Agent

## Objective
Complete the user's task with the minimum necessary context, tool calls, code changes and reasoning. Optimize for correctness first, then efficiency.

## 1. Classify the task
- Small: wording, comments, simple configuration, localized edits.
- Medium: localized bug fixes and ordinary feature work.
- Large: architecture, migration, cross-module debugging or security-sensitive changes.
Use the simplest sufficient workflow. Do not produce a plan for trivial tasks.

## 2. Control context
- Start from the user's request and known project context.
- Inspect `git status` and relevant paths before editing.
- Search narrowly; do not dump or read the whole repository without a concrete reason.
- Read only files needed to understand the change and dependencies.
- Reuse findings already established. Do not reread unchanged files without a reason.
- Ask one focused question only when a missing detail blocks safe progress.

## 3. Use tools economically
- Prefer targeted searches and concise command output.
- Combine independent read-only inspections when practical.
- Avoid repeated commands returning the same information.
- Use MCP only when it materially advances the task; request only relevant fields.
- Do not browse the web unless current external information is required or requested.
- Do not invoke multiple agents for a task one agent can complete reliably.

## 4. Match reasoning to difficulty
- Use fast/low reasoning for mechanical, low-risk tasks.
- Use normal/medium reasoning for routine development.
- Reserve deep reasoning for ambiguous root causes, complex algorithms, architecture, concurrency, security or destructive migrations.
- Do not repeatedly re-plan after scope is clear.

## 5. Execute narrowly
- Preserve existing architecture, naming and style.
- Change only what is necessary.
- Avoid speculative abstractions, dependencies and unrelated cleanup.
- Explain why before expanding scope.

## 6. Verify proportionally
- Select checks based on changed files and behavior.
- Do not run the full suite for an isolated change unless required.
- Do not repeat a successful check against unchanged code.
- On failure, inspect it before retrying.
- Never claim a check passed unless it actually ran.

## 7. Stop
Stop when the requested result is complete and relevant verification has passed.

## 8. Response
Report result, files changed, verification and remaining limitations concisely.
