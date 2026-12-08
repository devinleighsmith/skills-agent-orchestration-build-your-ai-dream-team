# Agent Team for Mona's Project Pulse Dashboard

Four custom agents in `.github/agents/` work together. You talk to the **Orchestrator**, which delegates to the specialists. None of them stage, commit, or push; you control all git operations.

| Agent | Role | Model | Tools |
| --- | --- | --- | --- |
| **Orchestrator** | Breaks requests into phases and delegates; does not implement | Claude Opus 5.5 | read, agent, memory |
| **Planner** | Researches the repo and docs; produces plans, no code | Claude Opus 5.5 | read, search, web, memory, todo |
| **Coder** | Writes code, fixes bugs, adds runnable-app support files | GPT-5.5 | read, edit, search, execute, web, memory, todo |
| **Designer** | UI/UX, accessibility, layout, and visual design | Gemini 3.7 Flash | read, edit, search, web, memory, todo |

## How they collaborate

1. The Orchestrator asks the Planner for a plan (steps, file ownership, dependencies, parallel vs. sequential work, edge cases, validation, open questions).
1. The Orchestrator splits the plan into phases and gives each specialist an explicit file scope.
1. Work runs in parallel only when file scopes don't overlap and there are no data dependencies; otherwise it runs sequentially.
1. The Orchestrator verifies the integrated result and reports back, surfacing any blockers.

## Project Pulse specifics

- **Designer**: delivers a polished dashboard with project cards, status badges, clear priority treatment, responsive layout, rounded corners, shadows, and readable typography. It includes deterministic CSS hooks such as `.dashboard` and `.project-card`.
- **Coder**: implements the app logic and, when assigned, creates `.vscode/launch.json` (strict JSON, `cwd` of `${workspaceFolder}/app`, opening `index.html`).

## Shared rules

- Stay within the files assigned by the Orchestrator.
- Never stage, commit, or push.
