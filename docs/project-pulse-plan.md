# Project Pulse Implementation Plan

## Summary

Build Mona's Project Pulse as a lightweight static dashboard with a polished project-card layout, status and priority treatments, responsive behavior, and accessible markup. GitHub Copilot CLI in the Codespace should use the Orchestrator to coordinate the Planner, Designer, and Coder, while the learner retains control of Git operations.

The implementation is limited to:

- `app/index.html`
- `app/styles.css`
- `app/project-data.json`
- `.vscode/launch.json`

## Ordered implementation steps

1. **Define the dashboard data contract.**
   - The Coder creates `app/project-data.json`.
   - Use a top-level `projects` array.
   - Each project includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Include representative active, at-risk, and completed projects so the dashboard states can be styled and validated.
   - Dependencies: none.

2. **Define the page structure.**
   - The Coder creates `app/index.html`.
   - Include a clear dashboard heading and an accessible container with deterministic `.dashboard` and `.project-card` hooks.
   - Structure each project card to display the project name, owner, status, recent activity, and priority.
   - Load the JSON data and render the cards deterministically with plain HTML, CSS, and JavaScript.
   - Provide a concise readable fallback or error state if the data cannot be loaded.
   - Dependencies: the `app/project-data.json` fields should be agreed before card rendering is finalized.

3. **Create the visual system and responsive layout.**
   - The Designer owns the design direction and assigns styling changes to `app/styles.css`.
   - Create a polished first view rather than a bare document.
   - Style `.dashboard` and `.project-card` with spacing, rounded corners, box shadows, clear typography, readable contrast, and responsive behavior.
   - Use status and priority badges or affordances that remain understandable without relying on color alone.
   - Preserve accessible text contrast and keyboard-friendly markup.
   - Dependencies: requires the final HTML structure and project-card hooks from step 2.

4. **Configure the dashboard launch experience.**
   - The Coder creates `.vscode/launch.json`.
   - Add a configuration named `Run Project Pulse Dashboard`.
   - Configure it to serve from `${workspaceFolder}/app` so opening the app serves `index.html` rather than a directory listing.
   - Use a deterministic local URL and open `index.html`.
   - Dependencies: requires `app/index.html` and `app/styles.css` to exist.

5. **Integrate and validate.**
   - The Coder performs the implementation integration and reports touched files and remaining risks.
   - The Designer reviews the final visual result for hierarchy, accessibility, responsiveness, and consistency.
   - The Orchestrator verifies that the data, markup, styles, and launch configuration work together.
   - Dependencies: all implementation files must be complete.

## Agent responsibilities

### Planner

- Research the brief and repository conventions.
- Identify file ownership, dependencies, parallel work opportunities, sequencing, risks, and validation expectations.
- Produce a plan that the Orchestrator can turn into explicit delegated phases.

### Designer

- Define the layout and information hierarchy for the dashboard.
- Style `app/index.html` and `app/styles.css`, with particular ownership of `app/styles.css`.
- Focus on visual clarity, responsive behavior, accessibility, status/priority treatment, and polished project cards.
- Do not stage, commit, or push changes.

### Coder

- Implement `app/project-data.json`, the HTML and JavaScript in `app/index.html`, and `.vscode/launch.json`.
- Make styling changes only when assigned by the Orchestrator; otherwise, consume the Designer's assigned design direction.
- Use clear, deterministic, testable behavior and validate JSON and launch configuration syntax.
- Do not stage, commit, or push changes.

### Orchestrator

- Delegate each file-scoped task with explicit dependencies.
- Keep Designer and Coder changes in separate phases when files overlap or design decisions must be confirmed.
- Verify the integrated result and report blockers, changed files, and validation results.

## Dependencies

- The HTML structure depends on the project JSON schema.
- Card rendering depends on the data fields and the agreed `.project-card` markup.
- Styling depends on the final HTML structure and card hooks.
- Launch configuration depends on `app/index.html` being present.
- The final integration review depends on completion of the data, markup, styling, and launch work.
- Git operations remain separate: agents do not stage, commit, or push.

## Parallel work decisions

### Safe to run in parallel

- The Designer can prepare the visual and responsive styling strategy while the Coder finalizes the top-level JSON sample data, provided the JSON field names and card fields are already agreed.
- The Coder can draft `.vscode/launch.json` after the launch target requirements are fixed, in parallel with the Designer reviewing `app/styles.css`, as no overlapping file edits are required.
- The Planner can identify validation scenarios independently of implementation.

### Must be sequential

- Create `app/project-data.json` before card rendering logic that assumes a specific schema.
- Create the final HTML structure and card hooks before final styling.
- Finish `app/index.html`, `app/styles.css`, and `app/project-data.json` before configuring and testing the launch flow.
- Complete implementation before the final integrated review.

## Edge cases and risks

- Invalid or missing JSON must not produce a misleading blank dashboard.
- Missing project fields should be handled without breaking card rendering.
- Long project names, owner names, or activity text need responsive text wrapping.
- Status and priority must not depend on color alone.
- The launch configuration must open `index.html`, not the app directory listing.
- JSON and launch configuration must contain strict valid JSON with no comments.
- The dashboard should remain usable at narrow viewport widths.
- Avoid external dependencies so the static app is easy to run in a Codespace.

## Validation expectations

1. Verify `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist at the assigned paths.
2. Parse `app/project-data.json` and confirm it has a top-level `projects` array with all required fields.
3. Confirm `app/index.html` contains visible dashboard markup and `.project-card` hooks.
4. Confirm `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
5. Confirm status and priority remain distinguishable in text or labels, and check keyboard and contrast basics.
6. Validate that the layout remains readable at desktop and mobile widths.
7. Parse `.vscode/launch.json` with strict JSON validation.
8. Confirm the configuration name is `Run Project Pulse Dashboard`, `cwd` is `${workspaceFolder}/app`, and it opens `index.html`.
9. Confirm no agent stages, commits, or pushes changes; Git operations are left to the learner.
