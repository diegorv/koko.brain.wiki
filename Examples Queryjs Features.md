# Examples: Queryjs Features

Sample files for the **Queryjs Features** feature.

---

## `__system/queryjs/_shared-open-tasks.js`

```javascript
// Shared renderer for "open tasks from #to-list pages" queries.
// Applies the common task filter + groups-by-file rendering; the caller
// decides which additional predicate (e.g. recency) to combine.
//
// Called via: kb.view('__system/queryjs/_shared-open-tasks', { ... })
//
// Expected `input`:
//   extraFilter:  (page) => boolean — optional, applied in addition to
//                 "has at least one open, non-empty task". Use it for
//                 recency or folder/tag narrowing.
//   emptyMessage: Shown when no page survives the filters.

const { extraFilter, emptyMessage } = input;

const hasOpenTasks = p =>
  p.file.tasks.some(t => !t.completed && t.text.trim() !== "");

let query = kb.pages(`"${kb.current().file.folder}"`)
  .whereTag("to-list")
  .where(hasOpenTasks);
if (typeof extraFilter === 'function') {
  query = query.where(extraFilter);
}
const pages = query.sort(p => p.file.ctime, "asc");

if (pages.length === 0) {
  kb.paragraph(emptyMessage);
  return;
}

const subtitleStyle = "font-size: 11px; opacity: 0.6; margin-bottom: 6px; display: block;";

for (const p of pages) {
  const cdate = kb.date(p.file.ctime).toFormat("dd/MM");
  const mdate = kb.date(p.file.mtime).toFormat("dd/MM/yyyy HH:mm");
  kb.header(4, p.file.link);
  kb.span(`(${cdate} → ${mdate})`, {
    cls: "cm-lp-dvjs-subtitle",
    attr: { style: subtitleStyle },
  });
  kb.taskList(
    p.file.tasks.filter(t => !t.completed && t.text.trim() !== "")
  );
}

```

---

## `__system/queryjs/_shared-period-radar.js`

```javascript
// Shared radar chart + averages table for "periodic" journal notes
// (month / quarter / year rolling up weekly / monthly / quarterly children).
//
// Called via: kb.view('__system/queryjs/_shared-period-radar', { ... })
//
// Expected `input`:
//   fields:       Array<{ key: string, label: string }>
//   tag:          Tag of the child notes to aggregate, e.g. 'type/journal/weekly'
//   periodType:   'month' | 'quarter' | 'year'
//   colors:       string[] — one per dataset (cycles if notes > colors.length)
//   header:       Table header, e.g. 'Monthly Averages'
//   headerRow:    First column label, e.g. 'Area' | 'Practice' | 'Habit'
//   emptyMessage: Shown when no note in the period has any data
//   labelFn:      (note, index) => string — dataset label (e.g. "W17 (20/04)")

const {
  fields,
  tag,
  periodType,
  colors,
  header,
  headerRow,
  emptyMessage,
  labelFn,
} = input;

const current = kb.current();
if (!current?.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const base = kb.tryDate(current.created);
if (!base) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const notes = kb.pages(`"${current.file.folder}"`)
  .whereTag(tag)
  .whereDate('created', base.startOf(periodType), base.endOf(periodType))
  .sort(p => p.created, 'asc')
  .array();

const datasets = notes
  .map((note, i) => {
    const data = fields.map(f => kb.number(note[f.key]));
    if (!data.some(v => v > 0)) return null;
    return { label: labelFn(note, i), data, color: colors[i % colors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph(emptyMessage);
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

kb.header(3, header);

const notesWithData = notes.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;
const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, n) => acc + kb.number(n[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  [headerRow, "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/_shared-weekly-radar.js`

```javascript
// Shared radar chart + averages table for weekly journal notes.
// Aggregates #type/journal/daily notes for the week of the current note,
// mapping each day Mon..Sun positionally.
//
// Called via: kb.view('__system/queryjs/_shared-weekly-radar', { ... })
//
// Expected `input`:
//   fields:       Array<{ key: string, label: string }>
//   header:       Table header, e.g. 'Weekly Averages'
//   headerRow:    First column label, e.g. 'Metric' | 'Habit'
//   emptyMessage: Shown when no day in the week has any data

const { fields, header, headerRow, emptyMessage } = input;

const current = kb.current();
if (!current?.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const weekStart = kb.tryDate(current.created);
if (!weekStart) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const weekEnd = weekStart.plus({ days: 6 });
const daysArr = kb.getDaysInRange(weekStart, weekEnd).array();

const dayColors = [
  'rgba(66,153,225,1)',   // Mon
  'rgba(72,187,120,1)',   // Tue
  'rgba(237,137,54,1)',   // Wed
  'rgba(139,108,239,1)',  // Thu
  'rgba(237,100,166,1)',  // Fri
  'rgba(56,178,172,1)',   // Sat
  'rgba(245,196,66,1)',   // Sun
];
const dayNames = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];

const noteByDay = kb.pages(`"${current.file.folder}"`)
  .whereTag('type/journal/daily')
  .whereDate('created', weekStart, weekEnd)
  .byDate('created', daysArr);

const datasets = noteByDay
  .map((note, i) => {
    if (!note) return null;
    const data = fields.map(f => kb.number(note[f.key]));
    if (!data.some(v => v > 0)) return null;
    return {
      label: `${dayNames[i]} ${daysArr[i].toFormat('dd/MM')}`,
      data,
      color: dayColors[i],
    };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph(emptyMessage);
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

kb.header(3, header);

// Average only over days that have at least one non-zero field — consistent
// with monthly/quarterly/yearly charts (zero-day entries would otherwise
// dilute the weekly average).
const notesWithData = noteByDay.filter(n => n && fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;
const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, n) => acc + kb.number(n[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  [headerRow, "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/meeting-list.js`

```javascript
const current = kb.current();
const dataAtual = kb.tryDate(current.created);
if (!dataAtual) {
	kb.paragraph("*No created date found on this note.*");
	return;
}

const inlinks = current.file.inlinks;
const linkSet = new Set(
	inlinks.map(l => l.path.split("/").pop().replace(".md", ""))
);

const resultado = kb.pages(`"${current.file.folder}"`)
	.whereTag('type/meeting')
	.whereDate('created', dataAtual, dataAtual)
	.where(p => linkSet.has(p.file.basename))
	.sort(p => {
		const dt = kb.tryDate(p.created);
		return dt ? dt.ts : 0;
	});

if (resultado.length === 0) {
	kb.paragraph("No meetings for today.");
} else {
	kb.ui.table(
		["Meeting", "Last Update", "Tags"],
		resultado.map(p => {
			const dt = kb.tryDate(p.created);
			const time = dt ? dt.toFormat("HH:mm") : "—";
			const tags = p.file.tags?.length > 0 ? kb.ui.tags(p.file.tags) : "—";
			return [p.file.link, time, tags];
		}),
		{
			align: ["left", "center", "left"],
			striped: true,
		}
	);
}

```

---

## `__system/queryjs/monthly-practices-chart.js`

```javascript
// Monthly Practices Chart — weekly practices for the month
await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'practice_exercise', label: 'Exercise' },
    { key: 'practice_eating', label: 'Eating' },
    { key: 'practice_sleep', label: 'Sleep' },
    { key: 'practice_journaling', label: 'Journaling' },
    { key: 'practice_inputs', label: 'Inputs' },
    { key: 'practice_focus', label: 'Focus' },
    { key: 'practice_presence', label: 'Presence' },
    { key: 'practice_relationships', label: 'Relationships' },
    { key: 'practice_projects', label: 'Projects' },
    { key: 'practice_outdoors', label: 'Outdoors' },
  ],
  tag: 'type/journal/weekly',
  periodType: 'month',
  colors: [
    'rgba(66,153,225,1)',   // W1
    'rgba(72,187,120,1)',   // W2
    'rgba(237,137,54,1)',   // W3
    'rgba(139,108,239,1)',  // W4
    'rgba(237,100,166,1)',  // W5
  ],
  header: 'Monthly Averages',
  headerRow: 'Practice',
  emptyMessage: "*No practices data found for this month.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? `W${d.weekNumber} (${d.toFormat('dd/MM')})` : `Week ${i + 1}`;
  },
});

```

---

## `__system/queryjs/monthly-satisfaction-chart.js`

```javascript
// Monthly Satisfaction Chart — weekly life satisfaction for the month
await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'satisfaction_health', label: 'Health' },
    { key: 'satisfaction_finances', label: 'Finances' },
    { key: 'satisfaction_work', label: 'Work' },
    { key: 'satisfaction_growth', label: 'Growth' },
    { key: 'satisfaction_partner', label: 'Partner' },
    { key: 'satisfaction_social', label: 'Social' },
    { key: 'satisfaction_fun', label: 'Fun' },
    { key: 'satisfaction_purpose', label: 'Purpose' },
  ],
  tag: 'type/journal/weekly',
  periodType: 'month',
  colors: [
    'rgba(66,153,225,1)',   // W1
    'rgba(72,187,120,1)',   // W2
    'rgba(237,137,54,1)',   // W3
    'rgba(139,108,239,1)',  // W4
    'rgba(237,100,166,1)',  // W5
  ],
  header: 'Monthly Averages',
  headerRow: 'Area',
  emptyMessage: "*No satisfaction data found for this month.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? `W${d.weekNumber} (${d.toFormat('dd/MM')})` : `Week ${i + 1}`;
  },
});

```

---

## `__system/queryjs/note-shortlist.js`

```javascript
// Curated link list demonstrating kb.list with KBLink items, plus
// kb.fileLink for hand-built links and kb.page for fetching a specific
// note by path. kb.list renders KBLink entries as clickable wikilinks
// while keeping plain strings as plain bullets.

const items = [];

// 1. Hand-built link to a known path (custom display text).
items.push(kb.fileLink("Inbox/README.md", false, "📥 Inbox README"));

// 2. Link to the current note.
const current = kb.current();
items.push(current.file.link);

// 3. Pages in this note's folder matching a tag, top 5 most recently edited.
const recentMeetings = kb.pages(`"${current.file.folder}"`)
	.whereTag('type/meeting')
	.sort(p => -kb.number(p.file.mtime))
	.slice(0, 5);
for (const p of recentMeetings) items.push(p.file.link);

// 4. Plain strings still work — they render as non-clickable bullets.
items.push("(end of shortlist)");

kb.list(items);

// 5. Demonstrate kb.page directly: pull a single page by path and render
//    a header that links back to it. kb.page returns undefined if the
//    note doesn't exist.
const readme = kb.page("README.md");
if (readme) {
	kb.header(3, readme.file.link);
	kb.paragraph(`Last touched: ${readme.file.mtime ?? "(unknown)"}`);
}

```

---

## `__system/queryjs/open-tasks.js`

```javascript
// Open Tasks — incomplete tasks from #to-list pages, grouped by file
await kb.view('__system/queryjs/_shared-open-tasks', {
  emptyMessage: "No open tasks found.",
});

```

---

## `__system/queryjs/project-progress-bars.js`

```javascript
// Project progress table using kb.ui.progressBar inside table cells.
// `progressBar` returns a *string* (unicode bar), so it composes with
// kb.ui.table and the regular kb.table render path.

const projects = kb.pages(`"${kb.current().file.folder}"`)
	.whereTag('type/project')
	.sort(p => -kb.number(p.progress));

if (projects.length === 0) {
	kb.paragraph("No notes tagged #type/project in this folder.");
} else {
	kb.ui.table(
		["Project", "Status", "Progress"],
		projects.map(p => {
			const value = Math.max(0, Math.min(100, kb.number(p.progress)));
			return [
				p.file.link,
				p.status ?? '—',
				kb.ui.progressBar(value, 100, { width: 18, showValue: true }),
			];
		}),
		{
			align: ['left', 'left', 'left'],
			striped: true,
		},
	);
}

```

---

## `__system/queryjs/project-status-cards.js`

```javascript
// Status board — one card per project, colored by status.
// Demonstrates kb.ui.statusCards with a custom color map and subtitles
// pulled from tags.

const projects = kb.pages(`"${kb.current().file.folder}"`)
	.whereTag('type/project')
	.sort(p => p.status || 'zz-unknown');

if (projects.length === 0) {
	kb.paragraph("No notes tagged #type/project in this folder yet.");
} else {
	kb.ui.statusCards(
		projects.map(p => ({
			title: p.file.basename,
			status: p.status ?? 'unknown',
			subtitle: p.file.tags.filter(t => t !== 'type/project').join(' · ') || '—',
		})).array(),
		{
			colors: {
				active:    { bg: 'rgba(34,197,94,0.12)',  border: 'rgba(34,197,94,0.6)' },
				blocked:   { bg: 'rgba(239,68,68,0.12)',  border: 'rgba(239,68,68,0.6)' },
				review:    { bg: 'rgba(234,179,8,0.12)',  border: 'rgba(234,179,8,0.6)' },
				done:      { bg: 'rgba(148,163,184,0.12)', border: 'rgba(148,163,184,0.6)' },
				unknown:   { bg: 'rgba(100,116,139,0.08)', border: 'rgba(100,116,139,0.4)' },
			},
		},
	);
}

```

---

## `__system/queryjs/quarterly-practices-chart.js`

```javascript
// Quarterly Practices Chart — monthly practices for the quarter
await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'practice_exercise', label: 'Exercise' },
    { key: 'practice_eating', label: 'Eating' },
    { key: 'practice_sleep', label: 'Sleep' },
    { key: 'practice_journaling', label: 'Journaling' },
    { key: 'practice_inputs', label: 'Inputs' },
    { key: 'practice_focus', label: 'Focus' },
    { key: 'practice_presence', label: 'Presence' },
    { key: 'practice_relationships', label: 'Relationships' },
    { key: 'practice_projects', label: 'Projects' },
    { key: 'practice_outdoors', label: 'Outdoors' },
  ],
  tag: 'type/journal/monthly',
  periodType: 'quarter',
  colors: [
    'rgba(66,153,225,1)',   // M1
    'rgba(72,187,120,1)',   // M2
    'rgba(237,137,54,1)',   // M3
  ],
  header: 'Quarterly Averages',
  headerRow: 'Practice',
  emptyMessage: "*No practices data found for this quarter.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? d.toFormat('MMMM') : `Month ${i + 1}`;
  },
});

```

---

## `__system/queryjs/quarterly-satisfaction-chart.js`

```javascript
// Quarterly Satisfaction Chart — monthly life satisfaction for the quarter
await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'satisfaction_health', label: 'Health' },
    { key: 'satisfaction_finances', label: 'Finances' },
    { key: 'satisfaction_work', label: 'Work' },
    { key: 'satisfaction_growth', label: 'Growth' },
    { key: 'satisfaction_partner', label: 'Partner' },
    { key: 'satisfaction_social', label: 'Social' },
    { key: 'satisfaction_fun', label: 'Fun' },
    { key: 'satisfaction_purpose', label: 'Purpose' },
  ],
  tag: 'type/journal/monthly',
  periodType: 'quarter',
  colors: [
    'rgba(66,153,225,1)',   // M1
    'rgba(72,187,120,1)',   // M2
    'rgba(237,137,54,1)',   // M3
  ],
  header: 'Quarterly Averages',
  headerRow: 'Area',
  emptyMessage: "*No satisfaction data found for this quarter.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? d.toFormat('MMMM') : `Month ${i + 1}`;
  },
});

```

---

## `__system/queryjs/recent-edits-timeline.js`

```javascript
// Recent edits in this note's folder — chronological feed grouped by day.
// Demonstrates kb.ui.timeline. Uses the file mtime to date each entry and
// kb.tryDate to skip entries without a parseable timestamp.

const recent = kb.pages(`"${kb.current().file.folder}"`)
	.sort(p => -kb.number(p.file.mtime))   // newest first
	.slice(0, 20)
	.map(p => {
		const dt = kb.tryDate(p.file.mtime);
		if (!dt) return null;
		return {
			date: dt.toFormat("yyyy-MM-dd"),
			title: p.file.basename,
			subtitle: p.file.folder || '(root)',
			dotColor: p.file.tags.includes('important')
				? 'rgba(239,68,68,0.9)'
				: undefined,
		};
	})
	.array()
	.filter(Boolean);

if (recent.length === 0) {
	kb.paragraph("No recently edited notes.");
} else {
	kb.ui.timeline(recent);
}

```

---

## `__system/queryjs/recent-open-tasks.js`

```javascript
// Recent Open Tasks — incomplete tasks from #to-list pages created in the last 7 days
const sevenDaysAgo = kb.date().minus({ days: 7 }).ts;

await kb.view('__system/queryjs/_shared-open-tasks', {
  extraFilter: p => p.file.ctime >= sevenDaysAgo,
  emptyMessage: "No open tasks from the last 7 days.",
});

```

---

## `__system/queryjs/tag-count.js`

```javascript
// Tag Count Table — lists the tags in this note's folder sorted by occurrence count
const counts = kb.pages(`"${kb.current().file.folder}"`)
	.flatMap(p => p.file.tags)
	.countBy();

const sorted = Object.entries(counts)
	.sort((a, b) => b[1] - a[1])
	.slice(0, 200);

if (sorted.length === 0) {
	kb.paragraph("No tags found.");
} else {
	kb.table(
		["Tag", "Count"],
		sorted.map(([tag, count]) => ["#" + tag, count])
	);
}

```

---

## `__system/queryjs/tag-heatmap.js`

```javascript
// Tag intensity heatmap — color-scaled grid of every tag in this note's folder
// sized by note count. Demonstrates kb.ui.heatmap (the non-calendar
// variant). Use the calendar versions (kb.ui.heatmapCalendar /
// yearlyCalendar) when the axis is dates; use this one for arbitrary
// categorical data.

const counts = new Map();
for (const tag of kb.pages(`"${kb.current().file.folder}"`).flatMap(p => p.file.tags).array()) {
	counts.set(tag, (counts.get(tag) ?? 0) + 1);
}

const items = Array.from(counts.entries())
	.map(([tag, count]) => ({ tag, count }))
	.sort((a, b) => b.count - a.count)
	.slice(0, 24);

if (items.length === 0) {
	kb.paragraph("No tags to plot.");
} else {
	kb.ui.heatmap(items, {
		value: (it) => it.count,
		label: (it) => it.tag,
		tooltip: (it) => `${it.tag}: ${it.count} note${it.count === 1 ? '' : 's'}`,
		cellSize: 80,
		showLegend: true,
	});
}

```

---

## `__system/queryjs/vault-overview-cards.js`

```javascript
// Overview dashboard for the notes in this note's folder.
// Demonstrates kb.ui.cards for at-a-glance metrics with mixed icons and
// preset color names.

const allPages = kb.pages(`"${kb.current().file.folder}"`);
const totalNotes = allPages.length;
const projects = allPages.whereTag('type/project').length;
const meetings = allPages.whereTag('type/meeting').length;
const openTasks = allPages.flatMap(p => p.file.tasks.filter(t => !t.completed)).length;
const distinctTags = allPages.flatMap(p => p.file.tags).distinct().length;

kb.ui.cards([
	{ label: "Notes", value: totalNotes, icon: "📒", color: "blue" },
	{ label: "Projects", value: projects, icon: "🚀", color: "purple" },
	{ label: "Meetings", value: meetings, icon: "🤝", color: "orange" },
	{ label: "Open tasks", value: openTasks, icon: "🛠️", color: openTasks > 20 ? "red" : "green" },
	{ label: "Tags", value: distinctTags, icon: "🏷️", color: "gray" },
], { columns: 5 });

```

---

## `__system/queryjs/vault-tag-cloud.js`

```javascript
// Tag cloud — every tag in this note's folder, sized by usage count.
// Demonstrates kb.ui.tagCloud. Pass either a string[] (it counts for you)
// or a Record<tag, count> (manual control).

const tagCounts = new Map();
for (const tag of kb.pages(`"${kb.current().file.folder}"`).flatMap(p => p.file.tags).array()) {
	tagCounts.set(tag, (tagCounts.get(tag) ?? 0) + 1);
}

if (tagCounts.size === 0) {
	kb.paragraph("No tags in this folder yet.");
} else {
	kb.ui.tagCloud(Object.fromEntries(tagCounts), {
		minFontSize: 12,
		maxFontSize: 30,
		color: "rgba(124,58,237,0.18)",
		showCount: true,
	});
}

```

---

## `__system/queryjs/weekly-habits-chart.js`

```javascript
// Weekly Habits Chart — daily Body & Mind habits (radar + averages)
await kb.view('__system/queryjs/_shared-weekly-radar', {
  fields: [
    { key: 'life_track_health_water', label: 'Water' },
    { key: 'life_track_health_meditation', label: 'Meditation' },
    { key: 'life_track_health_exercices', label: 'Exercise' },
    { key: 'life_track_agenda_review', label: 'Agenda Review' },
  ],
  header: 'Weekly Averages',
  headerRow: 'Habit',
  emptyMessage: "*No habits data found for this week.*",
});

```

---

## `__system/queryjs/weekly-meeting-list.js`

```javascript
const current = kb.current();
const created = kb.tryDate(current.created);
if (!created) {
	kb.paragraph("*No created date found on this note.*");
	return;
}

// Roll back to Monday of the same week
const startDate = created.startOf('week');
const endDate = startDate.plus({ days: 6 });

const resultado = kb.pages(`"${current.file.folder}"`)
	.whereTag('type/meeting', 'type/capture-notes')
	.whereDate('created', startDate, endDate)
	.sort(p => {
		const dt = kb.tryDate(p.created);
		return dt ? dt.ts : 0;
	});

if (resultado.length === 0) {
	kb.paragraph("No meetings this week.");
} else {
	kb.ui.table(
		["Meeting", "Date", "Tags"],
		resultado.map(p => {
			const dt = kb.tryDate(p.created);
			const date = dt ? dt.toFormat("dd/MM HH:mm") : "—";
			const tags = p.file.tags?.length > 0 ? kb.ui.tags(p.file.tags) : "—";
			return [p.file.link, date, tags];
		}),
		{
			align: ["left", "center", "left"],
			striped: true,
		}
	);
}

```

---

## `__system/queryjs/weekly-wellness-chart.js`

```javascript
// Weekly Wellness Chart — daily wellness metrics (radar + averages)
await kb.view('__system/queryjs/_shared-weekly-radar', {
  fields: [
    { key: 'life_track_sleep_quality', label: 'Sleep' },
    { key: 'life_track_energy', label: 'Energy' },
    { key: 'life_track_mood', label: 'Mood' },
    { key: 'life_track_health_water', label: 'Water' },
    { key: 'life_track_health_meditation', label: 'Meditation' },
    { key: 'life_track_health_exercices', label: 'Exercise' },
  ],
  header: 'Weekly Averages',
  headerRow: 'Metric',
  emptyMessage: "*No tracking data found for this week.*",
});

```

---

## `__system/queryjs/yearly-exercise-heatmap.js`

```javascript
// Yearly Exercise Heatmap — red palette, emoji on high-intensity days
const ref = kb.tryDate(kb.current().created) ?? kb.date();
const year = ref.year;

const dailies = kb.pages(`"${kb.current().file.folder}"`)
  .whereTag('type/journal/daily')
  .whereDate('created', ref.startOf('year'), ref.endOf('year'));

if (dailies.length === 0) {
  kb.paragraph(`*No daily notes found for ${year}.*`);
  return;
}

kb.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = kb.tryDate(p.created);
    const val = kb.number(p.life_track_health_exercices);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: val,
      color: 'red',
      content: val >= 4 ? '💪' : '',
    };
  }).array(),
  {
    year,
    colors: {
      red: ['#ff9e82', '#ff7b55', '#ff4d1a', '#e73400', '#bd2a00'],
    },
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
);

```

---

## `__system/queryjs/yearly-exercise-vertical.js`

```javascript
// Yearly Exercise — Vertical calendar with emoji on intense workout days
const ref = kb.tryDate(kb.current().created) ?? kb.date();
const year = ref.year;

const dailies = kb.pages(`"${kb.current().file.folder}"`)
  .whereTag('type/journal/daily')
  .whereDate('created', ref.startOf('year'), ref.endOf('year'));

if (dailies.length === 0) {
  kb.paragraph(`*No daily notes found for ${year}.*`);
  return;
}

kb.ui.yearlyCalendar(
  dailies.map(p => {
    const dt = kb.tryDate(p.created);
    const val = kb.number(p.life_track_health_exercices);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: val,
      color: 'red',
      content: val >= 4 ? '💪' : '',
    };
  }).array(),
  {
    year,
    colors: {
      red: ['#ff9e82', '#ff7b55', '#ff4d1a', '#e73400', '#bd2a00'],
    },
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
);

```

---

## `__system/queryjs/yearly-practices-by-month.js`

```javascript
// Yearly Practices by Month — monthly practices for the year
await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'practice_exercise', label: 'Exercise' },
    { key: 'practice_eating', label: 'Eating' },
    { key: 'practice_sleep', label: 'Sleep' },
    { key: 'practice_journaling', label: 'Journaling' },
    { key: 'practice_inputs', label: 'Inputs' },
    { key: 'practice_focus', label: 'Focus' },
    { key: 'practice_presence', label: 'Presence' },
    { key: 'practice_relationships', label: 'Relationships' },
    { key: 'practice_projects', label: 'Projects' },
    { key: 'practice_outdoors', label: 'Outdoors' },
  ],
  tag: 'type/journal/monthly',
  periodType: 'year',
  colors: [
    'rgba(66,153,225,1)',    // Jan
    'rgba(72,187,120,1)',    // Feb
    'rgba(237,137,54,1)',    // Mar
    'rgba(139,108,239,1)',   // Apr
    'rgba(237,100,166,1)',   // May
    'rgba(56,178,172,1)',    // Jun
    'rgba(245,196,66,1)',    // Jul
    'rgba(160,95,210,1)',    // Aug
    'rgba(236,72,153,1)',    // Sep
    'rgba(99,179,237,1)',    // Oct
    'rgba(154,205,50,1)',    // Nov
    'rgba(255,140,105,1)',   // Dec
  ],
  header: 'Yearly Averages (Monthly)',
  headerRow: 'Practice',
  emptyMessage: "*No practices data found for this year.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? d.toFormat('MMM') : `Month ${i + 1}`;
  },
});

```

---

## `__system/queryjs/yearly-practices-by-quarter.js`

```javascript
// Yearly Practices by Quarter — quarterly practices for the year
const quarterNames = ['Q1', 'Q2', 'Q3', 'Q4'];

await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'practice_exercise', label: 'Exercise' },
    { key: 'practice_eating', label: 'Eating' },
    { key: 'practice_sleep', label: 'Sleep' },
    { key: 'practice_journaling', label: 'Journaling' },
    { key: 'practice_inputs', label: 'Inputs' },
    { key: 'practice_focus', label: 'Focus' },
    { key: 'practice_presence', label: 'Presence' },
    { key: 'practice_relationships', label: 'Relationships' },
    { key: 'practice_projects', label: 'Projects' },
    { key: 'practice_outdoors', label: 'Outdoors' },
  ],
  tag: 'type/journal/quarterly',
  periodType: 'year',
  colors: [
    'rgba(66,153,225,1)',   // Q1
    'rgba(72,187,120,1)',   // Q2
    'rgba(237,137,54,1)',   // Q3
    'rgba(139,108,239,1)',  // Q4
  ],
  header: 'Yearly Averages',
  headerRow: 'Practice',
  emptyMessage: "*No practices data found for this year.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? `${quarterNames[d.quarter - 1]} ${d.year}` : `Q${i + 1}`;
  },
});

```

---

## `__system/queryjs/yearly-satisfaction-by-month.js`

```javascript
// Yearly Satisfaction by Month — monthly life satisfaction for the year
await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'satisfaction_health', label: 'Health' },
    { key: 'satisfaction_finances', label: 'Finances' },
    { key: 'satisfaction_work', label: 'Work' },
    { key: 'satisfaction_growth', label: 'Growth' },
    { key: 'satisfaction_partner', label: 'Partner' },
    { key: 'satisfaction_social', label: 'Social' },
    { key: 'satisfaction_fun', label: 'Fun' },
    { key: 'satisfaction_purpose', label: 'Purpose' },
  ],
  tag: 'type/journal/monthly',
  periodType: 'year',
  colors: [
    'rgba(66,153,225,1)',    // Jan
    'rgba(72,187,120,1)',    // Feb
    'rgba(237,137,54,1)',    // Mar
    'rgba(139,108,239,1)',   // Apr
    'rgba(237,100,166,1)',   // May
    'rgba(56,178,172,1)',    // Jun
    'rgba(245,196,66,1)',    // Jul
    'rgba(160,95,210,1)',    // Aug
    'rgba(236,72,153,1)',    // Sep
    'rgba(99,179,237,1)',    // Oct
    'rgba(154,205,50,1)',    // Nov
    'rgba(255,140,105,1)',   // Dec
  ],
  header: 'Yearly Averages (Monthly)',
  headerRow: 'Area',
  emptyMessage: "*No satisfaction data found for this year.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? d.toFormat('MMM') : `Month ${i + 1}`;
  },
});

```

---

## `__system/queryjs/yearly-satisfaction-by-quarter.js`

```javascript
// Yearly Satisfaction by Quarter — quarterly life satisfaction for the year
const quarterNames = ['Q1', 'Q2', 'Q3', 'Q4'];

await kb.view('__system/queryjs/_shared-period-radar', {
  fields: [
    { key: 'satisfaction_health', label: 'Health' },
    { key: 'satisfaction_finances', label: 'Finances' },
    { key: 'satisfaction_work', label: 'Work' },
    { key: 'satisfaction_growth', label: 'Growth' },
    { key: 'satisfaction_partner', label: 'Partner' },
    { key: 'satisfaction_social', label: 'Social' },
    { key: 'satisfaction_fun', label: 'Fun' },
    { key: 'satisfaction_purpose', label: 'Purpose' },
  ],
  tag: 'type/journal/quarterly',
  periodType: 'year',
  colors: [
    'rgba(66,153,225,1)',   // Q1
    'rgba(72,187,120,1)',   // Q2
    'rgba(237,137,54,1)',   // Q3
    'rgba(139,108,239,1)',  // Q4
  ],
  header: 'Yearly Averages',
  headerRow: 'Area',
  emptyMessage: "*No satisfaction data found for this year.*",
  labelFn: (note, i) => {
    const d = kb.tryDate(note.created);
    return d ? `${quarterNames[d.quarter - 1]} ${d.year}` : `Q${i + 1}`;
  },
});

```

---

## `__system/queryjs/yearly-sleep-heatmap.js`

```javascript
// Yearly Sleep Quality Heatmap — GitHub-style calendar colored by sleep_quality
const ref = kb.tryDate(kb.current().created) ?? kb.date();
const year = ref.year;

const dailies = kb.pages(`"${kb.current().file.folder}"`)
  .whereTag('type/journal/daily')
  .whereDate('created', ref.startOf('year'), ref.endOf('year'));

if (dailies.length === 0) {
  kb.paragraph(`*No daily notes found for ${year}.*`);
  return;
}

kb.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = kb.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: kb.number(p.life_track_sleep_quality),
    };
  }).array(),
  {
    year,
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
);

```

---

## `__system/queryjs/yearly-sleep-vertical.js`

```javascript
// Yearly Sleep Quality — Vertical calendar (months as columns, days as rows)
const ref = kb.tryDate(kb.current().created) ?? kb.date();
const year = ref.year;

const dailies = kb.pages(`"${kb.current().file.folder}"`)
  .whereTag('type/journal/daily')
  .whereDate('created', ref.startOf('year'), ref.endOf('year'));

if (dailies.length === 0) {
  kb.paragraph(`*No daily notes found for ${year}.*`);
  return;
}

kb.ui.yearlyCalendar(
  dailies.map(p => {
    const dt = kb.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: kb.number(p.life_track_sleep_quality),
    };
  }).array(),
  {
    year,
    colors: {
      default: ['#dbeafe', '#93c5fd', '#3b82f6', '#1d4ed8', '#1e3a8a'],
    },
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
);

```

---

## `__system/queryjs/yearly-wellness-heatmap.js`

```javascript
// Yearly Wellness Heatmap — average of all life_track metrics per day
const ref = kb.tryDate(kb.current().created) ?? kb.date();
const year = ref.year;

const dailies = kb.pages(`"${kb.current().file.folder}"`)
  .whereTag('type/journal/daily')
  .whereDate('created', ref.startOf('year'), ref.endOf('year'));

if (dailies.length === 0) {
  kb.paragraph(`*No daily notes found for ${year}.*`);
  return;
}

const fields = [
  'life_track_sleep_quality',
  'life_track_energy',
  'life_track_mood',
  'life_track_health_water',
  'life_track_health_meditation',
  'life_track_health_exercices',
];

kb.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = kb.tryDate(p.created);
    const values = fields.map(f => kb.number(p[f]));
    const avg = values.reduce((a, b) => a + b, 0) / values.length;
    return {
      date: dt ? dt.toISODate() : '',
      intensity: Math.round(avg * 10) / 10,
      color: avg >= 4 ? 'green' : avg >= 2.5 ? 'yellow' : 'red',
    };
  }).array(),
  {
    year,
    colors: {
      green: ['#c6e48b', '#7bc96f', '#49af5d', '#2e8840', '#196127'],
      yellow: ['#fff3bf', '#ffe066', '#ffd43b', '#fab005', '#e67700'],
      red: ['#ff9e82', '#ff7b55', '#ff4d1a', '#e73400', '#bd2a00'],
    },
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
);

```

---

## `daily-2026-01-05.md`

```markdown
---
created: 2026-01-05
tags:
  - type/journal/daily
life_track_sleep_quality: 3
life_track_energy: 3
life_track_mood: 3
life_track_health_water: 2
life_track_health_meditation: 0
life_track_health_exercices: 0
---

# Monday 05/01

Volta das ferias. Ainda ajustando o ritmo.

```

---

## `daily-2026-01-08.md`

```markdown
---
created: 2026-01-08
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 4
life_track_mood: 4
life_track_health_water: 4
life_track_health_meditation: 3
life_track_health_exercices: 3
---

# Thursday 08/01

Bom dia. Retomei a rotina de meditacao e academia.

```

---

## `daily-2026-01-12.md`

```markdown
---
created: 2026-01-12
tags:
  - type/journal/daily
life_track_sleep_quality: 2
life_track_energy: 2
life_track_mood: 2
life_track_health_water: 3
life_track_health_meditation: 1
life_track_health_exercices: 0
---

# Monday 12/01

Domingo de ressaca. Nao fiz nada produtivo.

```

---

## `daily-2026-01-15.md`

```markdown
---
created: 2026-01-15
tags:
  - type/journal/daily
life_track_sleep_quality: 5
life_track_energy: 4
life_track_mood: 5
life_track_health_water: 5
life_track_health_meditation: 4
life_track_health_exercices: 5
---

# Thursday 15/01

Dia excelente. Treino pesado, dormi super bem ontem. Humor top.

```

---

## `daily-2026-01-20.md`

```markdown
---
created: 2026-01-20
tags:
  - type/journal/daily
life_track_sleep_quality: 3
life_track_energy: 3
life_track_mood: 4
life_track_health_water: 4
life_track_health_meditation: 2
life_track_health_exercices: 3
---

# Tuesday 20/01

Dia normal. Caminhada ao inves de academia.

```

---

## `daily-2026-01-25.md`

```markdown
---
created: 2026-01-25
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 5
life_track_mood: 5
life_track_health_water: 5
life_track_health_meditation: 5
life_track_health_exercices: 4
---

# Sunday 25/01

Domingo ativo. Trilha de manha, meditacao longa a tarde.

```

---

## `daily-2026-02-09.md`

```markdown
---
created: 2026-02-09
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 3
life_track_mood: 4
life_track_health_water: 5
life_track_health_meditation: 2
life_track_health_exercices: 0
---

# Monday 09/02

Inicio de semana. Dormi bem, dia produtivo. Esqueci de fazer exercicio.

```

---

## `daily-2026-02-10.md`

```markdown
---
created: 2026-02-10
tags:
  - type/journal/daily
life_track_sleep_quality: 3
life_track_energy: 4
life_track_mood: 4
life_track_health_water: 4
life_track_health_meditation: 3
life_track_health_exercices: 4
---

# Tuesday 10/02

Dia bom. Fiz academia pela manha, meditei 15min.

```

---

## `daily-2026-02-11.md`

```markdown
---
created: 2026-02-11
tags:
  - type/journal/daily
life_track_sleep_quality: 2
life_track_energy: 2
life_track_mood: 3
life_track_health_water: 3
life_track_health_meditation: 0
life_track_health_exercices: 0
---

# Wednesday 11/02

Noite mal dormida. Dia cansativo, sem energia pra treinar.

```

---

## `daily-2026-02-12.md`

```markdown
---
created: 2026-02-12
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 4
life_track_mood: 5
life_track_health_water: 5
life_track_health_meditation: 4
life_track_health_exercices: 5
---

# Thursday 12/02

Melhor dia da semana! Treino pesado, meditacao longa, humor otimo.

```

---

## `daily-2026-02-13.md`

```markdown
---
created: 2026-02-13
tags:
  - type/journal/daily
life_track_sleep_quality: 3
life_track_energy: 3
life_track_mood: 4
life_track_health_water: 4
life_track_health_meditation: 2
life_track_health_exercices: 3
---

# Friday 13/02

> Open `queryjs-features/` as its own vault to run the `kb.view()` blocks in this note:
> `kb.view()` loads a script by its path from the vault root (`__system/queryjs/...`), so
> nested in another vault they do not load. The queries read only notes in this folder.

Sexta-feira 13! Dia tranquilo, academia leve. Reunioes produtivas.

Reunioes de hoje:
- [[meeting-standup-feb13]]
- [[meeting-retro-feb13]]

## Meeting List (via kb.view)

```queryjs
await kb.view("__system/queryjs/meeting-list")
```

## Meeting List (inline)

```queryjs
const tagPrefixo = "type/meeting";
const meetings = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.file.tags && p.file.tags.some(t => t.includes(tagPrefixo)))

kb.header(3, `Todas as reunioes (${meetings.length})`)
kb.list(meetings.file.link)
```

```

---

## `daily-2026-02-14.md`

```markdown
---
created: 2026-02-14
tags:
  - type/journal/daily
life_track_sleep_quality: 5
life_track_energy: 5
life_track_mood: 5
life_track_health_water: 5
life_track_health_meditation: 5
life_track_health_exercices: 4
---

# Saturday 14/02

Dia dos namorados + sabado. Tudo nota maxima, dia perfeito.

## Tasks #to-list
- [x] Comprar flores
- [x] Reservar restaurante
- [ ] Escrever carta

```

---

## `daily-2026-02-15.md`

```markdown
---
created: 2026-02-15
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 3
life_track_mood: 4
life_track_health_water: 3
life_track_health_meditation: 1
life_track_health_exercices: 0
---

# Sunday 15/02

Domingo de descanso. Leitura e netflix.

```

---

## `dashboard.md`

```markdown
---
type: dashboard
tags: [dashboard]
---

# Vault dashboard

> Open `queryjs-features/` as its own vault to run the `kb.view()` blocks in this note:
> `kb.view()` loads a script by its path from the vault root (`__system/queryjs/...`), so
> nested in another vault they do not load. The queries read only notes in this folder.

A reusable dashboard that composes the new scripts in `__system/queryjs/`.
Open this note in Kokobrain to see everything render at once.

## Overview cards

```queryjs
kb.view("__system/queryjs/vault-overview-cards");
```

## Recent edits

```queryjs
kb.view("__system/queryjs/recent-edits-timeline");
```

## Projects

```queryjs
kb.view("__system/queryjs/project-status-cards");
```

```queryjs
kb.view("__system/queryjs/project-progress-bars");
```

## Tags

```queryjs
kb.view("__system/queryjs/vault-tag-cloud");
```

```queryjs
kb.view("__system/queryjs/tag-heatmap");
```

## Shortlist

```queryjs
kb.view("__system/queryjs/note-shortlist");
```

```

---

## `meeting-planning-feb10.md`

```markdown
---
created: 2026-02-10
tags:
  - type/meeting
  - team/product
---

# Sprint Planning 10/02

Referencia: [[daily-2026-02-10]]

## Objetivos da Sprint 15
- Implementar QueryJS plugin
- Refatorar canvas nodes
- Adicionar suporte a Windows

## Story Points: 34

```

---

## `meeting-retro-feb13.md`

```markdown
---
created: 2026-02-13
tags:
  - type/meeting
  - team/engineering
---

# Retrospectiva Sprint 14

Referencia: [[daily-2026-02-13]]

## O que foi bom
- Deploy automatico funcionou sem problemas
- Code review mais rapido

## O que melhorar
- Documentacao de APIs
- Testes E2E mais estaveis

```

---

## `meeting-standup-feb13.md`

```markdown
---
created: 2026-02-13
tags:
  - type/meeting
  - team/engineering
---

# Standup 13/02

Referencia: [[daily-2026-02-13]]

## Participantes
- Diego
- Ana
- Carlos

## Discussao
- Sprint progress: 70% concluido
- Blocker: API de pagamentos fora do ar
- Proximo passo: investigar com time de infra

```

---

## `monthly-2026-02.md`

```markdown
---
created: 2026-02-01
tags:
  - type/journal/monthly
satisfaction_health: 4
satisfaction_finances: 3
satisfaction_work: 4
satisfaction_growth: 5
satisfaction_partner: 5
satisfaction_social: 3
satisfaction_fun: 3
satisfaction_purpose: 4
practice_exercise: 3
practice_eating: 3
practice_sleep: 4
practice_journaling: 5
practice_inputs: 4
practice_focus: 4
practice_presence: 3
practice_relationships: 4
practice_projects: 5
practice_outdoors: 2
---

# Fevereiro 2026

Mes do lancamento do QueryJS. Pouco tempo ao ar livre.

```

---

## `project-garden.md`

```markdown
---
created: 2026-02-01
status: planning
priority: 3
progress: 10
tags:
  - type/project
  - area/pessoal
---

# Projeto Horta

Montar uma horta vertical na varanda.

## Ideias
- Tomate cereja
- Manjericao
- Hortela
- Pimenta

## Proximos passos #to-list
- [ ] Pesquisar vasos verticais
- [ ] Comprar terra e adubo
- [ ] Plantar sementes de tomate
- [x] Escolher local na varanda

```

---

## `project-kokobrain.md`

```markdown
---
created: 2026-01-15
status: active
priority: 1
progress: 60
tags:
  - type/project
  - area/dev
---

# Projeto Kokobrain

A desktop note-taking app inspired by Obsidian em Svelte 5 + Tauri 2.

## Stack
- Frontend: Svelte 5, SvelteKit, TypeScript
- Backend: Tauri 2 (Rust)
- UI: shadcn-svelte

## Tasks
- [x] Implementar file explorer
- [x] Implementar editor com CodeMirror
- [x] Implementar backlinks
- [ ] Implementar graph view
- [ ] Implementar tasks query blocks
- [ ] Adicionar suporte a canvas

## Status
Em desenvolvimento ativo. Fase de plugins.

```

---

## `quarterly-2026-Q1.md`

```markdown
---
created: 2026-01-01
tags:
  - type/journal/quarterly
satisfaction_health: 4
satisfaction_finances: 3
satisfaction_work: 4
satisfaction_growth: 4
satisfaction_partner: 5
satisfaction_social: 3
satisfaction_fun: 3
satisfaction_purpose: 4
practice_exercise: 3
practice_eating: 3
practice_sleep: 3
practice_journaling: 4
practice_inputs: 4
practice_focus: 4
practice_presence: 3
practice_relationships: 4
practice_projects: 5
practice_outdoors: 2
---

# Q1 2026

Trimestre focado no Kokobrain.

```

---

## `weekly-2026-W07.md`

```markdown
---
created: 2026-02-09
tags:
  - type/journal/weekly
satisfaction_health: 4
satisfaction_finances: 3
satisfaction_work: 5
satisfaction_growth: 4
satisfaction_partner: 5
satisfaction_social: 3
satisfaction_fun: 4
satisfaction_purpose: 4
practice_exercise: 3
practice_eating: 4
practice_sleep: 3
practice_journaling: 5
practice_inputs: 4
practice_focus: 4
practice_presence: 2
practice_relationships: 4
practice_projects: 5
practice_outdoors: 2
---

# Semana 07 — 09/02 a 15/02

> Open `queryjs-features/` as its own vault to run the `kb.view()` blocks in this note:
> `kb.view()` loads a script by its path from the vault root (`__system/queryjs/...`), so
> nested in another vault they do not load. The queries read only notes in this folder.

## Objetivos da semana
- [x] Finalizar QueryJS plugin
- [x] Revisar PRs pendentes
- [ ] Preparar apresentacao de sexta

## Weekly Wellness Chart

```queryjs
kb.view("__system/queryjs/weekly-wellness-chart")
```

## Reuniões da semana

```queryjs
kb.view("__system/queryjs/weekly-meeting-list")
```

## Notas
Semana produtiva no geral. Quarta foi um dia ruim de sono mas quinta compensou.

```

---

## `yearly-2026.md`

```markdown
---
created: 2026-01-01
tags:
  - type/journal/yearly
---

# 2026

> Open `queryjs-features/` as its own vault to run the `kb.view()` blocks in this note:
> `kb.view()` loads a script by its path from the vault root (`__system/queryjs/...`), so
> nested in another vault they do not load. The queries read only notes in this folder.

## Sleep Quality Heatmap

```queryjs
kb.view("__system/queryjs/yearly-sleep-heatmap")
```

## Exercise Heatmap

```queryjs
kb.view("__system/queryjs/yearly-exercise-heatmap")
```

## Overall Wellness Heatmap

```queryjs
kb.view("__system/queryjs/yearly-wellness-heatmap")
```

## Heatmap Calendar (inline)

```queryjs
const dailies = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/journal/daily');

kb.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = kb.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: kb.number(p.life_track_mood),
    };
  }).array(),
  {
    year: 2026,
    colors: {
      default: ['#dbeafe', '#93c5fd', '#3b82f6', '#1d4ed8', '#1e3a8a'],
    },
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
)
```

## Sleep — Vertical Calendar

```queryjs
kb.view("__system/queryjs/yearly-sleep-vertical")
```

## Exercise — Vertical Calendar

```queryjs
kb.view("__system/queryjs/yearly-exercise-vertical")
```

## Yearly Calendar (inline)

```queryjs
const dailies = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/journal/daily');

kb.ui.yearlyCalendar(
  dailies.map(p => {
    const dt = kb.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: kb.number(p.life_track_mood),
    };
  }).array(),
  {
    year: 2026,
    colors: {
      default: ['#fef3c7', '#fcd34d', '#f59e0b', '#d97706', '#92400e'],
    },
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
)
```

```

