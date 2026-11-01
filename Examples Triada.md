# Examples: Triada

Sample files for the **Triada** feature.

---

## `README.md`

```markdown
# TRIADA in Kokobrain

A setup for the [TRIADA](https://maxclax.com/triada) method: three outcomes at every level (day, week, month, quarter), built on Agile Results (Rule of Three), The 12 Week Year (the quarter is the year) and the GTD inbox + weekly review.

## Files

| File | Purpose |
|------|---------|
| `templates/TRIADA Daily.md` | Three daily outcomes, the week's three in view, "why not move" select, journal |
| `templates/TRIADA Weekly.md` | Weekly outcomes (WO), Friday reflection (FR) with rollups, GTD weekly review, inbox |
| `templates/TRIADA Monthly.md` | Monthly outcomes, monthly reflection (MR) over the weeks |
| `templates/TRIADA Quarterly.md` | The 12-week year: three yearly outcomes, yearly reflection (YR) |
| `templates/TRIADA Mind Sweep.md` | GTD mind sweep, every item captured as an `#inbox` task |
| `__system/queryjs/triada-rollup.js` | Child periods inside the current period and how many outcomes shipped |
| `__system/queryjs/triada-parent-outcomes.js` | The three outcomes of the period above, kept in view |
| `__system/queryjs/triada-moved.js` | Days with movement this week vs last week |
| `__system/queryjs/triada-inbox.js` | Open `#inbox` tasks across the vault (first 20 notes) |
| `__system/queryjs/_shared-triada.js` | Helpers shared by the scripts |

## Conventions

- **Outcome** = a task tagged `#outcome`, written in the past tense: `- [ ] I have shipped the beta #outcome`.
- **Inbox item** = a task tagged `#inbox`. Quick Capture into any note works; process them in the weekly review.
- **Period notes** are found by their `type/journal/*` tag and `created` date, both written by the templates.
- **Movement** is the `moved` property on the daily note (`none` means no movement).

## Setup

1. Copy `templates/` into your templates folder and `__system/queryjs/` to `__system/queryjs/` at the vault root. If you use another folder, update the `kb.view('__system/queryjs/...')` paths in the templates and in the scripts.
2. **Settings → Periodic Notes**: point Daily, Weekly, Monthly and Quarterly at the four TRIADA templates.
3. Optional: run a 12-week cycle with a full year instead by adding a yearly note; the method treats the quarter as the year.

## Scope

TRIADA is meant to be set up in your own vault, not run from this folder. Its queries run in the period notes the templates create, and they read other notes, so they cannot be scoped to the folder of the note that runs them:

- **Period notes** (rollups, parent outcomes, movement) are found by `type/journal/*` tag and `created` date anywhere in the vault. Periodic Notes files each period under its own date subfolders (a week's days can span two months), and a script cannot read that setting. The date range keeps each read to one period, and it is capped at 100 notes.
- **Inbox** lists `#inbox` tasks from any note, since items are captured anywhere. It is capped at the first 20 notes.
- **Script paths** in `kb.view('__system/queryjs/...')` resolve from the vault root, so the scripts must sit at `__system/queryjs/` there (step 1 above).

If your vault already tags notes `type/journal/*`, `#outcome` or `#inbox`, TRIADA reads them too.

## Rhythm

| When | Where | What |
|------|-------|------|
| Every morning | Daily note | Write three outcomes. Pull one inbox item at a time. |
| Monday | Weekly note | Write three weekly outcomes under the month's three. |
| Friday evening | Weekly note, FR | Read the rollup, three wins, three improvements, empty the inbox. |
| Month end | Monthly note, MR | Read the week rollup, decide what changes. |
| Quarter end | Quarterly note, YR | Read month and week rollups, set the next 12 weeks. |
| When the head is full | Mind Sweep | Dump everything as `#inbox`. |

Missed a day? Open the next one. No streaks.

```

---

## `__system/queryjs/_shared-triada.js`

```javascript
// Shared helpers for the TRIADA scripts. A view's return value is not
// passed back to the caller, so the helpers are exposed on `window.__triada`:
//   await kb.view('__system/queryjs/_shared-triada');
//   const { outcomesOf, periodOf } = window.__triada;
//
// Conventions:
//   - An outcome is a task tagged #outcome, written in the past tense
//     ("I have shipped X #outcome").
//   - Period notes are tagged type/journal/{daily,weekly,monthly,quarterly}
//     and carry a `created` date inside their period.

const outcomesOf = page =>
  (page?.file?.tasks ?? []).filter(t => /(^|\s)#outcome\b/i.test(t.text));

const stripTag = text => text.replace(/\s*#outcome\b/gi, '').trim();

// Returns [start, end] of the period that contains the current note.
const periodOf = (page, unit) => {
  const created = kb.tryDate(page?.created);
  if (!created) return null;
  return [created.startOf(unit), created.endOf(unit)];
};

// Notes of a given period type whose `created` falls inside [start, end].
// Not scoped to a folder: Periodic Notes files each period type under its
// own date subfolders (a week's days span months), and a script cannot read
// that setting. The tag and date keep it to one period; the cap bounds a
// vault whose other notes reuse the tags (a quarter holds at most 92 days).
const notesIn = (tag, start, end) =>
  kb.pages()
    .whereTag(tag)
    .whereDate('created', start, end)
    .sort(p => kb.tryDate(p.created)?.ts ?? 0)
    .limit(100);

window.__triada = { outcomesOf, stripTag, periodOf, notesIn };

```

---

## `__system/queryjs/triada-inbox.js`

```javascript
// TRIADA inbox: open tasks tagged #inbox across the vault, grouped by note.
// Pull ONE item into today; the three outcomes stay in view.
// Vault-wide on purpose: items are captured into any note. Capped at
// MAX_NOTES notes so a large vault stays readable.

const MAX_NOTES = 20;
const isInbox = t =>
  !t.completed && /(^|\s)#inbox\b/i.test(t.text) && t.text.replace(/#inbox\b/gi, '').trim() !== '';
// One extra note tells whether the cap was hit.
const found = kb.pages().where(p => p.file.tasks.some(isInbox)).limit(MAX_NOTES + 1);
const capped = found.length > MAX_NOTES;
const pages = found.limit(MAX_NOTES);

const total = pages.reduce((n, p) => n + p.file.tasks.filter(isInbox).length, 0);
kb.header(4, `Inbox (${total}${capped ? '+' : ''})`);

if (total === 0) {
  kb.paragraph('Inbox zero.');
  return;
}

if (capped) {
  kb.paragraph(`*Showing the first ${MAX_NOTES} notes with inbox items. Process these to see the rest.*`);
}

for (const p of pages) {
  kb.paragraph('');
  kb.header(5, p.file.link);
  kb.taskList(p.file.tasks.filter(isInbox).map(t => ({
    text: t.text.replace(/\s*#inbox\b/gi, '').trim(),
    completed: false,
  })));
}

```

---

## `__system/queryjs/triada-moved.js`

```javascript
// "Why not" row rollup: how many days in the current week had movement,
// compared with the previous week. Reads the `moved` property written by
// the daily template's meta-bind select ("none" or empty = no movement).

await kb.view('__system/queryjs/_shared-triada');
const { periodOf, notesIn } = window.__triada;

const range = periodOf(kb.current(), 'week');
if (!range) {
  kb.paragraph('*No `created` date on this note.*');
  return;
}

const movedDays = (start, end) =>
  notesIn('type/journal/daily', start, end)
    .where(p => p.moved && p.moved !== 'none').length;

const thisWeek = movedDays(range[0], range[1]);
const lastWeek = movedDays(range[0].minus({ days: 7 }), range[1].minus({ days: 7 }));
const delta = thisWeek - lastWeek;

kb.ui.cards([
  { label: 'Days moved', value: `${thisWeek}/7`, color: 'green', icon: '🏃' },
  { label: 'Last week', value: `${lastWeek}/7`, color: 'gray', icon: '↩️' },
  { label: 'Change', value: delta > 0 ? `+${delta}` : `${delta}`, color: delta >= 0 ? 'green' : 'orange', icon: '📈' },
], { columns: 3 });

```

---

## `__system/queryjs/triada-parent-outcomes.js`

```javascript
// Shows the three outcomes of the period above the current note, so the
// day keeps the week in view, the week keeps the month, and so on.
//
//   kb.view('__system/queryjs/triada-parent-outcomes', {
//     unit: 'week',                      // period of the parent note
//     parentTag: 'type/journal/weekly',
//     parentLabel: 'Week',
//   })

await kb.view('__system/queryjs/_shared-triada');
const { outcomesOf, stripTag, periodOf, notesIn } = window.__triada;
const { unit, parentTag, parentLabel } = input;

const range = periodOf(kb.current(), unit);
if (!range) {
  kb.paragraph('*No `created` date on this note.*');
  return;
}

const parent = notesIn(parentTag, range[0], range[1]).first();
if (!parent) {
  kb.paragraph(`*No ${parentLabel.toLowerCase()} note yet. Create it and write its three outcomes.*`);
  return;
}

const outs = outcomesOf(parent);
kb.paragraph(`${parentLabel}: `);
kb.header(5, parent.file.link);
if (outs.length === 0) {
  kb.paragraph(`*The ${parentLabel.toLowerCase()} has no #outcome yet.*`);
} else {
  kb.taskList(outs.map(t => ({ text: stripTag(t.text), completed: t.completed })));
}

```

---

## `__system/queryjs/triada-rollup.js`

```javascript
// TRIADA reflection rollup: lists the child period notes inside the current
// note's period and how many of their three outcomes were shipped.
//
// Used by the weekly (FR), monthly (MR) and quarterly (YR) templates:
//   kb.view('__system/queryjs/triada-rollup', {
//     unit: 'week',                     // period of the current note
//     childTag: 'type/journal/daily',   // child notes to roll up
//     childLabel: 'Day',
//   })

await kb.view('__system/queryjs/_shared-triada');
const { outcomesOf, stripTag, periodOf, notesIn } = window.__triada;
const { unit, childTag, childLabel } = input;

const me = kb.current();
const range = periodOf(me, unit);
if (!range) {
  kb.paragraph('*No `created` date on this note.*');
  return;
}

const children = notesIn(childTag, range[0], range[1]);
if (children.length === 0) {
  kb.paragraph(`No ${childLabel.toLowerCase()} notes in this period yet.`);
} else {
  let shipped = 0;
  let planned = 0;
  let fullHits = 0;
  const rows = children.map(p => {
    const outs = outcomesOf(p);
    const done = outs.filter(t => t.completed).length;
    shipped += done;
    planned += outs.length;
    if (outs.length > 0 && done === outs.length) fullHits++;
    return [p.file.link, `${done}/${outs.length}`, kb.ui.progressBar(done, Math.max(outs.length, 3))];
  });

  kb.ui.cards([
    { label: `${childLabel}s with notes`, value: children.length, color: 'blue', icon: '🗓️' },
    { label: 'Outcomes shipped', value: `${shipped}/${planned}`, color: 'green', icon: '✅' },
    { label: `${childLabel}s with all three`, value: fullHits, color: 'purple', icon: '🎯' },
  ], { columns: 3 });

  kb.ui.table([childLabel, 'Shipped', 'Progress'], rows, {
    align: ['left', 'center', 'left'],
    striped: true,
  });

  const open = children.flatMap(p => outcomesOf(p).filter(t => !t.completed));
  if (open.length > 0) {
    kb.header(4, `Not shipped (${open.length}) — carry, rewrite or drop`);
    kb.list(open.map(t => stripTag(t.text)));
  }
}

// The current note's own three outcomes.
const mine = outcomesOf(me);
kb.header(4, `This ${unit}'s outcomes: ${mine.filter(t => t.completed).length}/${mine.length}`);
if (mine.length > 0) kb.taskList(mine.map(t => ({ text: stripTag(t.text), completed: t.completed })));

```

---

## `templates/TRIADA Daily.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
moved: none
tags:
  - type/journal/daily
---

# <% tp.date.now("ddd DD MMM YYYY") %>

> ◀️ [[<% yesterdayPath %>|Yesterday]] | [[<% tomorrowPath %>|Tomorrow]] ▶️
> 📆 [[<% weekPath %>|Week]] | 🗂️ [[<% monthPath %>|Month]] | 🧭 [[<% quarterPath %>|Quarter]]

**Why not move today?** `INPUT[inlineSelect(option(none,—), option(walk,🚶 walk), option(run,🏃 run), option(gym,🏋️ gym), option(yoga,🧘 yoga), option(other,✨ other)):moved]`

## Three outcomes
> _Past tense, as if already done: "I have shipped X". Three, not five._

- [ ] I have  #outcome
- [ ] I have  #outcome
- [ ] I have  #outcome

## This week's three
```queryjs
kb.view('__system/queryjs/triada-parent-outcomes', { unit: 'week', parentTag: 'type/journal/weekly', parentLabel: 'Week' })
```

## Pulled from the inbox
> _One item at a time, while the three stay in view._

- [ ]

## Journal


```

---

## `templates/TRIADA Mind Sweep.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
tags:
  - type/mind-sweep
---

# Mind sweep · <% tp.date.now("DD MMM YYYY") %>

> _Empty the head. Everything that holds attention goes here as an #inbox task: work, home, people, money, health, ideas, worries. Do not judge or sort yet. The weekly review processes them._

## Work
- [ ]  #inbox

## Home & errands
- [ ]  #inbox

## People
- [ ]  #inbox

## Money & admin
- [ ]  #inbox

## Health
- [ ]  #inbox

## Ideas & someday
- [ ]  #inbox

## Worries
- [ ]  #inbox

```

---

## `templates/TRIADA Monthly.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/monthly
---

# <% tp.date.now("MMMM YYYY") %>

> ◀️ [[<% prevMonthPath %>|Prev Month]] | [[<% nextMonthPath %>|Next Month]] ▶️
> 🧭 [[<% quarterPath %>|Quarter]]

## This quarter's three
```queryjs
kb.view('__system/queryjs/triada-parent-outcomes', { unit: 'quarter', parentTag: 'type/journal/quarterly', parentLabel: 'Quarter' })
```

## Monthly outcomes
> _Three outcomes for the month, each one a step toward the quarter. Past tense._

- [ ] I have  #outcome
- [ ] I have  #outcome
- [ ] I have  #outcome

---

# Monthly reflection (MR)

## Weeks
```queryjs
kb.view('__system/queryjs/triada-rollup', { unit: 'month', childTag: 'type/journal/weekly', childLabel: 'Week' })
```

## Three wins
1.
2.
3.

## What I learned

## What changes next month


---

## Weeks
<% weeklyLinksTable %>

```

---

## `templates/TRIADA Quarterly.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/quarterly
---

# Q<% quarter %> <% year %> · the 12-week year

> ◀️ [[<% prevQuarterPath %>|Prev Quarter]] | [[<% nextQuarterPath %>|Next Quarter]] ▶️

## Yearly outcomes (for these 12 weeks)
> _The quarter is the year. Three outcomes you can point at in 12 weeks and say "I shipped that". A closer outcome is a better outcome._

- [ ] I have  #outcome
- [ ] I have  #outcome
- [ ] I have  #outcome

---

# Yearly reflection (YR)

## Months
```queryjs
kb.view('__system/queryjs/triada-rollup', { unit: 'quarter', childTag: 'type/journal/monthly', childLabel: 'Month' })
```

## Weeks
```queryjs
kb.view('__system/queryjs/triada-rollup', { unit: 'quarter', childTag: 'type/journal/weekly', childLabel: 'Week' })
```

## What I shipped

## What I would not repeat

## What the next 12 weeks are about


---

## Months
<% monthlyLinksTable %>

```

---

## `templates/TRIADA Weekly.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/weekly
---

# Week <% week %> · <% year %>

> ◀️ [[<% prevWeekPath %>|Prev Week]] | [[<% nextWeekPath %>|Next Week]] ▶️
> 🗂️ [[<% monthPath %>|Month]] | 🧭 [[<% quarterPath %>|Quarter]]

## This month's three
```queryjs
kb.view('__system/queryjs/triada-parent-outcomes', { unit: 'month', parentTag: 'type/journal/monthly', parentLabel: 'Month' })
```

## Weekly outcomes (WO)
> _Three outcomes that, by Friday, move the month forward. Past tense._

- [ ] I have  #outcome
- [ ] I have  #outcome
- [ ] I have  #outcome

---

# Friday reflection (FR)
> _Friday evening or Saturday morning, once the week has settled._

## The week in numbers
```queryjs
kb.view('__system/queryjs/triada-rollup', { unit: 'week', childTag: 'type/journal/daily', childLabel: 'Day' })
```

## Movement
```queryjs
kb.view('__system/queryjs/triada-moved')
```

## Three wins
1.
2.
3.

## Three things to improve
1.
2.
3.

## Re-read the week
> _Which outcomes gave you a jolt on re-reading? Which left you flat? A flat one was probably not yours. Rewrite or drop it._


## Weekly review (GTD)
- [ ] Empty the inbox: process every #inbox item (do, schedule, delegate, drop)
- [ ] Run a mind sweep if the head feels full
- [ ] Carry, rewrite or drop each outcome that was not shipped
- [ ] Write next week's three outcomes

## Inbox
```queryjs
kb.view('__system/queryjs/triada-inbox')
```

---

## Days
<% dailyLinksTable %>

```

