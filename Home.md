# Kokobrain User Guide

Welcome to **Kokobrain**, a desktop note-taking app inspired by [Obsidian.md](https://obsidian.md). Kokobrain stores your notes as plain Markdown files (`.md`) in a folder on your computer — no cloud, no lock-in. You own your data.

This guide will walk you through every feature, from creating your first note to building a connected knowledge base.

## Where to Start

If you're new to Kokobrain, follow this path:

1. **[Getting Started](Getting-Started)** — Open a vault and create your first note
2. **[The Editor](Editor)** — Understand tabs, modes, and the status bar
3. **[Markdown Guide](Markdown)** — Learn to format your notes
4. **[Wikilinks](Wikilinks)** — Connect your notes together
5. **[Search & Navigation](Search-And-Navigation)** — Find anything fast

After that, explore any topic that interests you.

## Full Index

| # | Guide | What you'll learn |
|---|-------|-------------------|
| 01 | [Getting Started](Getting-Started) | What a vault is, how to open one, creating your first note, the app layout and the rail |
| 02 | [File Explorer](File-Explorer) | The Files navigator: browsing folders, creating/renaming/moving items, file icons |
| 03 | [The Editor](Editor) | Tabs, source mode vs. live preview, pinning, status bar, word count |
| 04 | [Markdown Guide](Markdown) | All supported Markdown syntax with examples |
| 05 | [Wikilinks & References](Wikilinks) | Linking notes, block references, embeds |
| 06 | [Search & Navigation](Search-And-Navigation) | Quick Switcher, Command Palette, full-text and semantic search |
| 07 | [Sidebar Panels](Sidebar-Panels) | The right sidebar (backlinks, outgoing links, properties) and the Tags view |
| 08 | [Periodic Notes & Calendar](Periodic-Notes-And-Calendar) | Daily/weekly/monthly/quarterly notes, the Calendar navigator |
| 09 | [Quick Capture & Templates](Quick-Notes-And-Templates) | Instant capture (composer popover + clipboard shortcut + Cmd+N), 1:1 meeting notes, template system |
| 10 | [Tasks & Todoist](Tasks-And-Todoist) | Aggregated task view, metadata, Todoist sync |
| 11 | [Canvas](Canvas) | Infinite visual canvas with nodes, edges, and colors |
| 12 | [Collection](12-collection.md) | Table and calendar views of notes, the `.view` format, the expression language |
| 13 | [QueryJS](Queryjs) | JavaScript API for programmatic vault queries |
| 14 | [Graph View](Graph-View) | Interactive knowledge graph of note connections |
| 15 | [File History](File-History) | Snapshots, diff viewer, retention policy, restore |
| 16 | [Table of Contents](Table-Of-Contents) | Auto-generated outline panel from document headings |
| 18 | [Trash](Trash) | Built-in recycle bin, restore, permanent deletion |
| 19 | [Settings](Settings) | Complete reference for all app settings |
| 20 | [Keyboard Shortcuts](Keyboard-Shortcuts) | Full shortcut reference card |
| 21 | [Kanban Board](Kanban) | Drag-and-drop task boards with lanes, cards, dates, colors, and tags |
| 22 | [Auto Organize](Auto-Organize) | Move notes and set their properties, icons and colors with rules |
| 23 | [Deep Links](Deep-Links) | Open notes and trigger actions from outside the app via `kokobrain://` URLs |
| 24 | [Meta-Bind](Meta-Bind) | Interactive inline inputs and action buttons that read/write frontmatter |
| 25 | [Types & Relationships](Types-And-Relationships) | Note types, relationships, lifecycle, the Types navigator, `.view` files and pins, the type and view key reference |
| 26 | [Theming](Theming) | Color themes, region layout, CSS variables, creating custom themes |
| 27 | [Calendar](Calendar) | Calendar tab: day/week/month views of Event notes, creating and moving events, the event note schema |
| 28 | [Vault Mods](Mods) | JavaScript mods in `_system/mods/`: rail buttons, actions, file access, raw app access, reload on save (Labs); the full mod author reference is in [mods/](Mods-Reference) |
| 29 | [Todoist Sync](Todoist-Sync) | Two-way sync with a Todoist project tree: setup, project notes, the task line and its anchor, completion, moves and sections, detaching, safety limits, the sync log, troubleshooting, privacy |

## Embedded Local Files (`file://` images)

Markdown images that reference a local file via `file://` (e.g. `![shot](file:///Users/you/Desktop/x.png)`) only render when the path falls inside one of these directories:

- `~/Documents/**`
- `~/kokobrain-vaults/**`
- `~/MyFiles/**`
- `~/kokobrain-vault/**`
- `~/Desktop/**`
- `~/Pictures/**`
- `~/Downloads/**`
- `~/Library/Caches/com.diegorv.kokobrain/**`

Files outside this list (e.g. `~/.ssh`, `/etc`, `~/Library/Keychains`) are blocked by the Tauri asset-protocol scope and simply do not load. `file://host/...` style URLs (SMB / UNC) are rejected outright.

## Conventions Used in This Guide

- **`Cmd+P`** — Press these keys simultaneously (macOS Command key + P).
- **`[[note name]]`** — Text you type literally in the editor.
- Code blocks show exact syntax to use.
- Callout boxes highlight important information:

> [!TIP]
> Power-user tricks and shortcuts.

> [!NOTE]
> Important context or clarification.

> [!WARNING]
> Actions that are hard to undo or may cause data loss.
