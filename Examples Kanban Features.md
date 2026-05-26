# Examples: Kanban Features

Sample files for the **Kanban Features** feature.

---

## `README.md`

```markdown
# Kanban examples

Three `.kanban` files, one per view mode, demonstrating the full feature
surface documented in [21-kanban.md](../../documentation/21-kanban.md).

| File | `viewMode` | What to look for |
|------|-----------|-------------------|
| `release-checklist.kanban` | `board` | Four lanes, archive section, WIP limits on "In Progress" and "Blocked", auto-complete on "Done", date metadata, color tints, tags, and wikilink-bearing cards. |
| `personal-week.kanban` | `list` | Compact stacked list view. Demonstrates `sortMode: "unchecked"` (unfinished cards float up). |
| `sprint-table-view.kanban` | `table` | Spreadsheet-style table with one row per card. Demonstrates `sortMode: "date-asc"` and per-tag color mapping in the Tags column. |

Toggle between the three view modes from the board toolbar — the layout
button group on the top-left switches Board → List → Table.

## Feature coverage cheat sheet

| Feature | Where to see it |
|---------|-----------------|
| Lane (`## Heading`) | All three files |
| Card (`- [ ]` / `- [x]`) | All three files |
| Archive (after `---`) | `release-checklist.kanban` only |
| Date metadata (`{YYYY-MM-DD}`) | All three files |
| Card color (`{color:NAME}`) | `release-checklist.kanban`, `personal-week.kanban` |
| Inline tag (`#tag`) | All three files |
| Wikilink (`[[Note]]`) | `release-checklist.kanban`, `personal-week.kanban` |
| Settings block (`%% kanban:settings %%`) | All three files |
| `laneSettings.<lane>.maxItems` | `release-checklist.kanban` |
| `laneSettings.<lane>.autoComplete` | `release-checklist.kanban` |
| `tagColors` | All three files |
| `viewMode` | One per file (see table above) |

## Interactions not shown in file format

These features are UI-only and cannot be demonstrated in static files:

| Feature | How to use |
|---------|-----------|
| **Keyboard navigation** | Arrow keys navigate lanes/cards, Enter edits, Space toggles checkbox, Delete removes, N adds card |
| **Card context menu** | Right-click a card for Edit, Archive, Card Color (color picker submenu), Delete |
| **Wikilink autocomplete** | Type `[[` while editing a card to get file suggestions |
| **Linked file preview** | Cards with `[[wikilink]]` show the linked file's content below the card |
| **Drag and drop** | Drag cards between lanes or reorder within a lane (Board view) |
| **Lane context menu** | Click lane menu (three dots) for rename, max items, auto-complete, archive completed, delete |
| **Date picker** | Click a date badge on a card to open an interactive date picker |

Copy any of these into your vault as starting points — the file extension
(`.kanban`) is what tells Kokobrain to render the board UI.

```

---

## `personal-week.kanban`

```
## Plan

- [ ] Review last week's [[Weekly Review]]
- [ ] Pick top three goals for this week
- [ ] Time-block deep-work sessions on the calendar

## Doing

- [ ] Draft the Q2 [[OKRs]] {2026-03-09} #goals
- [ ] Read chapter 4 of [[Atomic Habits]] #reading {color:blue}

## Waiting

- [ ] Reply from Alex on the [[New Office Plan]] {2026-03-11} {color:yellow}

## Done

- [x] Gym session, lower body #fitness
- [x] Grocery run #errand

%% kanban:settings
{
  "viewMode": "list",
  "sortMode": "unchecked",
  "tagColors": {
    "goals": "purple",
    "reading": "blue",
    "fitness": "green",
    "errand": "gray"
  }
}
%%

```

---

## `release-checklist.kanban`

```
## Backlog

- [ ] Write changelog entry for v2.0
- [ ] Draft announcement post {2026-03-15} #marketing
- [ ] Update screenshots for the landing page #marketing {color:gray}

## In Progress

- [ ] Migrate auth middleware to the new token store {2026-03-10} #backend #refactor
- [ ] Sync mobile build with the [[Release Plan]] {2026-03-12} {color:orange}
- [ ] QA pass on the [[Onboarding Tour]] #qa

## Blocked

- [ ] Resolve flaky E2E in `kanban-drag.test.ts` {color:red} #qa #flaky-test
- [ ] Wait for legal review on the new ToS {2026-03-18} {color:yellow} #legal

## Done

- [x] Cut release branch `release/2.0` {2026-03-05} #release
- [x] Bump version to 2.0.0-rc.1
- [x] Smoke-test on macOS 14 + 15 #qa

---

## Archive

- [x] Spike: investigate Tauri 2 file-watcher debounce {color:green}
- [x] Decide on JSON Canvas 1.0 as the canvas format

%% kanban:settings
{
  "viewMode": "board",
  "sortMode": "manual",
  "laneSettings": {
    "Done": { "autoComplete": true },
    "In Progress": { "maxItems": 3 },
    "Blocked": { "maxItems": 2 }
  },
  "tagColors": {
    "backend": "blue",
    "qa": "purple",
    "marketing": "green",
    "release": "orange",
    "legal": "gray",
    "flaky-test": "red"
  }
}
%%

```

---

## `sprint-table-view.kanban`

```
## Todo

- [ ] Implement filter chip component {2026-03-12} #frontend
- [ ] Wire empty state into the Tasks panel {2026-03-13} #frontend
- [ ] Add cursor-keyboard navigation to the file tree {2026-03-15} #frontend #a11y

## Code Review

- [ ] PR #842 — semantic search progress bar {2026-03-10} #review
- [ ] PR #845 — kanban table view {color:orange} #review

## Done

- [x] PR #840 — tag color picker {2026-03-08} #frontend
- [x] PR #841 — file-history retention policy {2026-03-09} #backend

%% kanban:settings
{
  "viewMode": "table",
  "sortMode": "date-asc",
  "tagColors": {
    "frontend": "blue",
    "backend": "purple",
    "review": "orange",
    "a11y": "green"
  }
}
%%

```

