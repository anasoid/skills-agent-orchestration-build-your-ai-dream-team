# Project Pulse Implementation Plan

## Summary

Create a small static Project Pulse dashboard that lets Mona's contributors quickly scan active projects, ownership, status, recent activity, and priority or risk. The implementation is limited to `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`; no framework or build system is required.

The result will be a polished, responsive dashboard with a clear title and visible project cards. Project records will come from a top-level `projects` array in JSON, and the VS Code launch configuration will serve `app/` with Python and open `http://localhost:5500/index.html` instead of exposing a directory listing.

The work follows the repository's agent roles:

- **Orchestrator**: coordinates phases, keeps file ownership non-overlapping, supplies the agreed data contract, and verifies the integrated result.
- **Planner**: provides this plan and identifies dependencies, sequencing, edge cases, and validation.
- **Designer**: owns the visual and accessibility direction, primarily for `app/styles.css`, and advises on semantic structure in `app/index.html`.
- **Coder**: implements the HTML, JSON data, and launch support in `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.

## Ordered implementation steps

1. **Establish the shared contract**
   - The Orchestrator confirms that the dashboard title is `Project Pulse`.
   - The Project Pulse data shape is a top-level `projects` array.
   - Every project object includes exactly or at least `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - The Coder owns the data contract and HTML field names; the Designer reviews the presentation needs before styling.

2. **Create the project data**
   - **Owner:** Coder
   - **File:** `app/project-data.json`
   - Create representative project records for multiple projects.
   - Use consistent status and priority values so badges and visual treatments are understandable and deterministic.
   - Keep `recentActivity` concise and contributor-friendly.
   - This file must be valid strict JSON and must not depend on external APIs.

3. **Define the dashboard structure and behavior**
   - **Owner:** Coder
   - **File:** `app/index.html`
   - Add a visible `Project Pulse` title and a main dashboard container.
   - Reference `styles.css` and load or reference `project-data.json`.
   - Render project cards with the exact class name `project-card`.
   - Display `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.
   - Use semantic elements, labels, and an informative loading or failure state if JSON cannot be loaded.
   - Keep JavaScript simple and deterministic, and avoid data writes or framework dependencies.
   - The HTML structure should provide hooks for `.dashboard` and `.project-card` and for status and priority treatments.

4. **Apply the visual system**
   - **Owner:** Designer
   - **File:** `app/styles.css`
   - Include `.dashboard` and `.project-card` selectors.
   - Create a responsive card grid with readable type, spacing, contrast, and clear visual hierarchy.
   - Add `border-radius`, `box-shadow`, status badges, and distinct priority/risk treatment.
   - Provide keyboard-visible focus styles and avoid relying on color alone.
   - Test the layout at desktop and narrow/mobile widths and preserve readability for long names or activity text.

5. **Create the VS Code preview launch**
   - **Owner:** Coder
   - **File:** `.vscode/launch.json`
   - Name the configuration `Run Project Pulse Dashboard`.
   - Use strict JSON with no comments.
   - Set `cwd` to `${workspaceFolder}/app`.
   - Serve with `python3 -m http.server 5500`.
   - Configure `serverReadyAction` to open `http://localhost:5500/index.html` (using the VS Code `%s` server-port pattern where required by the launch configuration).
   - Do not use the app directory root as the launch target.

6. **Integrate and validate**
   - The Orchestrator verifies that HTML references, JSON loading, CSS selectors, card rendering, and launch settings agree.
   - Resolve only integration defects discovered during validation; do not expand scope into extra dashboard features.
   - Stop the preview server after manual validation.

## Explicit file assignments

| File | Primary owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Page structure, Project Pulse title, stylesheet and data references, project-card markup, and JSON rendering |
| `app/styles.css` | Designer | `.dashboard` layout, `.project-card` styling, badges, typography, shadows, rounded corners, responsive behavior, and accessibility |
| `app/project-data.json` | Coder | Top-level `projects` array and records containing `name`, `owner`, `status`, `recentActivity`, and `priority` |
| `.vscode/launch.json` | Coder | Strict launch configuration named `Run Project Pulse Dashboard`, with `app/` as the working directory and `index.html` as the browser target |

## Designer responsibilities

- Establish visual hierarchy and a contributor-friendly information layout.
- Define readable card, status, priority, and focus treatments.
- Keep the first view recognizable as a polished Project Pulse dashboard.
- Use deterministic CSS hooks and responsive rules.
- Account for accessibility, including semantic markup recommendations, contrast, text labels, non-color status cues, and narrow-view behavior.
- Report design decisions and validation recommendations to the Orchestrator.
- Do not modify HTML, JSON, or launch configuration unless explicitly reassigned.

## Coder responsibilities

- Implement the static application code and JSON contract.
- Add the strict `.vscode/launch.json` support configuration.
- Preserve deterministic names and paths from the brief.
- Keep data loading and DOM rendering simple and explicit.
- Validate JSON and launch JSON parsing and inspect the integrated page.
- Report changed files and remaining risks to the Orchestrator.
- Do not redesign styles outside the explicit styling assignment.

## Dependencies

- `app/index.html` depends on the agreed field names in `app/project-data.json`.
- `app/styles.css` depends on the semantic hooks and class names used by `app/index.html`.
- Rendering depends on `app/project-data.json` being valid JSON.
- The launch preview depends on `.vscode/launch.json` and the final location of `app/index.html`.
- Final validation depends on all three app files and the launch file being present.

## Parallel work decisions

- Designer may draft `app/styles.css` in parallel with Coder creating `app/project-data.json`, provided the Orchestrator fixes the `.dashboard`, `.project-card`, status, and priority hooks first.
- Coder may create `.vscode/launch.json` in parallel with data and HTML work because it has no file overlap and only needs the known `app/` and `index.html` paths.
- Designer and Coder may work concurrently only while they preserve the single-owner file assignments above.
- Manual launch testing should wait until HTML, CSS, data, and launch files are complete.

## Sequential decisions

1. Agree on file ownership and the JSON field contract before implementation.
2. Create or finalize `app/project-data.json` before HTML rendering is considered complete.
3. Design markup hooks and CSS after the HTML structure is known; revisions that change shared class names must be coordinated through the Orchestrator.
4. Integrate HTML, CSS, and JSON, then add and verify `.vscode/launch.json`.
5. Run the app and complete manual validation before preparing the final handoff.

## Edge cases

- The JSON array may be empty; the UI should handle that state with a clear, styled message rather than a blank dashboard.
- JSON loading can fail or return malformed data; show an explicit error state and keep the page shell usable.
- Project names, owners, status labels, or activity text may be long; cards and badges must wrap or truncate safely without hiding essential information.
- Status and priority values may contain unknown strings; use neutral fallback styling rather than dropping the project.
- Narrow screens, zoom, and keyboard navigation must remain readable and operable.
- Browser access through `file://` may block JSON fetching, so validation and preview must use the HTTP server launched by VS Code.
- Port 5500 may already be in use; the launch task should not silently mask that conflict in validation.
- Launch configuration syntax must be strict JSON and must open `index.html`, not the app directory root.

## Validation expectations

- `docs/project-pulse-plan.md` contains a clear Project Pulse summary and all requested planning sections.
- `app/index.html` exists and contains the exact title `Project Pulse`.
- `app/index.html` references `styles.css` and `project-data.json`.
- `app/index.html` renders project cards using `project-card`.
- Each project card exposes the status, `recentActivity`, and priority values.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, responsive rules, and accessible focus treatment.
- `app/project-data.json` parses with `python3 -m json.tool`.
- The JSON root is an object with a top-level `projects` array.
- Every project record includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` parses with `python3 -m json.tool`.
- The launch is named `Run Project Pulse Dashboard`, uses `cwd` `${workspaceFolder}/app`, serves `python3 -m http.server 5500`, and opens `/index.html`.
- Manual preview starts successfully and displays the dashboard rather than a server directory listing.
- Desktop and mobile/narrow layouts remain readable and card content is not clipped.
- The Orchestrator's final review confirms the participating agents, file changes, validation results, and any limitations.

## Open questions

- Which representative project names and owners should appear in the initial dataset?
- Should status values be standardized to a short set such as Active, On hold, and Complete?
- Should priority values be standardized to High, Medium, and Low, or remain free-form?
- Is `recentActivity` intended as a human-readable sentence or a timestamp-plus-description value?
- Should unknown or empty JSON fields use a specific neutral display label?
- Is the VS Code environment guaranteed to provide a browser extension that supports the launch configuration's `serverReadyAction`, or should Coder use the repository-supported launch pattern confirmed during implementation?
