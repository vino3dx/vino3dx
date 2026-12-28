---
name: read-only-audit
description: Perform evidence-based read-only audits of software repositories without modifying files or project state.
---

# Read-Only Audit

## Hard restrictions
This skill is strictly read-only:
- Do not create, edit, delete, move or rename project files.
- Do not install packages or change configuration.
- Do not stage, commit, tag, push or alter branches.
- Do not run destructive commands, migrations or write-mode tools.
- Do not modify a running application or external service.

## Audit workflow
1. Establish the repository root, branch and working-tree state with read-only Git commands.
2. Identify only the directories and entry points relevant to the audit question.
3. Inspect relevant manifests, configuration, entry points and implementation.
4. Trace behavior only as far as needed to substantiate findings.
5. Search for related call sites or tests when they materially affect the conclusion.
6. Separate confirmed defects from hypotheses, design concerns and unverified risks.
7. Stop once sufficient evidence exists to answer the audit question.

## Evidence requirements
For each finding provide:
- Severity: critical / high / medium / low / informational.
- Status: confirmed or potential.
- File path and line or symbol reference where available.
- Concrete evidence and impact.
- Minimal recommended next step.

Do not invent test results, runtime behavior, compatibility claims or line numbers.

## Efficiency
- Do not recursively dump the repository.
- Avoid unrelated modules and broad searches.
- Prefer concise command output.
- Do not repeat inspections that have already established the same fact.

## Report format
- Scope and repository state.
- Findings ordered by severity.
- Risks and unknowns.
- Recommended minimal fixes.
- Explicit statement that no files or project state were modified.
