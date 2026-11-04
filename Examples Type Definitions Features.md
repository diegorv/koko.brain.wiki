# Examples: Type Definitions Features

Sample files for the **Type Definitions Features** feature.

---

## `README.md`

```markdown
# Type definitions examples

Sample notes demonstrating types, relationships, lifecycle flags, type
definitions and `.view` files -- inspired by the [Portent](https://portent.md)
knowledge base specification. Portent defines eight default types (Projects,
Operations, Responsibilities, Tasks, Events, Notes, Topics, People) with
graph-style relationships (`_belongs_to`, `_related_to`) and a
capture/organize/archive lifecycle. This folder shows how Kokobrain implements
those ideas with free-form types and frontmatter flags. Open it in Kokobrain to
see the Types navigator, the rail, relationship backlinks and the lifecycle
actions of the note action bar.

Every `.view` file lists only notes in a folder named
`type-definitions-features` (`file.folder.endsWith(...)`), so the views keep
working when the folder is copied into a larger vault. If you rename the
folder, update that filter. The type definitions in `_types/` cannot be
scoped: a type's list in the Types navigator holds every note of that type
across the vault, and these definitions merge with your own types of the same
name.

## What's here

| File | Demonstrates |
|------|--------------|
| **Type definitions (all 8 Portent types + Meeting)** | |
| `_types/Responsibility.md` | PORT: long-running area of accountability, pinned to the rail with `_rail: true` |
| `_types/Project.md` | PORT: type definition with custom icon, color, order, and template |
| `_types/Operation.md` | PORT: recurring work with frequency and `_belongs_to` display |
| `_types/Task.md` | PORT: one-off work with priority and `_belongs_to` display |
| `_types/Event.md` | ENTP: things that happened, with `date` on its list rows |
| `_types/Note.md` | ENTP: default type for knowledge artifacts |
| `_types/Topic.md` | ENTP: type definition with list properties display |
| `_types/Person.md` | ENTP: type definition with a custom sidebar label (`People`) |
| `_types/Meeting.md` | Custom type with `_title_color` and `date` / `attendees` on its list rows |
| **View files** | |
| `active-projects.view` | View with filter expression, custom icon/color, and `_title_color` |
| `recent-meetings.view` | View with date-based filter (`file.ctime`) and `duration()` function |
| `project-inbox.view` | `_group: Work`: listed under a **Work** subheading in Views, after the views without a group |
| `drafts.view` | `_visible: false`: left out of Views; reach it from the Files navigator or the palette's **Open view: Drafts** |
| `health.view` | `_rail: true`: pinned to the rail, with its own icon and color |
| `projects-by-status.view` | Two views under `views:`; `_rail_view: Active` makes the note list run the second one, while the editor opens on **All** |
| `dated-since-march.view` | A date filter, `date >= date('2026-03-01')` (the Filter panel's **on or after**), on a frontmatter `date`, oldest first |
| **Typed notes** | |
| `project-kokobrain.md` | Project note with relationships, `_favorite`, and `_favorite_index` |
| `project-website-redesign.md` | Archived project showing lifecycle flags |
| `project-inbox-example.md` | Project in the Inbox (`_organized: false`) with `status: draft` |
| `person-alice.md` | Person note linked via `manager` relationship from projects |
| `person-bob.md` | Person note with no `_organized` flag (counts as organized) |
| `topic-rust.md` | Topic note with favorites, `_order`, and multiple backlinks |
| `topic-svelte.md` | Topic note referenced by projects |
| `responsibility-stay-in-shape.md` | Responsibility with metrics and linked operations |
| `operation-strength-training.md` | Operation with `_belongs_to` Responsibility and frequency |
| `task-sign-up-playtomic.md` | Task with checklist, `_belongs_to` Responsibility |
| `event-product-launch.md` | Event with date, `_belongs_to` Project, multiple relationships |
| `note-portent-overview.md` | Note with `_belongs_to` and `_related_to`, reference material |
| `meeting-kickoff.md` | Untyped note with `_belongs_to` relationship |
| `meeting-weekly-standup.md` | Meeting note with `type`, `_order`, and attendees |

## How types work

1. Notes declare their type via `type: Project` in frontmatter (stored canonically as `_type`).
2. Type definition notes (`type: Type`) customize how each type appears in the Types navigator: label, icon, color, order, template, folder and the properties on its rows.
3. The Types navigator lists each type; clicking one fills the note list with its notes that are not archived, most recently modified first.
4. View files (`.view`) define saved filter queries that appear under Views in the Types navigator, above the types.

## How relationships work

1. `_belongs_to: "[[project-kokobrain]]"` creates a hierarchical link.
2. `_related_to: ["[[topic-rust]]", "[[topic-svelte]]"]` creates associations.
3. Any frontmatter field with wikilink values creates a relationship.
4. The Backlinks panel shows a Relationships section with these connections.

## How lifecycle works

1. `_organized: false` puts a note in the Inbox; a note without the flag counts as organized.
2. `_archived: true` hides it from default views; the rail's Archive item lists it.
3. `_favorite: true` lists it under Favorites and in the Pinned group of Today.
4. The note action bar above every note toggles these states: the star (`Cmd+D`), the Organized check circle (`Cmd+E`), and More > Archive / Restore.

## Trying it locally

1. Copy this folder into your vault.
2. Click **Types** in the rail (the layers icon).
3. Browse all types: Responsibilities, Projects, Operations, Meetings, Topics, Tasks, Events, Notes, and People. Then the views: Active Projects, Recent Meetings, Health, Projects by Status and Dated Since March 2026, with Project Inbox under **Work**. Drafts is not listed: press `Cmd+P` and run **Open view: Drafts**.
4. Look at the rail: **Responsibilities** and **Health** are pinned below Files. Right-click either in the Types navigator and choose **Unpin from rail** to remove the pin.
5. Open `project-kokobrain.md` and check the Backlinks panel for relationship backlinks.
6. Click **Inbox** in the rail to see `project-inbox-example.md`. Turn on **Explicit organization** in Settings > Types to have new notes start there too.
7. Click "Active Projects" in the Types navigator and use the Filter (funnel) and Sort (⇅) icons in the note list header to tweak the query: every edit writes back to `active-projects.view`.

See [Types & Relationships](../../documentation/25-types-and-relationships.md) for the full guide.

```

---

## `_types/Event.md`

```markdown
---
type: Type
_icon: calendar
_color: yellow
_order: 6
_sidebar_label: Events
_visible: true
_list_properties_display:
  - date
  - _belongs_to
---

# Event

An event is something that happened and should be retained in long-term memory.
Use for decisions, achievements, incidents, or personal moments.

```

---

## `_types/Meeting.md`

```markdown
---
type: Type
_icon: calendar
_color: purple
_order: 4
_sidebar_label: Meetings
_visible: true
_title_color: "#a855f7"
_list_properties_display:
  - date
  - attendees
---

# Meeting

A meeting note captures attendees, agenda, discussion points, and action items.

```

---

## `_types/Note.md`

```markdown
---
type: Type
_icon: file-text
_color: gray
_order: 8
_sidebar_label: Notes
_visible: true
_list_properties_display:
  - _belongs_to
  - _related_to
---

# Note

A note is a durable knowledge artifact -- documents, references, research summaries,
decision records, or reusable material. The default type for unclassified information.

```

---

## `_types/Operation.md`

```markdown
---
type: Type
_icon: repeat
_color: purple
_order: 3
_sidebar_label: Operations
_visible: true
_list_properties_display:
  - _belongs_to
  - frequency
---

# Operation

An operation is a recurring piece of work that can be completed in one sitting.
Use for procedures, reviews, checklists, or maintenance routines.

```

---

## `_types/Person.md`

```markdown
---
type: Type
_icon: users
_color: blue
_order: 2
_sidebar_label: People
_visible: true
---

# Person

A person you work with, manage, or collaborate on projects with.
Link people to projects via `manager`, `assignee`, or custom relationship fields.

```

---

## `_types/Project.md`

```markdown
---
type: Type
_icon: rocket
_color: red
_order: 1
_sidebar_label: Projects
_visible: true
_template: _system/templates/Project.md
_list_properties_display:
  - status
  - priority
---

# Project

A project is a body of work with a clear goal, timeline, and deliverables.
Projects can have sub-tasks, related topics, and assigned people.

```

---

## `_types/Responsibility.md`

```markdown
---
type: Type
_icon: target
_color: blue
_order: 0
_sidebar_label: Responsibilities
_visible: true
_rail: true
_list_properties_display:
  - status
---

# Responsibility

A responsibility is a long-running area of accountability with metrics or KPIs.
Responsibilities don't have a fixed end date -- they represent standards to maintain.

```

---

## `_types/Task.md`

```markdown
---
type: Type
_icon: check-square
_color: orange
_order: 5
_sidebar_label: Tasks
_visible: true
_list_properties_display:
  - _belongs_to
  - priority
---

# Task

A task is a one-off piece of work that can be completed in one sitting.
Tasks can also live in a dedicated tool and link back to projects via relationships.

```

---

## `_types/Topic.md`

```markdown
---
type: Type
_icon: tag
_color: green
_order: 4
_sidebar_label: Topics
_visible: true
_list_properties_display:
  - tags
---

# Topic

A topic is a subject area or domain of knowledge.
Use topics to group related notes and projects thematically.

```

---

## `active-projects.view`

```
_sidebar_label: Active Projects
_order: 10
_sort: modified
_icon: rocket
_color: green
_title_color: "#22c55e"
_list_properties_display:
  - status
  - priority
  - manager
views:
  - type: table
    name: Active Projects
filters: 'type == "Project" && status == "active" && file.folder.endsWith("/type-definitions-features")'

```

---

## `dated-since-march.view`

```
_sidebar_label: Dated Since March 2026
_order: 50
views:
  - type: table
    name: Dated Since March 2026
    sort:
      - column: date
        direction: ASC
filters:
  and:
    - 'file.folder.endsWith("/type-definitions-features")'
    - "date >= date('2026-03-01')"

```

---

## `drafts.view`

```
_sidebar_label: Drafts
_visible: false
views:
  - type: table
    name: Drafts
filters: 'status == "draft" && file.folder.endsWith("/type-definitions-features")'

```

---

## `event-product-launch.md`

```markdown
---
type: Event
date: 2026-03-15
_belongs_to: "[[project-kokobrain]]"
_related_to:
  - "[[person-alice]]"
  - "[[topic-rust]]"
tags:
  - milestone
_organized: true
---

# Kokobrain v2.0 Launch

Public release of Kokobrain 2.0 with the type system and semantic search.

## Outcome
- 500+ downloads in the first week
- Positive feedback on the type sidebar UX
- Three bug reports filed (all minor)

```

---

## `health.view`

```
_sidebar_label: Health
_rail: true
_order: 30
_icon: heart-pulse
_color: red
views:
  - type: table
    name: Health
filters: 'file.hasTag("health") && file.folder.endsWith("/type-definitions-features")'

```

---

## `meeting-kickoff.md`

```markdown
---
_belongs_to: "[[project-kokobrain]]"
date: 2026-01-15
attendees:
  - "[[person-alice]]"
  - "[[person-bob]]"
tags:
  - meeting
_organized: true
---

# Kickoff Meeting

Initial planning meeting for the Kokobrain type system.

## Decisions
- Use frontmatter `type` field (not folder-based typing)
- Relationship fields use wikilink values
- Lifecycle managed by `_organized` / `_archived` / `_favorite` flags
- Type definitions are notes with `type: Type`

## Action items
- [ ] Alice: draft type definition schema
- [ ] Bob: prototype type sidebar component

```

---

## `meeting-weekly-standup.md`

```markdown
---
type: Meeting
date: 2026-05-20
attendees:
  - "[[person-alice]]"
  - "[[person-bob]]"
_belongs_to: "[[project-kokobrain]]"
_organized: true
_order: 1
---

# Weekly Standup - May 20

## Attendees
- [[person-alice]] - Engineering lead
- [[person-bob]] - Frontend dev

## Agenda
1. Sprint progress review
2. Blocker discussion
3. Next week planning

## Action Items
- [ ] Alice: finalize search reranker integration
- [ ] Bob: fix type sidebar performance regression
- [x] Review PR #142

## Notes
Good progress on the semantic search front. Reranker model download flow needs UX polish.

```

---

## `note-portent-overview.md`

```markdown
---
type: Note
_related_to:
  - "[[topic-rust]]"
  - "[[topic-svelte]]"
_belongs_to: "[[project-kokobrain]]"
tags:
  - reference
  - knowledge-management
_organized: true
---

# Portent Overview

Reference note summarizing the Portent specification.

## Core Ideas
- **Types:** PORT (Project, Operation, Responsibility, Task) + ENTP (Event, Note, Topic, Person)
- **Relationships:** `_belongs_to` (strong/ownership) and `_related_to` (loose/association)
- **Lifecycle:** Capture → Organize → Archive

## Links
- Spec: https://portent.md
- Template vault: https://github.com/refactoringhq/portent-vault-template
- Author: Luca Rossi (https://refactoring.fm)

```

---

## `operation-strength-training.md`

```markdown
---
type: Operation
frequency: 3x per week
_belongs_to: "[[responsibility-stay-in-shape]]"
tags:
  - health
  - fitness
_organized: true
---

# Strength Training Routine

Recurring workout routine -- a procedure repeated on a regular schedule.

## Routine
1. Warm-up: 10 min mobility
2. Compound lifts: squat, deadlift, bench press (3x5)
3. Accessories: rows, pull-ups, lunges (3x10)
4. Cool-down: 5 min stretching

## Notes
- Track progressive overload in a spreadsheet
- Deload every 4th week

```

---

## `person-alice.md`

```markdown
---
type: Person
role: Engineering Manager
team: Platform
tags:
  - engineering
  - leadership
_organized: true
---

# Alice Smith

Engineering manager for the Platform team. Leads Kokobrain and related projects.

## Notes
- Prefers async communication over meetings
- Available for 1:1s on Tuesdays and Thursdays
- Deep expertise in Rust and systems programming

```

---

## `person-bob.md`

```markdown
---
type: Person
role: Frontend Engineer
team: Platform
_related_to: "[[topic-svelte]]"
tags:
  - engineering
  - frontend
---

# Bob Chen

Frontend engineer on the Platform team. New hire, still in onboarding.

This note has no `_organized` flag, so it counts as organized and is
not in the Inbox. Add `_organized: false` to send it there.

```

---

## `project-inbox-example.md`

```markdown
---
type: Project
status: draft
priority: medium
_organized: false
---

# New Mobile App Idea

This note is in the **Inbox** because `_organized: false`.

It appears in the rail's Inbox item whether or not Explicit organization is on: that switch only marks new notes.

Click **Organized** (the check circle) in the note action bar above the note, or press `Cmd+E`, to move it out of the inbox.

```

---

## `project-inbox.view`

```
_sidebar_label: Project Inbox
_group: Work
_order: 10
_sort: modified
_icon: inbox
views:
  - type: table
    name: Project Inbox
filters: 'type == "Project" && !organized && file.folder.endsWith("/type-definitions-features")'

```

---

## `project-kokobrain.md`

```markdown
---
type: Project
status: active
priority: high
manager: "[[person-alice]]"
_related_to:
  - "[[topic-rust]]"
  - "[[topic-svelte]]"
tags:
  - desktop
  - open-source
_organized: true
_favorite: true
_favorite_index: 1
_order: 1
---

# Kokobrain

Desktop note-taking app built with Svelte 5 and Tauri 2.

## Goals
- Full offline operation with local-first data
- Markdown files as the source of truth
- Fast search with FTS5 and semantic embeddings

## Tasks
- [x] Core editor with CodeMirror 6
- [x] Wikilink resolution and backlinks
- [x] Type system and relationship tracking
- [ ] Mobile companion app

```

---

## `project-website-redesign.md`

```markdown
---
type: Project
status: completed
priority: low
manager: "[[person-alice]]"
_belongs_to: "[[project-kokobrain]]"
tags:
  - marketing
  - design
_organized: true
_archived: true
---

# Website Redesign

Landing page redesign for the Kokobrain project site.

## Outcome
Shipped in Q1 2026. New design improved conversion by 40%.
This project is now archived.

```

---

## `projects-by-status.view`

```
_sidebar_label: Projects by Status
_order: 40
_rail_view: Active
filters: 'type == "Project" && file.folder.endsWith("/type-definitions-features")'
views:
  - type: table
    name: All
    order:
      - file.name
      - status
      - priority
  - type: table
    name: Active
    filters: 'status == "active"'

```

---

## `recent-meetings.view`

```
_sidebar_label: Recent Meetings
_order: 20
_sort: created
_icon: calendar
_color: purple
views:
  - type: table
    name: Recent Meetings
filters: 'type == "Meeting" && file.ctime > today() - duration("30d") && file.folder.endsWith("/type-definitions-features")'

```

---

## `responsibility-stay-in-shape.md`

```markdown
---
type: Responsibility
status: active
tags:
  - health
  - personal
_organized: true
_order: 1
---

# Stay in Good Shape

Long-running responsibility to maintain physical health.

## Metrics
- VO2 max above 45
- Train at least 3x per week
- Annual health checkup

## Related Operations
- [[operation-strength-training]]

## Related Projects
- Projects that belong to this responsibility appear in the Backlinks panel

```

---

## `task-sign-up-playtomic.md`

```markdown
---
type: Task
priority: low
_belongs_to: "[[responsibility-stay-in-shape]]"
_organized: true
---

# Sign Up to Playtomic

One-off task: create a Playtomic account to book padel courts.

- [ ] Download the app
- [ ] Create account
- [ ] Add payment method
- [ ] Book first session

```

---

## `topic-rust.md`

```markdown
---
type: Topic
tags:
  - programming
  - systems
_organized: true
_favorite: true
_favorite_index: 1
_order: 2
---

# Rust

Systems programming language focused on safety, speed, and concurrency.

## Why Rust for Kokobrain
- Memory safety without garbage collection
- Excellent FFI with Tauri for desktop apps
- Strong type system catches bugs at compile time

## Resources
- The Rust Book: https://doc.rust-lang.org/book/
- Rust by Example: https://doc.rust-lang.org/rust-by-example/

```

---

## `topic-svelte.md`

```markdown
---
type: Topic
tags:
  - programming
  - frontend
  - javascript
_organized: true
---

# Svelte

Compiler-based UI framework. Svelte 5 introduces runes for fine-grained reactivity.

## Why Svelte for Kokobrain
- Compiled output is small and fast
- Runes ($state, $derived, $effect) replace stores
- First-class TypeScript support
- SvelteKit for routing and SSR (used for dev server)

## Key patterns
- `$effect` + `untrack()` for service calls
- Stores expose getters; a getter may return a module-level `$derived`
- PaneForge for resizable panels

```

