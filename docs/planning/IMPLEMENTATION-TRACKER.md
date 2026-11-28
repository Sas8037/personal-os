# Personal OS Implementation Tracker

## 1. Purpose

Use this checklist to order implementation, verify running results and reference owner acceptance for the four workstreams below. [TASKS-AND-IMPROVEMENTS.md](TASKS-AND-IMPROVEMENTS.md) remains the authoritative record of overall tasks, findings, improvements and statuses.

## 2. Scope, decisions and dependencies

- Development environment and local HTTP preview support M1. Complete ENV-01 and ENV-02, then create the entry point in M1-01.1 through M1-01.4 before starting the server in ENV-03.1. After startup, run M1-01.5 and ENV-03.2 through ENV-03.4 against the initial page. Reuse that preview for frontend work while the full ENV-03 result is pending.
- Select and record the verification browser and version and the desktop and narrow widths before any layout check. Complete ENV-03.5 after both views are reachable through the running launch and return flow.
- Treat early markup and view-switching work in M1-05 through M1-08 as scaffolding until both paths are wired. Connect launch (M1-09) and return (M1-10) together in one authorized, runnable increment to the proposed frontend file. Expose the launcher and return control when both work. Verify M1-05.5, M1-06.4 through M1-06.6, M1-09.6 and M1-10.5 against that complete flow.
- The first M1 frontend checkpoint opens Personal OS to Workspace, launches Notes into an empty view and returns to Workspace. The proposed frontend is `apps/web/index.html`, with dependency-free HTML, CSS and minimal JavaScript. [Adopted M1 boundary](TASKS-AND-IMPROVEMENTS.md#m1--workspace-and-empty-notes-view).
- Complete M1 delivery adds a minimal read-only API returning a synthetic empty Notes collection, local frontend/API verification, passing GitHub Actions checks and an inspected frontend artifact, and verified live GitHub Pages delivery connected to a separately hosted HTTPS API. The empty collection is integration scaffolding. Editing, persistence, reliable saving and data recovery belong to the [broader first functional workflow](../../README.md#first-functional-milestone).
- Group order describes the intended sequence within each workstream. Follow explicit substep prerequisites across groups. Dependencies apply where the selected workflow, artifact or check requires them. Later groups do not authorize selecting tools, creating infrastructure or executing commands. Add implementation detail for M2–M13 when the relevant workflow, dependencies and acceptance criteria are sufficiently defined. Follow the timing and separate owner authorization requirements recorded for CP1–CP4. [Project-wide checkpoints](TASKS-AND-IMPROVEMENTS.md#project-wide-checkpoints).
- **Open decisions.** The M1 visual direction is recorded below. The verification environment, browser and version, preview command, and desktop and narrow widths remain open. Record the preview directory, port, bind address and URL when selected. Backend runtime, host, cost, public exposure of the synthetic endpoint, API details, and the deployment trigger and approval arrangement remain unresolved. Resolve each before its affected task. [Preview and unresolved decisions](TASKS-AND-IMPROVEMENTS.md#preview-and-unresolved-decisions).
- **Existing outcomes.** POS-005 covers the applicable setup and verification work. M1 includes the Workspace and Notes entry slice of POS-006 and the relevant POS-004 visual and interaction direction. Actions artifact preparation and Pages delivery support POS-007. Map later saving and data recovery work to POS-008 and POS-009 as applicable. POS-010 covers review of the combined first functional workflow. Checklist identifiers such as `ENV-01.1`, `M1-01.1`, `BE-01.1` and `PAGE-01.1` are local to this document. Preserve them in later updates and use existing POS IDs for cross-references. [Existing outcome details](TASKS-AND-IMPROVEMENTS.md#entry-details-and-evidence).

## 3. Completion and evidence rules

- Each authorized implementation task names one permitted file, the checklist steps in scope, acceptance criteria and checks. Dependencies that require other files are scoped separately.
- Codex reports implementation and verification evidence and suggests exact completion marks. ChatGPT reviews the evidence. The owner decides acceptance and authorizes exact tracking changes.
- A checked item records owner-accepted completion of that specific step, supported by an evidence reference. Passing checks, reporting completion, committing or publishing does not automatically check a box. Parent groups remain unchecked until the required substeps and the expected result are accepted.
- Changes to this checklist and changes to TASKS-AND-IMPROVEMENTS.md require separate authorized single-file tasks. Reconcile them in batches at meaningful boundaries. The main tracker references detailed checklist evidence here and need not change after every application edit.
- Preserve accepted evidence and report findings that invalidate earlier conclusions. Environment acceptance alone does not complete M1. [Communication standard](../development/COMMUNICATION-STANDARD.md).

## 4. Development environment and local web preview

### ENV-01 — Inspect the environment

**Expected result.** Development and verification capabilities are known.

- [ ] Accept the ENV-01 result.
  - [ ] ENV-01.1 Identify the development environment, operating system and available runtimes.
  - [ ] ENV-01.2 Identify an available browser and its version.
  - [ ] ENV-01.3 Inspect existing ports, processes and applicable instructions.
  - [ ] ENV-01.4 Record available tools without installing anything.
  - [ ] ENV-01.5 Identify missing capabilities that actually block preview.

### ENV-02 — Define preview

**Expected result.** The preview arrangement specifies how to serve and reach the frontend at the intended visibility.

- [ ] Accept the ENV-02 result.
  - [ ] ENV-02.1 Select an existing HTTP-serving command within the authorized scope.
  - [ ] ENV-02.2 Define the served directory, port and browser URL.
  - [ ] ENV-02.3 Distinguish the server bind address from the browser-accessible URL.
  - [ ] ENV-02.4 Identify port forwarding and visibility if development is remote.
  - [ ] ENV-02.5 Limit exposure to the intended audience.
  - [ ] ENV-02.6 Identify command side effects before execution authorization.

### ENV-03 — Run and inspect

**Expected result.** The frontend preview is reproducible over HTTP in the named environment.

- [ ] Accept the ENV-03 result.
  - [ ] ENV-03.1 Start the preview with the authorized command.
  - [ ] ENV-03.2 Open the application over HTTP.
  - [ ] ENV-03.3 Verify the entry path and relative resources.
  - [ ] ENV-03.4 Inspect refresh behavior, console errors and network failures.
  - [ ] ENV-03.5 Inspect the available layouts at desktop and narrow widths.
  - [ ] ENV-03.6 Verify stopping and restarting the server.
  - [ ] ENV-03.7 Record the command, URL, environment and limitations.

### ENV-04 — Prepare later tooling only when needed

**Expected result.** Justified tooling changes have defined outputs, scoped configuration and a reproducible preview. This group is optional for a no-build M1.

- [ ] Accept the ENV-04 result when needed.
  - [ ] ENV-04.1 Decide whether later work requires build or test tooling.
  - [ ] ENV-04.2 Define commands and generated outputs before execution.
  - [ ] ENV-04.3 Plan `.gitignore` before commands create dependencies or build artifacts.
  - [ ] ENV-04.4 Author necessary manifests or configuration through separately scoped tasks.
  - [ ] ENV-04.5 Verify that the preview remains reproducible.

## 5. M1 frontend implementation

Recheck structural steps where newly connected interactions affect them. Demonstrate behavior in the running application after wiring it up. Structural implementation alone does not satisfy the behavior checks.

### Visual direction for M1

**Reference evidence.** Codex's earlier rendered Chrome inspection of the supplied mock at 1440 × 900 and 768 × 860 showed a vivid wallpaper behind a slim bar, a translucent dock and dark framed panels. At the narrow width, parts of the right rail and dock clipped. That inspection describes the reference. Verify the Personal OS implementation separately through the running checks below.

Carry the color, typography and surface treatment into the Workspace → Notes → Workspace journey using original styling. Keep the mock HTML, screenshots, embedded libraries and reference assets outside the repository. M1 excludes simulated browser chrome, widgets, command search, extra apps, profile or status controls without implemented behavior, minimizing, dragging, application-window resizing and general window management. Include only working controls.

### M1-01 — Browser entry point

**Expected result.** A valid page runs over HTTP.

- [ ] Accept the M1-01 result.
  - [ ] M1-01.1 Create `apps/web/index.html` and its necessary parent directories.
  - [ ] M1-01.2 Add the document type, language, character encoding, viewport, title, head and body.
  - [ ] M1-01.3 Add organized CSS and JavaScript sections.
  - [ ] M1-01.4 Add the visible application container.
  - [ ] M1-01.5 Load the page through the selected server.

### M1-02 — Visual foundations

**Expected result.** Shared styling is consistent across the rendered application.

- [ ] Accept the M1-02 result.
  - [ ] M1-02.1 Define shared variables for deep navy surfaces, near-white text, muted blue-gray secondary text, a warm yellow or amber Notes accent, borders, focus, spacing and radii.
  - [ ] M1-02.2 Use compact system sans-serif typography with a clear hierarchy for headings and secondary text and readable line heights.
  - [ ] M1-02.3 Establish consistent sizing rules.
  - [ ] M1-02.4 Define shared hover and pressed states for buttons and a clearly visible keyboard focus treatment.
  - [ ] M1-02.5 Check text and focus contrast over the wallpaper and verify usable control sizes. Provide a sufficiently opaque fallback for translucent surfaces.
  - [ ] M1-02.6 Evaluate the visual foundations in actual application components.

### M1-03 — Application structure

**Expected result.** Workspace and Notes share a stable outer structure.

- [ ] Accept the M1-03 result.
  - [ ] M1-03.1 Add a slim top bar that shows Personal OS identity and Workspace context. Include the working navigation and main content.
  - [ ] M1-03.2 Create distinct Workspace and Notes containers.
  - [ ] M1-03.3 Define the shared layout and scrolling. Keep the top bar and wallpaper present across views.
  - [ ] M1-03.4 Establish semantic headings and landmarks.

### M1-04 — Workspace home

**Expected result.** Workspace is a clear starting screen with Notes as its available application.

- [ ] Accept the M1-04 result.
  - [ ] M1-04.1 Add the Workspace heading and a compact, centered, translucent dock-like launcher tray.
  - [ ] M1-04.2 Place only the Notes launcher in the tray.
  - [ ] M1-04.3 Add only the explanatory text needed to use the screen.
  - [ ] M1-04.4 Use an original cobalt and indigo wallpaper with broad, soft violet and magenta accents. Leave open space around the single launcher.
  - [ ] M1-04.5 Check that the screen excludes invented activity, files, accounts and statistics.

### M1-05 — Notes launcher

**Expected result.** The Notes launcher is an accessible application entry point.

- [ ] Accept the M1-05 result.
  - [ ] M1-05.1 Use a native button with a visible Notes label and the warm Notes accent.
  - [ ] M1-05.2 Give the button an accessible name that identifies Notes.
  - [ ] M1-05.3 Apply the shared hover, pressed and visible focus treatments to the Notes launcher.
  - [ ] M1-05.4 Make the intended launcher area clickable.
  - [ ] M1-05.5 Verify keyboard reachability and activation after connecting launch behavior in M1-09.

### M1-06 — View switching

**Expected result.** Navigation consistently displays and focuses the intended view.

- [ ] Accept the M1-06 result.
  - [ ] M1-06.1 Establish the agreed initial Workspace state.
  - [ ] M1-06.2 Define Workspace and Notes view names.
  - [ ] M1-06.3 Implement one view-switching mechanism.
  - [ ] M1-06.4 Update view visibility, navigation indication and focus on each switch.
  - [ ] M1-06.5 Keep inactive view content out of the tab order in both directions.
  - [ ] M1-06.6 Handle repeated navigation without duplicate content or handlers.
  - [ ] M1-06.7 Keep navigation free of a general router or framework.

### M1-07 — Notes frame

**Expected result.** Notes has a recognizable application surface for the empty view.

- [ ] Accept the M1-07 result.
  - [ ] M1-07.1 Add a compact Notes header with a heading and a native Back to Workspace button.
  - [ ] M1-07.2 Define the future note-list and document regions.
  - [ ] M1-07.3 Establish desktop proportions.
  - [ ] M1-07.4 Provide the empty layout without editing behavior.
  - [ ] M1-07.5 Style Notes as a dark, rounded surface with a fine border, a divider below the header and a soft shadow.

### M1-08 — Empty state

**Expected result.** The Notes view clearly communicates its empty state and available actions.

- [ ] Accept the M1-08 result.
  - [ ] M1-08.1 Use an accurate empty-state message such as “No notes yet.”
  - [ ] M1-08.2 Add brief, accurate supporting text.
  - [ ] M1-08.3 Give the empty state generous spacing and clear alignment beneath the Notes header.
  - [ ] M1-08.4 Check that the content and layout convey the actual capabilities of the view.
  - [ ] M1-08.5 Omit nonfunctional creation, saving and export controls.
  - [ ] M1-08.6 Check readability at narrow width and increased zoom.

### M1-09 — Launch behavior

**Expected result.** Notes opens end to end from the Workspace launcher.

- [ ] Accept the M1-09 result.
  - [ ] M1-09.1 Connect the launcher to the view-switching mechanism.
  - [ ] M1-09.2 Show Notes and hide Workspace content on launch.
  - [ ] M1-09.3 Update any active navigation indication.
  - [ ] M1-09.4 Move focus to the Notes heading when Notes opens.
  - [ ] M1-09.5 Keep programmatic focus targets out of the normal tab order where appropriate.
  - [ ] M1-09.6 Verify equivalent pointer and keyboard activation.

### M1-10 — Return behavior

**Expected result.** Returning from Notes restores Workspace and launcher focus reliably.

- [ ] Accept the M1-10 result.
  - [ ] M1-10.1 Connect Back to Workspace to the view-switching mechanism.
  - [ ] M1-10.2 Restore Workspace and clear stale navigation indications.
  - [ ] M1-10.3 Restore focus to the Notes launcher.
  - [ ] M1-10.4 Reuse the existing content and handlers on return.
  - [ ] M1-10.5 Verify repeated open and return cycles.

### M1-11 — Keyboard behavior

**Expected result.** The complete Workspace and Notes journey works without a mouse.

- [ ] Accept the M1-11 result.
  - [ ] M1-11.1 Check forward and reverse tab order.
  - [ ] M1-11.2 Launch Notes with Enter and Space.
  - [ ] M1-11.3 Verify that keyboard launch focuses the Notes heading and that Back to Workspace restores focus to the launcher.
  - [ ] M1-11.4 Confirm hidden controls are unreachable by keyboard.
  - [ ] M1-11.5 Remove unnecessary custom keyboard handling and positive `tabindex` values.
  - [ ] M1-11.6 Check visible focus across surfaces.

### M1-12 — Responsive behavior

**Expected result.** Both views remain usable at the selected desktop and narrow sizes.

- [ ] Accept the M1-12 result.
  - [ ] M1-12.1 Inspect both selected verification widths.
  - [ ] M1-12.2 Adapt the top bar and launcher tray to the available width with consistent page gutters.
  - [ ] M1-12.3 Fit the Notes surface and its regions to the available width within those gutters.
  - [ ] M1-12.4 Prevent the bar, tray and Notes surface from clipping or overlapping, and avoid unnecessary horizontal scrolling.
  - [ ] M1-12.5 Keep both views and Back to Workspace reachable through appropriate vertical scrolling at reduced heights.
  - [ ] M1-12.6 Resize while each view is open.

### M1-13 — Accessibility and interaction finish

**Expected result.** Navigation and content are understandable and accessible in the verified conditions.

- [ ] Accept the M1-13 result.
  - [ ] M1-13.1 Check headings, landmarks, control names and treatment of decorative graphics.
  - [ ] M1-13.2 Check contrast and increased zoom.
  - [ ] M1-13.3 Verify essential actions are available without hover.
  - [ ] M1-13.4 Respect reduced-motion preferences if transitions exist.
  - [ ] M1-13.5 Check focus and scrolling during navigation.

### M1-14 — Robustness and organization

**Expected result.** Repeated use gives consistent behavior, and the single file is easy to inspect.

- [ ] Accept the M1-14 result.
  - [ ] M1-14.1 Verify the agreed initial state after reload.
  - [ ] M1-14.2 Repeat navigation and resizing.
  - [ ] M1-14.3 Inspect the browser console for errors.
  - [ ] M1-14.4 Confirm handlers register once.
  - [ ] M1-14.5 Remove unused state, duplicate styles and dead code.
  - [ ] M1-14.6 Clearly organize foundations, Workspace, Notes, responsive styles, HTML and navigation logic.
  - [ ] M1-14.7 Confirm the first frontend checkpoint has no required external resources. During integration, verify that network requests match the agreed API scope.

### M1-15 — Final running-result pass

**Expected result.** The running first M1 frontend checkpoint is ready for owner inspection.

- [ ] Accept the M1-15 result.
  - [ ] M1-15.1 Start from a fresh load.
  - [ ] M1-15.2 Complete the pointer and keyboard-only journeys.
  - [ ] M1-15.3 Repeat both journeys at both verification widths.
  - [ ] M1-15.4 At both verification widths, inspect the wallpaper, palette, typography, bar, tray, Notes framing and empty-state spacing and alignment. Verify contrast with the opaque fallback, visible focus and layout fit through both journeys.
  - [ ] M1-15.5 Correct issues within the authorized file and task scope.
  - [ ] M1-15.6 Repeat checks affected by corrections.
  - [ ] M1-15.7 Record the environment, serving method, viewport sizes, results and limitations.

## 6. Backend development and integration

Apply the persistence checks below to the chosen workflow, including browser-only storage. For an authorized workflow that requires a service, use these outcomes in the relevant backend checks, including BE-05.4 and BE-06.2 through BE-06.3.

- For saving under POS-008, verify that a failed save preserves both the draft and the prior committed data. Verify that competing writes follow the selected policy and that retry saves the intended version and reports success. After the defined restart, reopen the saved data and verify that it matches the last successful save.
- For backup and restore under POS-009, use synthetic data. Verify that a backup and restore round trip preserves record identities and text. Test invalid input and interrupted restoration separately. In each case, verify that applicable existing data remains intact and that no partial import is applied.

The storage approach, restart procedure, competing-write policy and treatment of existing records and unsaved drafts during restoration remain open until chosen for the applicable workflow.

Use BE-01 through BE-04 to define and implement the synthetic read-only Notes API in separately authorized tasks. The local preview serves frontend files, and the API runs separately. Connect them after the frontend checkpoint and the API contract are ready. Gather local integration evidence in BE-05 and BE-06 before live Pages verification. Use BE-07 for the separate HTTPS host. Apply storage and real-data recovery checks only to later workflows that need them.

### BE-01 — Define the first responsibility

**Expected result.** An existing outcome has a bounded service responsibility and identified failure and trust boundaries.

- [ ] Accept the BE-01 result.
  - [ ] BE-01.1 Scope the M1 API to returning a synthetic empty Notes collection. Identify the workflow that needs the service for later slices.
  - [ ] BE-01.2 Distinguish browser persistence from owner-hosted services.
  - [ ] BE-01.3 Define the smallest server responsibility and its exclusions.
  - [ ] BE-01.4 Identify data ownership, trusted boundaries and relevant failure cases.
  - [ ] BE-01.5 Map the responsibility to existing POS outcomes.

### BE-02 — Prepare the backend environment

**Expected result.** Startup, verification, generated outputs and secret handling are defined.

- [ ] Accept the BE-02 result.
  - [ ] BE-02.1 Select a runtime and verification approach when authorized.
  - [ ] BE-02.2 Define the entry point, configuration and startup.
  - [ ] BE-02.3 Define permissions for dependencies and generated outputs.
  - [ ] BE-02.4 Define environment variables and secret handling.
  - [ ] BE-02.5 Keep private data and credentials outside frontend assets.

### BE-03 — Define contracts

**Expected result.** The workflow has explicit contracts and an implementable single-file task order.

- [ ] Accept the BE-03 result.
  - [ ] BE-03.1 Define records and stable identities when the workflow needs them.
  - [ ] BE-03.2 Define the required operations and request and response formats, including the agreed read-only Notes operation for M1.
  - [ ] BE-03.3 Define validation, errors and compatibility. Specify how the frontend recognizes a valid empty response and detects an invalid response.
  - [ ] BE-03.4 Define save acknowledgment and behavior for stale or competing writes where relevant.
  - [ ] BE-03.5 Identify the concrete single-file implementation order.

### BE-04 — Implement behavior

**Expected result.** The M1 read-only API returns the agreed synthetic empty collection and handles unsupported requests. Apply storage, input validation and access controls as required by the selected workflow.

- [ ] Accept the BE-04 result.
  - [ ] BE-04.1 Implement the required server operations. Verify that the M1 read operation returns the agreed synthetic empty collection.
  - [ ] BE-04.2 Validate input.
  - [ ] BE-04.3 Connect the selected storage for later workflows that require it.
  - [ ] BE-04.4 Enforce access restrictions at trusted boundaries.
  - [ ] BE-04.5 Return accurate success and failure results.
  - [ ] BE-04.6 Separate system behavior from transport and presentation.

### BE-05 — Integrate the frontend

**Expected result.** The frontend uses the API through focused interfaces and shows accurate loading, empty and error states with usable return navigation.

- [ ] Accept the BE-05 result.
  - [ ] BE-05.1 Configure the backend address without exposing secrets.
  - [ ] BE-05.2 Connect the Notes request to the agreed local API through a focused interface. Connect additional operations as their workflows are defined.
  - [ ] BE-05.3 Show loading while the request is pending and show the empty Notes state only after validating a successful empty response.
  - [ ] BE-05.4 Preserve drafts during interrupted or failed operations in later workflows with editing.
  - [ ] BE-05.5 Show an accurate error when the API is unavailable or returns an invalid response. Keep return navigation usable and support the agreed way to retry.
  - [ ] BE-05.6 Verify cross-origin behavior if applicable.

### BE-06 — Verify reliability

**Expected result.** End-to-end evidence covers the supported workflow and its applicable failure and access cases.

- [ ] Accept the BE-06 result.
  - [ ] BE-06.1 Check valid and invalid requests and applicable access restrictions. Locally delay a valid empty response and verify the transition from loading to the confirmed empty state.
  - [ ] BE-06.2 Test an unavailable API and an invalid response separately. Verify the error state and usable return navigation in both cases. Exercise storage failures when the workflow uses storage.
  - [ ] BE-06.3 Restore a valid API response and verify that a retry reaches the confirmed empty state. Apply restart, preservation, write retry and competing-write checks to later workflows where required.
  - [ ] BE-06.4 Check logs and errors for secret exposure.
  - [ ] BE-06.5 Inspect the complete frontend and backend workflow.

### BE-07 — Prepare backend hosting

**Expected result.** The M1 API is reachable over HTTPS on a separate host with verified access and exposure. Later real-data workflows need demonstrated repeatable operation and data recovery.

- [ ] Accept the BE-07 result when backend hosting is required.
  - [ ] BE-07.1 Select the host when the workflow and its operating requirements are defined and selection is authorized.
  - [ ] BE-07.2 Define installation, configuration and startup.
  - [ ] BE-07.3 Define update and operational recovery procedures. Include data backup and restoration for later workflows that require them.
  - [ ] BE-07.4 Verify access arrangements, including HTTPS and approved exposure for the hosted M1 API.
  - [ ] BE-07.5 Demonstrate recovery before relying on real data.

## 7. GitHub Pages preparation and publication

Pages hosts the static frontend. For M1, the browser must reach the separately hosted HTTPS API from the live Pages origin. Use GitHub Actions for the agreed checks and frontend artifact preparation. Publication requires an approved scope, an inspected artifact and authorization covering the delivery effects. [Git workflow and standing publication authorization](../development/GIT-WORKFLOW.md#standing-publication-authorization).

Complete PAGE-03.5 before building or verifying the artifact. Identify any required build inputs, commands and outputs. Verify the hosted HTTPS endpoint and its approved exposure before preparing the final M1 artifact with the intended API connection. Prepare the required verification and delivery configuration through separate single-file tasks. Inspect the artifact before applying any configuration that would publish it. Before publication, complete PAGE-06.1 and PAGE-06.2 by defining how to correct or withdraw the preview and confirming that user data stays separate.

Immediately before the publication trigger in PAGE-05.1, verify the actual artifact, intended audience, permitted backend connections and data exposure, and explicit authorization for that trigger. Apply this check to any action that deploys the site, including a push or configuration change. Perform PAGE-05.2 through PAGE-05.7 after deployment. Run the recovery exercise in PAGE-06.3 only when separately authorized.

### PAGE-01 — Define preview scope

**Expected result.** The preview has an agreed purpose, timing, data scope and accurately stated capabilities.

- [ ] Accept the PAGE-01 result.
  - [ ] PAGE-01.1 Choose preview timing and the capabilities to demonstrate.
  - [ ] PAGE-01.2 Define non-sensitive or synthetic preview content.
  - [ ] PAGE-01.3 Describe M1 as a synthetic, read-only preview. For later previews, label available persistence and recovery accurately, including draft-loss limits if applicable.
  - [ ] PAGE-01.4 Include a separately hosted HTTPS API in the M1 preview scope. Decide whether later previews need a backend as their scope is defined.

### PAGE-02 — Select publication arrangement

**Expected result.** The publication source, deployment trigger and permitted effects are explicit.

- [ ] Accept the PAGE-02 result.
  - [ ] PAGE-02.1 Inspect existing Pages settings and automation.
  - [ ] PAGE-02.2 Select the source, deployment method and trigger when authorized.
  - [ ] PAGE-02.3 Define how a repository push relates to deployment.
  - [ ] PAGE-02.4 Obtain explicit authorization covering configuration and publication effects.
  - [ ] PAGE-02.5 Reassess applicable standing-publication conditions if the arrangement affects them.

### PAGE-03 — Prepare the artifact

**Expected result.** The intended frontend artifact serves correctly at its project path and contains only approved content.

- [ ] Accept the PAGE-03 result.
  - [ ] PAGE-03.1 Establish serving at the intended Pages project path.
  - [ ] PAGE-03.2 Account for `apps/web/index.html` as the proposed frontend source.
  - [ ] PAGE-03.3 Check relative assets, navigation and refresh.
  - [ ] PAGE-03.4 Exclude secrets, private records and unintended files.
  - [ ] PAGE-03.5 Define any necessary build commands and outputs before execution.

### PAGE-04 — Implement delivery configuration

**Expected result.** Agreed GitHub Actions checks pass and produce an inspectable frontend artifact tied to its source revision. The selected delivery arrangement has verified permissions and artifact scope.

- [ ] Accept the PAGE-04 result.
  - [ ] PAGE-04.1 Author GitHub Actions checks, frontend artifact preparation and any delivery configuration through separately scoped single-file tasks.
  - [ ] PAGE-04.2 Record the passing Actions run and inspect the frontend artifact for the intended source revision. Verify artifact and publication permissions.
  - [ ] PAGE-04.3 Inspect which files and audiences the deployment includes.
  - [ ] PAGE-04.4 Limit configuration to what the selected arrangement requires.

### PAGE-05 — Publish and inspect

**Expected result.** The authorized preview runs at the verified live URL and deployed revision, with evidence for its claimed capabilities.

- [ ] Accept the PAGE-05 result.
  - [ ] PAGE-05.1 Execute the authorized deployment.
  - [ ] PAGE-05.2 Verify the live URL and deployed revision.
  - [ ] PAGE-05.3 Check launch, navigation, refresh and relative assets in the live preview.
  - [ ] PAGE-05.4 Inspect console output, layouts and keyboard behavior.
  - [ ] PAGE-05.5 Investigate origin and storage implications when a later preview claims persistence.
  - [ ] PAGE-05.6 From the live Pages site, verify the browser reaches the separately hosted HTTPS API and displays the empty Notes state after a valid response.
  - [ ] PAGE-05.7 Record separate evidence for repository push, deployment and running browser behavior.

### PAGE-06 — Define recovery

**Expected result.** The owner has a verified way to correct or withdraw the preview while keeping user data separate.

- [ ] Accept the PAGE-06 result.
  - [ ] PAGE-06.1 Identify correction or withdrawal procedures.
  - [ ] PAGE-06.2 Keep user data separate from software deployment.
  - [ ] PAGE-06.3 Verify recovery under applicable authorization.

## 8. Workstream acceptance summaries

Complete M1 delivery requires owner acceptance of the first frontend checkpoint, the local frontend and API integration, the passing Actions checks and inspected artifact, and the live Pages journey connected to its HTTPS API. Review each result with its own evidence, including the reproducible local preview.

### Local preview readiness

- [ ] Owner accepts a reproducible HTTP preview in the named environment, with the command, served directory, port, URL and visibility recorded. Evidence covers entry and relative resources, refresh, console and network checks, desktop and narrow inspection, and server stop and restart. Apply ENV-04 only if the chosen work requires it.

### First M1 frontend checkpoint

- [ ] Owner accepts the running journey. Personal OS opens to Workspace. The Notes launcher opens an accurate empty view from both pointer and keyboard. Return restores Workspace and launcher focus, and hidden controls stay out of the tab order. Evidence covers repeated navigation, desktop and narrow layouts, increased zoom, visible focus, console and network checks, preservation of existing work, and the owner's acceptance of this scope.

### Local frontend and API integration

- [ ] Owner accepts the local integrated M1 journey at the agreed desktop and narrow widths. Evidence covers pointer and keyboard operation, focus and return navigation, loading to a valid empty response, unavailable API and invalid responses, and successful retry. For later workflows, verify applicable contracts, access restrictions, storage, preservation through failures, restart, competing writes and real-data recovery.

### GitHub Actions and Pages delivery

- [ ] Owner accepts the passing Actions checks, inspected frontend artifact, and authorized live Pages delivery at its verified URL and deployed revision. Evidence covers preview scope and exposure, the live Workspace and Notes journey, layouts and keyboard behavior, the browser connection to the separately hosted HTTPS API, and the applicable correction or withdrawal procedure.

## 9. Evidence and owner-acceptance references

- With a completion mark, reference the checklist ID or workstream summary, the report or working revision, the executed checks and relevant environment and limitations, and the owner's exact acceptance reference. Reuse a report reference across related steps where its scope supports each one.
- Retain the evidence label supported by the record. Distinguish proposed work, implemented behavior, tested results, attributed reports, assumptions and owner acceptance. For a Pages preview, identify the deployed revision and URL separately from repository publication evidence. [Evidence language](../development/COMMUNICATION-STANDARD.md#evidence-language).
- At reconciliation, reference the accepted checklist IDs and evidence from the applicable POS outcome. Review the evidence and obtain authorization for the exact single-file tracking edits. [Tracker update rules](../development/COMMUNICATION-STANDARD.md#task-progress-and-suggested-tracker-updates).
