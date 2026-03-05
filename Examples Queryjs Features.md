# Examples: Queryjs Features

Sample files for the **Queryjs Features** feature.

---

## `__system/queryjs/meeting-list.js`

```javascript
const current = dv.current();
const dataAtual = dv.tryDate(current.created);
if (!dataAtual) {
	dv.paragraph("*No created date found on this note.*");
	return;
}

const inlinks = current.file.inlinks;
const linkNames = inlinks.map(l => l.path.split("/").pop().replace(".md", ""));

const resultado = dv.pages()
	.where(p => linkNames.some(name => name === p.file.name || p.file.path.includes(name)))
	.whereTag('type/meeting')
	.whereDate('created', dataAtual, dataAtual)
	.sort(p => {
		const dt = dv.tryDate(p.created);
		return dt ? dt.ts : 0;
	});

if (resultado.length === 0) {
	dv.paragraph("No meetings for today.");
} else {
	dv.ui.table(
		["Meeting", "Last Update", "Tags"],
		resultado.map(p => {
			const dt = dv.tryDate(p.created);
			const time = dt ? dt.toFormat("HH:mm") : "—";
			const tags = p.file.tags?.length > 0 ? dv.ui.tags(p.file.tags) : "—";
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
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const monthDate = dv.tryDate(current.created);
if (!monthDate) {
  dv.paragraph("*Invalid created date.*");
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
const weeklyNotes = dv.pages('#type/journal/weekly')
  .whereDate('created', monthStart, monthEnd);

const sorted = weeklyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per week that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const weekDate = dv.tryDate(nota.created);
    const label = weekDate ? `W${weekDate.weekNumber} (${weekDate.toFormat('dd/MM')})` : `Week ${i + 1}`;
    return { label, data, color: weekColors[i % weekColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No practices data found for this month.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Monthly averages table
dv.header(3, 'Monthly Averages');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/monthly-satisfaction-chart.js`

```javascript
// Monthly Satisfaction Chart - Radar chart with weekly life satisfaction for the month
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const monthDate = dv.tryDate(current.created);
if (!monthDate) {
  dv.paragraph("*Invalid created date.*");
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
const weeklyNotes = dv.pages('#type/journal/weekly')
  .whereDate('created', monthStart, monthEnd);

const sorted = weeklyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per week that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const weekDate = dv.tryDate(nota.created);
    const label = weekDate ? `W${weekDate.weekNumber} (${weekDate.toFormat('dd/MM')})` : `Week ${i + 1}`;
    return { label, data, color: weekColors[i % weekColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No satisfaction data found for this month.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Monthly averages table
dv.header(3, 'Monthly Averages');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/open-tasks.js`

```javascript
// Open Tasks — incomplete tasks from #to-list pages, grouped by file
const pages = dv.pages("#to-list")
	.where(p => p.file.tasks.some(t => !t.completed && t.text.trim() !== ""))
	.sort(p => p.file.ctime, "asc");

if (pages.length === 0) {
	dv.paragraph("No open tasks found.");
} else {
	for (const p of pages) {
		const cdate = dv.date(p.file.ctime).toFormat("dd/MM");
		const mdate = dv.date(p.file.mtime).toFormat("dd/MM/yyyy HH:mm");
		dv.header(4, p.file.link);
		dv.span(`(${cdate} → ${mdate})`, {
			cls: "cm-lp-dvjs-subtitle",
			attr: { style: "font-size: 11px; opacity: 0.6; margin-bottom: 6px; display: block;" }
		});
		dv.taskList(
			p.file.tasks.filter(t => !t.completed && t.text.trim() !== "")
		);
	}
}

```

---

## `__system/queryjs/quarterly-practices-chart.js`

```javascript
// Quarterly Practices Chart - Radar chart with monthly practices for the quarter
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const quarterDate = dv.tryDate(current.created);
if (!quarterDate) {
  dv.paragraph("*Invalid created date.*");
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
const monthlyNotes = dv.pages('#type/journal/monthly')
  .whereDate('created', quarterStart, quarterEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const monthDate = dv.tryDate(nota.created);
    const label = monthDate ? monthDate.toFormat('MMMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No practices data found for this quarter.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Quarterly averages table
dv.header(3, 'Quarterly Averages');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/quarterly-satisfaction-chart.js`

```javascript
// Quarterly Satisfaction Chart - Radar chart with monthly life satisfaction for the quarter
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const quarterDate = dv.tryDate(current.created);
if (!quarterDate) {
  dv.paragraph("*Invalid created date.*");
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
const monthlyNotes = dv.pages('#type/journal/monthly')
  .whereDate('created', quarterStart, quarterEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const monthDate = dv.tryDate(nota.created);
    const label = monthDate ? monthDate.toFormat('MMMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No satisfaction data found for this quarter.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Quarterly averages table
dv.header(3, 'Quarterly Averages');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/recent-open-tasks.js`

```javascript
// Recent Open Tasks — incomplete tasks from #to-list pages created in the last 7 days
const sevenDaysAgo = dv.date().minus({ days: 7 }).ts;

const pages = dv.pages("#to-list")
	.where(p => p.file.ctime >= sevenDaysAgo)
	.where(p => p.file.tasks.some(t => !t.completed && t.text.trim() !== ""))
	.sort(p => p.file.ctime, "asc");

if (pages.length === 0) {
	dv.paragraph("No open tasks from the last 7 days.");
} else {
	for (const p of pages) {
		const cdate = dv.date(p.file.ctime).toFormat("dd/MM");
		const mdate = dv.date(p.file.mtime).toFormat("dd/MM/yyyy HH:mm");
		dv.header(4, p.file.link);
		dv.span(`(${cdate} → ${mdate})`, {
			cls: "cm-lp-dvjs-subtitle",
			attr: { style: "font-size: 11px; opacity: 0.6; margin-bottom: 6px; display: block;" }
		});
		dv.taskList(
			p.file.tasks.filter(t => !t.completed && t.text.trim() !== "")
		);
	}
}

```

---

## `__system/queryjs/tag-count.js`

```javascript
// Tag Count Table — lists all tags sorted by occurrence count
const counts = dv.pages()
	.flatMap(p => p.file.tags)
	.countBy();

const sorted = Object.entries(counts)
	.sort((a, b) => b[1] - a[1])
	.slice(0, 200);

if (sorted.length === 0) {
	dv.paragraph("No tags found.");
} else {
	dv.table(
		["Tag", "Count"],
		sorted.map(([tag, count]) => ["#" + tag, count])
	);
}

```

---

## `__system/queryjs/weekly-habits-chart.js`

```javascript
// Weekly Habits Chart - Radar chart with daily Body & Mind habits for the week
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const weekStart = dv.tryDate(current.created);
if (!weekStart) {
  dv.paragraph("*Invalid created date.*");
  return;
}

const fields = [
  { key: 'life_track_health_water', label: 'Water' },
  { key: 'life_track_health_meditation', label: 'Meditation' },
  { key: 'life_track_health_exercices', label: 'Exercise' },
  { key: 'life_track_agenda_review', label: 'Agenda Review' },
];

const weekEnd = weekStart.plus({ days: 6 });
const days = dv.getDaysInRange(weekStart, weekEnd);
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
const dailyNotes = dv.pages('#type/journal/daily')
  .whereDate('created', weekStart, weekEnd);

const noteByDay = dailyNotes.byDate('created', daysArr);

// Build radar datasets — one line per day that has data
const datasets = noteByDay
  .map((nota, i) => {
    if (!nota) return null;
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    return { label: `${dayNames[i]} ${daysArr[i].toFormat('dd/MM')}`, data, color: dayColors[i] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No habits data found for this week.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Weekly averages table
dv.header(3, 'Weekly Averages');

const averages = fields.map(f => {
  const sum = noteByDay.reduce((acc, nota) => acc + dv.number(nota?.[f.key]), 0);
  return Math.round((sum / daysArr.length) * 10) / 10;
});

dv.table(
  ["Habit", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/weekly-meeting-list.js`

```javascript
const current = dv.current();
const created = dv.tryDate(current.created);
if (!created) {
	dv.paragraph("*No created date found on this note.*");
	return;
}

// Roll back to Monday of the same week
const startDate = created.startOf('week');
const endDate = startDate.plus({ days: 6 });

const resultado = dv.pages()
	.whereTag('type/meeting', 'type/capture-notes')
	.whereDate('created', startDate, endDate)
	.sort(p => {
		const dt = dv.tryDate(p.created);
		return dt ? dt.ts : 0;
	});

if (resultado.length === 0) {
	dv.paragraph("No meetings this week.");
} else {
	dv.ui.table(
		["Meeting", "Date", "Tags"],
		resultado.map(p => {
			const dt = dv.tryDate(p.created);
			const date = dt ? dt.toFormat("dd/MM HH:mm") : "—";
			const tags = p.file.tags?.length > 0 ? dv.ui.tags(p.file.tags) : "—";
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
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const weekStart = dv.tryDate(current.created);
if (!weekStart) {
  dv.paragraph("*Invalid created date.*");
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
const days = dv.getDaysInRange(weekStart, weekEnd);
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
const dailyNotes = dv.pages('#type/journal/daily')
  .whereDate('created', weekStart, weekEnd);

const noteByDay = dailyNotes.byDate('created', daysArr);

// Build radar datasets — one line per day that has data
const datasets = noteByDay
  .map((nota, i) => {
    if (!nota) return null;
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    return { label: `${dayNames[i]} ${daysArr[i].toFormat('dd/MM')}`, data, color: dayColors[i] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No tracking data found for this week.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Weekly averages table
dv.header(3, 'Weekly Averages');

const averages = fields.map(f => {
  const sum = noteByDay.reduce((acc, nota) => acc + dv.number(nota?.[f.key]), 0);
  return Math.round((sum / daysArr.length) * 10) / 10;
});

dv.table(
  ["Metric", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-exercise-heatmap.js`

```javascript
// Yearly Exercise Heatmap — red palette, emoji on high-intensity days
const dailies = dv.pages('#type/journal/daily');

if (dailies.length === 0) {
  dv.paragraph("*No daily notes found.*");
  return;
}

dv.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = dv.tryDate(p.created);
    const val = dv.number(p.life_track_health_exercices);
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
const dailies = dv.pages('#type/journal/daily');

if (dailies.length === 0) {
  dv.paragraph("*No daily notes found.*");
  return;
}

dv.ui.yearlyCalendar(
  dailies.map(p => {
    const dt = dv.tryDate(p.created);
    const val = dv.number(p.life_track_health_exercices);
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
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = dv.tryDate(current.created);
if (!yearDate) {
  dv.paragraph("*Invalid created date.*");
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
const monthlyNotes = dv.pages('#type/journal/monthly')
  .whereDate('created', yearStart, yearEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const mDate = dv.tryDate(nota.created);
    const label = mDate ? mDate.toFormat('MMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No practices data found for this year.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
dv.header(3, 'Yearly Averages (Monthly)');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-practices-by-quarter.js`

```javascript
// Yearly Practices by Quarter - Radar chart with quarterly practices for the year
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = dv.tryDate(current.created);
if (!yearDate) {
  dv.paragraph("*Invalid created date.*");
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
const quarterlyNotes = dv.pages('#type/journal/quarterly')
  .whereDate('created', yearStart, yearEnd);

const sorted = quarterlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per quarter that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const qDate = dv.tryDate(nota.created);
    const label = qDate ? `${quarterNames[qDate.quarter - 1]} ${qDate.year}` : `Q${i + 1}`;
    return { label, data, color: quarterColors[i % quarterColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No practices data found for this year.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
dv.header(3, 'Yearly Averages');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Practice", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-satisfaction-by-month.js`

```javascript
// Yearly Satisfaction by Month - Radar chart with monthly life satisfaction for the year
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = dv.tryDate(current.created);
if (!yearDate) {
  dv.paragraph("*Invalid created date.*");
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
const monthlyNotes = dv.pages('#type/journal/monthly')
  .whereDate('created', yearStart, yearEnd);

const sorted = monthlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per month that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const mDate = dv.tryDate(nota.created);
    const label = mDate ? mDate.toFormat('MMM') : `Month ${i + 1}`;
    return { label, data, color: monthColors[i % monthColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No satisfaction data found for this year.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
dv.header(3, 'Yearly Averages (Monthly)');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-satisfaction-by-quarter.js`

```javascript
// Yearly Satisfaction by Quarter - Radar chart with quarterly life satisfaction for the year
const current = dv.current();
if (!current || !current.created) {
  dv.paragraph("*No created date found on this note.*");
  return;
}

const yearDate = dv.tryDate(current.created);
if (!yearDate) {
  dv.paragraph("*Invalid created date.*");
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
const quarterlyNotes = dv.pages('#type/journal/quarterly')
  .whereDate('created', yearStart, yearEnd);

const sorted = quarterlyNotes.sort(p => p.created, 'asc').array();

// Build radar datasets — one line per quarter that has data
const datasets = sorted
  .map((nota, i) => {
    const data = fields.map(f => dv.number(nota[f.key]));
    if (!data.some(v => v > 0)) return null;
    const qDate = dv.tryDate(nota.created);
    const label = qDate ? `${quarterNames[qDate.quarter - 1]} ${qDate.year}` : `Q${i + 1}`;
    return { label, data, color: quarterColors[i % quarterColors.length] };
  })
  .filter(Boolean);

if (datasets.length === 0) {
  dv.paragraph("*No satisfaction data found for this year.*");
  return;
}

await dv.ui.chart('radar', {
  labels: fields.map(f => f.label),
  datasets,
  max: 5,
  stepSize: 1,
});

// Yearly averages table
dv.header(3, 'Yearly Averages');

const notesWithData = sorted.filter(n => fields.some(f => dv.number(n[f.key]) > 0));
const count = notesWithData.length || 1;

const averages = fields.map(f => {
  const sum = notesWithData.reduce((acc, nota) => acc + dv.number(nota[f.key]), 0);
  return Math.round((sum / count) * 10) / 10;
});

dv.table(
  ["Area", "Avg", "Visual"],
  fields.map((f, i) => [f.label, averages[i].toFixed(1), dv.progressBar(averages[i], 5)])
);

```

---

## `__system/queryjs/yearly-sleep-heatmap.js`

```javascript
// Yearly Sleep Quality Heatmap — GitHub-style calendar colored by sleep_quality
const dailies = dv.pages('#type/journal/daily');

if (dailies.length === 0) {
  dv.paragraph("*No daily notes found.*");
  return;
}

dv.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = dv.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: dv.number(p.life_track_sleep_quality),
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
const dailies = dv.pages('#type/journal/daily');

if (dailies.length === 0) {
  dv.paragraph("*No daily notes found.*");
  return;
}

dv.ui.yearlyCalendar(
  dailies.map(p => {
    const dt = dv.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: dv.number(p.life_track_sleep_quality),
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
const dailies = dv.pages('#type/journal/daily');

if (dailies.length === 0) {
  dv.paragraph("*No daily notes found.*");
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

dv.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = dv.tryDate(p.created);
    const values = fields.map(f => dv.number(p[f]));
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

## Meeting List (via dv.view)

```queryjs
await dv.view("Resources/help/examples/queryjs-features/__system/queryjs/meeting-list")
```

## Meeting List (inline)

```queryjs
const tagPrefixo = "type/meeting";
const meetings = dv.pages()
    .where(p => p.file.tags && p.file.tags.some(t => t.includes(tagPrefixo)))

dv.header(3, `Todas as reunioes (${meetings.length})`)
dv.list(meetings.file.link)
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
dv.view("Resources/help/examples/queryjs-features/__system/queryjs/weekly-wellness-chart")
```

## Reuniões da semana

```queryjs
dv.view("Resources/help/examples/queryjs-features/__system/queryjs/weekly-meeting-list")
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
dv.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-sleep-heatmap")
```

## Exercise Heatmap

```queryjs
dv.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-exercise-heatmap")
```

## Overall Wellness Heatmap

```queryjs
dv.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-wellness-heatmap")
```

## Heatmap Calendar (inline)

```queryjs
const dailies = dv.pages('#type/journal/daily');

dv.ui.heatmapCalendar(
  dailies.map(p => {
    const dt = dv.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: dv.number(p.life_track_mood),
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
dv.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-sleep-vertical")
```

## Exercise — Vertical Calendar

```queryjs
dv.view("Resources/help/examples/queryjs-features/__system/queryjs/yearly-exercise-vertical")
```

## Yearly Calendar (inline)

```queryjs
const dailies = dv.pages('#type/journal/daily');

dv.ui.yearlyCalendar(
  dailies.map(p => {
    const dt = dv.tryDate(p.created);
    return {
      date: dt ? dt.toISODate() : '',
      intensity: dv.number(p.life_track_mood),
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

