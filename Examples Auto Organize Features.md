# Examples: Auto Organize Features

Sample files for the **Auto Organize Features** feature.

---

## `Inbox/bug-double-save-on-rename.md`

```markdown
---
status: open
priority: high
tags: [bug, frontend, editor]
foundAt: 2026-03-08
---

# Bug — double save on rename

After renaming a file from the file explorer, the editor fires two save
events: one for the old path (which 404s) and one for the new path. The
second one succeeds, but the failed first call leaves a console error.

## Reproduction

1. Open any `.md` file in a tab.
2. Rename it from the file tree.
3. Watch the console — you should see one failed save before the
   successful one.

## Suspected cause

The tab's `path` field is updated synchronously, but the in-flight
debounced save still holds a snapshot of the old path. Should debounce
on `(path, content)` rather than just `content`.

**This note matches the "Tag-as-bug → Bug Tracker" rule** (`status` is
`open`, not `closed`) and will be moved to `Inbox/Bugs/` the next time
Auto Organize evaluates. Once `status` flips to `closed`, the rule no longer
matches and the file stays where it is.

```

---

## `Inbox/project-done-example.md`

```markdown
---
status: done
tags: [project, archived]
completedAt: 2026-03-04
---

# Project: Self-hosted analytics rollout

Final pass complete — dashboards are live on the internal cluster and the
team has been onboarded. Closing this note out.

## What shipped

- Plausible deployed behind the SSO gateway.
- Three core dashboards: site, app, conversion.
- Runbook handed off to the platform team.

## Lessons

- The migration from GA4 was faster than expected once the goal events
  were standardized.
- Self-hosting added ~6 hours of ongoing toil per month — acceptable for
  the privacy gain.

**This note matches the "Archive done projects" rule** and will be moved
to `Archive/Projects/` the next time Auto Organize evaluates after a save.

```

---

## `Inbox/recipe-overnight-oats.md`

```markdown
---
tags: [recipe, breakfast, quick]
servings: 1
prepMinutes: 5
---

# Overnight oats

A make-ahead breakfast that takes five minutes the night before.

## Ingredients

- 50 g rolled oats
- 150 ml milk or oat milk
- 1 tbsp chia seeds
- 1 tsp maple syrup
- Toppings: fresh fruit, nut butter, granola

## Method

1. Stir everything except the toppings in a jar.
2. Refrigerate overnight.
3. Top in the morning and eat cold.

**This note matches the "Move recipes to Cooking folder" rule** and will
be moved to `Cooking/` the next time Auto Organize evaluates after a save.

```

---

## `README.md`

```markdown
# Auto Organize examples

A sample `auto-organize-rules.json` plus three notes that each match a
different rule. Use this to see how rules, expressions, icons, and
excluded folders fit together before wiring up your own.

## What's here

| File | Demonstrates |
|------|--------------|
| `auto-organize-rules.json` | Five rules (one disabled), each with a different expression shape and three with custom icon assignments. Three excluded folders. |
| `Inbox/project-done-example.md` | Matches **"Archive done projects"** — combines a frontmatter property and a tag, demonstrates the `&&` operator. |
| `Inbox/recipe-overnight-oats.md` | Matches **"Move recipes to Cooking folder"** — single-tag expression with an emoji icon. |
| `Inbox/bug-double-save-on-rename.md` | Matches **"Tag-as-bug → Bug Tracker"** — combines a tag with an inequality (`status != 'closed'`), demonstrates conditional routing as state changes. |

## Inside a large vault

Auto Organize rules run on every note in the vault, so each example rule is
scoped to this folder:

- Every `expression` ends with
  `file.folder.endsWith('/auto-organize-features/Inbox')`, so a rule only
  matches notes directly in this folder's `Inbox/`. Your own notes with a
  `#recipe` or `#project` tag are never moved.
- Every `destination` is relative to the note: `{parent}/Cooking` resolves
  to `auto-organize-features/Cooking`, wherever this folder sits in the vault.
  The bug rule uses `{folder}/Bugs`, which resolves to `Inbox/Bugs`.
- `excludedFolders` are vault-relative (`Templates`, `_system`, `Archive`
  at the vault root). They only stop rules from running there and never
  move anything.

Limits: the scope matches the folder by name, so the rules stop matching
if you rename `auto-organize-features/` or open it as a vault under another
folder name, and
an unrelated `.../auto-organize-features/Inbox/` elsewhere in the vault would
match too. Write your own rules without the folder condition, or with your
own folder in it.

## How Auto Organize evaluates the rules

1. After every save (debounced by `autoOrganize.debounceMs`, default 3000 ms),
   the file is checked against each rule **in order**.
2. **Every matching rule applies its properties**, and **the first matching
   rule with a destination moves the note**. A later rule with a destination
   does not move it again.
3. Files in any `excludedFolders` path are never considered.

## Trying it locally

To exercise these rules:

1. Copy `auto-organize-rules.json` to `<your vault>/.kokobrain/auto-organize-rules.json`.
   If that file already holds your own rules, add these to its `rules`
   array instead of replacing it.
2. Keep this folder (with its `Inbox/`) anywhere in your vault, under the
   name `auto-organize-features`.
3. In **Settings → Auto Organize**, flip **Enabled** on.
4. Open each note in `Inbox/` and press `Cmd+S` (no edits needed). After
   the debounce delay the file moves to its destination inside
   `auto-organize-features/` (`Archive/Projects`, `Cooking` or `Inbox/Bugs`).

See [Auto Organize](../../documentation/22-auto-organize.md) for the full feature
guide and the expression language reference.

```

---

## `auto-organize-rules.json`

```
{
  "rules": [
    {
      "id": "1709827200000",
      "name": "Archive done projects",
      "expression": "status == 'done' && file.hasTag('project') && file.folder.endsWith('/auto-organize-features/Inbox')",
      "destination": "{parent}/Archive/Projects",
      "enabled": true,
      "icon": {
        "iconPack": "lucide",
        "iconName": "archive",
        "color": "#9ca3af"
      }
    },
    {
      "id": "1709827300000",
      "name": "Move recipes to Cooking folder",
      "expression": "file.hasTag('recipe') && file.folder.endsWith('/auto-organize-features/Inbox')",
      "destination": "{parent}/Cooking",
      "enabled": true,
      "icon": {
        "iconPack": "emoji",
        "iconName": "🍳"
      }
    },
    {
      "id": "1709827400000",
      "name": "Tag-as-bug → Bug Tracker",
      "expression": "file.hasTag('bug') && status != 'closed' && file.folder.endsWith('/auto-organize-features/Inbox')",
      "destination": "{folder}/Bugs",
      "enabled": true,
      "icon": {
        "iconPack": "lucide",
        "iconName": "bug",
        "color": "#dc2626",
        "textColor": "#dc2626"
      }
    },
    {
      "id": "1709827500000",
      "name": "Daily journals to year folder",
      "expression": "type == 'journal' && file.hasTag('daily') && file.folder.endsWith('/auto-organize-features/Inbox')",
      "destination": "{parent}/Journal/2026",
      "enabled": true
    },
    {
      "id": "1709827600000",
      "name": "Deprecated rule (kept for reference)",
      "expression": "file.hasTag('old-format') && file.folder.endsWith('/auto-organize-features/Inbox')",
      "destination": "{parent}/Archive/Legacy",
      "enabled": false
    }
  ],
  "excludedFolders": [
    "Templates",
    "_system",
    "Archive"
  ]
}

```

