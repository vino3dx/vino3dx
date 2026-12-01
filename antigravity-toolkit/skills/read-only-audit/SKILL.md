---
name: read-only-audit
description: Perform evidence-based read-only repository audits without modifying files or project state.
---

# Read-Only Audit

## Hard restrictions
- Do not create, edit, delete, move or rename project files.
- Do not install packages or change configuration.
- Do not stage, commit, tag, push or alter branches.
- Do not run destructive commands, migrations or write-mode tools.
- Do not modify a running application or external service.

## Workflow
1. Establish repository root, branch and working-tree state with read-only Git commands.
2. Identify only directories and entry points relevant to the question.
3. Inspect relevant manifests, configuration and implementation.
4. Trace behavior only as far as needed to substantiate findings.
5. Search related call sites or tests when they materially affect the conclusion.
6. Separate confirmed defects from hypotheses and unverified risks.
7. Stop once sufficient evidence exists.

## Evidence
For each finding provide severity, confirmed/potential status, file path and line/symbol reference where available, concrete evidence, impact and minimal next step.

Do not invent test results, runtime behavior, compatibility claims or line numbers.

## Efficiency
Do not dump the whole repository. Avoid unrelated modules, broad searches and repeated inspections.

## Report
- Scope and repository state.
- Findings ordered by severity.
- Risks and unknowns.
- Recommended minimal fixes.
- Explicit statement that no files or project state were modified.
