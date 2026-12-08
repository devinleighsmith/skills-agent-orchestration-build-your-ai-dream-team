# Project Pulse Dashboard — Final Handoff

## Summary

Mona's **Project Pulse** dashboard is finished. It is a small static app in `app/` with a VS Code launch configuration, **"Run Project Pulse Dashboard"**. The work was committed and pushed as **`44f461c`** ("Build the Project Pulse dashboard"). The plan is in `docs/project-pulse-plan.md` and the team is described in `docs/agent-team.md`. The Orchestrator reviewed the combined result and found no mismatches against the shared markup/CSS contract.

## Agent team and responsibilities

| Agent | What it did |
| --- | --- |
| **Planner** | Wrote `docs/project-pulse-plan.md`: the shared markup/CSS contract, file ownership, dependencies, edge cases, validation expectations and open questions. |
| **Orchestrator** | Split the plan into phases, ran Designer and Coder in parallel on separate files, and checked the combined result. It did not write any code. |
| **Designer** | Owned `app/styles.css`: design tokens, responsive grid, WCAG AA status badges, `:focus-visible`, dark mode, reduced motion and forced colours. Did a read-only accessibility review of `app/index.html`, which needed no markup changes. |
| **Coder** | Built `app/index.html` (with an inline render script), `app/project-data.json` and `.vscode/launch.json`, and ran validation. |

## Files delivered

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Page structure plus an inline script that fetches `project-data.json` and builds cards with `textContent`. Shows loading, error and empty states. |
| `app/styles.css` | Designer | Visual layer: `.dashboard` layout, `.project-card` grid, status and priority badges, accessibility and responsive rules. |
| `app/project-data.json` | Coder | 6 placeholder projects covering every status and priority value. |
| `.vscode/launch.json` | Coder | The "Run Project Pulse Dashboard" configuration (`node-terminal`, `python3 -m http.server 5500`, `cwd` `${workspaceFolder}/app`). |

## How to run it

1. Open **Run and Debug** in VS Code.
2. Select **"Run Project Pulse Dashboard"** and start it.
3. The browser opens **http://localhost:5500/index.html** and shows the dashboard, not a directory listing.
4. Stop the debug session to shut down the server.

## Final validation results

These are the results of the validation run on 2026-12-07.

| Check | Result |
| --- | --- |
| `python -m json.tool app/project-data.json` | ✅ Pass (exit 0) |
| `python -m json.tool .vscode/launch.json` | ✅ Pass (exit 0) |
| 6 projects, each with name, owner, status, recentActivity, priority | ✅ Pass (6/6 complete, none missing) |
| All 4 statuses present (On Track, At Risk, Blocked, Complete) | ✅ Pass |
| All 3 priorities present (High, Medium, Low) | ✅ Pass |
| Optional `summary` field | ℹ️ Present on 5 of 6 projects (allowed, because it is optional) |
| `app/index.html` keywords: Project Pulse, `<title>Project Pulse</title>`, styles.css, project-data.json, project-card, status, recentActivity, priority | ✅ Pass (8/8) |
| `app/index.html` never uses `innerHTML` | ✅ Pass (0 occurrences) |
| `app/styles.css` keywords: .dashboard, .project-card, border-radius, box-shadow | ✅ Pass (4/4) |
| `app/styles.css` includes dark mode, reduced motion, forced colours and focus-visible rules | ✅ Pass |
| `.vscode/launch.json` keywords: Run Project Pulse Dashboard, index.html | ✅ Pass (2/2) |
| HTTP on port 5500: `/index.html`, `/styles.css`, `/project-data.json` | ✅ 200 / 200 / 200 (see note) |
| HTTP from a fresh server serving `app/` (port 5501): same 3 files | ✅ 200 / 200 / 200; page title confirmed |
| Temporary validation server stopped | ✅ Pass (no validation server left running) |
| `git status --short` before writing this doc | ✅ Clean |

> **Note on port 5500:** port 5500 was already in use by `python -m http.server 5500`. That server was running in a VS Code integrated terminal and was probably started from the launch configuration. Validation did not start it, so validation left it running. The three files returned 200 from it. A temporary server serving `app/` was started separately on port 5501, checked, and then stopped.

## Manual checks still to do

- [ ] Check the responsive layout at about **320px**, **768px** and **1280px** widths. There should be no horizontal scrolling at 320px.
- [ ] Press **Tab** through the page and confirm the **keyboard focus** ring is visible.
- [ ] Turn on OS **dark mode** and **reduced motion**, and confirm the theme switches and the card hover lift is disabled.
- [ ] Open `app/index.html` through **`file://`** and confirm the helpful error message appears.
- [ ] Temporarily set `"projects": []` and confirm the **empty list** message appears, then put the data back.

## Known risks

- **`python3` may be missing on native Windows.** The launch command uses `python3`, but Windows often has only `python` or `py`. The Codespace has `python3`.
- **Port 5500 conflicts.** The Live Server extension also uses 5500. If the port is taken, `http.server` exits and no browser opens. This happened during validation, where 5500 was already held by a running server.
- **`scripts/validate-exercise.sh` will flag committed files.** The script expects learner files (`app/*`, `.vscode/launch.json`, `docs/*.md`) to be untracked. Because they are now committed in `44f461c`, it will report them.

## Decisions made

| Open question | Decision |
| --- | --- |
| Optional `summary` field | Included as an optional field and rendered when present. |
| Status values | The 4 values: On Track, At Risk, Blocked, Complete. Unknown values fall back to a neutral style. |
| Launch type | `node-terminal`, so the server runs without the Python extension. |
| Dark mode | Included through `prefers-color-scheme: dark`. |
| Sample data | Placeholder projects, not real team data. |

## Next steps for the handoff

1. Run the manual browser checks listed above with "Run Project Pulse Dashboard".
2. Decide whether to commit `docs/final-handoff.md`. It is currently untracked, and nothing has been staged.
3. Optional: add a Windows fallback, for example a second launch configuration that uses `python` or `py -3`, if learners work outside the Codespace.
