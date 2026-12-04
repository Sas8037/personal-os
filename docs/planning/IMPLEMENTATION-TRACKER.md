# Personal OS Implementation Tracker

## Timeline and next task

**Current position.** M1 has a published inline Workspace → empty Notes → Workspace round trip. The owner selected React, TypeScript and Vite for the M1 frontend migration. Keep the current preview available while the replacement is built and verified. Frontend checkpoint acceptance and full M1 delivery remain open. [Published round trip](https://github.com/Sas8037/personal-os/commit/e7b0610191bd2e4085cf351f800cf90d79c1bb58) · [Accepted M1 progress](#accepted-m1-progress).

**Next proposed implementation file.** Add repository-root `package.json` for one frontend build, with compatible package versions and a supported Node/npm target agreed first. Windows Node/npm availability remains a setup dependency. Use a local candidate until the production build passes browser checks and the Pages cutover is separately authorized. [Frontend implementation](#5-m1-frontend-implementation) · [Preview prerequisite](#loopback-preview-prerequisite) · [Frontend acceptance](#first-m1-frontend-checkpoint).

| Stage | What follows or can proceed in parallel | Acceptance or review |
| --- | --- | --- |
| [M1 — Workspace and empty Notes](#m1--workspace-and-empty-notes) | Build and verify the React, TypeScript and Vite frontend while keeping the inline preview available. Backend contract and runtime assessment can proceed alongside the frontend work when authorized. Integrate after both are runnable, then verify delivery. | [M1 acceptance summaries](#8-workstream-acceptance-summaries) |
| [M2 — Session writing](#10-m2-session-writing) | A usable Workspace and Notes entry point and agreed interaction direction support in-memory creation and editing. | [M2 acceptance](#m2-session-writing) · [CP1](#cp1--before-persistence-implementation) |
| [M3 — Reliable saving](#11-m3-reliable-saving) | Begin persistence implementation after M2 and the CP1 review. Verify save, retry and reopening after the defined full restart. | [M3 acceptance](#m3-reliable-saving) · [CP2](#cp2--before-export-and-restore-implementation) |
| [M4 — Backup and restore](#12-m4-backup-and-restore) | After M3 and the CP2 review, verify versioned export, restore into a verified empty store and preservation after failed imports. | [M4 acceptance](#m4-backup-and-restore) |
| [M5–M13 — Later work](#m5m13--later-work) | Use M1–M4 evidence for M5. Follow the existing later roadmap, including CP3 after M6 and CP4 after M11. | [Project-wide checkpoints](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints) |

[Scope and decisions](#2-scope-decisions-and-dependencies) · [Completion and evidence rules](#3-completion-and-evidence-rules) · [Evidence and owner acceptance](#9-evidence-and-owner-acceptance-references)

## M1 — Workspace and empty Notes

The [first frontend checkpoint](#first-m1-frontend-checkpoint) covers the Workspace and Notes round trip. [Full M1 delivery](#8-workstream-acceptance-summaries) also requires the read-only synthetic Notes API, local integration and verified delivery.

1. Reuse the [local preview evidence](#4-development-environment-and-local-web-preview) as the baseline for the [frontend migration](#m1-frontend-split), then verify the round trip from the production candidate.
2. When authorized, assess the [backend contract and runtime](#be-01--define-the-first-responsibility) in parallel (BE-01–03). Use the owner’s decisions to scope the endpoint implementation (BE-04) and verify it independently (BE-06).
3. Start [local integration](#be-05--integrate-the-frontend) after the frontend round trip and endpoint run separately. Use [BE-06](#be-06--verify-reliability) for integrated evidence before live verification.
4. Use the [hosted HTTPS API checks](#be-07--prepare-backend-hosting) and [Pages preparation and publication](#7-github-pages-preparation-and-publication) for the final Actions artifact and authorized delivery. Review the [M1 acceptance summaries](#8-workstream-acceptance-summaries) alongside the recorded evidence.

### 4. Development environment and local web preview

**Read-only baseline check (ENV-01–03 and M1-01).** Verify repository identity, revision and existing work before editing. Reuse the reported Windows PowerShell and Chrome evidence where it still applies. Recheck the saved scaffold, relevant tools and current port availability before an authorized run.

See the [local preview smoke test](#local-preview-smoke-test), [asset-capable loopback evidence](#asset-capable-loopback-preview-evidence) and [accepted M1 progress](#accepted-m1-progress). Follow the [loopback preview prerequisite](#loopback-preview-prerequisite) for production build verification.

#### ENV-01 — Inspect the environment

**Expected result.** Development and verification capabilities are known.

- [x] Accept the ENV-01 result.
  - [x] ENV-01.1 Identify the development environment, operating system and available runtimes.
  - [x] ENV-01.2 Identify an available browser and its version.
  - [x] ENV-01.3 Inspect existing ports, processes and applicable instructions.
  - [x] ENV-01.4 Record available tools without installing anything.
  - [x] ENV-01.5 Identify missing capabilities that actually block preview.

#### ENV-02 — Define preview

**Expected result.** The preview arrangement specifies how to serve and reach the frontend at the intended visibility.

- [x] Accept the ENV-02 result.
  - [x] ENV-02.1 Select an existing HTTP-serving command within the authorized scope.
  - [x] ENV-02.2 Define the served directory, port and browser URL.
  - [x] ENV-02.3 Distinguish the server bind address from the browser-accessible URL.
  - [ ] ENV-02.4 Identify port forwarding and visibility if development is remote. This does not apply to the accepted same-host preview.
  - [x] ENV-02.5 Limit exposure to the intended audience.
  - [x] ENV-02.6 Identify command side effects before execution authorization.

#### ENV-03 — Run and inspect

**Expected result.** The frontend preview is reproducible over HTTP in the named environment.

- [ ] Accept the ENV-03 result.
  - [x] ENV-03.1 Confirm the preview port is free and start the listener with the authorized command.
  - [x] ENV-03.2 Open the application over HTTP.
  - [x] ENV-03.3 Verify the entry path and relative resources.
  - [x] ENV-03.4 Inspect refresh behavior, console errors and network failures.
  - [ ] ENV-03.5 Inspect both Workspace and Notes through the working round trip at 1440 × 900 and 390 × 844 CSS pixels.
  - [x] ENV-03.6 Verify that stopping releases the port, restarting restores browser access, and final shutdown leaves the port free.
  - [x] ENV-03.7 Record the command, URL, environment and limitations.

#### ENV-04 — Prepare later tooling only when needed

**Expected result.** Justified tooling changes have defined outputs, scoped configuration and a reproducible preview. This group is optional for a no-build M1.

- [ ] Accept the ENV-04 result when needed.
  - [ ] ENV-04.1 Decide whether later work requires build or test tooling.
  - [ ] ENV-04.2 Define commands and generated outputs before execution.
  - [ ] ENV-04.3 Plan `.gitignore` before commands create dependencies or build artifacts.
  - [ ] ENV-04.4 Author necessary manifests or configuration through separately scoped tasks.
  - [ ] ENV-04.5 Verify that the preview remains reproducible.

### 5. M1 frontend implementation

Recheck structural steps where newly connected interactions affect them. Demonstrate behavior in the running application after wiring it up. Structural implementation alone does not satisfy the behavior checks.

#### M1 frontend split

**Owner decision.** Use React, TypeScript and Vite for one cohesive browser build. Keep the Workspace identity, top bar, wallpaper, native Notes launcher and Back to Workspace control. The browser host owns the two-view state, landmark naming and focus transfer. Notes owns the empty view and exposes a return action to the host. Use React for rendering and keep the view switch independent of routing infrastructure (M1-06.7). Session editing remains M2, reliable saving remains M3, and backup and restore remain M4. [Repository ownership blueprint](../../README.md#ownership-and-dependency-boundaries).

| Proposed source | Responsibility |
| --- | --- |
| Repository-root `package.json` | One private npm project for the frontend, with compatible React, React DOM, TypeScript, Vite, the Vite React plugin and React type declarations. |
| `tsconfig.json` and `vite.config.ts` | Type-check the frontend sources and produce a static artifact from both HTML entry paths with the Pages base `/personal-os/`. Scope each file separately. |
| `apps/web/index.html` and `apps/web/src/main.tsx` | Mount one React root and wire startup, the two views, landmark naming, and focus transfer and restoration. Connect the candidate HTML after the host and views are ready. |
| `apps/web/src/Workspace.tsx` and `apps/web/styles/workspace.css` | Workspace markup, launcher, shared tokens, wallpaper, bar and layout. |
| `apps/notes/src/Notes.tsx` and `apps/notes/notes.css` | Notes empty view, native Back to Workspace control and Notes layout. |

##### Loopback preview prerequisite

The [Windows loopback run](#asset-capable-loopback-preview-evidence) verified the current inline app and temporary assets. Use that result as a baseline. The production candidate needs its own loopback verification against the compiled HTML, JavaScript and CSS under the Pages project prefix. Use `127.0.0.1:8765` after confirming the port is free. [Vite public base path](https://vite.dev/guide/build#public-base-path).

The owner reports a Linux trial as feasibility evidence. The [runtime check](#react-migration-feasibility-and-runtime) records its limits and the Windows result. Select a supported Node/npm environment and a compatible set of package versions before dependency setup. Confirm the intended native Windows commands with `node --version` and `npm.cmd --version` if Windows is selected. Installation or environment changes require their own authorization. [Vite runtime requirements](https://vite.dev/guide/).

##### Single-file migration order

1. Start with repository-root `package.json` only. Confirm the agreed runtime and compatible dependency versions, and review the manifest and proposed type-check and build scripts. The manifest prepares the build. Dependency installation and lockfile generation belong to separate tasks.
2. Define generated-output handling under ENV-04 before dependency or build commands write files. Scope `.gitignore`, `package-lock.json`, `tsconfig.json` and `vite.config.ts` separately. Configure the existing root redirect and `apps/web/index.html` as the two HTML entries for one build. Inspect the proposed `dist/` layout and `/personal-os/` asset base. [Vite multi-page builds](https://vite.dev/guide/build#multi-page-app).
3. Prepare the Workspace and Notes components and styles in individual source tasks, followed by the React host. In the local candidate, connect the browser entry point after the host and views are ready. Keep launch and return functional together. Keep the currently published inline preview and root redirect available while the candidate is assembled.
4. Verify the production candidate before authorizing Pages cutover. Keep migration work local while files or checks are incomplete, and keep any workflow, settings or deployment changes separately scoped. Standing tracker publication covers the routine rebuild of the existing preview. The migration cutover requires its own authorization.

##### Verify the cutover

1. In the authorized build environment, verify Node/npm versions, run `npm ci` from the reviewed lockfile, then run the planned `npm run typecheck` (`tsc --noEmit`) and `npm run build` (`vite build`). Inspect `dist/index.html`, `dist/apps/web/index.html` and the referenced generated assets. The output should contain the intended static frontend files. [Vite TypeScript guidance](https://vite.dev/guide/features.html#typescript).
2. Serve the production output over loopback under `/personal-os/`. Test the root redirect, direct app URL and refresh. Run M1-11–15 and ENV-03.5 with pointer and keyboard at 1440 × 900 and 390 × 844 CSS pixels. Check visible focus, landmark naming and hidden-view behavior. Inspect Console and Network, including HTTP status, content types and the generated asset URLs under the project base. Stop the preview and confirm port release.
3. Present the successful production and browser evidence, exact artifact, destination and withdrawal plan for separate cutover authorization. After an authorized cutover, verify the deployed revision and repeat the round trip at `https://sas8037.github.io/personal-os/` and `https://sas8037.github.io/personal-os/apps/web/index.html`, including the redirect, direct refresh and generated assets. Review frontend checkpoint acceptance separately from full M1 delivery, which still includes the read-only API and its live integration. [Vite Pages deployment guidance](https://vite.dev/guide/static-deploy.html#github-pages).

#### Visual direction for M1

Use the [recorded mock inspection](#visual-reference-inspection) as evidence of the visual reference. Verify Personal OS through the running checks below.

Carry the color, typography and surface treatment into the Workspace → Notes → Workspace journey using original styling. Keep the mock HTML, screenshots, embedded libraries and reference assets outside the repository. M1 excludes simulated browser chrome, widgets, command search, extra apps, profile or status controls without implemented behavior, minimizing, dragging, application-window resizing and general window management. Include only working controls.

#### M1-01 — Browser entry point

**Expected result.** A valid page runs over HTTP.

- [ ] Accept the M1-01 result.
  - [x] M1-01.1 Create `apps/web/index.html` and its necessary parent directories.
  - [x] M1-01.2 Add the document type, language, character encoding, viewport, title, head and body.
  - [ ] M1-01.3 Add organized CSS and JavaScript sections.
  - [x] M1-01.4 Add the visible application container.
  - [x] M1-01.5 Load the page through the selected server.

#### M1-02 — Visual foundations

**Expected result.** Shared styling is consistent across the rendered application.

- [ ] Accept the M1-02 result.
  - [ ] M1-02.1 Define shared variables for deep navy surfaces, near-white text, muted blue-gray secondary text, a warm yellow or amber Notes accent, borders, focus, spacing and radii.
  - [x] M1-02.2 Use compact system sans-serif typography with a clear hierarchy for headings and secondary text and readable line heights.
  - [x] M1-02.3 Establish consistent sizing rules.
  - [ ] M1-02.4 Define shared hover and pressed states for buttons and a clearly visible keyboard focus treatment.
  - [ ] M1-02.5 Check text and focus contrast over the wallpaper and verify usable control sizes. Provide a sufficiently opaque fallback for translucent surfaces.
  - [ ] M1-02.6 Evaluate the visual foundations in actual application components.

#### M1-03 — Application structure

**Expected result.** Workspace and Notes share a stable outer structure.

- [ ] Accept the M1-03 result.
  - [ ] M1-03.1 Add a slim top bar that shows Personal OS identity and Workspace context. Include the working navigation and main content.
  - [ ] M1-03.2 Create distinct Workspace and Notes containers.
  - [ ] M1-03.3 Define shared page gutters and scrolling. Keep the top bar and wallpaper present across views.
  - [x] M1-03.4 Establish semantic headings and landmarks.

#### M1-04 — Workspace home

**Expected result.** Workspace is a clear starting screen with Notes as its available application.

- [ ] Accept the M1-04 result.
  - [ ] M1-04.1 Lay out the Workspace heading and a compact, centered, translucent dock-like launcher tray with an opaque fallback.
  - [ ] M1-04.2 Place only the Notes launcher in the tray.
  - [ ] M1-04.3 Add only the explanatory text needed to use the screen.
  - [ ] M1-04.4 Use an original cobalt and indigo wallpaper with broad, soft violet and magenta accents. Leave open space around the single launcher.
  - [ ] M1-04.5 Check that the screen excludes invented activity, files, accounts and statistics.

#### M1-05 — Notes launcher

**Expected result.** The Notes launcher is an accessible application entry point.

- [ ] Accept the M1-05 result.
  - [ ] M1-05.1 Use a native button with a visible Notes label and the warm Notes accent.
  - [ ] M1-05.2 Give the button an accessible name that identifies Notes.
  - [ ] M1-05.3 Apply the shared hover, pressed and visible focus treatments to the Notes launcher.
  - [ ] M1-05.4 Make the intended launcher area clickable.
  - [ ] M1-05.5 Verify keyboard reachability and activation after connecting launch behavior in M1-09.

#### M1-06 — View switching

**Expected result.** Navigation consistently displays and focuses the intended view.

- [ ] Accept the M1-06 result.
  - [ ] M1-06.1 Establish Workspace as the initial view.
  - [ ] M1-06.2 Define Workspace and Notes view names.
  - [ ] M1-06.3 Implement one view-switching mechanism.
  - [ ] M1-06.4 Update view visibility, navigation indication and focus on each switch.
  - [ ] M1-06.5 Keep inactive view content out of the tab order in both directions.
  - [ ] M1-06.6 Register navigation handlers once. Verify that repeated navigation creates neither duplicate content nor duplicate behavior.
  - [ ] M1-06.7 Keep navigation free of a general router or framework.

#### M1-07 — Notes frame

**Expected result.** Notes has a recognizable application surface for the empty view.

- [ ] Accept the M1-07 result.
  - [ ] M1-07.1 Add a compact Notes header with a heading and a native Back to Workspace button.
  - [ ] M1-07.2 Define the future note-list and document regions.
  - [ ] M1-07.3 Establish desktop proportions.
  - [ ] M1-07.4 Provide the empty layout without editing behavior.
  - [ ] M1-07.5 Style Notes as a dark, rounded surface with a fine border, a divider below the header and a soft shadow.

#### M1-08 — Empty state

**Expected result.** The Notes view clearly communicates its empty state and available actions.

- [ ] Accept the M1-08 result.
  - [ ] M1-08.1 Use an accurate empty-state message such as “No notes yet.”
  - [ ] M1-08.2 Add brief, accurate supporting text.
  - [ ] M1-08.3 Give the empty state generous spacing and clear alignment beneath the Notes header.
  - [ ] M1-08.4 Check that the content and layout convey the actual capabilities of the view.
  - [ ] M1-08.5 Omit nonfunctional creation, saving and export controls.
  - [ ] M1-08.6 Check readability at narrow width and increased zoom.

#### M1-09 — Launch behavior

**Expected result.** Notes opens end to end from the Workspace launcher.

- [ ] Accept the M1-09 result.
  - [ ] M1-09.1 Connect the launcher to the view-switching mechanism.
  - [ ] M1-09.2 Show Notes and hide Workspace content on launch.
  - [ ] M1-09.3 Update any active navigation indication.
  - [ ] M1-09.4 Move focus to the Notes heading when Notes opens.
  - [ ] M1-09.5 Keep programmatic focus targets out of the normal tab order where appropriate.
  - [ ] M1-09.6 Verify equivalent pointer and keyboard activation.

#### M1-10 — Return behavior

**Expected result.** Returning from Notes restores Workspace and launcher focus reliably.

- [ ] Accept the M1-10 result.
  - [ ] M1-10.1 Connect Back to Workspace to the view-switching mechanism.
  - [ ] M1-10.2 Restore Workspace and clear stale navigation indications.
  - [ ] M1-10.3 Restore focus to the Notes launcher.
  - [ ] M1-10.4 Reuse the existing content and handlers on return.
  - [ ] M1-10.5 Verify repeated open and return cycles.

#### M1-11 — Keyboard behavior

**Expected result.** The complete Workspace and Notes journey works without a mouse.

- [ ] Accept the M1-11 result.
  - [ ] M1-11.1 Check forward and reverse tab order.
  - [ ] M1-11.2 Run the keyboard journey at both sizes, including Enter and Space activation of the Notes launcher.
  - [ ] M1-11.3 Verify that keyboard launch focuses the Notes heading and that Back to Workspace restores focus to the launcher.
  - [ ] M1-11.4 Confirm hidden controls are unreachable by keyboard.
  - [ ] M1-11.5 Remove unnecessary custom keyboard handling and positive `tabindex` values.
  - [ ] M1-11.6 Check visible focus across surfaces.

#### M1-12 — Responsive behavior

**Expected result.** Both views remain usable at the selected desktop and narrow sizes.

- [ ] Accept the M1-12 result.
  - [ ] M1-12.1 Inspect both views at 1440 × 900 and 390 × 844 CSS pixels.
  - [ ] M1-12.2 Adapt the top bar and launcher tray to the available width with consistent page gutters.
  - [ ] M1-12.3 Fit the Notes surface and its regions to the available width within those gutters.
  - [ ] M1-12.4 Prevent the bar, tray and Notes surface from clipping or overlapping, and avoid unnecessary horizontal scrolling.
  - [ ] M1-12.5 Keep both views and Back to Workspace reachable through appropriate vertical scrolling at reduced heights.
  - [ ] M1-12.6 Resize with each view open and verify that Back to Workspace remains reachable from Notes.

#### M1-13 — Accessibility and interaction finish

**Expected result.** Navigation and content are understandable and accessible in the verified conditions.

- [ ] Accept the M1-13 result.
  - [ ] M1-13.1 Check headings, landmarks, control names and treatment of decorative graphics.
  - [ ] M1-13.2 Increase browser zoom and check readability, contrast, and the opaque fallback.
  - [ ] M1-13.3 Verify essential actions are available without hover.
  - [ ] M1-13.4 If transitions exist, verify that they respect reduced-motion preferences.
  - [ ] M1-13.5 Check focus and scrolling during navigation.

#### M1-14 — Robustness and organization

**Expected result.** Repeated use gives consistent behavior, and the single file is easy to inspect.

- [ ] Accept the M1-14 result.
  - [ ] M1-14.1 Refresh after using each view and verify that Workspace opens in its initial state.
  - [ ] M1-14.2 Repeat launch, return and resizing. Check for duplicate behavior.
  - [ ] M1-14.3 Inspect Console and Network for errors, failed requests and unexpected requests.
  - [ ] M1-14.4 Confirm handlers register once.
  - [ ] M1-14.5 Remove unused state, duplicate styles and dead code.
  - [ ] M1-14.6 Clearly organize foundations, Workspace, Notes, responsive styles, HTML and navigation logic.
  - [ ] M1-14.7 Confirm the first frontend checkpoint has no required external resources. During integration, verify that network requests match the agreed API scope.

#### M1-15 — Final running-result pass

**Expected result.** The running first M1 frontend checkpoint is ready for owner inspection.

- [ ] Accept the M1-15 result.
  - [ ] M1-15.1 Serve the updated file through the verified preview. Verify that `/` and `/index.html` both open Workspace from a fresh load.
  - [ ] M1-15.2 Run the complete pointer journey and the keyboard-only journey as separate checks.
  - [ ] M1-15.3 Repeat both journeys at both verification widths.
  - [ ] M1-15.4 At both verification widths, inspect the wallpaper, palette, typography, bar, tray, Notes framing and empty-state spacing and alignment. Verify contrast with the opaque fallback, visible focus and layout fit through both journeys.
  - [ ] M1-15.5 Correct issues within the authorized file and task scope.
  - [ ] M1-15.6 Repeat checks affected by corrections.
  - [ ] M1-15.7 Stop the listener and confirm the port is free (ENV-03.6). Record the environment, serving method, viewport sizes, results and limitations for owner review.

### 6. Backend development and integration

**Backend task split.** Start contract and runtime assessment in BE-01 through BE-03 alongside frontend work. Record the owner’s selections before assigning the BE-04 implementation to the selected source file. Give any needed manifest or configuration its own task. Use the direct contract, restart and log checks in BE-06 to verify the API independently. Start BE-05 only when the frontend round trip and local endpoint are runnable. Keep the frontend preview and API on their separately defined listeners. Gather integrated evidence in BE-05 and BE-06 before live verification. Apply storage and real-data recovery checks only to later workflows that need them. See [persistence and recovery across workstreams](#persistence-and-recovery-across-workstreams).

#### BE-01 — Define the first responsibility

**Expected result.** An existing outcome has a bounded service responsibility and identified failure and trust boundaries.

- [ ] Accept the BE-01 result.
  - [ ] BE-01.1 Scope the M1 API to returning a synthetic empty Notes collection. Identify the workflow that needs the service for later slices.
  - [ ] BE-01.2 Distinguish browser persistence from owner-hosted services.
  - [ ] BE-01.3 Define the smallest server responsibility and its exclusions.
  - [ ] BE-01.4 Identify data ownership, trusted boundaries and relevant failure cases.
  - [ ] BE-01.5 Map the responsibility to existing POS outcomes.

#### BE-02 — Prepare the backend environment

**Expected result.** Startup, verification, generated outputs and secret handling are defined.

- [ ] Accept the BE-02 result.
  - [ ] BE-02.1 Inventory runtimes in the actual development environment and identify what each viable candidate needs on the intended host. Select the runtime and verification approach when authorized.
  - [ ] BE-02.2 Select the backend entry file, configuration, local bind address and port separately from the frontend preview.
  - [ ] BE-02.3 Define the startup, request-check, shutdown and restart commands, generated outputs and dependency permissions.
  - [ ] BE-02.4 Define environment variables and secret handling. Agree which local browser origins can read the API and which access rules need checking again on the host.
  - [ ] BE-02.5 Keep private data and credentials outside frontend assets.

#### BE-03 — Define contracts

**Expected result.** The workflow has explicit contracts and an implementable single-file task order.

- [ ] Accept the BE-03 result.
  - [ ] BE-03.1 Define records and stable identities when the workflow needs them.
  - [ ] BE-03.2 Define the read-only operation’s HTTP method, path, success status, content type and exact JSON shape.
  - [ ] BE-03.3 Define validation, compatibility and error handling for unknown paths and unsupported methods. Distinguish a valid empty collection, malformed JSON and JSON with the wrong shape. Agree on browser failure and retry behavior.
  - [ ] BE-03.4 Define save acknowledgment and behavior for stale or competing writes where relevant.
  - [ ] BE-03.5 Name the exact source file for the first implementation and define the single-file task order. Scope each required manifest or configuration file separately.

#### BE-04 — Implement behavior

**Expected result.** The M1 read-only API returns the agreed synthetic empty collection and handles unsupported requests. Apply storage, input validation and access controls as required by the selected workflow.

- [ ] Accept the BE-04 result.
  - [ ] BE-04.1 Create the entry point in the selected file and implement the agreed Notes operation with its specified status, headers and synthetic empty response.
  - [ ] BE-04.2 Validate input.
  - [ ] BE-04.3 Connect the selected storage for later workflows that require it.
  - [ ] BE-04.4 Apply the selected local bind and browser access settings. Enforce applicable access rules at trusted boundaries.
  - [ ] BE-04.5 Implement the agreed behavior for unsupported methods and unknown paths. Return accurate success and failure results.
  - [ ] BE-04.6 Separate system behavior from transport and presentation.

#### BE-05 — Integrate the frontend

**Frontend integration tasks.** Once the migrated frontend and the API run independently, plan a runnable integration covering the address, request, loading, response validation, empty state, error, retry and leaving Notes during a request. Use the [frontend file boundaries](#m1-frontend-split) to scope each source or configuration change separately and preserve working behavior between revisions.

**Expected result.** The frontend uses the API through focused interfaces and shows accurate loading, empty and error states with usable return navigation.

- [ ] Accept the BE-05 result.
  - [ ] BE-05.1 Choose how `apps/web/index.html` receives its API address and verify how the Pages artifact will receive the hosted address. Keep credentials out of frontend configuration.
  - [ ] BE-05.2 Connect the Notes request to the agreed local API through a focused interface. Connect additional operations as their workflows are defined.
  - [ ] BE-05.3 Show loading while the request is pending. Validate the response before showing the empty Notes state.
  - [ ] BE-05.4 Preserve drafts during interrupted or failed operations in later workflows with editing.
  - [ ] BE-05.5 Show a usable error for an unavailable API or invalid response. Keep Back to Workspace available. Connect retry to a new request and reflect its result.
  - [ ] BE-05.6 Verify that the local browser can read the response from the frontend’s origin. Leave Notes while a request is pending. Verify that its late response cannot update Workspace or replace the state of a newly opened Notes view.

#### BE-06 — Verify reliability

**Read-only verification.** Test the direct endpoint first. Test the integrated browser journey once both components are running. Run only the authorized commands and record the separate results.

**Expected result.** End-to-end evidence covers the supported workflow and its applicable failure and access cases.

- [ ] Accept the BE-06 result.
  - [ ] BE-06.1 Run the API and preview separately and check their intended roles. Verify the endpoint directly against the agreed contract, including unsupported requests and applicable access restrictions. In the browser, delay a valid response and verify loading changes to the empty state.
  - [ ] BE-06.2 Stop the API to verify the unavailable state and return navigation. Simulate malformed JSON and a valid JSON response with the wrong shape separately, and verify both are treated as errors. Exercise storage failures when the workflow uses storage.
  - [ ] BE-06.3 Use the documented stop and restart commands and verify port release and restored API access. Restore a valid response and verify that browser retry reaches the empty state. Apply data preservation across restart, write retry and competing-write checks to later workflows where required.
  - [ ] BE-06.4 Inspect logs and responses for private data, credentials and unnecessary internal details. Record the runtime, commands and results.
  - [ ] BE-06.5 Repeat the integrated journey with pointer and keyboard at 1440 × 900 and 390 × 844 CSS pixels. Record the results for owner review.

#### BE-07 — Prepare backend hosting

**Expected result.** The M1 API is reachable over HTTPS on a separate host with verified access and exposure. Later real-data workflows need demonstrated repeatable operation and data recovery.

- [ ] Accept the BE-07 result when backend hosting is required.
  - [ ] BE-07.1 Obtain owner decisions on host, cost limit, expected availability and endpoint exposure before hosting.
  - [ ] BE-07.2 Define installation, configuration and startup. Scope each host configuration file separately from host settings and deployment.
  - [ ] BE-07.3 Define how to stop or replace the hosted API and handle updates and operational recovery. Include data backup and restoration for later workflows that require them.
  - [ ] BE-07.4 After authorized host startup, verify HTTPS, the response contract, and approved access for the intended Pages origin. Repeat the browser access check from the live site.
  - [ ] BE-07.5 Demonstrate recovery before relying on real data.

### 7. GitHub Pages preparation and publication

Pages hosts the static frontend. For M1, the browser must reach the separately hosted HTTPS API from the live Pages origin. Use GitHub Actions for the agreed checks and frontend artifact preparation. Publication requires an approved scope, an inspected artifact and authorization covering the delivery effects. [Git workflow and standing publication authorization](../development/GIT-WORKFLOW.md#standing-publication-authorization).

Complete PAGE-03.5 before building or verifying the artifact. Identify any required build inputs, commands and outputs. Verify the hosted HTTPS endpoint and its approved exposure before preparing the final M1 artifact with the intended API connection. Prepare the required verification and delivery configuration through separate single-file tasks. Inspect the artifact before applying any configuration that would publish it. Before publication, complete PAGE-06.1 and PAGE-06.2 by defining how to correct or withdraw the preview and confirming that user data stays separate.

**Delivery task split.** Resolve audience, Pages source, trigger, approval and withdrawal through owner decisions in PAGE-01, PAGE-02 and PAGE-06. Scope the verification workflow, artifact preparation and any separate delivery configuration by file in PAGE-04. Keep configuration changes distinct from settings and deployment actions. Run the verification workflow and prepare and inspect a candidate artifact before any publication action.

Immediately before the publication trigger in PAGE-05.1, review the actual candidate artifact, its source revision and API address, repository and deployment permissions, intended audience, permitted backend connections, data exposure and withdrawal procedure. Verify explicit authorization for that trigger, including a push or settings change that deploys the site. Perform PAGE-05.2 through PAGE-05.7 after deployment. Run the recovery exercise in PAGE-06.3 only when separately authorized.

#### PAGE-01 — Define preview scope

**Expected result.** The preview has an agreed purpose, timing, data scope and accurately stated capabilities.

- [ ] Accept the PAGE-01 result.
  - [ ] PAGE-01.1 Agree on preview timing, audience and capabilities to demonstrate.
  - [ ] PAGE-01.2 Define non-sensitive or synthetic preview content.
  - [ ] PAGE-01.3 Describe M1 as a synthetic, read-only preview. For later previews, label available persistence and recovery accurately, including draft-loss limits if applicable.
  - [ ] PAGE-01.4 Include a separately hosted HTTPS API in the M1 preview scope. Decide whether later previews need a backend as their scope is defined.

#### PAGE-02 — Select publication arrangement

**Expected result.** The publication source, deployment trigger and permitted effects are explicit.

- [ ] Accept the PAGE-02 result.
  - [ ] PAGE-02.1 Inspect the current Pages source and repository automation. Verify what a push would trigger.
  - [ ] PAGE-02.2 Select the source, deployment method and trigger when authorized.
  - [ ] PAGE-02.3 Identify which actions prepare the artifact and which can publish it, including any push-triggered deployment.
  - [ ] PAGE-02.4 Obtain explicit authorization covering configuration and publication effects.
  - [ ] PAGE-02.5 Reassess applicable standing-publication conditions if the arrangement affects them.

#### PAGE-03 — Prepare the artifact

**Expected result.** The intended frontend artifact serves correctly at its project path and contains only approved content.

- [ ] Accept the PAGE-03 result.
  - [ ] PAGE-03.1 Establish serving at the intended Pages project path.
  - [ ] PAGE-03.2 Account for `apps/web/index.html` as the proposed source. Define which frontend files belong in the artifact. Set the hosted HTTPS API address through the agreed mechanism and inspect the resulting configuration.
  - [ ] PAGE-03.3 Check relative assets, navigation and refresh.
  - [ ] PAGE-03.4 Exclude secrets, private records and unintended files.
  - [ ] PAGE-03.5 Define the agreed Actions checks and any build inputs, commands and outputs before execution.

#### PAGE-04 — Implement delivery configuration

**Expected result.** Agreed GitHub Actions checks pass and produce an inspectable frontend artifact tied to its source revision. The selected delivery arrangement has verified permissions and artifact scope.

- [ ] Accept the PAGE-04 result.
  - [ ] PAGE-04.1 Add the verification workflow in a single-file task and verify it can run without publishing. Add artifact preparation to the chosen workflow through a scoped task. Give each separate delivery workflow or configuration file its own task.
  - [ ] PAGE-04.2 Run the agreed Actions checks and prepare a candidate artifact for a specific commit. Record the passing run and verify artifact and publication permissions.
  - [ ] PAGE-04.3 Download and inspect the actual artifact. Record exactly which files it contains and check the entry file, relative paths, hosted HTTPS API address, intended audience and absence of secrets, private data and unintended files.
  - [ ] PAGE-04.4 Limit configuration to what the selected arrangement requires.

#### PAGE-05 — Publish and inspect

**Expected result.** The authorized preview runs at the verified live URL and deployed revision, with evidence for its claimed capabilities.

- [ ] Accept the PAGE-05 result.
  - [ ] PAGE-05.1 Publish the inspected artifact through the separately authorized Pages process.
  - [ ] PAGE-05.2 Verify the live URL and deployed revision. Tie the deployment to the inspected artifact, passing Actions run and source commit.
  - [ ] PAGE-05.3 Verify a fresh load, refresh and relative resources at the live project URL.
  - [ ] PAGE-05.4 Run the live Workspace → Notes → Workspace journey with pointer and keyboard at 1440 × 900 and 390 × 844 CSS pixels. Inspect Console and Network and record any limitations.
  - [ ] PAGE-05.5 Investigate origin and storage implications when a later preview claims persistence.
  - [ ] PAGE-05.6 From the live Pages site, verify the browser reaches the separately hosted HTTPS API and displays the empty Notes state after a valid response.
  - [ ] PAGE-05.7 Record separate evidence for repository push, deployment and running browser behavior. Present the frontend, local integration, Actions, artifact and live verification evidence for owner acceptance.

#### PAGE-06 — Define recovery

**Expected result.** The owner has a verified way to correct or withdraw the preview while keeping user data separate.

- [ ] Accept the PAGE-06 result.
  - [ ] PAGE-06.1 Define how to correct or withdraw the frontend preview. Coordinate with BE-07.3 for stopping or replacing the API.
  - [ ] PAGE-06.2 Keep user data separate from software deployment.
  - [ ] PAGE-06.3 Verify recovery under applicable authorization.

### 8. Workstream acceptance summaries

Complete M1 delivery requires owner acceptance of the first frontend checkpoint, the local frontend and API integration, the passing Actions checks and inspected artifact, and the live Pages journey connected to its HTTPS API. Review each result with its own evidence, including the reproducible local preview.

#### Local preview readiness

- [ ] Owner accepts a reproducible HTTP preview in the named environment, with the command, served directory, port, URL and visibility recorded. Evidence covers entry and relative resources, refresh, console and network checks, desktop and narrow inspection, and server stop and restart. Apply ENV-04 only if the chosen work requires it.

#### First M1 frontend checkpoint

- [ ] Owner accepts the running journey. Personal OS opens to Workspace. The Notes launcher opens an accurate empty view from both pointer and keyboard. Return restores Workspace and launcher focus, and hidden controls stay out of the tab order. Evidence covers repeated navigation, desktop and narrow layouts, increased zoom, visible focus, console and network checks, preservation of existing work, and the owner's acceptance of this scope.

#### Local frontend and API integration

- [ ] Owner accepts the local integrated M1 journey at the agreed desktop and narrow widths. Evidence covers pointer and keyboard operation, focus and return navigation, loading to a valid empty response, unavailable API and invalid responses, and successful retry. For later workflows, verify applicable contracts, access restrictions, storage, preservation through failures, restart, competing writes and real-data recovery.

#### GitHub Actions and Pages delivery

- [ ] Owner accepts the passing Actions checks, inspected frontend artifact, and authorized live Pages delivery at its verified URL and deployed revision. Evidence covers preview scope and exposure, the live Workspace and Notes journey, layouts and keyboard behavior, the browser connection to the separately hosted HTTPS API, and the applicable correction or withdrawal procedure.

## 10. M2 session writing

This checklist details the [proposed M2 roadmap outcome](TASKS-AND-IMPROVEMENTS.md#m2--session-writing) under [POS-004 and POS-006](TASKS-AND-IMPROVEMENTS.md#pos-004pos-010--first-milestone-outcomes). Start with a usable Workspace and Notes entry point and the owner-approved interaction direction for the list and editor. Each implementation change requires its own authorized single-file task.

M2 creates and edits drafts in memory for the active page. [M3 covers reliable saving and reopening](TASKS-AND-IMPROVEMENTS.md#m3--reliable-saving). [M4 covers backup and restore](TASKS-AND-IMPROVEMENTS.md#m4--backup-and-restore). Keep [CP1](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints) after M2 and before persistence implementation, with separate owner authorization for the review. The choices below about editor format, blank and duplicate titles, ordering, narrow navigation, focus, the M1 read-only integration and public preview remain open for owner decision.

### M2-01 — Scope and prerequisites

**Expected result.** The M2 session-writing boundary and its entry conditions are clear.

- [ ] Accept the M2-01 result.
  - [ ] M2-01.1 Link the Session writing roadmap entry and the relevant POS-004 and POS-006 outcomes.
  - [ ] M2-01.2 Confirm the Workspace → Notes → Workspace entry and return journey runs at the agreed sizes.
  - [ ] M2-01.3 Identify the owner-approved interaction and visual direction needed for the list and editor. Carry forward the established Workspace identity, palette, spacing, and focus behavior.
  - [ ] M2-01.4 Set the M2 user outcome: create at least two notes, select them, edit them independently, and retain drafts while navigating in the same open page.
  - [ ] M2-01.5 Define the session boundary and the scope of the local and, if authorized, hosted preview. Use synthetic notes for verification.
  - [ ] M2-01.6 Keep M3 persistence, M4 recovery, and the separately authorized CP1 review in their documented positions. Record unresolved M2 decisions before authorizing the affected code.

### M2-02 — Interaction and design decisions

**Expected result.** A concise, workable Notes experience is agreed before assigning the affected implementation.

- [ ] Accept the M2-02 result.
  - [ ] M2-02.1 Define the empty, newly created, selected, and populated Notes states and their available actions.
  - [ ] M2-02.2 Propose a simple list and editor with a visible New note action and a clear return path to Workspace.
  - [ ] M2-02.3 Decide whether the first editor uses a plain-text body with a separate title. Treat this as the recommended M2 baseline pending owner decision.
  - [ ] M2-02.4 Decide the display label for blank titles, whether duplicate titles are allowed, and how list items are ordered. Default recommendations are an Untitled label, duplicates allowed, and stable creation order.
  - [ ] M2-02.5 Decide how the list and editor fit a narrow viewport and how the user returns from a focused editor to the list when space requires separate views.
  - [ ] M2-02.6 Document decisions on creation focus, selection focus, and session-loss copy. Keep optional tabs, expanded toolbars, rich formatting, and broader Notes features out of the initial proposed slice unless separately authorized.

### M2-03 — Session state and note identity

**Expected result.** A note keeps its identity and own content for the lifetime of the session.

- [ ] Accept the M2-03 result.
  - [ ] M2-03.1 Identify the Notes session as the owner of the collection, active note identity, and draft contents.
  - [ ] M2-03.2 Define the minimum record fields and the active-selection representation. Propose an ID, title, and body, with only ordering data needed by the chosen behavior.
  - [ ] M2-03.3 Choose a unique ID scheme for the session. Assign an ID once on creation and keep it stable across edits and navigation.
  - [ ] M2-03.4 Key selection and updates by ID so blank, matching, and renamed titles do not identify the wrong note.
  - [ ] M2-03.5 Define initial state, the no-selection case, and behavior if a stale selection does not refer to an existing note.
  - [ ] M2-03.6 Define how state is kept across view switches and how a fresh page gets a new session. Reserve persistent IDs and a storage contract for the decisions that need them.

### M2-04 — File scope and build order

**Expected result.** Each proposed implementation increment names its file and can be verified on its own.

- [ ] Accept the M2-04 result.
  - [ ] M2-04.1 Inspect the actual frontend entry point and existing M1 navigation before assigning code work.
  - [ ] M2-04.2 Prefer the existing entry file for a small self-contained increment when it remains readable. Confirm the exact permitted file in each later task.
  - [ ] M2-04.3 Split any necessary module, test file, manifest, or configuration into its own owner-authorized single-file task.
  - [ ] M2-04.4 Identify which changes must land together to keep the app usable, including exposing New note with a working editor and selection.
  - [ ] M2-04.5 Reuse existing verification tools where they can prove the workflow. Record any tooling decision or dependency separately before use.
  - [ ] M2-04.6 Define what each proposed increment proves, its prerequisites, and the read-only checks that span increments.

### M2-05 — Notes layout and editor shell

**Expected result.** The empty state and editor are understandable and preserve the established visual direction.

- [ ] Accept the M2-05 result.
  - [ ] M2-05.1 Give Notes one clear main heading, a list region, and a labeled editor area with meaningful landmarks.
  - [ ] M2-05.2 Add a visible session-only notice where it will be seen before entering content. Keep its wording consistent across states.
  - [ ] M2-05.3 Show an honest empty state with the available New note action, then replace it with the correct list and editor state after creation.
  - [ ] M2-05.4 Use native controls for creation and note selection, or document and verify the keyboard pattern if another semantic control is needed.
  - [ ] M2-05.5 Carry the shared surface, type, gutter, and focus styles into Notes. Give the selected item a clear visual treatment independent of color alone.
  - [ ] M2-05.6 Make the list and editor usable at desktop and narrow widths, including long labels and short viewport heights.

### M2-06 — Create notes

**Expected result.** Creating a note makes one new, editable, independently identified draft.

- [ ] Accept the M2-06 result.
  - [ ] M2-06.1 Create exactly one record with a fresh ID per deliberate New note activation.
  - [ ] M2-06.2 Set the initial title and body consistently with the chosen blank-note behavior.
  - [ ] M2-06.3 Select the new note and place focus at the agreed starting field.
  - [ ] M2-06.4 Insert the new item predictably in the list and show its selected state.
  - [ ] M2-06.5 Create a second and third note without replacing, resetting, or silently discarding existing drafts.
  - [ ] M2-06.6 Check mouse and native keyboard activation and ensure each activation creates one note without page navigation or duplicate records.

### M2-07 — Select and distinguish notes

**Expected result.** The active editor corresponds to the list item selected by identity.

- [ ] Accept the M2-07 result.
  - [ ] M2-07.1 Select an existing note by stable ID and load its own current title and body into the editor.
  - [ ] M2-07.2 Restore the correct editor state on repeated switching between two or more notes.
  - [ ] M2-07.3 Update the visible and programmatic selection indicator together.
  - [ ] M2-07.4 Preserve selection when a title changes or when two notes display the same title.
  - [ ] M2-07.5 Apply the agreed list ordering without unexpectedly changing which note is active.
  - [ ] M2-07.6 Handle reselecting the active note and an unavailable selection predictably while preserving valid drafts.

### M2-08 — Edit draft content

**Expected result.** Title and body edits immediately belong to the selected draft in memory.

- [ ] Accept the M2-08 result.
  - [ ] M2-08.1 Label the title and body controls and keep their association with the selected note clear.
  - [ ] M2-08.2 Write title edits to the selected ID and refresh its list label without disturbing typing focus.
  - [ ] M2-08.3 Write body edits to the selected ID and preserve Unicode, line breaks, and meaningful whitespace.
  - [ ] M2-08.4 Render user-provided content as text. Verify that markup-like input appears literally and does not become page content.
  - [ ] M2-08.5 Support typing, pasting, clearing, and repeated edits without changing another note’s content.
  - [ ] M2-08.6 Verify that composing text, if in the supported input environment, does not lose characters or reset the caret when the display updates.

### M2-09 — Draft retention during navigation

**Expected result.** In-app navigation preserves the notes, their contents, and the agreed selection.

- [ ] Accept the M2-09 result.
  - [ ] M2-09.1 Retain the complete draft when switching to a different note and back.
  - [ ] M2-09.2 Retain all drafts when adding a note and returning to earlier drafts.
  - [ ] M2-09.3 Keep notes alive when returning to Workspace and reopening Notes in the same page.
  - [ ] M2-09.4 Restore the agreed active note and focus on reopening, or use the agreed fallback if no note was selected.
  - [ ] M2-09.5 Exercise repeated Workspace returns and rapid note switches without duplicate records, handlers, or stale content.
  - [ ] M2-09.6 Exercise narrow list/editor navigation and viewport resize while editing. Preserve content and the agreed selection through both.

### M2-10 — Session limits and M1 read-only integration

**Expected result.** The M2 session is honestly scoped and M1 read-only behavior cannot destroy or publish drafts.

- [ ] Accept the M2-10 result.
  - [ ] M2-10.1 Explain in plain language that drafts last only while the page stays open and are lost on refresh or tab close.
  - [ ] M2-10.2 Define the fresh-session result after reload. Verify it with synthetic data and keep it distinct from reopening Notes within the active page.
  - [ ] M2-10.3 Keep drafts in memory without browser storage, export/import, or backend write requests. Verify the claimed boundary in source and browser checks.
  - [ ] M2-10.4 Preserve the existing M1 read-only API contract and agree how its empty, loading, and error states relate to entry into the writable M2 session.
  - [ ] M2-10.5 Ensure any retained M1 read-only request, delayed response, retry, or error cannot erase or replace active drafts.
  - [ ] M2-10.6 Decide separately whether M2 should be enabled in a public preview. Any permitted preview identifies session limits and uses synthetic data for testing.

### M2-11 — Keyboard, focus, and accessibility

**Expected result.** The complete session-writing journey can be understood and operated with the keyboard.

- [ ] Accept the M2-11 result.
  - [ ] M2-11.1 Verify sensible forward and reverse tab order through the launcher, Notes controls, list, editor, and return path.
  - [ ] M2-11.2 Verify native keyboard activation for New note, note selection, and returning without accidental submissions or duplicated actions.
  - [ ] M2-11.3 Verify focus after opening Notes, creating a note, selecting an existing one, switching narrow views, and returning to Workspace.
  - [ ] M2-11.4 Keep inactive views and controls out of the tab order and update labels or landmarks as the visible view changes.
  - [ ] M2-11.5 Verify visible focus and understandable selected, empty, and session-only states using the accessibility tree and keyboard.
  - [ ] M2-11.6 Check text and focus contrast, zoom, scrolling, and readable labels without depending on hover or color alone.

### M2-12 — Local end-to-end verification

**Expected result.** The running M2 experience is repeatable in the named environment.

- [ ] Accept the M2-12 result.
  - [ ] M2-12.1 Record the actual revision, preview commands, browser, viewports, and any limits before running the test.
  - [ ] M2-12.2 At desktop size, use a pointer to create, select, edit, and revisit multiple notes, then return through Workspace and reopen Notes.
  - [ ] M2-12.3 At narrow size, repeat the same journey, including list/editor navigation and reachability of New note and Back to Workspace.
  - [ ] M2-12.4 Use only the keyboard to repeat the core workflow at both sizes with distinct synthetic titles and bodies.
  - [ ] M2-12.5 Verify blank titles, duplicate titles, Unicode and multiline content, long titles, empty bodies, repeated edits, and clearing a field.
  - [ ] M2-12.6 Test resize, increased zoom, and short height while editing. Check Console, Network, and browser storage for unexpected activity or exposure.

### M2-13 — Regression and failure verification

**Expected result.** The M2 change preserves M1 and does not misrepresent durability.

- [ ] Accept the M2-13 result.
  - [ ] M2-13.1 Verify the M1 entry and return path, expected initial view, and focus restoration against the existing baseline.
  - [ ] M2-13.2 Verify the retained M1 read-only interface and its agreed loading, unavailable, invalid, and retry behavior wherever it applies.
  - [ ] M2-13.3 Switch notes or navigate back during a pending read-only request and confirm a late response cannot overwrite the session.
  - [ ] M2-13.4 Exercise rapid switching and selection of same-title notes. Check for lost, cross-written, or duplicated drafts.
  - [ ] M2-13.5 Verify same-page reopen preserves drafts and a deliberate full refresh starts the expected new session. Check that the notice correctly describes both.
  - [ ] M2-13.6 Confirm no persistent save affordance or misleading saved status is exposed. Confirm behavior after any corrections with the same evidence checks.

### M2-14 — Publication and evidence, if authorized

**Expected result.** Any published preview is tied to the verified change and checks the actual live experience.

- [ ] Accept the M2-14 result.
  - [ ] M2-14.1 Confirm the exact task scope, commit destination, and whether publication and its Pages effects are covered by the standing instruction.
  - [ ] M2-14.2 Verify that required checks apply to the exact revision and that the outgoing diff contains only the authorized file.
  - [ ] M2-14.3 Inspect any deployment output for the intended preview and for unintended files, private data, credentials, or backend writes.
  - [ ] M2-14.4 Verify the remote revision and any deployment run separately. Record the publication method and what remains local.
  - [ ] M2-14.5 If the M2 preview is published, open the live Pages root and direct app URL. Repeat the core multiple-note journey with synthetic data.
  - [ ] M2-14.6 Record the local and live evidence with clear limits. For an unpublished slice, report its local scope and the remaining publication decision.

### M2-15 — M2 acceptance and CP1 handoff

**Expected result.** M2 has specific acceptance evidence and preserves the boundary before persistence work.

- [ ] Accept the M2-15 result.
  - [ ] M2-15.1 Summarize the outcome, exact revision, included files, supported environment, and remaining limitations.
  - [ ] M2-15.2 Map creation, selection, identity, editing, draft retention, keyboard use, and session loss to the exact checklist evidence.
  - [ ] M2-15.3 Report any unverified item or failed condition, identify recovery or a proposed follow-up, and keep its mark open.
  - [ ] M2-15.4 Present the full M2 scope and the explicitly temporary behavior for the owner’s acceptance decision.
  - [ ] M2-15.5 Apply only specifically authorized completion marks in a separate tracker task and attach the owner-decision reference.
  - [ ] M2-15.6 Prepare the CP1 review handoff for separate authorization after M2. Record that persistence work remains subject to the CP1 timing in the roadmap.

### M2 session writing

- [ ] Owner accepts the running session-writing workflow. Evidence shows that the user can create, select, edit and distinguish multiple notes with stable identities at the agreed desktop and narrow widths using a pointer or keyboard. Drafts stay separate and survive note switches and same-page Workspace returns. The session-only notice explains draft loss on refresh or tab close, and a fresh page starts a new session. Any retained M1 read-only requests leave drafts intact. Record the tested revision, scope, evidence limits and owner decision. CP1 follows M2 and requires separate authorization before M3 persistence work.

## CP1 — Before persistence implementation

CP1 follows M2 and precedes persistence implementation. It requires separate owner authorization. Use the [project-wide checkpoint criteria](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints) and the M2 evidence before proceeding to M3.

## 11. M3 reliable saving

The [proposed M3 roadmap outcome](TASKS-AND-IMPROVEMENTS.md#m3--reliable-saving) uses POS-005 for storage and verification decisions and POS-008 for save and restart behavior. [POS outcome details](TASKS-AND-IMPROVEMENTS.md#pos-004pos-010--first-milestone-outcomes). M3 implementation depends on the owner-accepted M2 editing result. CP1 follows M2 and precedes persistence implementation. CP2 follows M3 and precedes M4 export or restore implementation and claims of reliable saving. Each checkpoint requires separate owner authorization. [Project-wide checkpoints](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints).

Storage method, save behavior, conflict policy, supported environment, full restart procedure and preview scope remain open for owner decision. If the chosen storage path uses a service, apply the relevant [BE-05 integration checks](#be-05--integrate-the-frontend) and [BE-06 reliability checks](#be-06--verify-reliability). Each implementation change requires its own authorized single-file task.

### M3-01 — Scope and prerequisites

**Expected result.** The owner can review the M3 boundary, its dependencies, and what will count as evidence.

- [ ] Accept the M3-01 result.
  - [ ] M3-01.1 Link the M3 roadmap and POS-008. Use POS-005 for persistence and verification decisions and the accepted M2 result for the editing baseline.
  - [ ] M3-01.2 Verify that M2 can create, select, and edit separate notes with stable IDs and retain drafts during navigation.
  - [ ] M3-01.3 Record the separately authorized CP1 review and its disposition after M2. Resolve blockers relevant to persistence before beginning M3 implementation.
  - [ ] M3-01.4 Define the M3 user journey: edit multiple notes, save, perform the defined full restart, and reopen the last successfully committed content.
  - [ ] M3-01.5 List the required failure cases: an edit during a save, a rejected write, a late or stale result, a competing write, and a successful retry.
  - [ ] M3-01.6 Reserve export and restore for M4. Keep CP2 after M3 and before export or restore implementation and claims of reliable saving.

### M3-02 — Persistence and supported-environment decisions

**Expected result.** The persistence method, support boundary, and rationale are recorded before affected code is assigned.

- [ ] Accept the M3-02 result.
  - [ ] M3-02.1 Inventory the editor, available verification tools, and actual runtime environment after M2.
  - [ ] M3-02.2 Under POS-005, compare at least localStorage and IndexedDB for the workload, failure behavior, consistency, concurrent writers, inspection, and maintenance.
  - [ ] M3-02.3 If an owner-hosted service is proposed, compare what it adds and what startup, access, and failure checks it requires. Reference the applicable BE steps.
  - [ ] M3-02.4 Record the owner’s selected persistence method and the reason for it. Keep toolchain, hosting, and deployment decisions scoped to the selected path.
  - [ ] M3-02.5 Define the supported browser and OS, storage origin and profile, data mode, and any backend or network conditions the milestone will claim.
  - [ ] M3-02.6 Decide how to verify storage availability and write failure in that environment. Identify methods that require simulation or cannot be observed directly.

### M3-03 — Note records and ownership

**Expected result.** Draft and committed records each have one owner, and persisted records contain the intended note data.

- [ ] Accept the M3-03 result.
  - [ ] M3-03.1 Keep editor draft ownership with Notes and define where committed records live. Workspace retains only its own view state.
  - [ ] M3-03.2 Preserve the M2 note ID across edits, successful saves, and reopen. Define behavior for equal or empty display titles without changing identity.
  - [ ] M3-03.3 Choose the minimum persisted fields and any order needed to reopen and select the same notes.
  - [ ] M3-03.4 Define the minimum record-format identifier and validation rules, including required fields, malformed values, and duplicate IDs.
  - [ ] M3-03.5 Decide how unsupported format versions and partial or unreadable records are surfaced and handled without silently resetting stored data.
  - [ ] M3-03.6 Specify which UI details, if any, persist. Keep save correctness independent of incidental focus, view state, or selection restoration.

### M3-04 — Write contract and success boundary

**Expected result.** The caller can tell which version was committed and which outcomes leave durability uncertain.

- [ ] Accept the M3-04 result.
  - [ ] M3-04.1 Define the exact draft snapshot, note IDs, and version or equivalent identity included in a save request.
  - [ ] M3-04.2 Define the write unit and success boundary: what is committed together, what can succeed separately, and what the user will see for either result.
  - [ ] M3-04.3 Specify an acknowledgment that identifies the committed version. Report Saved only after the selected persistence path establishes success for that version.
  - [ ] M3-04.4 Define outcomes for validation errors, unavailable storage, stale writes, collisions, and interrupted or uncertain acknowledgments.
  - [ ] M3-04.5 Require a failed or unacknowledged write to leave the draft available. Define how the prior committed data is protected and what must be verified before reporting it as intact.
  - [ ] M3-04.6 Apply the relevant BE-05 and BE-06 checks if the chosen path uses a service. Preserve the M1 read-only and M2 editing behavior where it still applies.

### M3-05 — Read and reopen contract

**Expected result.** Reopening loads validated committed records and distinguishes the actual reason for missing data.

- [ ] Accept the M3-05 result.
  - [ ] M3-05.1 Define how the application determines whether the store is new, empty, unavailable, unreadable, or populated.
  - [ ] M3-05.2 Define the initial read and any loading state so an incomplete or failed read is never presented as an empty library.
  - [ ] M3-05.3 Validate record identity, required content, and the expected format before exposing records for editing.
  - [ ] M3-05.4 Preserve the existing store on load failure. Avoid writing an empty replacement or rebuilding over unreadable data.
  - [ ] M3-05.5 Define what can be retried after the store becomes available and what needs a clearly explained follow-up or manual intervention.
  - [ ] M3-05.6 Define the initial list order and selection after reopening according to the chosen policy. Demonstrate that duplicate display titles still identify distinct notes.

### M3-06 — Save interaction and status

**Expected result.** A user can tell what needs saving, what is pending, and what was actually saved.

- [ ] Accept the M3-06 result.
  - [ ] M3-06.1 Record the owner’s decision on how a save is triggered, its scope, and any shortcuts. Explicit Save is a proposed small baseline.
  - [ ] M3-06.2 Specify behavior for a new draft, an unchanged committed note, a changed note, and a note with an empty but valid title or body.
  - [ ] M3-06.3 Define clear Unsaved, Saving if applicable, Saved, and Save failed states. Define how conflict or uncertain outcomes are communicated.
  - [ ] M3-06.4 Use a native, clearly labeled save control where relevant. Define the enabled or disabled conditions and visible feedback.
  - [ ] M3-06.5 Define what the interface shows when a save succeeds for one note while another note still has unsaved edits.
  - [ ] M3-06.6 Check that status is next to the relevant note or save action, is announced appropriately, and remains understandable without relying on color.

### M3-07 — Multiple notes and in-page navigation

**Expected result.** Saving and navigation target the intended note and keep unrelated drafts intact.

- [ ] Accept the M3-07 result.
  - [ ] M3-07.1 Create and edit multiple synthetic notes with distinct IDs and visually distinguishable fixture content.
  - [ ] M3-07.2 Save the selected note or the agreed batch. Verify that the correct IDs and content are committed.
  - [ ] M3-07.3 Verify that an unsaved edit to another note survives selection changes, a save elsewhere, and same-page return through Workspace.
  - [ ] M3-07.4 Keep editor text, list labels, active selection, and the save status aligned with the correct note when switching quickly.
  - [ ] M3-07.5 Define how a previously saved draft becomes dirty again after editing or clearing content, and how reverting to its committed value is handled.
  - [ ] M3-07.6 Verify that repeating the same save request does not create duplicate note identities or falsely mark neighboring drafts as saved.

### M3-08 — Edits during a pending save and stale results

**Expected result.** A result can affect only the draft and revision it belongs to.

- [ ] Accept the M3-08 result.
  - [ ] M3-08.1 Define how the system recognizes a save started for an earlier draft or selection.
  - [ ] M3-08.2 Capture the requested content before the write starts. Use the same identity when interpreting its outcome.
  - [ ] M3-08.3 Edit the note while an earlier save is pending and confirm the older acknowledgment does not clear the newer draft’s Unsaved state.
  - [ ] M3-08.4 Switch to another note or Workspace during a pending save. Confirm late success or failure never overwrites the visible draft or steals focus.
  - [ ] M3-08.5 Exercise delayed or reversed completion order using the selected path or a controlled simulation. Verify the committed version follows the chosen write policy.
  - [ ] M3-08.6 Where saving is synchronous in the chosen path, record which timing cases are inapplicable and explain what stale state or competing-context mechanisms still need testing.

### M3-09 — Competing writes and conflicts

**Expected result.** Concurrent changes follow a defined policy with observable results and preserved drafts.

- [ ] Accept the M3-09 result.
  - [ ] M3-09.1 Identify credible competing writers, such as independent tabs, windows, or sessions using the same store. State which contexts are supported.
  - [ ] M3-09.2 Obtain the owner’s decision on the competing-write policy and how a user sees or resolves a conflict. Document any constrained support.
  - [ ] M3-09.3 Define how incompatible or stale writes are detected or prevented at the commit boundary and how the application confirms the actual committed state.
  - [ ] M3-09.4 Use two relevant contexts with the same note baseline to exercise a competing write and verify that the stored result follows the policy.
  - [ ] M3-09.5 Verify that a rejected or losing write keeps its draft visible and cannot silently replace the winning committed version.
  - [ ] M3-09.6 Check that retry against newer committed data follows the agreed resolution policy. Record any concurrency situation the selected design cannot prove or support.

### M3-10 — Failed writes and retry

**Expected result.** A failed save is visible, preserves what can be preserved, and supports a verifiable recovery path.

- [ ] Accept the M3-10 result.
  - [ ] M3-10.1 Start with a successfully committed note, make an identifiable change, and exercise the relevant storage-denied, unavailable, rejected, or quota failure cases.
  - [ ] M3-10.2 Confirm the error status is accurate and that the edited draft remains available and can still be navigated or edited.
  - [ ] M3-10.3 Verify through the most direct supported check that a failed write preserves the prior committed data. Identify any simulated part of the test.
  - [ ] M3-10.4 Define handling when the client cannot tell if a write committed. Recheck stored state or follow the chosen recovery policy before displaying Saved.
  - [ ] M3-10.5 Restore normal conditions, confirm which draft revision Retry will attempt, then verify that successful retry commits that content and updates the correct status.
  - [ ] M3-10.6 Repeat a relevant failure during retry. Confirm the draft remains available and the interface reports the actual outcome without duplicating writes or notes.

### M3-11 — Defined full restart and ordinary reopen

**Expected result.** The last successfully saved notes reopen after a verified full restart in the claimed environment.

- [ ] Accept the M3-11 result.
  - [ ] M3-11.1 Record the owner-approved restart procedure and the exact browser profile, origin, launch method, and supporting services it applies to.
  - [ ] M3-11.2 Use identifiable synthetic fixtures. Save multiple notes successfully and record the acknowledged IDs and committed text before shutdown.
  - [ ] M3-11.3 Perform the defined full application restart. Document the concrete stop and relaunch actions and relevant checks. A page refresh alone does not satisfy this step.
  - [ ] M3-11.4 Reopen Notes via the normal Workspace path. Verify IDs, titles, body text, and any agreed list order against the acknowledged version.
  - [ ] M3-11.5 Follow a previously saved note with a failed or deliberately unsaved edit. Use the defined restart to verify the persisted result is the last successful commit.
  - [ ] M3-11.6 Repeat the combined save, restart, and reopen journey for both the ordinary success path and the successful retry path. Record which environments were actually exercised.

### M3-12 — Data boundaries and recovery limits

**Expected result.** The milestone’s claims match the storage behavior and its demonstrated scope.

- [ ] Accept the M3-12 result.
  - [ ] M3-12.1 State where committed notes live and what the selected browser profile, origin, or service boundary means for use.
  - [ ] M3-12.2 Describe the expected behavior and user guidance after profile loss, site-data clearing, storage eviction, device loss, or the relevant service loss cases.
  - [ ] M3-12.3 Distinguish the lifetime of unsaved drafts from the lifetime of acknowledged commits. Identify any navigation or close warning as an explicit interaction decision.
  - [ ] M3-12.4 Verify that the user can understand what was saved and what would be lost after a relevant interruption.
  - [ ] M3-12.5 Keep restart evidence separate from power-loss tolerance, device recovery, backup guarantees, and M4 export or restore.
  - [ ] M3-12.6 Use synthetic data in acceptance tests. Any preview or use involving personal data or a new exposure remains a separate scope decision.

### M3-13 — File scope and implementation sequence

**Expected result.** Each authorized change is coherent and names its own permitted file.

- [ ] Accept the M3-13 result.
  - [ ] M3-13.1 Inspect the accepted M2 result, current entry points, and any files that would need to change for the selected storage path.
  - [ ] M3-13.2 Plan a thin save and load boundary that separates UI state from persistence while fitting the actual codebase and workload.
  - [ ] M3-13.3 Name the permitted file, dependencies, expected result, and evidence for each implementation task before it begins.
  - [ ] M3-13.4 Split a new module, configuration, manifest, test file, or deployment change into its own task where needed.
  - [ ] M3-13.5 Keep a runnable increment honest throughout the sequence. Expose a save control only once its required save path and accurate status work together.
  - [ ] M3-13.6 Reuse the available test environment where it covers the requirements. Scope any new tooling decisions before installing or committing it.

### M3-14 — Browser and accessibility verification

**Expected result.** The combined workflow remains usable and honest at both agreed sizes.

- [ ] Accept the M3-14 result.
  - [ ] M3-14.1 Record the tested revision, browser and OS, profile and origin, storage or service path, and actual preview commands.
  - [ ] M3-14.2 At desktop width, use a pointer to edit and save multiple notes, verify status, and reopen the committed content after the defined restart.
  - [ ] M3-14.3 At narrow width, verify the applicable editing, saving, error, retry, and reopening journeys without clipped controls or hidden status.
  - [ ] M3-14.4 Use only the keyboard to save and recover from a failed save. Verify reachability, focus after status changes, and clear feedback.
  - [ ] M3-14.5 Verify title and body fidelity with multiline, Unicode, empty, and duplicate-title synthetic notes. Check Console and Network for unintended activity where relevant.
  - [ ] M3-14.6 Repeat the M1 launch and return and M2 draft-navigation checks on the same candidate revision. Document any relevant regression and recheck after correction.

### M3-15 — Evidence and publication, if authorized

**Expected result.** The review separates observed behavior, simulations, publication, and live validation.

- [ ] Accept the M3-15 result.
  - [ ] M3-15.1 Build a compact evidence matrix giving the expected and observed result for ordinary save, pending edits, failed write, retry, stale response, collision, and full restart.
  - [ ] M3-15.2 Identify which cases used real storage, which were induced or simulated, and which restart actions were performed manually. Record the limits of each result.
  - [ ] M3-15.3 Record remaining unsupported cases, blockers, and material behavior that could not be reproduced. Keep their checks open.
  - [ ] M3-15.4 Before any authorized publication, verify the exact outgoing revision, changed-file scope, intended preview behavior, and any Pages or service effects.
  - [ ] M3-15.5 Report repository publication, deployment outcome, and live validation separately. If live validation is in scope, verify the published save and reopen journey only in its claimed environment.
  - [ ] M3-15.6 Cross-reference focused M3 evidence from the applicable POS outcomes through separately authorized tracker edits. Keep POS-010’s later combined workflow review separate.

### M3-16 — M3 acceptance and CP2 handoff

**Expected result.** The owner can review M3 against a bounded set of reproducible results and authorize CP2 separately.

- [ ] Accept the M3-16 result.
  - [ ] M3-16.1 Summarize the exact revision, selected storage method and environment, approved restart procedure, and claimed limits.
  - [ ] M3-16.2 Present evidence of saved, unsaved, and failed-save states, version-correct commits, preservation of prior data and current drafts, and successful retry.
  - [ ] M3-16.3 Present the combined save, defined full restart, and reopen evidence for the last acknowledged versions, with limitations.
  - [ ] M3-16.4 Map each requested completion mark to its actual evidence and record open decisions, failures, or unsupported paths separately.
  - [ ] M3-16.5 Ask the owner to accept the demonstrated M3 scope and authorize only the applicable tracker changes. Leave unaccepted items open.
  - [ ] M3-16.6 Prepare the separately authorized CP2 review after M3, before M4 export or restore implementation and claims of reliable saving. Keep CP2 distinct from the M5 combined workflow review.

### M3 reliable saving

- [ ] Owner accepts the demonstrated save → defined full restart → reopen workflow in the chosen environment. Evidence shows that save status reflects the actual committed revision, unsaved edits and prior committed data are preserved through the relevant failures, stale and competing writes follow the chosen policy, and retry saves the intended version. Reopening restores the last successfully committed notes. Record the supported scope, version, actual checks and evidence limits. CP2 remains separately authorized and precedes export or restore implementation and claims of reliable saving. Restart evidence does not establish backup or power-loss protection.

## CP2 — Before export and restore implementation

CP2 follows M3 and precedes export or restore implementation and claims of reliable saving. It requires separate owner authorization. Use the [project-wide checkpoint criteria](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints) and the M3 evidence before proceeding to M4.

## 12. M4 backup and restore

The [proposed M4 roadmap outcome](TASKS-AND-IMPROVEMENTS.md#m4--backup-and-restore) under POS-009 requires a user-controlled versioned backup and restoration into an independently verified empty store. M4 implementation depends on M3 save and reopen evidence and a CP2 review that requires separate authorization. CP2 follows M3 and precedes M4 export or restore implementation and claims of reliable saving. [Project-wide checkpoints](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints).

Decisions about populated destinations, existing notes, unsaved drafts, backup scope, format, compatibility, limits and preview exposure remain open. If the chosen storage path uses a service, apply the relevant [BE-06 reliability checks](#be-06--verify-reliability) and [BE-07 hosting and recovery checks](#be-07--prepare-backend-hosting). Each implementation change requires its own authorized single-file task. [M5](TASKS-AND-IMPROVEMENTS.md#m5--first-workflow-reviewed) remains the combined-workflow review under POS-010 and requires separate authorization. [POS-009 and POS-010 outcome details](TASKS-AND-IMPROVEMENTS.md#pos-004pos-010--first-milestone-outcomes).

### M4-01 — Scope and prerequisites

**Expected result.** The owner can review the recovery boundary, its prerequisites, and its evidence requirements.

- [ ] Accept the M4-01 result.
  - [ ] M4-01.1 Link the M4 roadmap and POS-009. Reference the M3 save and reopen evidence and applicable backend checks.
  - [ ] M4-01.2 Confirm the selected persistence path and document-format behavior from M3, including stable note IDs and the meaning of a committed revision.
  - [ ] M4-01.3 Record the separately authorized CP2 review after M3 and the disposition of any blockers before starting M4 implementation.
  - [ ] M4-01.4 Define the required user journey: export a versioned file under the user’s control and use it to restore notes into an independently verified empty store.
  - [ ] M4-01.5 Identify which records and note properties are within the backup scope. Preserve note identity and text as required, and explicitly decide other fields.
  - [ ] M4-01.6 Use synthetic data for verification. Keep automatic backups, synchronization, and broader disaster recovery outside the proposed slice unless separately authorized.

### M4-02 — Restore policy and owner decisions

**Expected result.** The user can understand how the import affects the destination before any change is made.

- [ ] Accept the M4-02 result.
  - [ ] M4-02.1 Record restoration into an empty store as the required acceptance case.
  - [ ] M4-02.2 Obtain the owner’s policy for a destination with existing notes. Empty-store-only, merge, and replacement are options, with no default adopted by this plan.
  - [ ] M4-02.3 Decide how the workflow handles unsaved drafts, in-progress saves, and any active editor before restoration.
  - [ ] M4-02.4 Define the policy for matching IDs, repeat imports, and existing notes with equal titles. Keep note identity distinct from the display title.
  - [ ] M4-02.5 Define how an unavailable, unreadable, or uninitialized destination is distinguished from a genuinely empty destination.
  - [ ] M4-02.6 Define when the workflow blocks, when it offers a preview or confirmation, and which changes require separate authorization.

### M4-03 — Versioned backup format

**Expected result.** The file has a documented identity and version with a specific compatibility policy.

- [ ] Accept the M4-03 result.
  - [ ] M4-03.1 Select the file encoding, backup format, and version representation. Treat candidate formats and extensions as proposals until decided.
  - [ ] M4-03.2 Define the backup envelope and the required note fields, including stable ID and the exported title and body content.
  - [ ] M4-03.3 Specify optional fields, ordering, timestamps or other metadata only where the selected scope needs them.
  - [ ] M4-03.4 Set rules for empty backups, duplicate IDs, unknown fields, and the supported version range.
  - [ ] M4-03.5 Define behavior for an older supported version, an unsupported future version, and a different file format. Scope any migration separately.
  - [ ] M4-03.6 Document concrete small valid and invalid examples so export and restore can be verified against the same contract.

### M4-04 — Export snapshot and fidelity

**Expected result.** A backup file represents a coherent, explainable selection of note records.

- [ ] Accept the M4-04 result.
  - [ ] M4-04.1 Identify whether export represents committed notes only or includes drafts under a separately chosen policy. Make the decision visible before export.
  - [ ] M4-04.2 Define the exact record set and consistency point for the backup. Tie it to the selected persistence boundary.
  - [ ] M4-04.3 Define how pending or competing writes affect the snapshot. Verify the exported file cannot silently mix incompatible states.
  - [ ] M4-04.4 Serialize the required IDs and fields without altering meaningful whitespace, line breaks, Unicode, blank values, or distinct notes with the same title.
  - [ ] M4-04.5 Exclude data outside the backup scope, including credentials, unrelated settings, service secrets, and internal runtime details.
  - [ ] M4-04.6 Inspect an exported synthetic file against known committed records and verify the chosen fields and backup version.

### M4-05 — Export action and file ownership

**Expected result.** The user can obtain a readable file and tell whether it was actually created.

- [ ] Accept the M4-05 result.
  - [ ] M4-05.1 Provide a clearly labeled export action with concise copy about what it includes.
  - [ ] M4-05.2 Choose a predictable filename and file type. Avoid deriving a filename from private note text.
  - [ ] M4-05.3 Use the selected environment’s supported save or download flow so the user controls the resulting file.
  - [ ] M4-05.4 Distinguish preparation, file handoff, cancellation, and failure accurately. Limit success claims to what the browser or service can observe.
  - [ ] M4-05.5 Verify that canceled or failed export leaves the notes and drafts untouched and permits a safe retry.
  - [ ] M4-05.6 Explain that the exported file can contain note text and that the user chooses where to keep it. Demonstrate access to the actual saved synthetic file.

### M4-06 — Restore file selection and preflight

**Expected result.** Choosing a file and checking the destination can finish without writing any notes.

- [ ] Accept the M4-06 result.
  - [ ] M4-06.1 Provide a clearly labeled restore action and an accessible file picker. Explain the intended destination.
  - [ ] M4-06.2 Handle cancellation, repeated selection, and an unreadable file without changing committed notes or in-memory drafts.
  - [ ] M4-06.3 Enforce the chosen file-size and record-count limits before expensive processing where possible. Treat the extension as a hint rather than proof of validity.
  - [ ] M4-06.4 Read the file using the documented encoding. Show useful status for reading or validation where it matters.
  - [ ] M4-06.5 Check the destination’s actual availability and state without treating errors as empty results.
  - [ ] M4-06.6 Keep validation and preflight free of changes to the destination and demonstrate that behavior with synthetic records.

### M4-07 — Input validation and safe content handling

**Expected result.** Only a fully validated backup can proceed to a restore plan.

- [ ] Accept the M4-07 result.
  - [ ] M4-07.1 Reject malformed, truncated, or unparseable input with an understandable reason.
  - [ ] M4-07.2 Check the backup identity, version, required fields, permitted types, and configured field or resource limits.
  - [ ] M4-07.3 Detect missing, invalid, and duplicate note IDs within the incoming data. Distinguish these from destination conflicts.
  - [ ] M4-07.4 Check compatibility before proposing a write. If a supported migration is later authorized, validate the resulting records before commit.
  - [ ] M4-07.5 Render imported titles and bodies as text in restore summaries and in the editor. Test markup-like input with harmless synthetic fixtures.
  - [ ] M4-07.6 Validate the entire candidate before commit. A bad record among valid records must not leave an applied subset.

### M4-08 — Restore plan and confirmation

**Expected result.** The user sees the intended result and the committed plan still reflects the current destination.

- [ ] Accept the M4-08 result.
  - [ ] M4-08.1 Build a read-only summary showing the relevant counts, destination, and any collisions or exclusions without exposing unnecessary note content.
  - [ ] M4-08.2 Apply the owner-approved rules for existing notes, unsaved drafts, matching IDs, and repeated imports.
  - [ ] M4-08.3 Explain what would be added, skipped, blocked, or replaced where the selected policy permits each action.
  - [ ] M4-08.4 Require appropriate confirmation for any permitted action that can replace existing notes or discard drafts. Test canceling before commit.
  - [ ] M4-08.5 Recheck the applicable destination and draft state at the commit boundary. Block or re-plan if the earlier summary no longer applies.
  - [ ] M4-08.6 Ensure the user can back out or choose a corrected file when validation, policy, or preconditions prevent a restore.

### M4-09 — Restore write boundary

**Expected result.** A confirmed restore either applies the documented result or leaves the applicable prior state intact.

- [ ] Accept the M4-09 result.
  - [ ] M4-09.1 Use the selected storage path to define how complete validation, staging, and commit protect against partial import.
  - [ ] M4-09.2 Keep staging separate from the note set displayed as committed. Define safe cleanup of abandoned staging without deleting unrelated data.
  - [ ] M4-09.3 Integrate with M3 write coordination so pending saves, active drafts, or competing operations cannot silently overwrite the result.
  - [ ] M4-09.4 Preserve incoming note IDs and text and apply the approved destination policy at the write boundary.
  - [ ] M4-09.5 Report success only when the result is confirmed in the selected persistence path. Define an outcome for a completion that cannot be established.
  - [ ] M4-09.6 Refresh the note list and editor from the verified committed result. Preserve or reset selection and focus according to the agreed policy.

### M4-10 — Failure, interruption, and retry

**Expected result.** A failure or interruption does not leave partial imports or conceal the state of the destination.

- [ ] Accept the M4-10 result.
  - [ ] M4-10.1 Define failures before commit, during the selected write path, and after commit with uncertain acknowledgment.
  - [ ] M4-10.2 For a known failed import, verify that applicable existing notes, unsaved drafts, and the prior committed state remain intact.
  - [ ] M4-10.3 Exercise an interruption at a meaningful point in restore and inspect the destination for partial or unintended data.
  - [ ] M4-10.4 If the result is uncertain, re-read the destination or use the chosen reconciliation procedure before reporting success or retrying.
  - [ ] M4-10.5 Define safe retry after invalid input, transient storage error, interruption, or destination change. Avoid duplicate or repeated destructive effects.
  - [ ] M4-10.6 State the limits of the interruption tests. Distinguish observed recovery from any claim about physical power loss or broader failure modes.

### M4-11 — End-to-end round-trip verification

**Expected result.** An actual exported file restores the agreed records into an independently confirmed empty store.

- [ ] Accept the M4-11 result.
  - [ ] M4-11.1 Create and save multiple distinguishable synthetic notes, including blank and duplicate titles where supported, multiline text, Unicode, and markup-like text.
  - [ ] M4-11.2 Record the source manifest of stable IDs and in-scope content at the selected export boundary.
  - [ ] M4-11.3 Export through the user interface and open or inspect the actual downloaded or saved file.
  - [ ] M4-11.4 Prepare a separate synthetic empty destination in the claimed environment. Verify emptiness through the selected persistence path without clearing a live store.
  - [ ] M4-11.5 Restore through the normal user workflow. Compare every restored ID and in-scope field against the recorded source manifest.
  - [ ] M4-11.6 Reopen Notes on the destination and verify the restored result through the selected M3 restart procedure where the M4 acceptance scope claims persistence after restart.

### M4-12 — Negative cases and preservation evidence

**Expected result.** Invalid files and failed restores are tested separately with observable before and after state.

- [ ] Accept the M4-12 result.
  - [ ] M4-12.1 Capture a synthetic baseline of applicable existing committed notes and unsaved drafts before each negative case.
  - [ ] M4-12.2 Test malformed, truncated, wrong-format, unsupported-version, and oversized input as applicable. Confirm that the store and drafts stay unchanged.
  - [ ] M4-12.3 Test missing or invalid fields and duplicate incoming IDs, including a valid record next to an invalid record. Confirm no partial import.
  - [ ] M4-12.4 Test non-empty destinations, ID collisions, repeated imports, and unsaved drafts according to the chosen policy.
  - [ ] M4-12.5 Induce a storage failure and, separately, interrupt an in-progress restore where meaningful. Verify preservation at the write boundary and after reopen.
  - [ ] M4-12.6 Record expected and observed outcomes, fixture or failure trigger, revision, environment, and which results used real storage, simulation, or a manual restart.

### M4-13 — Usability, accessibility, and honest status

**Expected result.** Export and restore can be understood and completed with the supported input methods.

- [ ] Accept the M4-13 result.
  - [ ] M4-13.1 Verify the user can find export and restore and understands which notes will be affected before taking action.
  - [ ] M4-13.2 Verify logical forward and reverse tab order, visible focus, and native keyboard activation for supported controls.
  - [ ] M4-13.3 Check focus on opening and closing confirmation or selection controls, after cancellation, and after an error or successful restore.
  - [ ] M4-13.4 Verify that progress, validation errors, and results are understandable and announced appropriately without relying on color alone.
  - [ ] M4-13.5 At the agreed desktop and narrow sizes, check text, zoom, scrolling, confirmation visibility, and access to the exit path.
  - [ ] M4-13.6 Repeat the existing M1 navigation, M2 editing, and applicable M3 save and reopen checks to catch regressions.

### M4-14 — File scope and implementation sequence

**Expected result.** Each later implementation task names one file and leaves a usable, honest result.

- [ ] Accept the M4-14 result.
  - [ ] M4-14.1 Inspect the accepted persistence and editor code before choosing the concrete files for M4.
  - [ ] M4-14.2 Plan the boundaries for snapshot creation, format rules, validation, restore planning, commit, and user controls against the actual codebase.
  - [ ] M4-14.3 Name one permitted file, its prerequisites, acceptance criteria, and evidence for each proposed implementation task.
  - [ ] M4-14.4 Scope each module, schema, fixture, test file, configuration change, or deployment change separately when needed.
  - [ ] M4-14.5 Keep the application usable between changes. Expose only export or restore controls whose relevant success, cancel, and failure behavior is ready.
  - [ ] M4-14.6 Reuse existing tooling where it covers the verification needs. Keep extra dependencies or environment changes subject to their own decisions.

### M4-15 — Publication and evidence, if authorized

**Expected result.** Publication and live behavior are tied to a verified revision and the approved preview scope.

- [ ] Accept the M4-15 result.
  - [ ] M4-15.1 Record the candidate revision and the exact preview scope, destination, and claimed storage environment.
  - [ ] M4-15.2 Before authorized publication, verify the exact outgoing file and that no backup files, note content, credentials, or unintended artifacts are included.
  - [ ] M4-15.3 Check that the standing publication instruction covers the actual effect. Scope any new service or preview exposure separately.
  - [ ] M4-15.4 Report the remote commit and automation or deployment result separately from observed recovery behavior.
  - [ ] M4-15.5 If live validation is authorized, use synthetic data and an isolated destination to test the published export and restore flow. Record any difference from the local environment.
  - [ ] M4-15.6 Keep evidence of actual recovery tests distinct from document review, build success, and simulated error handling.

### M4-16 — M4 acceptance and M5 handoff

**Expected result.** The owner can accept the demonstrated recovery scope and carry its evidence into the separate combined review.

- [ ] Accept the M4-16 result.
  - [ ] M4-16.1 Summarize the verified revision, storage path, supported backup version, selected restore policy, and actual environment.
  - [ ] M4-16.2 Present proof of a user-controlled backup file, successful restore into an empty store, and preserved note identities and text.
  - [ ] M4-16.3 Present separate evidence that invalid input and failed or interrupted restore preserve applicable existing state and apply no partial import.
  - [ ] M4-16.4 Identify open decisions, limitations, and unsupported conditions. Tie suggested marks to actual evidence and leave unaccepted checks open.
  - [ ] M4-16.5 Ask the owner to accept the bounded M4 behavior and authorize only the supported marks in a separate tracker task.
  - [ ] M4-16.6 Prepare the M4 evidence for the separately authorized M5 combined workflow review under POS-010. Keep M4 acceptance distinct from acceptance of the combined workflow.

### M4 backup and restore

- [ ] Owner accepts export of a user-controlled, versioned file and restoration from that file into a verified empty store in the claimed environment. A synthetic round trip preserves note identities, text, and other explicitly scoped fields. Invalid input and failed or interrupted restoration are tested separately and preserve applicable existing notes, drafts, and committed state without partial import. Record the chosen restore policy, backup version, verified revision, checks, and limitations. Preserve CP2 timing and the separate M5 review.

## M5–M13 — Later work

- [M5 — First workflow reviewed](TASKS-AND-IMPROVEMENTS.md#m5--first-workflow-reviewed) uses the M1–M4 evidence for the separate combined-workflow review under POS-010.
- [M6 — Venture Foundry v1](TASKS-AND-IMPROVEMENTS.md#later-application-direction) is followed by [CP3](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints).
- [M7–M10](TASKS-AND-IMPROVEMENTS.md#later-application-direction) cover daily-use Notes, Workspace and Settings, files and documents, and owner-hosted storage.
- [M11 — Raspberry Pi operation](TASKS-AND-IMPROVEMENTS.md#later-application-direction) is followed by [CP4](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints) before real-data use on that host.
- [M12–M13](TASKS-AND-IMPROVEMENTS.md#later-application-direction) cover Venture Foundry release and ongoing operation, and local AI assistance.

The roadmap preserves the conditions for each milestone. CP3 and CP4 require separate owner authorization.

## Shared references

### 1. Purpose

Use this checklist to order implementation, verify running results and reference owner acceptance for the workstreams and milestones in the timeline. [TASKS-AND-IMPROVEMENTS.md](TASKS-AND-IMPROVEMENTS.md) remains the authoritative record of overall tasks, findings, improvements and statuses.

### 2. Scope, decisions and dependencies

- Development environment and local HTTP preview support M1. Recheck ENV-01 and ENV-02 and confirm the entry point in M1-01.1 through M1-01.4 before starting the server in ENV-03.1. After startup, run M1-01.5 and ENV-03.2 through ENV-03.4 against the entry page. Reuse the preview for frontend work while the full ENV-03 result is pending.
- Use 1440 × 900 and 390 × 844 CSS pixels for the first frontend checkpoint. Record the verification browser and version. Complete ENV-03.5 after both views are reachable through the running launch and return flow.
- Preserve the working launch (M1-09) and return (M1-10) together through the [frontend migration](#m1-frontend-split). Prepare the local candidate before changing the public preview. Verify M1-05.5, M1-06.4 through M1-06.6, M1-09.6 and M1-10.5 against the complete production flow before cutover, then repeat the live checks after authorized publication.
- The first M1 frontend checkpoint opens Personal OS to Workspace, launches Notes into an empty view and returns to Workspace. `apps/web/index.html` is the current inline entry point and remains the direct app path in the [React, TypeScript and Vite migration](#m1-frontend-split). [Adopted M1 boundary](TASKS-AND-IMPROVEMENTS.md#m1--workspace-and-empty-notes-view).
- Complete M1 delivery adds a minimal read-only API returning a synthetic empty Notes collection, local frontend/API verification, passing GitHub Actions checks and an inspected frontend artifact, and verified live GitHub Pages delivery connected to a separately hosted HTTPS API. The empty collection is integration scaffolding. Editing, persistence, reliable saving and data recovery belong to the [broader first functional workflow](../../README.md#first-functional-milestone).
- Group order describes the intended sequence within each workstream. Follow explicit substep prerequisites across groups. Dependencies apply where the selected workflow, artifact or check requires them. Later groups do not authorize selecting tools, creating infrastructure or executing commands. The [M2 session-writing checklist](#10-m2-session-writing), [M3 reliable-saving checklist](#11-m3-reliable-saving) and [M4 backup and restore checklist](#12-m4-backup-and-restore) detail the proposed scope for those milestones. Add implementation detail for M5–M13 when the relevant workflow, dependencies and acceptance criteria are sufficiently defined. Follow the timing and separate owner authorization requirements recorded for CP1–CP4. [Project-wide checkpoints](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints).
- **Open decisions.** See the [visual direction](#visual-direction-for-m1) and [tested local preview arrangement](#local-preview-smoke-test). Supported environments beyond this checkpoint remain open. Backend runtime, source file, API contract and retry behavior, hosting provider, cost, availability, exposure, Pages source, deployment method, trigger and approval arrangement remain unresolved. Resolve each before its affected task. [Preview and unresolved decisions](TASKS-AND-IMPROVEMENTS.md#preview-and-unresolved-decisions).
- **Existing outcomes.** POS-005 covers the applicable setup and verification work. M1 includes the Workspace and Notes entry slice of POS-006 and the relevant POS-004 visual and interaction direction. Actions artifact preparation and Pages delivery support POS-007. Map later saving and data recovery work to POS-008 and POS-009 as applicable. POS-010 covers review of the combined first functional workflow. Checklist identifiers such as `ENV-01.1`, `M1-01.1`, `BE-01.1` and `PAGE-01.1` are local to this document. Preserve them in later updates and use existing POS IDs for cross-references. [Existing outcome details](TASKS-AND-IMPROVEMENTS.md#entry-details-and-evidence).

#### Persistence and recovery across workstreams

Apply the persistence checks below to the chosen workflow, including browser-only storage. For an authorized workflow that requires a service, use these outcomes in the relevant backend checks, including BE-05.4 and BE-06.2 through BE-06.3.

- For saving under POS-008, verify that a failed save preserves both the draft and the prior committed data. Verify that competing writes follow the selected policy and that retry saves the intended version and reports success. After the defined restart, reopen the saved data and verify that it matches the last successful save.
- For backup and restore under POS-009, use synthetic data. Verify that a backup and restore round trip preserves record identities and text. Test invalid input and interrupted restoration separately. In each case, verify that applicable existing data remains intact and that no partial import is applied.

The storage approach, restart procedure, competing-write policy and treatment of existing records and unsaved drafts during restoration remain open until chosen for the applicable workflow.

### 3. Completion and evidence rules

- Each authorized implementation task names one permitted file, the checklist steps in scope, acceptance criteria and checks. Dependencies that require other files are scoped separately. Keep splits open as implementation reveals dependencies. Give each additional file its own authorized task and group same-file steps that must land together for a runnable change.
- Codex reports implementation and verification evidence and suggests exact completion marks. ChatGPT reviews the evidence. The owner decides acceptance and authorizes exact tracking changes.
- A checked item records owner-accepted completion of that specific step, supported by an evidence reference. Passing checks, reporting completion, committing or publishing does not automatically check a box. Parent groups remain unchecked until the required substeps and the expected result are accepted.
- Changes to this checklist and changes to TASKS-AND-IMPROVEMENTS.md require separate authorized single-file tasks. Reconcile them in batches at meaningful boundaries. The main tracker references detailed checklist evidence here and need not change after every application edit.
- Preserve accepted evidence and report findings that invalidate earlier conclusions. Environment acceptance alone does not complete M1. [Communication standard](../development/COMMUNICATION-STANDARD.md).

### 9. Evidence and owner-acceptance references

- With a completion mark, reference the checklist ID or workstream summary, the report or working revision, the executed checks and relevant environment and limitations, and the owner's exact acceptance reference. Reuse a report reference across related steps where its scope supports each one.
- Retain the evidence label supported by the record. Distinguish proposed work, implemented behavior, tested results, attributed reports, assumptions and owner acceptance. For a Pages preview, identify the deployed revision and URL separately from repository publication evidence. [Evidence language](../development/COMMUNICATION-STANDARD.md#evidence-language).
- At reconciliation, reference the accepted checklist IDs and evidence from the applicable POS outcome. Review the evidence and obtain authorization for the exact single-file tracking edits. [Tracker update rules](../development/COMMUNICATION-STANDARD.md#task-progress-and-suggested-tracker-updates). Apply only the checklist marks the owner accepted, in a separately authorized tracker update.

#### Accepted M1 progress

**Owner acceptance.** In the December 2, 2026 conversation, the owner's “Record accepted M1 progress and expand M2 into a checklist with the same level of detail as M1” task authorized exactly the evidence-supported marks below. The acceptance covers the recorded environment, preview arrangement and checked Workspace scaffold steps.

- **ENV-01 and ENV-01.1–ENV-01.5.** Codex's reported Windows assessment identified Windows x64 25H2, PowerShell 5.1, available .NET runtimes, Chrome 158.0.8127.37, relevant processes and port state, and tools for the preview. The assessment followed the repository instructions and identified no capability blocking the preview. No tools were installed.
- **ENV-02, ENV-02.1–ENV-02.3 and ENV-02.5–ENV-02.6.** The owner approved the assessed PowerShell `TcpListener` command. It served `apps/web` on loopback `127.0.0.1:8765`, and Chrome reached `http://127.0.0.1:8765/` on the same Windows host. The assessment recorded the command's working-directory change and temporary listener before approval. Port forwarding did not apply (ENV-02.4).
- **ENV-03.1–ENV-03.4 and ENV-03.6–ENV-03.7.** The [reported smoke test](#local-preview-smoke-test) recorded the port, authorized command, environment, both HTTP entry URLs, refresh, Console and Network, stop and restart, and final port release. The relative-resource check covered the scaffold and its favicon request. ENV-03.5 and the ENV-03 result remain open. [Smoke-test baseline](https://github.com/Sas8037/personal-os/tree/819cd3bd1676b9e16c74e1c89ff3aef7d8cb7924).
- **M1-01.1, M1-01.2, M1-01.4 and M1-01.5.** Source inspection confirms the entry file, required HTML structure and visible Workspace container. The reported local preview returned HTTP 200 for the entry page and rendered Workspace. The JavaScript section remains open under M1-01.3. [Workspace foundations commit](https://github.com/Sas8037/personal-os/commit/0f3370bb7c018343058c68cc4ed7a17e9a78ba38).
- **M1-02.2, M1-02.3 and M1-03.4.** The foundations commit contains shared system typography, heading and secondary-text hierarchy, readable line heights, shared sizing rules and the Workspace heading and landmarks. Codex reported Chrome checks at 1440 × 900 and 390 × 844 CSS pixels and inspection of the Workspace accessibility tree. The live Pages browser check confirmed the Workspace scaffold. Evidence applies to that scaffold. The two-view frontend, local API integration, Actions artifact and M1 delivery acceptance remain open. [Workspace foundations commit](https://github.com/Sas8037/personal-os/commit/0f3370bb7c018343058c68cc4ed7a17e9a78ba38) · [Pages preview run](https://github.com/Sas8037/personal-os/actions/runs/46698172373).

#### Local preview smoke test

**Reported smoke-test evidence.** At `819cd3bd1676b9e16c74e1c89ff3aef7d8cb7924`, Codex reported serving the existing `apps/web/index.html` from `C:\Users\saul.saavedra\personal-os\apps\web` with the approved Windows PowerShell `TcpListener` block, run unchanged via `Start-Job`. It bound only to `127.0.0.1:8765` without forwarding. In Chrome `158.0.8127.37`, `http://127.0.0.1:8765/` and `/index.html` returned HTTP 200, matched the saved scaffold and refreshed successfully. The Workspace fit at 1440 × 900 and 390 × 844 CSS pixels. Console and Network showed no warnings, errors, failed requests or unexpected requests. The browser requested the document and the favicon, which returned HTTP 204. The listener released the port after each stop, and restart restored browser access. The accepted smoke-test steps and their evidence limits are recorded in [Accepted M1 progress](#accepted-m1-progress). ENV-03.5 remains open until both views work through launch and return.

#### Asset-capable loopback preview evidence

**Tested on December 4, 2026.** At [`3edfc82`](https://github.com/Sas8037/personal-os/commit/3edfc829f0da8e3b42fb6c2c2386cb280a4e5215), PowerShell 5.1 bound only to `127.0.0.1:8765`. Chrome 158 verified the existing root redirects from `/` and `/index.html`, direct app refresh, and the Workspace → empty Notes → Workspace pointer and keyboard journey at 1440 × 900 and 390 × 844. The HTML responses were HTTP 200. Console and Network showed no application errors. Chrome made an incidental favicon request during one redirect.

Temporary fixtures served `/apps/web/styles/workspace.css` and `/apps/notes/notes.css` as `text/css`, and `/apps/web/src/main.js` and `/apps/notes/view.js` as `text/javascript`, all with HTTP 200. Both stylesheets applied and the fixture host imported `../../notes/view.js`. An unknown route and `/README.md` returned HTTP 404. Restarting without fixtures served the inline app, and shutdown released port 8765. Temporary files were removed and all eight repository files matched the starting inventory and bytes. This evidence covers the inline app and fixture routing. The migrated production artifact requires its own verification.

#### React migration feasibility and runtime

- **Owner-reported Linux trial.** The owner identified a Linux trial as feasibility evidence for React, TypeScript and Vite. Trial commands, versions, output and a revision were unavailable in the inspected project and handoffs. This supports proceeding with the plan. Reproduce production and browser checks for the actual Personal OS candidate.
- **Verified Windows availability on December 4, 2026.** In Windows PowerShell 5.1, `Get-Command` and `where.exe` found neither `node.exe` nor `npm.cmd` on PATH. The checked common Node install paths and Windows uninstall entries also had no matching installation. The checked Windows environment cannot yet run the dependency or build commands. Select and separately authorize a supported runtime before those steps.

#### Visual reference inspection

**Reference evidence.** Codex's earlier rendered Chrome inspection of the supplied mock at 1440 × 900 and 768 × 860 showed a vivid wallpaper behind a slim bar, a translucent dock and dark framed panels. At the narrow width, parts of the right rail and dock clipped. That inspection describes the reference. Verify the Personal OS implementation separately through the running checks below.
