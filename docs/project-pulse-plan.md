# Project Pulse Dashboard — Implementation Plan

## Summary

Build Mona's **Project Pulse** dashboard as a small static app in `app/`, plus a VS Code launch configuration called **Run Project Pulse Dashboard**.

**What's in the repo now:**
- There is no `app/` folder and no `.vscode/launch.json`. `.vscode/tasks.json` already exists and must not be changed.
- The requirements come from `.github/project-pulse-brief.md`, `.github/steps/3-step.md`, the checks in `.github/workflows/3-step.yml`, and the agent definitions in `.github/agents/*.agent.md` and `docs/agent-team.md`.
- `scripts/validate-exercise.sh` expects learner files such as `app/*`, `.vscode/launch.json` and `docs/*.md` to be untracked in the template. The agents must never stage, commit or push.

**Who does what:**
- **Designer** owns `app/styles.css`: the polished visual layer, accessibility and responsive layout.
- **Coder** owns `app/index.html` (page structure and an inline render script), `app/project-data.json`, and `.vscode/launch.json` (strict JSON).

**Why an inline script:** only three app files are in scope, so the rendering logic goes in an inline `<script>` in `index.html`. Don't add an `app.js`.

**What lets the two agents work at the same time:** this plan defines a shared **markup/CSS contract** (class names and data values) up front. With that fixed, Designer and Coder can work in parallel on files that don't overlap.

### Shared markup/CSS contract (both agents must follow it)

| Element | Hook |
|---|---|
| Page root | `<main class="dashboard">` |
| Header | `.dashboard-header` with `<h1>` text exactly **Project Pulse**, plus `.dashboard-subtitle` |
| Summary strip (optional) | `.summary-bar` containing `.summary-item` (counts by status) |
| Card grid | `<section class="project-grid" aria-label="Projects">` |
| Card | `<article class="project-card">` with `data-status="<slug>"` and `data-priority="<slug>"` |
| Card title | `<h2 class="project-name">` |
| Owner | `.project-owner` |
| Status badge | `<span class="status-badge status-<slug>">` where slug ∈ `on-track`, `at-risk`, `blocked`, `complete`, `unknown` |
| Priority | `<span class="priority-badge priority-<slug>">` where slug ∈ `high`, `medium`, `low`, `unknown` |
| Recent activity | `.project-activity` |
| Summary (optional field) | `.project-summary` |
| Field labels | `<dl class="project-meta">` with `<dt>` and `<dd>` |
| Loading / error / empty states | `.dashboard-message` plus `.is-loading`, `.is-error` or `.is-empty`, inside a `role="status"` / `aria-live="polite"` region |

**Data values.** Status: `"On Track" | "At Risk" | "Blocked" | "Complete"`. Priority: `"High" | "Medium" | "Low"`. Convert values to slugs by lower-casing them and replacing spaces with `-`.

---

## Ordered implementation steps

### Phase 0 — Confirm the contract (Orchestrator, sequential)
1. The Orchestrator passes the contract above to both Designer and Coder as fixed input. No files are touched.

### Phase 1 — Parallel build (no shared files)

**Step 1A — Designer → `app/styles.css`**
- The `.dashboard` layout:
  - A centered container with a max width.
  - Readable system font stack, line-height around 1.5, and comfortable spacing.
  - Background and colors defined as CSS custom properties in `:root`.
- `.project-grid`: CSS Grid using `repeat(auto-fill, minmax(280px, 1fr))` with a gap.
- `.project-card`:
  - `border-radius`, `box-shadow`, padding and a light border.
  - A small lift on hover and focus-within, disabled under `prefers-reduced-motion`.
  - A left accent border driven by `[data-priority]`.
- `.status-badge` pills, one color per status slug. Colors need WCAG AA contrast, and the badge text must still say the status (don't rely on color alone).
- `.priority-badge` treatment for high, medium and low. High should be the most prominent, for example a stronger color or a ▲ icon added with `::before`.
- Styling for `.dashboard-message` states, `.summary-bar`, and `dl.project-meta`.
- A visible `:focus-visible` style.
- Responsive behavior: one column under about 600px, a wider grid on desktop, and no horizontal scroll at 320px.
- Optional: `prefers-color-scheme` support.
- **Must literally include:** `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.

**Step 1B — Coder → `app/project-data.json`**
- Strict JSON with a top-level `"projects"` array of 5–6 projects.
- Every project has `name`, `owner`, `status`, `recentActivity` and `priority`. An optional `summary` field covers the brief's "contributor-friendly summary".
- The sample data should cover every status value and every priority value, so all badge styles can be seen.

**Step 1C — Coder → `.vscode/launch.json`** (strict JSON, no comments, no trailing commas)
- `"version": "0.2.0"` with one configuration:
  - `"name": "Run Project Pulse Dashboard"`
  - `"type": "node-terminal"`, `"request": "launch"`. This runs a shell command without needing the Python extension.
  - `"command": "python3 -m http.server 5500"`
  - `"cwd": "${workspaceFolder}/app"`
  - `"serverReadyAction": { "pattern": "Serving HTTP on .* port ([0-9]+)", "uriFormat": "http://localhost:%s/index.html", "action": "openExternally" }`
- **Must literally include:** `Run Project Pulse Dashboard` and `index.html`.
- Leave `.vscode/tasks.json` alone.

**Step 1D — Coder → `app/index.html`** (after 1B in the Coder's own order, because it reads the data shape)
- `<!DOCTYPE html>`, `lang="en"`, the meta charset and viewport tags, and `<title>Project Pulse</title>`.
- `<link rel="stylesheet" href="styles.css">`.
- The `<h1>` and the structure from the contract.
- An inline `<script>` that:
  - Calls `fetch('project-data.json')` as a relative path.
  - Checks `response.ok`, parses the JSON, and checks that `projects` is an array.
  - Renders one `article.project-card` per project.
- Rendering rules:
  - Build elements with `textContent`, never `innerHTML`, when inserting data.
  - Show the `status`, `recentActivity` and `priority` values with visible labels.
- Show helpful states for loading, fetch errors, invalid data and an empty list (see Edge cases).
- **Must literally include:** `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.

### Phase 2 — Integration review (sequential, after Phase 1)
2. **Designer** reviews `app/index.html` read-only for markup accessibility: heading order, landmarks, labels and the live region. The Designer reports any requested changes but does not edit `index.html`.
3. **Coder** makes any requested markup changes in `app/index.html`. If any class names differ from the contract, the Designer fixes `app/styles.css` in a separate pass, never at the same time as the Coder's edit.

### Phase 3 — Validation and report (sequential)
4. The **Coder** runs the validation commands (see Validation expectations). The **Orchestrator** checks the combined result and reports the files touched and any remaining risks, without running git commands.

---

## File assignments

| File | Owner | Phase |
|---|---|---|
| `app/styles.css` | Designer | 1A (plus a Phase 2 fix if needed) |
| `app/project-data.json` | Coder | 1B |
| `.vscode/launch.json` | Coder | 1C |
| `app/index.html` | Coder (Designer reviews read-only) | 1D, then Phase 2 |
| `docs/project-pulse-plan.md` | Orchestrator or Coder saves this plan | Pre-Phase 0 |
| `.vscode/tasks.json`, `.github/**`, `scripts/**`, `.devcontainer/**` | Nobody (do not modify) | — |

## Dependencies

- Everything depends on the Phase 0 contract.
- 1D (`index.html`) depends on the data shape from 1B (`project-data.json`). Both belong to the Coder, so the Coder does them in that order.
- 1A (`styles.css`) depends only on the contract, not on any other file.
- 1C (`launch.json`) depends on nothing except knowing that `app/index.html` will exist.
- Phase 2 depends on 1A and 1D being finished.
- Phase 3 depends on Phase 2.

## Parallel work decisions

**Can run in parallel**
- **Designer (1A: `app/styles.css`)** and **Coder (1B → 1C → 1D: `app/project-data.json`, `.vscode/launch.json`, `app/index.html`)**. Their file scopes don't overlap, and the fixed contract removes the data dependency between them.

**Must run sequentially**
- Phase 0 comes before Phase 1.
- Inside the Coder's track, 1B comes before 1D (1C can go anywhere in that track).
- Phase 2 review comes before Phase 2 fixes. Any `index.html` change and any `styles.css` change in Phase 2 happen in separate passes.
- Phase 3 validation comes last.

---

## Edge cases

1. **Opening via `file://`:** `fetch` fails under file URLs. Show a clear `.is-error` message such as "Run the 'Run Project Pulse Dashboard' launch configuration to view live data." Don't fail silently.
2. **Fetch errors:** a non-OK HTTP response (for example a 404) or invalid JSON shows an error state with details logged to `console.error`.
3. **Missing or wrong data:** if `projects` is missing or isn't an array, show an error state that says the data is invalid.
4. **Empty list:** an empty `projects` array shows the `.is-empty` message.
5. **Incomplete projects:** a missing field shows "Not provided" or "—" and the card still renders.
6. **Unknown values:** an unrecognized `status` or `priority` uses the `unknown` slug with a neutral style. Values like `"at risk"` or `"AT RISK"` are made case-insensitive before conversion.
7. **Long text:** long names or activity text wrap with `overflow-wrap: anywhere` and never break the layout.
8. **Unsafe content:** HTML or script text in the data is shown as plain text because the script uses `textContent`.
9. **Port 5500 already in use:** `http.server` exits with an error and the browser never opens.
10. **No `python3` command:** native Windows may only have `python` or `py`. The Codespace has `python3`, so the target environment is fine.
11. **Directory listing instead of the dashboard:** prevented by setting `cwd` to `${workspaceFolder}/app` and opening `/index.html` explicitly.
12. **Accessibility:** status is shown as text as well as color, text meets contrast requirements, keyboard focus is visible, reduced motion is respected, and there is a single `<h1>` with each card using an `<h2>`.

## Validation expectations

- `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both succeed. Strict JSON means no comments and no trailing commas.
- Keyword checks that mirror `.github/workflows/3-step.yml`:
  - `app/index.html` contains: Project Pulse, styles.css, project-data.json, project-card, status, recentActivity, priority.
  - `app/styles.css` contains: .dashboard, .project-card, border-radius, box-shadow.
  - `app/project-data.json` contains: projects, name, owner, status, recentActivity, priority.
  - `.vscode/launch.json` contains: Run Project Pulse Dashboard, index.html.
- Every project in the data has all five required fields.
- **Manual run:** start Run and Debug → **Run Project Pulse Dashboard**. The browser should open `http://localhost:5500/index.html` and show the cards, not a directory listing. Then stop the server.
- **Manual responsive check:** look at about 320px, 768px and 1280px widths. Use the keyboard (Tab) to check focus styles.
- **Error-path check:** open the page via `file://` or break the data path, and confirm the error message appears.
- Optionally run `bash scripts/validate-exercise.sh`. It fails if learner files are *tracked*, so run it before the learner commits, or ignore that one check.

## Open questions

1. **Optional `summary` field:** recommended in the data, or stick to the five required fields? The plan treats it as optional.
2. **Status values:** are `On Track`, `At Risk`, `Blocked` and `Complete` the right set? Should the summary bar count active projects (everything except `Complete`)?
3. **Launch type:** `node-terminal` is assumed so `python3 -m http.server 5500` works without the Python extension. Acceptable, or prefer `debugpy` with `"module": "http.server"`?
4. **Port conflicts:** is port 5500 fixed? The Live Server extension also uses 5500.
5. **Dark mode:** should the Designer add `prefers-color-scheme: dark` support, or keep it out of scope?
6. **Sample data:** real team/project names for Mona, or placeholders?
