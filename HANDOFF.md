# HANDOFF.md — Backlog Assistant

---

## 1. WHAT WE BUILT

### Files Created or Modified

| File | Description |
|------|-------------|
| `index.html` | The entire application — a single-file, self-contained Backlog Assistant and priority queue tool built with vis.js and PapaParse |
| `HANDOFF.md` | This file |

No other files were created. `sample-backlog.csv` was pre-existing sample data, not modified.

### What the App Does (high-level)

- Upload a Jira CSV export and visualize work items as a dependency graph
- Nodes are color-coded by issue type; arrows show blocking relationships
- Objectives act as group containers; their children cluster beneath them
- A **Priority Queue** panel ranks all non-Objective issues by how many items they transitively unblock, grouped by priority level
- A **Blocking View** modal shows a table of every blocker → blocked relationship
- Session state (positions, added/removed edges, rank overrides) persists via localStorage auto-save and manual Export/Import Work JSON

---

## 2. CURRENT STATE

### Working

- **CSV upload & graph rendering** — Jira CSV parsed; nodes rendered with type colors, priority chevron icons, tooltips
- **Priority icons** — Critical `^^^`, High `^^`, Medium `^`, Low `v` (upside-down caret); Objectives show no icon
- **Objective grouping** — Relates-linked items cluster under Objective nodes with dashed area overlay; drag-to-group and right-click un-relate
- **Collapse/Expand objectives** — toggle buttons on each Objective node; "Collapse All / Expand All" header button
- **Dependency editing** — Add Dependency mode, right-click to remove/reverse edges; Changes panel tracks all mutations
- **Priority Queue** — groups items by Critical/High/Medium/Low; ranks by transitive unblocks count; "Unblocks N items (X directly, Y through chain)" explanation; expand row for detail
- **Completed items excluded from blocking logic** — done/closed/cancelled items are not counted as blockers in the PQ blocked-by count or unblocks BFS
- **Closed items excluded at import** — issues with Done/Closed/Resolved/Released/Won't Do/Cancelled/Canceled status are filtered from `parsed.issues` immediately after CSV parse, before any other logic runs
- **Rank Override** — right-click any node (graph or PQ row) → "Override rank…" → enter required reason → item floats to top of its priority group; amber border + ★ prefix in graph; amber badge in PQ; hover shows reason; right-click → "Remove rank override" reverts
- **New item highlighting** — on CSV reload, items whose Issue ID was not present in the previous upload get ✦ prefix + cyan glow in graph and "✦ New" badge in PQ; tooltip says "New in this upload"; cleared on next reload; first-load shows nothing as new
- **Retain relationships on CSV reload** — when a new CSV is uploaded over an existing session, the edges established in the visualizer are carried forward (CSV Jira link columns ignored); edges referencing issues absent from the new CSV are dropped
- **Retain positions on CSV reload** — node positions are captured into `_carryPositions` before state reset and applied after the new graph stabilises, bypassing the full `applySession` (which would clobber the new retained-edge state)
- **Session persistence** — localStorage auto-save (1.5 s debounce), Export Work (JSON), Import Work (JSON); includes node positions, added/removed edges, collapsed objectives, rank overrides
- **Position drift fix** — `applySession` restores node positions *last* (after edge restoration, group rebuild, rank-override visual updates, and objective collapsing) so no preceding node mutation can overwrite them
- **Scroll-to-zoom fix** — `buildGraph` calls `network.destroy()` before creating a new vis.Network, preventing stale wheel/pointer event listeners from accumulating on the container across CSV reloads
- **Blocking View modal** — table of every blocker → blocked-items relationship, grouped by Objectives and Work Items
- **PQ filters** — filter by type chips, priority chips, date ("As of"), hide completed toggle

### Partially Built / Known Gaps

- Nothing is explicitly half-built; all requested features are complete.

### Not Started

- Nothing was scoped but left unstarted in this session.

---

## 3. CURRENT BUGS / KNOWN ISSUES

### Fixed This Session (for reference)

| Bug | Fix Applied |
|-----|-------------|
| "Unblocks nothing" shown despite visible graph edge | Removed priority-rank filter from transitive BFS in `computePriorityQueueItems` — it was excluding any unblocked item of lower priority than the blocker |
| Indirect unblocks not counted | Same fix — the BFS traversal was correct but the count filter zeroed out all cross-priority hops |
| Position drift between sessions | Moved `visNodes.update(posUpdates)` to the very end of `applySession` (after rank-override and collapse operations that were clobbering positions) |
| All items highlighted as new on first load | `state.newIssueKeys` now only populated when `isReload === true`; first load sets it to `new Set()` |
| Scroll-to-zoom broken after CSV reload | Added `network.destroy()` at top of `buildGraph` to clean up stale event listeners |

### Outstanding / Watch Items

- **`PQ_DONE_STATUSES` exact-case matching** — the done-status filter uses exact string matching (e.g. `"Done"` not `"done"`). If a Jira instance exports statuses in different casing, items won't be filtered. Status values seen in the sample data match the set exactly.
- **Relates edges and objective grouping on reload** — relates edges (which drive objective grouping, not rendered as arrows) are carried forward in `state.csvEdges` on reload. If the user has no relates edges in the session (because they were never in the CSV and never manually added), objective groupings will be lost on reload unless the user re-drags items into objectives.
- **localStorage size limit** — auto-save uses `localStorage.setItem`; large graphs (many nodes/edges) could hit the ~5 MB browser limit silently. The code has a `catch` that swallows the error.

---

## 4. EXACTLY WHERE WE LEFT OFF

### Last Thing Completed

Fixed scroll-to-zoom breakage caused by stale vis.js event listeners accumulating on the graph container across CSV reloads. Added `if (network) { network.destroy(); network = null; }` at the top of `buildGraph`.

### Last User Message

> "Scroll to zoom is no longer working correctly"

This was fixed. The session ended immediately after with a request for this handoff doc.

### Next Prompt (if continuing)

No specific next feature was queued. Likely candidates based on the trajectory of the session:

1. **Graph edge visual for completed blockers** — edges *from* done items could be shown dashed/gray to visually indicate they're resolved (the PQ already excludes them from counts, but the graph still shows bold red arrows from done nodes)
2. **Sidebar blocked-by reflects completion** — the issue detail sidebar still shows done items in the "Blocked By" list; could be filtered or annotated with a strikethrough
3. **Persist new-item highlights in session export** — currently `newIssueKeys` is transient (not saved to JSON); if the user exports and re-imports in the same session, new-item highlights are preserved via state, but not across browser refreshes
4. **PQ date filter** — the "As of" date input exists in the UI but its filtering logic (against `completionDate`) may not be wired to real Jira data depending on CSV column names

---

## 5. KEY DECISIONS MADE

### Architecture

- **Single HTML file** — entire app (HTML, CSS, JS) lives in `index.html`. No build step, no bundler, no backend. PapaParse and vis.js loaded from CDN.
- **vis.js DataSet as source of truth for graph** — node/edge state is mirrored between `state.*` (JS objects) and `visNodes`/`visEdges` (vis DataSets). Mutations always update both.
- **`state.csvEdges` vs `state.newDeps`** — CSV-parsed edges go in `csvEdges`; user-added edges go in `newDeps`. On CSV reload, retained edges are placed in `csvEdges` (not `newDeps`) so the Changes panel starts clean and they become the new baseline.

### Feature-Specific Decisions

- **Rank override stored in `state.rankOverrides`** (`key → { reason }`) and persisted in session JSON. Not stored in the node DataSet — `makeVisNode` reads from state on every call.
- **Position restoration order** — positions applied *last* in `applySession` (after all other mutations) to prevent rank-override `visNodes.update` calls and `collapseObjective` hide operations from overwriting restored coordinates before the canvas redraws.
- **CSV reload position carry-forward uses `_carryPositions` (module-level variable)** rather than the full `applySession` from localStorage, because `applySession` would also restore old edges/overrides that conflict with the new retained-edge state. `_carryPositions` is consumed once in `stabilizationIterationsDone` and cleared.
- **Done-item exclusion at parse time** — filtering `parsed.issues` immediately after `parseCSV` (before edge retention, position capture, `isReload` detection) ensures all downstream logic sees a clean dataset with no completed items.
- **Completed blockers excluded in PQ only** — graph edges *from* done items are still rendered (they're part of the user's established graph), but `computePriorityQueueItems` skips them when building `blockedByMap` / `unblocksMap`, so the PQ blocked-by count and unblocks BFS are accurate.
- **New item detection uses Issue ID (key)** — `oldIssueKeys` captured from `state.issues` before reset; `state.newIssueKeys` = keys in `parsed.issues` not in `oldIssueKeys`. Only set on `isReload === true`; empty Set on first load.
- **`network.destroy()` on rebuild** — vis.js `destroy()` cleans up internal event listeners (including the wheel handler for scroll-to-zoom) without touching externally-created DataSets; new `visNodes`/`visEdges` DataSets are created fresh each time so there's no conflict.

### Jira CSV Quirks

- **Priority column** may have a numeric prefix (e.g. `"2-Critical"`) — stripped with `/^\d+\s*[-–]\s*/` regex before comparison.
- **Priority column header casing** varies between Jira exports — looked up with case-insensitive fallback (`colI` function).
- **Multiple Sprint columns** — `cols('Sprint')` returns all matching indices; first non-empty value wins.
- **Multiple Story Points columns** — checked in order: `Custom field (Story Points)`, `Custom field (Story point estimate)`, `Custom field (Story Points (Fibonacci))`, `Custom field (Story Points Legacy)`.
- **Blocking/blocked-by edges** come from both `Outward issue link (Blocks)` and `Inward issue link (Blocks)` columns; relates edges from similar outward/inward columns.
- **`PQ_DONE_STATUSES`** exact values that appear in this project's Jira export: `Done`, `Closed`, `Resolved`, `Released`, `Won't Do`, `Cancelled`, `Canceled`.

---

## 6. FILE STRUCTURE

```
C:\Users\a620847\Desktop\my-project\
├── index.html          ← entire application (HTML + CSS + JS, ~2500 lines)
├── sample-backlog.csv  ← sample Jira export used for testing
└── HANDOFF.md          ← this file
```

### Key Sections Inside `index.html`

| Lines (approx) | Content |
|----------------|---------|
| 1–448 | `<head>` + all CSS (layout, legend, sidebar, PQ panel, override dialog, badges) |
| 449–580 | HTML structure (header, upload screen, graph area, sidebar, PQ panel, override dialog, blocking modal) |
| 581–630 | State object, color maps |
| 631–744 | `parseCSV()` |
| 745–800 | `makeVisNode()`, `makeVisEdge()`, `buildTooltip()` |
| 801–970 | Objective area drawing, group helpers, collapse/expand |
| 971–1290 | `buildGraph()` with all vis.js event handlers (click, drag, context menu, stabilization) |
| 1291–1420 | `rebuildObjectiveGroups()`, `separateIsolatedNodes()`, `setAddingEdge()` |
| 1421–1610 | Context menu, edge mutation (`removeEdge`, `reverseEdge`, `undoRemove`), sidebar rendering |
| 1611–1830 | Session persistence (`buildSessionData`, `applySession`, `scheduleAutoSave`, `exportWork`, `importWork`) |
| 1831–1940 | `loadFile()` with reload/edge-retention/position-carry logic |
| 1941–2000 | Event listeners (buttons, drag-drop, tabs) |
| 2001–2250 | Priority Queue (state, scoring, `pqPriorityIcon`, `pqBuildRow`, `pqRender`, event wiring, resize handle) |
| 2251–2430 | Blocking View modal |
| 2431–2490 | Rank override functions (`showOverrideDialog`, `applyRankOverride`, `removeRankOverride`, PQ right-click) |
| 2491–2510 | Utilities (`trunc`, `esc`) |
