---
name: harness-review
description: Use this skill when reviewing changes in this Harness repository against CODEX.md, docs/ARCHITECTURE.md, docs/ADR.md, tests, and build expectations.
---

# Harness Review

Review repository changes against the local project rules.

## Inputs

Read these files first when present:

- `/CODEX.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`

Then inspect the changed files with git commands.

## Checklist

Evaluate:

- Architecture compliance with `ARCHITECTURE.md`
- Technology stack compliance with `ADR.md`
- Tests for new behavior
- CRITICAL rules in `CODEX.md`
- Build and test command viability

## Output

Lead with findings, ordered by severity, using file and line references. If no issues are found, say so clearly and mention any remaining test gaps or residual risks.

When the user explicitly asks for the table format, use columns for item, result, and notes. Mark each row as pass or fail and include concrete details.

Suggest concrete fixes for violations.
