# Changelog

All notable changes to the Handoff VSCode extension will be documented here.

## [0.20.0] — 2026-12-30

### Added

- Home shows progress, effort and budget first, then today's tasks and the daily closing next to each other. Long lists keep to a maximum height and scroll inside their block, so Home stays short in a large project. The columns follow the width of Home, also next to the Inspector
- Home: milestones that are open come first, by urgency; finished ones are behind a button. Completion is now the share of finished tasks, with the hours used next to it. The effort donut is smaller, and finished milestones share one part of its ring
- The Inspector is there only while something is selected, so every view has the whole width until you open a task or another item. What you clicked stays in its place
- Home: today's tasks are sorted by what is under way, then by due date. While you press buttons there, the rows stay where they are, so a second click at the same place never changes another task
- Roadmap: a whole plan can be shown in the Gantt chart, and the plan filter of the Gantt chart includes the tasks linked to the items of a plan
- Project settings: finished milestones are behind a button, like on Home. The label list in Metrics scrolls and says how many labels there are
- A task shows the task it was found with, and a session shows the plan, items and track it works on
- Review Board: items with the English labels of handoff-mcp 0.53.0 (`Confirmed`, `Memo:`) can be read and answered

### Changed

- With handoff-mcp 0.52.0 or later, the status of a task is changed through it, so its checks apply (for example an estimate before a task goes to review or done) and what it refuses is shown with the reason. Without it, or with an older version, the extension writes the file as before
- Forked and merged sessions end up as the ones handoff-mcp makes. A merge is refused when a session was changed meanwhile

### Fixed

- Review Board: an answer and an item handoff-mcp adds at the same moment no longer overwrite each other (needs handoff-mcp 0.52.0 or later)
- Review Board: what you press right after each other on one item is all kept. The second change used to be refused as made elsewhere
- Review Board: only the list scrolls, not the page around it as well
- Roadmap: many tasks off the roadmap scroll in a box of their own, and no longer push the plans out of view
- A list in brackets within a title or a note, such as `[ - ]` or `[ 1,  2 ]`, no longer keeps a task from being saved or gets changed
- `Handoff: Set Display Order` takes whole numbers only. With another number, handoff-mcp could not read the tasks of the project
- Home narrowed to a project or an assignee keeps the dates and colors of the milestones

## [0.19.0] — 2026-12-30

### Added

The Roadmap needs handoff-mcp 0.52.0 or later.

- Roadmap by plan: each plan with its progress and items, and for the plan you select the work that comes next, why the rest waits, and a request you can copy to have an AI session go on with it
- Roadmap: open tasks that are on no plan are listed. Put one on a plan item, or keep it off the roadmap, from there. When you create a task that lands on no plan, you can put it on one right away
- Roadmap: how a plan is worked on (when found bugs are fixed, how often you approve, and so on) is shown in words with where each value comes from, and can be changed. Changes that take a decision out of your hands ask first
- Roadmap: found bugs and improvements that wait for triage, and whether your approval covers the plan
- Review Board: a decision the work goes on with says so until you answer, and the recommended choice is marked
- A task that waits for its branch to be merged is no longer marked as done without asking
- handoff-mcp installed with `npm install -g handoff-mcp-server` is found without setting `handoff.mcp.path`

### Fixed

- Review Board: a tick on a nested choice, or on one that starts with `*`, `+` or a number, counts as an answer and is kept in the decision record when you resolve the item, as in handoff-mcp 0.52.0. The item no longer says that such a tick does not count
- macOS and Windows: a project folder that is moved into the workspace is listed without a refresh

### Removed

- The time tracker: the automatic timing of tasks in progress, its buttons and status bar item, the four timer commands and the `handoff.timeTracker.*` settings. Hours are still shown, and logged by hand or by handoff-mcp. With it goes the notice that another worktree manages the timer
- At the first start, timer files that an older version left in `.handoff/timer/` are removed, because handoff-mcp would add their old running time to a task. Time the old version had not recorded yet is named in the Handoff output channel, not added. If a project's `config.toml` sets `timer_provider = "vscode"`, remove that line: handoff-mcp would wait for a timer that no longer exists

## [0.18.5] — 2026-12-29

### Fixed

- Review Board: the extension reads and writes the board by the same rules as handoff-mcp. A choice you tick is enough to answer a decision, a memo keeps its lines (also below `メモ:` and after a full-width colon), a heading inside a code block no longer splits an item, and resolving the last item keeps what follows it. A memo or a decision that would damage the board is refused with the reason, and the text you typed stays in the editor
- Review Board: ticking a choice changes the line you clicked, also with nested lists, code blocks, `*`, `+` and numbered lists. If you tick a choice that is not counted as an answer, the item says so and asks you to write it in the memo as well
- Review Board: resolving an item records the choices, the memo and the item's attributes, as handoff-mcp does. Resolving an answered decision or a provisional item asks first: keep the answer only (the default, adds your text to the memo and leaves the item for the AI session), resolve anyway, or go back
- Review Board: images are looked up from `.handoff/`, then from the project folder, so paths such as `../design/a.png` are shown, also in a git worktree whose `.handoff` is a link. The tooltip of an image that is not found names the places that were checked. Files outside the project are neither read nor written
- VRT comparison opened from the Review Board: the first golden image can be approved, and approval is disabled when the path of the actual image matches two different files
- Task detail: the last plan item of a task can be unlinked, and linking or unlinking a requirement no longer changes the plan items (or the other way round). Notices of handoff-mcp about links it kept are shown
- Items of plan documents are no longer counted as requirements in the summary, the coverage figures and the requirements view, and they no longer block a task's readiness
- Roadmap: tasks that wait for a review are counted next to the finished ones ("0/4 (4 in review)"), so an item that is "Implemented" no longer looks as if nothing had been done
- Review Board: if a memo changes elsewhere while you are typing, the newer memo is shown before your text can replace it. A memo that starts with a code fence or contains a `# ` heading is refused, because the board could not give it back
- Requirements view: the table, the list and the P0 count cover the active project only. A task opened by its ID alone shows its spec coverage, a document linked through several items is listed once, and check items no longer lower a task's coverage
- macOS: documents can be saved again when the installed handoff-mcp cannot be run on this machine
- A document with a very long, specially crafted heading (for example thousands of unclosed `<!--` or `[[`) no longer freezes the extension for seconds
- A `config.toml` saved with a UTF-8 byte order mark is read instead of being treated as empty

### Removed

- The worktrees card on Home (agents, claimed tasks, progress and merge status per git worktree), the worktree mark of a session and the command `Handoff: Filter by Worktree`. Claiming and releasing tasks, the lock shown on a task, and the timer's protection against counting twice work as before

### Security

- Updated markdown-it, smol-toml, DOMPurify and es-toolkit to versions without known vulnerabilities

## [0.18.4] — 2026-12-24

### Fixed

- Timer: idle time is no longer added to a task's actual hours, also when you stop the timer after a break or reload the window. Time since your last activity counts only if you continue before the idle timeout (`handoff.timeTracker.idleTimeoutMinutes`)
- Timer: hours that could not be saved are kept and recorded later, also after a window reload. If their task cannot be found, the task ID and minutes appear in the Handoff output channel
- Timer: requests from handoff-mcp are picked up even if VS Code reports no file change. A request whose project or task is not loaded yet is kept for up to 5 minutes, then discarded with the reason in the Handoff output channel. While another window holds the timer, requests are left to that window
- Timer: time saved by v0.18.2 or earlier that names no project is no longer added to a task that happens to have the same ID. The task ID and minutes appear in the Handoff output channel instead
- Creating a task while handoff-mcp creates one no longer gives both the same ID (requires handoff-mcp v0.51.2 or later; with an older version, or without handoff-mcp, tasks are created as before). If handoff-mcp does not confirm the new task, a message asks you to check the task list before creating it again
- Verification matrix: sections are numbered as handoff-mcp numbers them (the text before the first heading is always section 0), so a matrix made in the extension no longer gets duplicate items or records on the wrong section when handoff-mcp syncs it. Existing matrices with the old numbers are shown correctly at once and repaired in the file the next time you change them. If the numbers cannot be matched to the headings for certain, the matrix is left unchanged and a warning tells you how to correct it
- A change that could not be saved is now reported once, with the reason, instead of twice
- After a change made while the project data is being read, the views no longer continue with the old data
- A project that is deleted while VS Code is running disappears from the views without `Handoff: Refresh`. On Linux, a project created several directories deep at once is picked up as well
- When two projects have a task with the same ID: an agent card on Home opens the task of the agent's own project, hiding a Gantt row no longer hides the row of the other project, and a task detail never shows the other project's checklist
- Roadmap: items of a plan document that handoff-mcp cannot read are shown if the extension can read them. If it cannot either, the Roadmap names the document and the reason
- Requirements dashboard: linked tasks show their titles instead of only their IDs
- Create Task for Requirement creates the task in the project of the requirement's document, even if another project is active
- Set dev_stage says why nothing was changed when the document no longer exists
- Check and Repair dev_stage counts what remains after a repair in the same way as the check does
- Timer: work done after the system clock was set back is recorded, and a window no longer overwrites the timer state of another window or of handoff-mcp
- Undo / Redo: a late reply to one no longer hides that the other was refused
- Temporary files that a killed process left among the documents are removed after an hour, the next time a document is saved
- The trace tree is updated when only the titles in the report have changed
- Edit Section (Documents tree) puts the cursor on the heading of the section: it used to stop too far up, by the length of the front matter. "Edit in source" finds the right line even while another program is writing the document

## [0.18.3] — 2026-12-23

### Added

- Command `Handoff: Check and Repair dev_stage`: lists the requirements of the active project whose dev_stage does not match the states of their tasks, and repairs them after you confirm (requires handoff-mcp v0.51.2 or later)
- Every control that sets a dev_stage by hand marks the choices that task states will overwrite

### Fixed

- Changing a task's status in the extension now updates the dev_stage of the requirements linked to it, as handoff-mcp does — from the status menu, the Kanban board, quick actions, the timer, claim / release, and Undo / Redo. Requires handoff-mcp v0.51.2 or later; with an older version, or without handoff-mcp, the status is saved as before and a notice says that the dev_stage was not updated
- Changes to documents (checks, dev_stage, references, links, metadata) no longer overwrite what handoff-mcp writes to the same document at the same time. This uses the documents lock of handoff-mcp v0.51.2 or later; with an older version, or without handoff-mcp, the extension detects that the document has changed and applies your change to the new content. A change that cannot be saved is reported with the reason
- Undo / Redo: a step that could not be saved stays in the history and shows the reason, so you can try it again or remove it
- When two projects have a task with the same ID, changing or opening one of them no longer affects the other. This covers the task tree menu, Home, Board, Table, Team, Gantt, the Inspector, and Undo / Redo, also after you switch the active project
- Timers record their hours on the project and task where they were started, also after you switch the active project: tasks with the same ID in two projects are timed and shown separately. A running timer is brought back after a window reload or restart, without counting the time VS Code was closed
- Set dev_stage in the Requirements Explorer writes to the project the requirement belongs to, even if another project becomes active while the list is open
- Tasks reopened with handoff-mcp v0.51.1 or earlier are no longer shown with their old completion date, and their age counts up to today
- Completing a reopened task records the current time instead of keeping the earlier completion date
- An open Inspector shows the new content when the trace report is generated again, including related items and run history, without selecting the item again
- Linux: projects, documents, reports and timer requests in a `.handoff` directory created while VS Code is running are picked up without `Handoff: Refresh`
- Saving a change no longer reads the project data a second time
- Generating a report no longer stops after 15 seconds on a busy machine

## [0.18.2] — 2026-12-13

### Fixed

- Gantt chart: parent/child aggregation now follows actual directory nesting instead of id dot-notation — a task created under a parent via `parent_id` (handoff-mcp) no longer needs a dotted id (e.g. `t24.1`) to roll up into its parent's bar. Fixes task hierarchies that were created with non-dot-convention ids (e.g. `api` nested under `backend`) silently disappearing from Gantt aggregation.

## [0.18.1] — 2026-12-06

### Fixed

- Review Board: toggling a decision item's checkbox no longer destroys its `item_type`/`priority`/`assignee`/`date` attributes when a blank line separates the heading from the attribute block — previously this made the item unrecognizable as a decision type after the first toggle, so subsequent toggles stopped working
- Review Board: checkboxes stay interactive after the body re-renders (stabilized the body-rendering effect so it doesn't needlessly reset them to disabled)

## [0.18.0] — 2026-12-05

### Improved

- Review Board: full Markdown rendering — checkboxes (`- [ ]` / `- [x]`), fenced code blocks with syntax highlighting (highlight.js), headings, lists, blockquotes, tables, horizontal rules, inline code, bold, italic, and links now render properly in body and memo fields (previously only bold and links were supported)
- Review Board: smart body expand/collapse — short bodies (≤ 10 source lines) show in full without a toggle; long bodies collapse with a "show more" button (replaces the previous `<details>` wrapper)
- Review Board: memo Markdown rendering — the memo display mode now renders Markdown; input remains plain text
- Review Board: single newlines preserved as `<br>` via dedicated breaks-mode engine (restores the pre-0.17 behavior lost in the markdown-it migration)
- Review Board: `.review-md` scoped styles for card-width overflow (tables and code blocks scroll horizontally)
- Decisions tab: full Markdown rendering (same engine as Review Board body)
- Shared markdown-it engine: external links now open in a new tab with `target="_blank"` and `rel="noopener noreferrer"` (applies to Review Board and Document Viewer)
- Shared markdown-it engine: `markdown-it-checkbox` plugin (MIT) adds read-only task-list checkboxes with a guard against false matches in prose text

## [0.17.0] — 2026-11-29

### Added

- Roadmap View: MCP-sourced roadmap data via `handoff-mcp metrics` (~0.3 s) — replaces direct `.handoff/docs/` parsing for milestone fallback, enriches plan_subitems with `item_progress` and `depends_on`; falls back to file-based when MCP binary is unavailable
- Roadmap View: migration prompt banner in milestone-fallback mode — guides users to create a plan document for richer roadmap tracking; click action shows an informational message
- Roadmap View: `depends_on` labels on milestones — each milestone shows the milestones it depends on (← depends on: v0.3) sourced from MCP data
- Roadmap View: milestone fallback when no plan document exists — projects with milestones but no plan document now show a roadmap of milestones with task-level progress

## [0.16.1] — 2026-11-19

### Fixed

- Roadmap View: milestone progress now includes descendant tasks — a plan SubItem linking only a parent task (e.g. `t-verify`) automatically counts its children and grandchildren, matching the Metrics/Project Settings tab

## [0.16.0] — 2026-11-18

### Added

- **Review Board** — Structured review panel for browsing check items, memos, and watchers from handoff-mcp review sessions. Status/category/watcher filters, image compare with side-by-side/overlay/diff display modes, inline editing, MCP-driven resolve and decision recording, content-hash change detection, and pending-badge indicators.
- **PDF & Report Export** — Export documents, reports, or full project bundles to PDF via Typst or WeasyPrint. Template picker for branded output; chart images embedded in report sections.
- **Chart Image Export** — Export dashboard, Gantt, Kanban board, and metrics charts as PNG via MCP file-channel. SVG legends with series labels and Y-axis labels on all chart types. View-specific dispatch and filter application.
- **VRT (Visual Regression Testing)** — Three-pane golden/actual/diff image compare with approval gate. VRT verdict badges on requirements and campaigns. Inline thumbnails in Requirements Explorer.
- **HTML Mock Preview** — Preview GUI mock HTML files directly from document sections.
- **Roadmap View** — Visual phase-progress timeline with completion status and date ranges.
- **Test Spec Panel** — View test specifications with method, environment, preconditions, and steps.
- **Requirements Explorer** — `goToVerifies` navigation, layer filter dropdown, test-item icon.
- Mermaid rendering in documents via configurable external command
- Cross-layer trace navigation between requirement layers

### Improved

- Home section: removed Mermaid chart (replaced by chart image export); auto-panel creation for first open
- Chart legends: consistent SVG legends across all chart types with auto-positioned labels

## [0.15.0] — 2026-10-27

### Added

- **Milestone TreeView** — Dedicated Activity Bar panel listing all milestones with status, progress, date, and color; filter by status
- **Milestone commands** — `changeMilestoneStatus` and `filterMilestones` for quick management
- **Mock attribute display** — Requirements Explorer shows mock/golden icons
- **Gantt Chart milestones** — Milestone markers rendered as diamond shapes on the Gantt timeline

### Improved

- Requirement Mindmap: tree filter switched from dim to hide mode

### Fixed

- E2E test fixes for handoff-mcp v0.43.0 compatibility

## [0.14.1] — 2026-10-24

### Fixed

- Trace Table: requirements mode now shows all items when V-model mode is unavailable
- Requirement Mindmap: default layer changed to first non-brainstorm left layer
- Requirement Mindmap: added layer selector dropdown when multiple left layers exist

## [0.14.0] — 2026-10-18

### Added

- **Requirement Mindmap** — Interactive 2D tree visualization of V-model traceability data with SVG + Canvas dual backend, d3-hierarchy layout (tree / radial modes), 4-level LOD, viewport culling, expand/collapse, filter panel, context menu, keyboard navigation, Inspector integration, high-contrast theme support, and ARIA accessibility
- handoff-mcp CLI: trace tree action commands

### Fixed

- ErrorBoundary: host message listener moved outside boundary to survive React crashes
- Context menu: disabled states for items without documents or linked tasks
- Focus ring visibility improved

## [0.13.0] — 2026-10-15

### Added

- **5-Section Shell** — Rebuilt UI with header + 5 navigable sections (Home, Work, Specs, Plan, Sessions) and Inspector-centric navigation
- **Requirements Explorer** — TreeView with inline operations, grouping, and coverage filters
- **V-model Map** — Layer visualization with drill-down
- **Trace Matrix / Table** — N×M requirement–test traceability matrix
- **Coverage Trend Chart** — Track requirement coverage over time
- **Inspector** — Context-sensitive detail panel with selection model for tasks, documents, sessions, referrals, and requirements
- **Document Viewer** — Section outlines, verification state, SubItem UI, treemap, impact analysis
- **Suspect / Stale Display** — Suspect banners in editor and explorer
- **Diagnostics UI** — Health cards with WHY/HOW guidance
- **Diagram Rendering** — Inline SVG for `plantuml` / `aelm` code blocks
- **Create Task form** — Header **+ Task** button with requirement links
- **Document links** — Link/unlink documents from Inspector (undoable)
- **Verification Campaign UI** — Browse campaigns, record checks, attach evidence
- **Report Explorer** — Browse, manage, and approve reports with template editing
- **Metrics Snapshot Trend Charts** — Effort and velocity trends over time
- **Plan Document Explorer** — Browse plan documents with coverage indicators
- **Gantt Enhancements** — Plan filter, baseline comparison bars, suspect highlighting

### Changed

- UI rebuilt on V1 architecture
- TraceGraph replaced with table-centric trace matrix
- Removed deprecated settings and commands

### Fixed

- Timer double-counting, stale banner timer, React hooks warnings, render error reporting

## [0.12.0] — 2026-09-26

### Added

- **Requirements view** — A table-centric requirements view (works with handoff-mcp 0.36.0+): KPI summary (total / implemented / tested / verified / P0 not started), P0 alert banner, remaining-work summary, category progress, per-task coverage, and a sortable, filterable requirements table with an expandable detail panel (code and test references, linked tasks, jump to the document)
- **Requirements Explorer** — New sidebar tree grouped by category, priority or development stage, with "no tests" / "P0 only" / advanced filters and inline actions (set development stage, create a task for a requirement, open the requirement in its document, open code/test references, backfill stable IDs)
- **Verification matrix sub-items** — Requirement items in the document viewer with stable ID, priority and development stage; bulk check and bulk stage change; filter bar; linked-task badges
- **Coverage indicators** — Requirement coverage on Kanban cards, Gantt bars and the task detail's spec coverage section
- **Faster requirements loading** — Reads the requirement item list from handoff-mcp's `_requirements_summary.json` instead of opening every document

### Changed

- **Development stage badges** — Colour-coded by stage in the requirements table

### Fixed

- **Render errors** — Errors caught by the webview are now written to the "Handoff" output channel instead of being lost in the hidden webview console

## [0.11.0] — 2026-08-25

### Added

- **Multi-worktree overview** — When several AI agents work in separate git worktrees, the Dashboard shows active agents, claimed tasks with lease time, progress per worktree, merge status against `main` (merged / unmerged / conflict risk, with suggested merge order) and which session runs in which worktree
- **Worktree filter and session scope** — Filter the Task Explorer by worktree; sessions show their scope (primary / worktree / ephemeral); task locks and lease expiry are shown on tasks
- **Session-loop progress** — Progress of automated session loops is visible per worktree

## [0.10.2] — 2026-07-31

### Fixed

- **Malformed documents** — A document with broken YAML frontmatter is skipped and reported in the output channel instead of crashing the extension

## [0.10.1] — 2026-07-21

### Fixed

- **Stale views** — Data reloads when the panel or the task tree regains focus, so changes made by AI agents show up without a manual refresh

## [0.10.0] — 2026-07-19

### Added

- **Document graph** — Task nodes, shared-scope links, a verification-progress ring on each document, tooltips and an improved layout

### Changed

- **Document storage** — Documents are read from single Markdown files with YAML frontmatter (handoff-mcp's current format)

### Fixed

- **Gantt** — Drag dead zone, assignee filter reset, and the empty state of the workload heat gauge

## [0.9.0] — 2026-07-15

### Added

- **Document management** — Documents sidebar (grouped by type, with sections), a document viewer with rendered Markdown and section editing, cross-reference view in the bottom panel, and a document relationship graph

## [0.8.0] — 2026-07-08

### Added

- **Nested Workspace Support** — Recursive scan for `.handoff` directories across a workspace, with project grouping in the Task Explorer, project badges on task cards, and collision-safe task IDs across projects
- **Unified Project Filter** — A shared project selector now drives Dashboard, Gantt Chart, Metrics, Team Panel, and Session Timeline consistently, with selection persisted across reloads
- **Gantt Visibility Toggles** — Hide-completed toggle plus per-row hide/show with an individual restore popup, persisted in `config.toml`

### Changed

- **Projection Accuracy** — Done/skipped tasks now use `actual_hours` instead of `estimate_hours` in workload heat gauge, auto-scheduler leveling, and Team/Metrics panel stats, so future estimates aren't inflated by completed work

### Fixed

- **Project Selector Crash** — Switching projects while a Gantt assignee filter was active could blank the entire GUI. The root cause was a React rules-of-hooks violation (an early return before hooks in `GanttChart`); fixed by moving the empty-state guard into conditional JSX so hooks always run. Also added a root-level ErrorBoundary and defensive guards on `done_criteria`/`labels` access to contain future render crashes

## [0.7.0] — 2026-07-05

### Added

- **Multi-Session Support** — Session type extension with parent-child tree, fork/merge commands, session switching, and task session filter
- **Session Timeline** — SVG fork graph visualization (newest-first, git log style) with timeline filter
- **GUI Action Buttons** — Inline action buttons on task items (status, log time), session items (copy ID, fork, switch), and referral items (set status). Title bar buttons on Sessions and Referrals views
- **Session Status Grouping** — Sessions panel now groups by status (Active > Paused > Open > Closed) with collapsed Closed group, like the task explorer
- **Session Description** — Shows branch · commit · timeline info on each session row
- **Gantt Dependency Fixes** — Dependency clamping, group move undo, auto-schedule improvements
- **Dashboard Drill-Down** — Click KPI cards to filter, AI estimate multiplier dedup, metrics adjusted display
- **AI Estimate Multiplier** — Editable from settings and team panel
- **Effort Donut** — AI-adjusted display with overrun visualization
- **Session Loop v2** — Multi-agent workflow with parameterizable session-execute

### Fixed

- **Flaky Timer Test** — Increased timeout for flood test to prevent intermittent CI failure
- **Lint Environment** — Resolved WebView lint configuration issues
- **Auto-Schedule** — Fixed started_at handling and findSlot hang with cycle validation

## [0.6.0] — 2026-06-28

### Added

- **Timer Coordination** — MCP ⇄ VSCode bidirectional timer control via `.handoff/timer/` protocol. AI agents can now start, stop, pause, and resume the time tracker through handoff-mcp commands
- **MCP Activity-Aware Idle Detection** — Idle detection now considers MCP activity (timer requests from AI agents) alongside editor interactions. Idle time is excluded from elapsed tracking
- **Heartbeat & Authority** — VSCode publishes `authority.json` (owner + TTL) and `state.json` so the MCP server knows the extension is alive and can read current timer state
- **Request-Ack Protocol** — MCP writes command requests as JSON files; VSCode processes and deletes them (ack-by-deletion) with idempotency keys to prevent duplicate execution

### Fixed

- **Heartbeat Self-Feedback Loop** — Timer file watcher no longer watches `authority.json`, which the heartbeat loop writes every 10s. Previously this reset `lastActivityAt` and prevented idle detection from ever firing while a timer was tracking

## [0.5.2] — 2026-06-27

### Fixed

- Correct handoff-mcp link in empty-project welcome view

## [0.5.1] — 2026-06-26

### Changed

- Rename Marketplace displayName to 'Handoff MCP Dashboard'

## [0.5.0] — 2026-06-24

### Added

- **Dashboard** — Project overview with KPI cards, Kanban board, effort budget, daily closing, today's tasks, and recent activity feed
- **Gantt Chart** — Interactive timeline with drag-to-reschedule, milestone grouping, compare mode, progress line, and workload view
- **Metrics Panel** — Effort hours, velocity trends, session analytics, label/milestone breakdowns
- **Task Explorer** — Tree view with status icons, priority badges, milestone filtering, and context menu actions
- **Task Detail** — Done-criteria checklist, schedule, dependencies, time tracking
- **Time Tracker** — Start/stop timer with idle detection, linked to active task, persists across restarts
- **Session Browser** — Browse AI session history with summaries, decisions, blockers, and file pointers
- **Kanban Board** — Drag-and-drop status changes that write back to `.handoff/`
- **Effort Budget** — Configure total hours in `config.toml`, track burn rate on dashboard
- **Status Bar** — Task count and active timer display
- **i18n** — English and Japanese UI support
- **Auto-refresh** — File watcher on `.handoff/` with configurable interval
