---
name: execute
description: Use this skill when the user asks to run a Harness phase by name, especially with prompts like "$execute test-html-screen", "execute test-html-screen", or "run phase test-html-screen". It validates the requested phase under phases/{phase-name} and runs scripts/execute.py for that phase.
---

# Execute

## Overview

Run an existing Harness phase from this repository with the local executor.

## Workflow

1. Parse the phase name from the user request. For `$execute test-html-screen`, the phase name is `test-html-screen`.
2. Confirm `phases/{phase-name}/index.json` exists before running anything.
3. Read `phases/{phase-name}/index.json` enough to understand the pending, blocked, error, or completed steps.
4. If the user included `--push` or explicitly asked to push, run the push variant. Otherwise run the normal executor.
5. Execute from the repository root:

```powershell
python scripts/execute.py {phase-name}
```

Push variant:

```powershell
python scripts/execute.py {phase-name} --push
```

6. Report the executor outcome, changed files, and any failed or blocked step.

## Guardrails

- Do not create a new phase in this skill. Reason: phase creation belongs to the `harness` skill.
- Do not invent a phase name if the user did not provide one. Ask for the exact phase name.
- Do not run `--push` unless the user requested it.
- Do not reset or revert unrelated worktree changes.
- If the executor fails because of sandboxing, rerun the same command with escalation approval.

## Recovery

For a failed or blocked step, follow the executor's recovery contract: edit the phase step status back to `"pending"` and remove `error_message` or `blocked_reason` only when the user asks to retry or the needed fix is clear.
