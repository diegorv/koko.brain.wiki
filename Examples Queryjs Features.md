# Examples: Queryjs Features

Sample files for the **Queryjs Features** feature.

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
const linkNames = inlinks.map(l => l.path.split("/").pop().replace(".md", ""));

const resultado = kb.pages()
	.where(p => linkNames.some(name => name === p.file.name || p.file.path.includes(name)))
	.whereTag('type/meeting')
	.whereDate('created', dataAtual, dataAtual)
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
// Monthly Practices Chart - Radar chart with weekly practices for the month
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const monthDate = kb.tryDate(current.created);
if (!monthDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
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
];

const monthStart = monthDate.startOf('month');
const monthEnd = monthDate.endOf('month');

const weekColors = [
  'rgba(66,153,225,1)',   // W1
  'rgba(72,187,120,1)',   // W2
  'rgba(237,137,54,1)',   // W3
  'rgba(139,108,239,1)',  // W4
  'rgba(237,100,166,1)',  // W5
];

// Find weekly notes in this month
const weeklyNotes = kb.pages('#type/journal/weekly')
  .whereDate('created', monthStart, monthEnd);

const sorted = weeklyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per week that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const weekDate = kb.tryDate(nota.created);
    const label = weekDate ? `W${weekDate.weekNumber} (${weekDate.toFormat('dd/MM')})` : `Week ${i + 1}`;
    return { label, data, color: weekColors[i % weekColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No practices data found for this month.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Monthly averages table
kb.header(3, 'Monthly Averages');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/monthly-satisfaction-chart.js`

```javascript
// Monthly Satisfaction Chart - Radar chart with weekly life satisfaction for the month
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const monthDate = kb.tryDate(current.created);
if (!monthDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
  { key: 'satisfaction_health', label: 'Health' },
  { key: 'satisfaction_finances', label: 'Finances' },
  { key: 'satisfaction_work', label: 'Work' },
  { key: 'satisfaction_growth', label: 'Growth' },
  { key: 'satisfaction_partner', label: 'Partner' },
  { key: 'satisfaction_social', label: 'Social' },
  { key: 'satisfaction_fun', label: 'Fun' },
  { key: 'satisfaction_purpose', label: 'Purpose' },
];

const monthStart = monthDate.startOf('month');
const monthEnd = monthDate.endOf('month');

const weekColors = [
  'rgba(66,153,225,1)',   // W1
  'rgba(72,187,120,1)',   // W2
  'rgba(237,137,54,1)',   // W3
  'rgba(139,108,239,1)',  // W4
  'rgba(237,100,166,1)',  // W5
];

// Find weekly notes in this month
const weeklyNotes = kb.pages('#type/journal/weekly')
  .whereDate('created', monthStart, monthEnd);

const sorted = weeklyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per week that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const weekDate = kb.tryDate(nota.created);
    const label = weekDate ? `W${weekDate.weekNumber} (${weekDate.toFormat('dd/MM')})` : `Week ${i + 1}`;
    return { label, data, color: weekColors[i % weekColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No satisfaction data found for this month.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Monthly averages table
kb.header(3, 'Monthly Averages');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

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

// 2. Look up a specific note (or fall back to a plain string).
const current = kb.current();
if (current) items.push(current.file.link);

// 3. Pages matching a tag, top 5 most recently edited.
const recentMeetings = kb.pages('#meeting')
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
const pages = kb.pages("#to-list")
	.where(p => p.file.tasks.some(t => !t.completed && t.text.trim() !== ""))
	.sort(p => p.file.ctime, "asc");

if (pages.length === 0) {
	kb.paragraph("No open tasks found.");
} else {
	for (const p of pages) {
		const cdate = kb.date(p.file.ctime).toFormat("dd/MM");
		const mdate = kb.date(p.file.mtime).toFormat("dd/MM/yyyy HH:mm");
		kb.header(4, p.file.link);
		kb.span(`(${cdate} → ${mdate})`, {
			cls: "cm-lp-dvjs-subtitle",
			attr: { style: "font-size: 11px; opacity: 0.6; margin-bottom: 6px; display: block;" }
		});
		kb.taskList(
			p.file.tasks.filter(t => !t.completed && t.text.trim() !== "")
		);
	}
}

```

---

## `__system/queryjs/project-progress-bars.js`

```javascript
// Project progress table using kb.ui.progressBar inside table cells.
// `progressBar` returns a *string* (unicode bar), so it composes with
// kb.ui.table and the regular kb.table render path.

const projects = kb.pages('#project')
	.sort(p => -kb.number(p.progress));

if (projects.length === 0) {
	kb.paragraph("No notes tagged #project.");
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

const projects = kb.pages('#project')
	.sort(p => p.status || 'zz-unknown');

if (projects.length === 0) {
	kb.paragraph("No notes tagged #project yet.");
} else {
	kb.ui.statusCards(
		projects.map(p => ({
			title: p.file.basename,
			status: p.status ?? 'unknown',
			subtitle: p.file.tags.filter(t => t !== 'project').join(' · ') || '—',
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
// Quarterly Practices Chart - Radar chart with monthly practices for the quarter
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const quarterDate = kb.tryDate(current.created);
if (!quarterDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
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
];

const quarterStart = quarterDate.startOf('quarter');
const quarterEnd = quarterDate.endOf('quarter');

const monthColors = [
  'rgba(66,153,225,1)',   // Month 1
  'rgba(72,187,120,1)',   // Month 2
  'rgba(237,137,54,1)',   // Month 3
];

// Find monthly notes in this quarter
const monthlyNotes = kb.pages('#type/journal/monthly')
  .whereDate('created', quarterStart, quarterEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const monthDate = kb.tryDate(nota.created);
    const label = monthDate ? monthDate.toFormat('MMMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No practices data found for this quarter.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Quarterly averages table
kb.header(3, 'Quarterly Averages');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/quarterly-satisfaction-chart.js`

```javascript
// Quarterly Satisfaction Chart - Radar chart with monthly life satisfaction for the quarter
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const quarterDate = kb.tryDate(current.created);
if (!quarterDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
  { key: 'satisfaction_health', label: 'Health' },
  { key: 'satisfaction_finances', label: 'Finances' },
  { key: 'satisfaction_work', label: 'Work' },
  { key: 'satisfaction_growth', label: 'Growth' },
  { key: 'satisfaction_partner', label: 'Partner' },
  { key: 'satisfaction_social', label: 'Social' },
  { key: 'satisfaction_fun', label: 'Fun' },
  { key: 'satisfaction_purpose', label: 'Purpose' },
];

const quarterStart = quarterDate.startOf('quarter');
const quarterEnd = quarterDate.endOf('quarter');

const monthColors = [
  'rgba(66,153,225,1)',   // Month 1
  'rgba(72,187,120,1)',   // Month 2
  'rgba(237,137,54,1)',   // Month 3
];

// Find monthly notes in this quarter
const monthlyNotes = kb.pages('#type/journal/monthly')
  .whereDate('created', quarterStart, quarterEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const monthDate = kb.tryDate(nota.created);
    const label = monthDate ? monthDate.toFormat('MMMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No satisfaction data found for this quarter.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Quarterly averages table
kb.header(3, 'Quarterly Averages');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/recent-edits-timeline.js`

```javascript
// Recent edits — chronological feed grouped by day.
// Demonstrates kb.ui.timeline. Uses the file mtime to date each entry and
// kb.tryDate to skip entries without a parseable timestamp.

const recent = kb.pages()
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

const pages = kb.pages("#to-list")
	.where(p => p.file.ctime >= sevenDaysAgo)
	.where(p => p.file.tasks.some(t => !t.completed && t.text.trim() !== ""))
	.sort(p => p.file.ctime, "asc");

if (pages.length === 0) {
	kb.paragraph("No open tasks from the last 7 days.");
} else {
	for (const p of pages) {
		const cdate = kb.date(p.file.ctime).toFormat("dd/MM");
		const mdate = kb.date(p.file.mtime).toFormat("dd/MM/yyyy HH:mm");
		kb.header(4, p.file.link);
		kb.span(`(${cdate} → ${mdate})`, {
			cls: "cm-lp-dvjs-subtitle",
			attr: { style: "font-size: 11px; opacity: 0.6; margin-bottom: 6px; display: block;" }
		});
		kb.taskList(
			p.file.tasks.filter(t => !t.completed && t.text.trim() !== "")
		);
	}
}

```

---

## `__system/queryjs/tag-count.js`

```javascript
// Tag Count Table — lists all tags sorted by occurrence count
const counts = kb.pages()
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
// Tag intensity heatmap — color-scaled grid of every tag in the vault
// sized by note count. Demonstrates kb.ui.heatmap (the non-calendar
// variant). Use the calendar versions (kb.ui.heatmapCalendar /
// yearlyCalendar) when the axis is dates; use this one for arbitrary
// categorical data.

const counts = new Map();
for (const tag of kb.pages().flatMap(p => p.file.tags).array()) {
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
// Vault overview dashboard — top of every weekly review.
// Demonstrates kb.ui.cards for at-a-glance metrics with mixed icons and
// preset color names.

const allPages = kb.pages();
const totalNotes = allPages.length;
const projects = allPages.whereTag('project').length;
const meetings = allPages.whereTag('meeting').length;
const openTasks = allPages.flatMap(p => p.file.tasks.where(t => !t.completed)).length;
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
// Tag cloud — every tag in the vault, sized by usage count.
// Demonstrates kb.ui.tagCloud. Pass either a string[] (it counts for you)
// or a Map<tag, count> (manual control).

const tagCounts = new Map();
for (const tag of kb.pages().flatMap(p => p.file.tags).array()) {
	tagCounts.set(tag, (tagCounts.get(tag) ?? 0) + 1);
}

if (tagCounts.size === 0) {
	kb.paragraph("No tags in this vault yet.");
} else {
	kb.ui.tagCloud(tagCounts, {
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
// Weekly Habits Chart - Radar chart with daily Body & Mind habits for the week
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const weekStart = kb.tryDate(current.created);
if (!weekStart) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
  { key: 'life_track_health_water', label: 'Water' },
  { key: 'life_track_health_meditation', label: 'Meditation' },
  { key: 'life_track_health_exercices', label: 'Exercise' },
  { key: 'life_track_agenda_review', label: 'Agenda Review' },
];

const weekEnd = weekStart.plus({ days: 6 });
const days = kb.getDaysInRange(weekStart, weekEnd);
const daysArr = days.array();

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

// Find daily notes in this week and map each day to its note (or null)
const dailyNotes = kb.pages('#type/journal/daily')
  .whereDate('created', weekStart, weekEnd);

const noteByDay = dailyNotes.byDate('created', daysArr);

// Build radar datasets — one line per day that has data
const datasets = noteByDay
  .map((nota, i) => {
    if (!nota) return null;
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    return { label: `${dayNames[i]} ${daysArr[i].toFormat('dd/MM')}`, data, color: dayColors[i] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No habits data found for this week.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Weekly averages table
kb.header(3, 'Weekly Averages');

const averages = fields.map(f => {
  const sum = noteByDay.reduce((acc, nota) => acc + kb.number(nota?.[f.key]), 0);
  return Math.round((sum / daysArr.length) * 10) / 10;
});

kb.table(
  ["Habit", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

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

const resultado = kb.pages()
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
// Weekly Wellness Chart - Radar chart with daily wellness metrics for the week
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const weekStart = kb.tryDate(current.created);
if (!weekStart) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
  { key: 'life_track_sleep_quality', label: 'Sleep' },
  { key: 'life_track_energy', label: 'Energy' },
  { key: 'life_track_mood', label: 'Mood' },
  { key: 'life_track_health_water', label: 'Water' },
  { key: 'life_track_health_meditation', label: 'Meditation' },
  { key: 'life_track_health_exercices', label: 'Exercise' },
];

const weekEnd = weekStart.plus({ days: 6 });
const days = kb.getDaysInRange(weekStart, weekEnd);
const daysArr = days.array();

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

// Find daily notes in this week and map each day to its note (or null)
const dailyNotes = kb.pages('#type/journal/daily')
  .whereDate('created', weekStart, weekEnd);

const noteByDay = dailyNotes.byDate('created', daysArr);

// Build radar datasets — one line per day that has data
const datasets = noteByDay
  .map((nota, i) => {
    if (!nota) return null;
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    return { label: `${dayNames[i]} ${daysArr[i].toFormat('dd/MM')}`, data, color: dayColors[i] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No tracking data found for this week.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Weekly averages table
kb.header(3, 'Weekly Averages');

const averages = fields.map(f => {
  const sum = noteByDay.reduce((acc, nota) => acc + kb.number(nota?.[f.key]), 0);
  return Math.round((sum / daysArr.length) * 10) / 10;
});

kb.table(
  ["Metric", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-exercise-heatmap.js`

```javascript
// Yearly Exercise Heatmap — red palette, emoji on high-intensity days
const dailies = kb.pages('#type/journal/daily');

if (dailies.length === 0) {
  kb.paragraph("*No daily notes found.*");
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
    year: 2026,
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
const dailies = kb.pages('#type/journal/daily');

if (dailies.length === 0) {
  kb.paragraph("*No daily notes found.*");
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
    year: 2026,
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
// Yearly Practices by Month - Radar chart with monthly practices for the year
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = kb.tryDate(current.created);
if (!yearDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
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
];

const yearStart = yearDate.startOf('year');
const yearEnd = yearDate.endOf('year');

const monthColors = [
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
];

// Find monthly notes in this year
const monthlyNotes = kb.pages('#type/journal/monthly')
  .whereDate('created', yearStart, yearEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const mDate = kb.tryDate(nota.created);
    const label = mDate ? mDate.toFormat('MMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No practices data found for this year.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
kb.header(3, 'Yearly Averages (Monthly)');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-practices-by-quarter.js`

```javascript
// Yearly Practices by Quarter - Radar chart with quarterly practices for the year
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = kb.tryDate(current.created);
if (!yearDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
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
];

const yearStart = yearDate.startOf('year');
const yearEnd = yearDate.endOf('year');

const quarterColors = [
  'rgba(66,153,225,1)',   // Q1
  'rgba(72,187,120,1)',   // Q2
  'rgba(237,137,54,1)',   // Q3
  'rgba(139,108,239,1)',  // Q4
];
const quarterNames = ['Q1', 'Q2', 'Q3', 'Q4'];

// Find quarterly notes in this year
const quarterlyNotes = kb.pages('#type/journal/quarterly')
  .whereDate('created', yearStart, yearEnd);

const sorted = quarterlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per quarter that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const qDate = kb.tryDate(nota.created);
    const label = qDate ? `${quarterNames[qDate.quarter - 1]} ${qDate.year}` : `Q${i + 1}`;
    return { label, data, color: quarterColors[i % quarterColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No practices data found for this year.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
kb.header(3, 'Yearly Averages');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-satisfaction-by-month.js`

```javascript
// Yearly Satisfaction by Month - Radar chart with monthly life satisfaction for the year
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = kb.tryDate(current.created);
if (!yearDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
  { key: 'satisfaction_health', label: 'Health' },
  { key: 'satisfaction_finances', label: 'Finances' },
  { key: 'satisfaction_work', label: 'Work' },
  { key: 'satisfaction_growth', label: 'Growth' },
  { key: 'satisfaction_partner', label: 'Partner' },
  { key: 'satisfaction_social', label: 'Social' },
  { key: 'satisfaction_fun', label: 'Fun' },
  { key: 'satisfaction_purpose', label: 'Purpose' },
];

const yearStart = yearDate.startOf('year');
const yearEnd = yearDate.endOf('year');

const monthColors = [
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
];

// Find monthly notes in this year
const monthlyNotes = kb.pages('#type/journal/monthly')
  .whereDate('created', yearStart, yearEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const mDate = kb.tryDate(nota.created);
    const label = mDate ? mDate.toFormat('MMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No satisfaction data found for this year.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
kb.header(3, 'Yearly Averages (Monthly)');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-satisfaction-by-quarter.js`

```javascript
// Yearly Satisfaction by Quarter - Radar chart with quarterly life satisfaction for the year
const current = kb.current();
if (!current || !current.created) {
  kb.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = kb.tryDate(current.created);
if (!yearDate) {
  kb.paragraph("*Invalid created date.*");
  return;
}

const fields = [
  { key: 'satisfaction_health', label: 'Health' },
  { key: 'satisfaction_finances', label: 'Finances' },
  { key: 'satisfaction_work', label: 'Work' },
  { key: 'satisfaction_growth', label: 'Growth' },
  { key: 'satisfaction_partner', label: 'Partner' },
  { key: 'satisfaction_social', label: 'Social' },
  { key: 'satisfaction_fun', label: 'Fun' },
  { key: 'satisfaction_purpose', label: 'Purpose' },
];

const yearStart = yearDate.startOf('year');
const yearEnd = yearDate.endOf('year');

const quarterColors = [
  'rgba(66,153,225,1)',   // Q1
  'rgba(72,187,120,1)',   // Q2
  'rgba(237,137,54,1)',   // Q3
  'rgba(139,108,239,1)',  // Q4
];
const quarterNames = ['Q1', 'Q2', 'Q3', 'Q4'];

// Find quarterly notes in this year
const quarterlyNotes = kb.pages('#type/journal/quarterly')
  .whereDate('created', yearStart, yearEnd);

const sorted = quarterlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per quarter that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => kb.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const qDate = kb.tryDate(nota.created);
    const label = qDate ? `${quarterNames[qDate.quarter - 1]} ${qDate.year}` : `Q${i + 1}`;
    return { label, data, color: quarterColors[i % quarterColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  kb.paragraph("*No satisfaction data found for this year.*");
  return;
}

await kb.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
kb.header(3, 'Yearly Averages');

const notesWithData = sorted.filter(n => fields.some(f => kb.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + kb.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

kb.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), kb.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-sleep-heatmap.js`

```javascript
// Yearly Sleep Quality Heatmap — GitHub-style calendar colored by sleep_quality
const dailies = kb.pages('#type/journal/daily');

if (dailies.length === 0) {
  kb.paragraph("*No daily notes found.*");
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
    year: 2026,
    intensityScaleStart: 1,
    intensityScaleEnd: 5,
  }
);

```

---

## `__system/queryjs/yearly-sleep-vertical.js`

```javascript
// Yearly Sleep Quality — Vertical calendar (months as columns, days as rows)
const dailies = kb.pages('#type/journal/daily');

if (dailies.length === 0) {
  kb.paragraph("*No daily notes found.*");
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
    year: 2026,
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
const dailies = kb.pages('#type/journal/daily');

if (dailies.length === 0) {
  kb.paragraph("*No daily notes found.*");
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
    year: 2026,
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

Sexta-feira 13! Dia tranquilo, academia leve. Reunioes produtivas.

Reunioes de hoje:
- [[meeting-standup-feb13]]
- [[meeting-retro-feb13]]

## Meeting List (via kb.view)

```queryjs
await kb.view("Resources/help/examples/queryjs-features/__system/queryjs/meeting-list")
```

## Meeting List (inline)

```queryjs
const tagPrefixo = "type/meeting";
const meetings = kb.pages()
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

## Tasks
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

## `project-garden.md`

```markdown
---
created: 2026-02-01
status: planning
priority: 3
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

## Proximos passos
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

## `weekly-2026-W07.md`

```markdown
---
created: 2026-02-09
tags:
  - type/journal/weekly
---

# Semana 07 — 09/02 a 15/02

## Objetivos da semana
- [x] Finalizar QueryJS plugin
- [x] Revisar PRs pendentes
- [ ] Preparar apresentacao de sexta

## Weekly Wellness Chart

```queryjs
kb.view("Resources/help/examples/queryjs-features/__system/queryjs/weekly-wellness-chart")
```

## Reuniões da semana

```queryjs
kb.view("Resources/help/examples/queryjs-features/__system/queryjs/weekly-meeting-list")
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

## Sleep Quality Heatmap

```queryjs
kb.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-sleep-heatmap")
```

## Exercise Heatmap

```queryjs
kb.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-exercise-heatmap")
```

## Overall Wellness Heatmap

```queryjs
kb.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-wellness-heatmap")
```

## Heatmap Calendar (inline)

```queryjs
const dailies = kb.pages('#type/journal/daily');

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
kb.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-sleep-vertical")
```

## Exercise — Vertical Calendar

```queryjs
kb.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-exercise-vertical")
```

## Yearly Calendar (inline)

```queryjs
const dailies = kb.pages('#type/journal/daily');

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

