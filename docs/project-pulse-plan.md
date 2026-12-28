# Project Pulse Dashboard Implementation Plan

## Summary

Build Mona's Project Pulse as a small static, responsive dashboard. The app will load project information from `app/project-data.json`, render project cards and status information in `app/index.html` with JavaScript, and use `app/styles.css` for the polished visual system. `.vscode/launch.json` will provide a deterministic **Run Project Pulse Dashboard** launch configuration that serves `app/` and opens `index.html`.

## Agent responsibilities

### Designer

- Define the dashboard information hierarchy and responsive layout.
- Specify project-card structure, status badges, priority treatment, typography, spacing, shadows, rounded corners, and accessible contrast.
- Include deterministic CSS hooks such as `.dashboard` and `.project-card`.
- Ensure keyboard visibility and semantic structure remain usable for contributors.
- Keep all CSS implementation in `app/styles.css` unless the Orchestrator assigns another design file.

### Coder

- Create `app/index.html` with the dashboard shell and data-rendering logic.
- Fetch or load `app/project-data.json` and render the `projects` array into the dashboard.
- Create `app/project-data.json` with the required project fields.
- Create `.vscode/launch.json` with the VS Code launch configuration that serves `app/` and opens `index.html`.
- Keep JavaScript behavior deterministic and add explicit error handling for unavailable or malformed project data.
- Validate the result in a browser and with basic static checks.

## Ordered implementation steps

1. **Establish the dashboard structure**
   - The Coder creates `app/index.html`.
   - Include the page title, dashboard heading, and a semantic container for project cards.
   - Include a data-loading or rendering script and a link to `app/styles.css`.
   - Add a predictable loading or error state for project data.
   - The Designer provides the semantic structure and class names needed for the visual treatment.

2. **Create representative project data**
   - The Coder creates `app/project-data.json`.
   - Use a top-level `projects` array.
   - Give every project `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Include enough varied statuses and priorities to make status badges and priority treatments meaningful.
   - Keep the JSON valid and free of comments or trailing commas.

3. **Implement the visual system**
   - The Designer leads `app/styles.css`.
   - Style `.dashboard`, `.project-card`, status badges, priority indicators, and responsive card layout.
   - Provide readable typography and spacing, visible keyboard focus, sufficient contrast, and layouts for narrow and wide screens.
   - The Coder can apply supporting implementation details only when explicitly assigned the stylesheet.

4. **Integrate dynamic rendering**
   - The Coder updates `app/index.html` to read `app/project-data.json`.
   - Render only project fields defined by the brief.
   - Create project cards from data rather than duplicating static project markup.
   - Escape or safely construct rendered content to prevent invalid HTML when project text contains special characters.
   - Display a user-visible message if data loading fails.

5. **Configure the runnable app**
   - The Coder creates `.vscode/launch.json`.
   - Use strict JSON with no comments.
   - Name the launch configuration **Run Project Pulse Dashboard**.
   - Set `cwd` to `${workspaceFolder}/app`.
   - Configure the app to open `index.html`, not a directory listing.

6. **Integrate and validate**
   - The Orchestrator verifies that HTML, CSS, JSON, and launch configuration work together.
   - Confirm card rendering, responsive layout, error behavior, and launch behavior.

## File assignments

| File | Owner | Assigned responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Dashboard shell, semantic project-card structure, data loading, and client-side rendering |
| `app/styles.css` | Designer, with Coder support when assigned | Dashboard layout, project-card design, badges, priorities, responsiveness, contrast, and focus states |
| `app/project-data.json` | Coder | Top-level `projects` array with `name`, `owner`, `status`, `recentActivity`, and `priority` fields |
| `.vscode/launch.json` | Coder | Deterministic VS Code launch configuration for the dashboard |

## Dependencies

- `app/index.html` should define or consume stable class names before visual implementation is finalized.
- `app/project-data.json` must exist before dynamic rendering can be tested.
- `app/styles.css` depends on the final card and badge markup in `app/index.html`.
- The launch configuration depends on the app files existing under `app/`.
- Responsive and accessibility validation depends on the integrated HTML, CSS, and rendered data.
- Integration verification is the final dependency and follows implementation.

## Parallel work decisions

The following work can run in parallel:

- The Designer can define and implement `app/styles.css` once the HTML structure and CSS hooks are agreed.
- The Coder can create `app/project-data.json` while the Designer implements `app/styles.css`.
- The Coder can create `.vscode/launch.json` after the `app/` structure is known, in parallel with styling and data work.
- The Designer and Coder can review responsive and accessibility requirements independently while implementation is in progress.

The following work must run sequentially:

1. Agree on the HTML structure and CSS hooks before detailed card styling.
2. Create `app/project-data.json` before browser testing of dynamic data rendering.
3. Complete HTML and CSS integration before launch-configuration validation.
4. Complete implementation before final integrated validation.

## Validation expectations

- `app/project-data.json` parses successfully and contains a top-level `projects` array.
- Every project object includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `app/index.html` loads `app/styles.css` and displays project cards from the JSON data.
- The dashboard presents active projects, owners, statuses, recent activity, and priority or risk clearly.
- The layout is usable at narrow mobile widths and at standard desktop widths.
- Status badges and priority treatments are visually distinct and do not rely only on color.
- Text contrast, focus indicators, and semantic headings remain accessible.
- Loading and failure states are understandable when data is delayed or unavailable.
- `.vscode/launch.json` is strict valid JSON and contains **Run Project Pulse Dashboard**.
- The launch configuration sets `cwd` to `${workspaceFolder}/app` and opens `index.html` rather than a directory listing.
- Opening the launch configuration displays the Project Pulse dashboard.
- Browser validation covers at least initial load, responsive layout, card rendering, and data-error behavior.
- Static validation can be performed with JSON parsing and HTML/CSS syntax checks when available.

## Edge cases and risks

- Missing, invalid, or empty project data must not produce a blank or misleading dashboard.
- Project names or activity text containing HTML characters must render safely.
- Long owner names or summaries must not break card widths or overlap status badges.
- Very narrow screens must remain readable and avoid horizontal overflow.
- Status and priority values may vary, so styling should use resilient badge and card patterns rather than project-name-specific rules.
- A launch configuration that serves the repository root could expose a directory listing instead of the dashboard; the launch configuration must explicitly serve `app/` and open `index.html`.
- JSON loading through a local server should be tested as written because `fetch` calls may fail when `index.html` is opened directly from the filesystem.
