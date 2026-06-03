---
name: harness
description: "Use this skill when working in this repository's Harness workflow: reading docs, designing phases and steps, creating phases/index.json and phases/{task}/step files, or running scripts/execute.py to execute steps with Codex."
---

# Harness Workflow

Use this repository's Harness framework for planned, stepwise implementation.

## Workflow

1. Read `/docs/` documents such as `PRD.md`, `ARCHITECTURE.md`, and `ADR.md`.
2. Discuss unresolved product or technical decisions with the user before writing a plan.
3. When the user asks for an implementation plan, split work into small steps and ask for feedback before creating files.
4. After approval, create or update the Harness files described below.
5. Execute with `python3 scripts/execute.py {task-name}` when the user asks to run the phase.

## Step Design

Follow these rules when designing steps:

- Keep each step focused on one layer or module. Split cross-module work into multiple steps.
- Make each step self-contained. Do not rely on prior chat context; include required file paths and decisions in the step file.
- Require the agent to read relevant docs and files before editing.
- Specify interfaces and signatures when useful, but leave implementation details to the executing Codex agent unless the behavior is critical.
- Use executable acceptance criteria such as `npm run build` and `npm test`.
- Write concrete cautions in the form "Do not do X. Reason: Y."
- Use kebab-case step names such as `project-setup`, `api-layer`, or `auth-flow`.

## Files

Create `phases/index.json` if missing. If it exists, append a new entry:

```json
{
  "phases": [
    {
      "dir": "0-mvp",
      "status": "pending"
    }
  ]
}
```

Create `phases/{task-name}/index.json`:

```json
{
  "project": "<project-name>",
  "phase": "<task-name>",
  "steps": [
    { "step": 0, "name": "project-setup", "status": "pending" },
    { "step": 1, "name": "core-types", "status": "pending" }
  ]
}
```

Create one `phases/{task-name}/step{N}.md` per step with:

Use this structure for each `step{N}.md` file:

- Title: `# Step {N}: {name}`
- Required reading: list `docs/ARCHITECTURE.md`, `docs/ADR.md`, and files from earlier steps.
- Work: describe concrete implementation instructions.
- Acceptance Criteria: include executable commands such as `npm run build` and `npm test`.
- Verification: require running AC commands, checking `ARCHITECTURE.md`, `ADR.md`, and `CODEX.md`, then updating the step in `index.json`.
- Prohibitions: list step-specific "do not" items and require preserving existing tests.

On success, set the step to `"completed"` and add a one-line `"summary"`.
After three failed fix attempts, set `"error"` and add `"error_message"`.
When user input is required, set `"blocked"` and add `"blocked_reason"`.

Do not prefill timestamps. `scripts/execute.py` writes `created_at`, `started_at`, `completed_at`, `failed_at`, and `blocked_at`.

## Execution

Use:

```bash
python3 scripts/execute.py {task-name}
python3 scripts/execute.py {task-name} --push
```

`scripts/execute.py` handles:

- Branch checkout or creation as `feat-{task-name}`
- Guardrail injection from `CODEX.md` and `docs/*.md`
- Completed step summary accumulation
- Up to 3 retries using the previous error as feedback
- Separate code and metadata commits
- Phase and step timestamp updates

For recovery, change a failed or blocked step's `status` back to `"pending"` and remove `error_message` or `blocked_reason`, then rerun the executor.
