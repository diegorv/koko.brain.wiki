# Examples: Mods

Sample files for the **Mods** feature.

---

## `click-counter/main.js`

```javascript
// Example vault mod. To try it, copy this folder to <vault>/_system/mods/click-counter/
// and turn on Settings > Labs > Vault mods. Guide: help/documentation/28-mods.md,
// reference: help/documentation/mods/README.md
//
// The data lives in <vault>/.kokobrain/mods/click-counter/data.json, outside
// the notes: search, file history and the file tree never see it.

/** Bump it when the shape changes, and convert older data in readData */
const VERSION = 1;
const DEFAULTS = { version: VERSION, count: 0, step: 1 };
const STEPS = [1, 5, 10];

/** Anything thrown, as text: a Tauri rejection is a bare string, not an Error */
function errorMessage(err) {
	const message = err?.message;
	return typeof message === 'string' ? message : String(err);
}

/** Whether `data` is exactly the shape this version saves */
function isCounterData(data) {
	return (
		typeof data === 'object' && data !== null && !Array.isArray(data) &&
		Object.keys(data).length === 3 && data.version === VERSION &&
		Number.isSafeInteger(data.count) && data.count >= 0 && STEPS.includes(data.step)
	);
}

/**
 * The saved data, or the defaults when there is none. A data.json that is not
 * valid JSON was already moved aside by the host, so starting over cannot
 * overwrite it. Data of an unknown shape throws: saving over it would lose it.
 */
async function readData(ctx) {
	let data;
	try {
		data = await ctx.loadData();
	} catch (err) {
		if (err?.name !== 'ModDataCorruptError') throw new Error(`Cannot read the counter: ${errorMessage(err)}`);
		ctx.notify(`The saved counter was not valid JSON; it was kept in ${err.corruptPath} and the counter starts over`, { kind: 'warning' });
		return { ...DEFAULTS };
	}
	if (data === null) return { ...DEFAULTS };
	if (!isCounterData(data)) throw new Error('The saved counter has an unknown shape; it was left unchanged');
	return data;
}

export default {
	onload(ctx) {
		ctx.addAction({
			id: 'click',
			title: 'Click',
			description: 'Adds the step to the counter',
			run: async (_input, run) => {
				const data = await readData(ctx);
				const next = { ...data, count: data.count + data.step };
				if (run.signal.aborted) return;
				await ctx.saveData(next);
				ctx.notify(`Count: ${next.count}`);
			},
		});

		ctx.addAction({
			id: 'settings',
			title: 'Choose the step',
			description: 'How much one click adds',
			run: async (_input, run) => {
				const data = await readData(ctx);
				const picked = await run.ui.pick({
					title: 'Step',
					items: STEPS.map((step) => ({
						id: String(step),
						title: `Add ${step}`,
						description: step === data.step ? 'Current' : undefined,
						step,
					})),
				});
				if (picked === null || picked.step === data.step) return;
				if (run.signal.aborted) return;
				// Read again: a click during the picker saved a newer count.
				const latest = await readData(ctx);
				if (run.signal.aborted) return;
				await ctx.saveData({ ...latest, step: picked.step });
				ctx.notify(`Each click now adds ${picked.step}`);
			},
		});

		ctx.addAction({
			id: 'reset',
			title: 'Reset',
			description: 'Sets the counter back to 0',
			run: async (_input, run) => {
				const data = await readData(ctx);
				const ok = await run.ui.confirm({
					title: 'Reset the counter?',
					message: `It is at ${data.count}.`,
					confirmLabel: 'Reset',
					destructive: true,
				});
				if (!ok) return;
				const latest = await readData(ctx);
				if (run.signal.aborted) return;
				await ctx.saveData({ ...latest, count: 0 });
				ctx.notify('Count: 0');
			},
		});

		ctx.addRailButton({
			id: 'main',
			title: 'Click counter',
			icon: 'lucide:mouse-pointer-click',
			actions: ['click', 'settings', 'reset'],
		});
	},
};

```

---

## `click-counter/manifest.json`

```
{
	"id": "click-counter",
	"name": "Click counter",
	"version": "1.0.0",
	"description": "Example mod: a counter saved with loadData/saveData, a step setting picked from a list, and safe handling of a corrupt data file"
}

```

---

## `daily-journal/main.js`

```javascript
// Example vault mod. To try it, copy this folder to <vault>/_system/mods/daily-journal/
// and turn on Settings > Labs > Vault mods. Guide: help/documentation/28-mods.md,
// reference: help/documentation/mods/README.md
//
// Uses ctx.app (daily note path, editor) and ctx.labs (palette): both are raw
// or experimental, with no compatibility promise.

const ACTION_ID = 'add-entry';

/** Anything thrown, as text: a Tauri rejection is a bare string, not an Error */
function errorMessage(err) {
	const message = err?.message;
	return typeof message === 'string' ? message : String(err);
}

const pad2 = (n) => String(n).padStart(2, '0');

/** HH:mm in local time: the journal follows the user's clock, not UTC */
const localTime = (d) => `${pad2(d.getHours())}:${pad2(d.getMinutes())}`;

/** A folder setting with an edge slash yields "//" in app paths, which ctx.vault rejects */
const collapse = (path) => path.replace(/\/{2,}/g, '/');

/** An absolute app path as the vault-relative path ctx.vault takes */
function toVaultPath(vaultRoot, absolute) {
	const prefix = `${vaultRoot}/`;
	if (!absolute.startsWith(prefix)) throw new Error(`"${absolute}" is outside the vault`);
	return collapse(absolute.slice(prefix.length)).replace(/^\//, '');
}

/** `text` with `lines` added at the end, each on its own line, in the note's line ending: a CRLF note stays CRLF. */
function appendLines(text, lines) {
	if (lines.length === 0) return text;
	const eol = text.includes('\r\n') ? '\r\n' : '\n';
	const gap = text === '' || text.endsWith('\n') ? '' : eol;
	return `${text}${gap}${lines.join(eol)}${eol}`;
}

/**
 * Appends `line` to the note at `absolute`. When the editor shows exactly
 * this note, the line goes in through CodeMirror, like typing: unsaved edits,
 * caret and undo stay, and autosave writes it. Otherwise the note is read and
 * written on disk, which refuses a note with unsaved edits in a background
 * tab. `viaEditor: false` forces the disk route. Resolves to the route taken,
 * or null once stopped.
 */
async function appendLine(ctx, absolute, line, stopped, viaEditor) {
	const { activeTab: tab, editorView: view } = ctx.app.editorStore;
	if (viaEditor && tab && collapse(tab.path) === collapse(absolute) && view?.dom.isConnected) {
		const text = view.state.doc.toString();
		// Right after a tab switch the view can still hold the previous note. The view's doc
		// uses "\n"; the tab keeps a CRLF file's raw text until the first edit.
		if (text === tab.content.replace(/\r\n?/g, '\n')) {
			if (stopped()) return null;
			view.dispatch({ changes: { from: text.length, insert: appendLines(text, [line]).slice(text.length) } });
			return 'editor';
		}
	}
	const path = toVaultPath(ctx.app.vaultStore.path, absolute);
	let text;
	try {
		text = await ctx.vault.read(path);
	} catch (err) {
		throw new Error(`Cannot read ${path}: ${errorMessage(err)}`);
	}
	if (stopped()) return null;
	const next = appendLines(text, [line]);
	// ctx.vault matches tabs by exact path, so a tab opened at a path with "//" needs both steps by hand.
	const openTab = () => ctx.app.editorStore.tabs.find((t) => collapse(t.path) === collapse(absolute));
	const before = openTab();
	if (before && before.content !== before.savedContent) throw new Error(`"${path}" has unsaved changes in an open tab`);
	await ctx.vault.write(path, next);
	const after = openTab();
	if (after && after.content === after.savedContent && after.content !== next) {
		ctx.app.syncExternalContentToEditor(after.path, next, true, 'none');
	}
	return 'disk';
}

export default {
	onload(ctx) {
		ctx.addAction({
			id: ACTION_ID,
			title: 'Add a journal entry',
			description: "Appends a timestamped line to today's daily note",
			input: { placeholder: 'What happened?' },
			run: async (text, run) => {
				const entry = text.trim();
				if (!entry) throw new Error('Type an entry');
				// The time the user pressed Enter, not the time a dialog closed.
				const now = new Date();
				const absolute = ctx.app.dailyNotePath(now);
				const path = toVaultPath(ctx.app.vaultStore.path, absolute);

				const existed = await ctx.vault.exists(path);
				if (!existed) {
					const create = await run.ui.confirm({
						title: "Today's note does not exist",
						message: `Create ${path} from your daily note template?`,
						confirmLabel: 'Create',
					});
					if (!create || run.signal.aborted) return;
					// Creates it from the Periodic Notes template and opens it.
					await ctx.app.openOrCreateDailyNote();
				}

				if (run.signal.aborted) return;
				// A just-created note has no unsaved edits, and the editor may still show
				// the previous note (an equal template passes the content check), so
				// write it on disk.
				const route = await appendLine(ctx, absolute, `- ${localTime(now)} ${entry}`, () => run.signal.aborted, existed);
				// A toast, not run.log: a run with output stays open on Done, covering a note it just opened.
				if (route) ctx.notify(`Added to ${path} (${route === 'editor' ? 'in the open note' : 'on disk'})`, { kind: 'success' });
			},
		});
		ctx.labs.place(ACTION_ID, { palette: true });

		ctx.addRailButton({
			id: 'main',
			title: 'Daily journal',
			icon: 'lucide:notebook-pen',
			actions: [ACTION_ID],
		});
	},
};

```

---

## `daily-journal/manifest.json`

```
{
	"id": "daily-journal",
	"name": "Daily journal",
	"version": "1.0.0",
	"description": "Example mod: appends a timestamped line to today's daily note, from the rail or the command palette"
}

```

---

## `dialogs-tour/main.js`

```javascript
// Example vault mod. To try it, copy this folder to <vault>/_system/mods/dialogs-tour/
// and turn on Settings > Labs > Vault mods. Guide: help/documentation/28-mods.md,
// reference: help/documentation/mods/README.md
//
// Every dialog goes through run.ui, so Stop closes the open one and the
// wizard ends there: an awaited run.ui call rejects with an AbortError, which
// the host reads as "cancelled", not "failed". Cancel (Esc) resolves instead:
// prompt to null, pick to null, confirm to false.

/** The notes this mod creates go here, so it never touches your own folders */
const FOLDER = 'Dialogs tour';

/** Extra fields on a pick item survive: pick resolves to the item itself */
const MOODS = [
	{ id: 'calm', title: 'Calm', description: 'Slow and steady', tag: 'mood/calm' },
	{ id: 'busy', title: 'Busy', description: 'Many things at once', tag: 'mood/busy' },
	{ id: 'tired', title: 'Tired', description: 'Running low', tag: 'mood/tired' },
];

/**
 * A title as one safe file name without extension; '' when nothing is left (the caller refuses it).
 * Replaces path separators, ":", the characters that end a [[link]] target (# | ^ [ ]) and control
 * characters; drops leading dots (a dotfile is hidden); caps the name at 200 UTF-8 bytes.
 */
function safeName(title) {
	const MAX_BYTES = 200;
	const cleaned = String(title)
		.replace(/[\\/:#|^[\]]/g, ' ')
		.replace(/\p{Cc}/gu, ' ')
		.replace(/\s+/g, ' ')
		.trim()
		.replace(/^[.\s]+/, '');
	const encoder = new TextEncoder();
	let name = '';
	let bytes = 0;
	for (const char of cleaned) {
		bytes += encoder.encode(char).length;
		if (bytes > MAX_BYTES) break;
		name += char;
	}
	return name.trim();
}

/** Ends the tour on a user cancel; a toast, because a run without output closes by itself */
function cancelled(ctx, step) {
	ctx.notify(`Cancelled at the ${step} step; nothing was written`);
}

export default {
	onload(ctx) {
		ctx.addAction({
			id: 'tour',
			title: 'Start the tour',
			description: `Five dialogs, then a note in "${FOLDER}"`,
			run: async (_input, run) => {
				const title = await run.ui.prompt({
					title: 'Name the note',
					message: 'Step 1 of 5: prompt. Esc cancels.',
					label: 'Title',
					placeholder: 'A day at the lake',
				});
				// '' is an empty submit, not a cancel: test for null.
				if (title === null) return cancelled(ctx, 'title');
				const name = safeName(title);
				if (!name) throw new Error('Type a title with at least one letter or digit');

				const mood = await run.ui.pick({ title: 'Step 2 of 5: pick a mood', items: MOODS });
				if (mood === null) return cancelled(ctx, 'mood');

				const body = await run.ui.prompt({
					title: 'Write a few lines',
					message: 'Step 3 of 5: a multiline prompt. Cmd+Enter submits.',
					multiline: true,
				});
				if (body === null) return cancelled(ctx, 'text');

				const path = `${FOLDER}/${name}.md`;
				const ok = await run.ui.confirm({
					title: 'Create the note?',
					message: `Step 4 of 5: confirm.\n${path}, tagged #${mood.tag}`,
					confirmLabel: 'Create',
				});
				if (!ok) return cancelled(ctx, 'confirm');

				// Step 5: loading runs the task at once, under a spinner. Its signal
				// aborts on Cancel and on Stop; on Stop the call also rejects right away
				// while the task goes on, so the task checks the signal before it writes.
				const created = await run.ui.loading('Creating the note', async (signal) => {
					if (await ctx.vault.exists(path)) throw new Error(`${path} already exists`);
					if (signal.aborted) return null;
					return ctx.vault.create(path, `# ${title.trim()}\n\n#${mood.tag}\n\n${body}\n`);
				}, { cancellable: true });
				if (created === null) return cancelled(ctx, 'loading');

				await run.ui.alert({ title: 'Done', message: `Created ${created}`, kind: 'success' });
				if (run.signal.aborted) return;
				await ctx.workspace.openNote(created);
			},
		});

		ctx.addRailButton({
			id: 'main',
			title: 'Dialogs tour',
			icon: 'lucide:messages-square',
			actions: ['tour'],
		});
	},
};

```

---

## `dialogs-tour/manifest.json`

```
{
	"id": "dialogs-tour",
	"name": "Dialogs tour",
	"version": "1.0.0",
	"description": "Example mod: a wizard that uses every run.ui dialog (prompt, pick, confirm, loading, alert) to create a note"
}

```

---

## `folder-report/main.js`

```javascript
// Example vault mod. To try it, copy this folder to <vault>/_system/mods/folder-report/
// and turn on Settings > Labs > Vault mods. Guide: help/documentation/28-mods.md,
// reference: help/documentation/mods/README.md
//
// Right-click a folder in Files and pick "Folder report: Report on this folder".
// Uses ctx.app (the editor, to update a report that is open) and ctx.labs (the
// menu placement): both are raw or experimental, with no compatibility promise.

/** Reports go here, so the mod never writes into the folders it reads */
const REPORT_FOLDER = 'Folder report';
/** Only the text between these markers is regenerated; the rest of the note is the user's */
const START = '<!-- folder-report:generated:start v1 -->';
const END = '<!-- folder-report:generated:end -->';
/** Keeps a huge folder's report readable */
const MAX_LISTED = 200;

/** Anything thrown, as text: a Tauri rejection is a bare string, not an Error */
function errorMessage(err) {
	const message = err?.message;
	return typeof message === 'string' ? message : String(err);
}

/**
 * A wikilink pinned to this exact file, shown as its name ([[Folder/Name.md|Name]]):
 * [[Folder/Name]] would resolve by name only and could reach a namesake elsewhere.
 * Plain text when the path would break the link syntax.
 */
function link(path) {
	const name = path.split('/').pop().replace(/\.md$/i, '');
	return /[[\]|#^\\]/.test(path) ? path : `[[${path}|${name}]]`;
}

/**
 * `text` with the generated block replaced by `block`. Refuses unless the
 * note holds exactly one start and one end marker, each alone on its line, in
 * order: an edited marker is the user's to fix, not something to guess at.
 */
function replaceBlock(text, block) {
	const lines = text.split('\n');
	// A CRLF note keeps "\r" at the end of each line.
	const bare = lines.map((line) => line.replace(/\r$/, ''));
	const start = bare.indexOf(START);
	const end = bare.indexOf(END);
	const count = (marker) => bare.filter((line) => line === marker).length;
	if (start < 0 || end < start || count(START) !== 1 || count(END) !== 1) {
		throw new Error('The report markers were edited or removed; restore them or delete the report note');
	}
	// The start marker is never the last line, so its ending is the note's.
	const cr = lines[start].endsWith('\r') ? '\r' : '';
	return [...lines.slice(0, start), ...block.split('\n').map((line) => line + cr), ...lines.slice(end + 1)].join('\n');
}

/** Vault-relative path (ctx.vault, run.target, onNoteSaved) to the absolute form ctx.app and ctx.kb() use. */
function toAbsolute(ctx, path) {
	return `${ctx.app.vaultStore.path}/${path}`;
}

/**
 * Absolute app path to the vault-relative form ctx.vault takes. Throws outside the vault.
 * Collapses "//" first: app paths built from a folder setting with an edge slash
 * (a daily-note folder set to "Journal/") carry it, and ctx.vault rejects it.
 */
function toVaultPath(ctx, absolute) {
	const root = ctx.app.vaultStore.path.replace(/\/+$/, '');
	const path = absolute.replace(/\/{2,}/g, '/');
	if (!path.startsWith(`${root}/`)) throw new Error(`"${absolute}" is outside the vault`);
	return path.slice(root.length + 1);
}

/** The one range that turns `before` into `after`, for a minimal editor change. */
function changedRange(before, after) {
	const max = Math.min(before.length, after.length);
	let from = 0;
	while (from < max && before[from] === after[from]) from++;
	let tail = 0;
	while (tail < max - from && before[before.length - 1 - tail] === after[after.length - 1 - tail]) tail++;
	return { from, to: before.length - tail, insert: after.slice(from, after.length - tail) };
}

/**
 * Applies `edit(text) => newText` to a note that may be open in the editor.
 * `absolutePath` is an app path (`${ctx.app.vaultStore.path}/Folder/Note.md`).
 * `edit` must be synchronous and return a string; it runs exactly once.
 * Resolves to whether the text changed. Rejects when the note is missing,
 * when `edit` throws, and when a background tab holds unsaved edits of this note.
 */
async function editNote(ctx, absolutePath, edit) {
	const { activeTab: tab, editorView: view } = ctx.app.editorStore;
	const normalized = (path) => path.replace(/\/{2,}/g, '/');
	if (tab && normalized(tab.path) === normalized(absolutePath) && view?.dom.isConnected) {
		const text = view.state.doc.toString();
		// An editor not yet showing this note must not take the edit: it would land in another note.
		// The view's doc uses "\n"; the tab keeps a CRLF file's raw text until the first edit.
		if (text === tab.content.replace(/\r\n?/g, '\n')) {
			const next = edit(text);
			if (next === text) return false;
			view.dispatch({ changes: changedRange(text, next) });
			return true;
		}
	}
	const path = toVaultPath(ctx, absolutePath);
	const text = await ctx.vault.read(path);
	const next = edit(text);
	if (next === text) return false;
	// ctx.vault matches tabs by exact path, so a tab opened at a path with "//" needs both steps by hand.
	const openTab = () => ctx.app.editorStore.tabs.find((t) => normalized(t.path) === normalized(absolutePath));
	const before = openTab();
	if (before && before.content !== before.savedContent) throw new Error(`"${path}" has unsaved changes in an open tab`);
	await ctx.vault.write(path, next);
	const after = openTab();
	if (after && after.content === after.savedContent && after.content !== next) {
		ctx.app.syncExternalContentToEditor(after.path, next, true, 'none');
	}
	return true;
}

/**
 * Every Markdown note under `folder`, listing one folder at a time so Cancel and
 * Stop (both abort `signal`) take effect between them. Null once aborted.
 */
async function walk(ctx, folder, signal) {
	const notes = [];
	const queue = [folder];
	let listed = 0;
	while (queue.length > 0) {
		if (signal.aborted) return null;
		const current = queue.shift();
		let entries;
		try {
			entries = await ctx.vault.list(current);
		} catch (err) {
			throw new Error(`Cannot list ${current}: ${errorMessage(err)}`);
		}
		for (const entry of entries) {
			if (entry.isFolder) queue.push(entry.path);
			else if (/\.md$/i.test(entry.name)) notes.push(entry.path);
		}
		listed++;
	}
	// A Cancel during the last listing still resolves the dialog with this value.
	if (signal.aborted) return null;
	return { notes: notes.sort(), folders: listed };
}

export default {
	onload(ctx) {
		ctx.addAction({
			id: 'report',
			title: 'Report on this folder',
			description: `Lists the folder's notes in a note under "${REPORT_FOLDER}"`,
			run: async (_input, run) => {
				if (run.target?.on !== 'folder') throw new Error('Right-click a folder in Files to run this');
				const folder = run.target.path;
				// '' is the vault root: a report of every note is not what this example is for.
				if (folder === '') throw new Error('Pick a folder, not the vault root');
				if (folder === REPORT_FOLDER || folder.startsWith(`${REPORT_FOLDER}/`)) {
					throw new Error(`"${REPORT_FOLDER}" holds the reports themselves`);
				}

				// A loading dialog, not run.progress: this action ends by opening the report, and a
				// run that showed progress or logged keeps its view open on Done on top of it.
				const found = await run.ui.loading(`Reading ${folder}...`, (signal) => walk(ctx, folder, signal), { cancellable: true });
				if (!found || run.signal.aborted) return;
				const path = `${REPORT_FOLDER}/${folder.replaceAll('/', ' - ')}.md`;
				const ok = await run.ui.confirm({
					title: 'Write the report?',
					message: `${found.notes.length} notes in ${found.folders} folders. The report goes to ${path}.`,
					confirmLabel: 'Write',
				});
				if (!ok) return;

				const listed = found.notes.slice(0, MAX_LISTED).map((note) => `- ${link(note)}`);
				if (found.notes.length > MAX_LISTED) listed.push(`- and ${found.notes.length - MAX_LISTED} more`);
				const block = [
					START,
					`Generated ${new Date().toLocaleString()}: ${found.notes.length} notes in ${found.folders} folders.`,
					'',
					...listed,
					END,
				].join('\n');

				if (run.signal.aborted) return;
				if (await ctx.vault.exists(path)) {
					// Through the editor when it shows the report, so the caret stays with the user's
					// text; on disk otherwise, refused when a background tab holds unsaved edits.
					await editNote(ctx, toAbsolute(ctx, path), (text) => (run.signal.aborted ? text : replaceBlock(text, block)));
				} else {
					if (run.signal.aborted) return;
					await ctx.vault.create(path, `# Report: ${folder}\n\nYour notes here are kept when the report is regenerated.\n\n${block}\n`);
				}
				if (run.signal.aborted) return;
				await ctx.workspace.openNote(path);
			},
		});
		ctx.labs.place('report', { menu: { on: ['folder'] } });
	},
};

```

---

## `folder-report/manifest.json`

```
{
	"id": "folder-report",
	"name": "Folder report",
	"version": "1.0.0",
	"description": "Example mod: right-click a folder to write a report of its notes, regenerated in place without touching your own text"
}

```

---

## `hello/main.js`

```javascript
// Example vault mod. To try it, copy this folder to <vault>/_system/mods/hello/
// and turn on Settings > Labs > Vault mods. Guide: help/documentation/28-mods.md

/** The notes this mod creates go here, so it never touches your own folders */
const FOLDER = 'Hello mod';

/**
 * A title as one safe file name without extension; '' when nothing is left (the caller refuses it).
 * Replaces path separators, ":", the characters that end a [[link]] target (# | ^ [ ]) and control
 * characters; drops leading dots (a dotfile is hidden); caps the name at 200 UTF-8 bytes.
 */
function safeName(title) {
	const MAX_BYTES = 200;
	const cleaned = String(title)
		.replace(/[\\/:#|^[\]]/g, ' ')
		.replace(/\p{Cc}/gu, ' ')
		.replace(/\s+/g, ' ')
		.trim()
		.replace(/^[.\s]+/, '');
	const encoder = new TextEncoder();
	let name = '';
	let bytes = 0;
	for (const char of cleaned) {
		bytes += encoder.encode(char).length;
		if (bytes > MAX_BYTES) break;
		name += char;
	}
	return name.trim();
}

export default {
	onload(ctx) {
		ctx.addAction({
			id: 'say-hello',
			title: 'Say hello',
			description: 'Shows a toast',
			run: () => ctx.notify('Hello from a mod'),
		});

		ctx.addAction({
			id: 'new-note',
			title: 'New note',
			description: `Creates a note in "${FOLDER}" and opens it`,
			input: { placeholder: 'Note title' },
			run: async (text, run) => {
				const title = text.trim();
				const name = safeName(title);
				// Enter on an empty field runs the action with ''.
				if (!name) throw new Error('Type a title with at least one letter or digit');
				const path = `${FOLDER}/${name}.md`;

				// Stop aborts run.signal: check it between steps.
				if (run.signal.aborted) return;
				await ctx.vault.create(path, `# ${title}\n\nCreated by the hello mod.\n`);
				if (run.signal.aborted) return;
				// No run.log or run.progress: a run with output stays open on Done, on top of the note.
				await ctx.workspace.openNote(path);
			},
		});

		ctx.addRailButton({
			id: 'main',
			title: 'Hello',
			icon: 'lucide:sparkles',
			actions: ['say-hello', 'new-note'],
		});
	},
};

```

---

## `hello/manifest.json`

```
{
	"id": "hello",
	"name": "Hello",
	"version": "1.0.0",
	"description": "Example mod: a toast, and an action that asks for a title, creates a note and opens it"
}

```

---

## `kokobrain-mod.d.ts`

```
// Type declarations for Kokobrain vault mods, for checking a plain `main.js`
// in an editor (or with `tsc`). Standalone: no imports; it needs only the DOM
// lib (for `AbortSignal`, `DOMException` and `HTMLElement`).
//
// Use from a mod: put this file next to `main.js` and annotate the default
// export in a JSDoc comment. The type lives only in the comment, so the loader
// never sees it (a real `import` would make the mod fail to load):
//
//   // @ts-check
//   /** @type {import('./kokobrain-mod').Mod} */
//   const mod = {
//   	onload(ctx) {
//   		ctx.addAction({ id: 'hi', title: 'Say hi', run: () => ctx.notify('Hi') });
//   	},
//   };
//   export default mod;
//
// `Mod` gives `ctx` the full `ModContext` (stable contract plus `labs`, `app`
// and `kb`). Use `ModV1` instead to type a mod against the stable contract
// only, so any use of `ctx.labs`, `ctx.app` or `ctx.kb` is a type error.
// Guide: help/documentation/mods/12-types-build-and-test.md
//
// The file has three parts, each marked by a banner:
// 1. STABLE: contract v1, verbatim from the app's contract (the `...V1` types).
//    src/tests/help/mods-types.test.ts fails the app's type check when this
//    part drifts from the contract the app is built against.
// 2. UNSTABLE: `ctx.labs`. Experimental, outside contract v1.
// 3. RAW: `ctx.app` and `ctx.kb()`, the app's live internals. Hand-written,
//    partial and loose; nothing checks them against the app, and they can
//    change in any release.

// ===========================================================================
// 1. STABLE: vault mods API, contract version 1
// ===========================================================================

/** The mod's identity, from its manifest */
export interface ModInfoV1 {
	/** Manifest id, equal to the mod's folder name */
	id: string;
	/** Manifest display name */
	name: string;
	/** Manifest version string */
	version: string;
	/** Vault-relative folder of the mod, e.g. `_system/mods/hello` */
	dir: string;
}

/** Toast style for `ctx.notify` */
export type ModNotifyKindV1 = 'info' | 'success' | 'warning' | 'error';

/** Options for `ctx.notify` */
export interface ModNotifyOptionsV1 {
	/** Toast style; `'info'` when omitted */
	kind?: ModNotifyKindV1;
}

/** One line of text an action asks for before it runs */
export interface ModActionInputV1 {
	/** Placeholder of the text field */
	placeholder?: string;
}

/**
 * What a running action receives as its second argument. The picker shows the
 * run: its progress bar, its log, and Stop.
 */
export interface ModRunV1 {
	/** Clicked menu target; absent from rail and palette invocations. */
	target?: {
		/** Surface the action was selected from */
		on: 'note' | 'folder';
		/** Vault-relative path; an empty string is the vault root */
		path: string;
	};
	/**
	 * Aborted on Stop, when the mod unloads (mods switched off, the mod switched
	 * off or deleted) and when the vault closes; not when the mod reloads after a
	 * save, which waits for its runs to end. Check `signal.aborted` between steps
	 * or pass it to `fetch`: a synchronous loop cannot be stopped.
	 */
	signal: AbortSignal;
	/** Adds a line to the run's log; the run view keeps the last 500 */
	log: (text: string) => void;
	/** Sets the progress bar to `done` of `total`, with an optional label */
	progress: (done: number, total: number, label?: string) => void;
	/**
	 * The dialogs of this run, with the same methods as `ctx.ui`. Use it in
	 * actions, and `ctx.ui` outside them.
	 *
	 * When `signal` aborts (Stop or unload), the run's open and queued dialogs
	 * close and their promises reject with a `DOMException` named `AbortError`,
	 * so the action stops at its next `await`; later calls reject with it at once.
	 * `loading`'s task signal also aborts then, and its promise rejects without
	 * waiting for the task, whose JavaScript may still be running. The user
	 * cancelling a dialog still resolves `undefined` / `false` / `null`.
	 */
	ui: ModUiV1;
}

/**
 * An action a mod adds with `ctx.addAction`; its rail buttons list it in their
 * picker. An action has one live run at a time: starting it again while it runs
 * opens the live run instead of starting another.
 */
export interface ModActionV1 {
	/** Unique within the mod */
	id: string;
	/** Picker row title, also named in the error toast when `run` fails */
	title: string;
	/** Picker row subtitle */
	description?: string;
	/** When set, picking the action shows a text field; Enter runs it with the text, Escape cancels */
	input?: ModActionInputV1;
	/**
	 * Runs the action with the typed text (`''` without `input`) and its run;
	 * may be async. A throw or rejection ends the run failed and shows an error
	 * toast, unless the run's signal was aborted first.
	 */
	run: (input: string, run: ModRunV1) => unknown;
}

/**
 * A rail button a mod adds with `ctx.addRailButton`; a click opens a picker of
 * its actions, or, when it resolves to one action, runs it (or opens its text field)
 */
export interface ModRailButtonV1 {
	/** Unique within the mod */
	id: string;
	/** Button tooltip and picker title */
	title: string;
	/** Icon ref, `pack:name` (e.g. `lucide:sparkles`) or a bare lucide name */
	icon: string;
	/** Action ids the picker lists, in this order; every action of the mod when omitted. Unknown ids are skipped */
	actions?: string[];
}

/** A direct child of a folder, as `ctx.vault.list` returns it */
export interface ModVaultEntryV1 {
	/** File or folder name, e.g. `Idea.md` */
	name: string;
	/** Vault-relative path, e.g. `Ideas/Idea.md` */
	path: string;
	/** Whether the entry is a folder */
	isFolder: boolean;
}

/** One frontmatter property, as `ctx.vault.updateFrontmatter` hands them to `mutate` */
export interface ModPropertyV1 {
	/** The YAML key, e.g. `status` */
	key: string;
	/** The parsed value; a `list` property holds a `string[]` */
	value: string | number | boolean | string[];
	/** The value's type, detected from the YAML on read and used to write it back */
	type: 'text' | 'list' | 'number' | 'date' | 'boolean';
}

/**
 * Vault file access for a mod. Every path is vault-relative (`Ideas/Idea.md`):
 * a path that is empty, starts with `/`, or has an empty, `.` or `..` segment
 * rejects with `Invalid vault path "<path>"`. File system errors reject as they come.
 */
export interface ModVaultV1 {
	/** Resolves to the file's text */
	read: (path: string) => Promise<string>;
	/** Resolves to whether a file or folder exists at `path` */
	exists: (path: string) => Promise<boolean>;
	/** Resolves to the folder's direct children (no recursion, dot entries left out); `''` lists the vault root */
	list: (folder: string) => Promise<ModVaultEntryV1[]>;
	/**
	 * Creates a new file at exactly `path`, creating missing parent folders, and
	 * resolves to `path`. Rejects with `"<path>" already exists; use write` when
	 * something is already there; never renames.
	 */
	create: (path: string, content: string) => Promise<string>;
	/**
	 * Overwrites an existing file; an open tab shows the new content. Rejects
	 * with `"<path>" does not exist; use create` for a missing file, and with
	 * `"<path>" has unsaved changes in an open tab` instead of losing the user's edits.
	 */
	write: (path: string, content: string) => Promise<void>;
	/**
	 * Rewrites the frontmatter of the Markdown note at `path` (`.md`, `.markdown`)
	 * and leaves its body as it is. Any other file rejects with
	 * `Mod "<id>": vault.updateFrontmatter needs a Markdown note`, nothing written;
	 * a missing note rejects with the read error.
	 *
	 * `mutate` gets the current properties in file order and returns the new full
	 * list. It must be pure: it can run twice.
	 *
	 * Nothing is written when the rebuilt note equals the file byte for byte. The
	 * first write may normalize the YAML (a block list becomes a flow list), so
	 * returning the same array does not promise that nothing is written.
	 *
	 * An open tab keeps its unsaved body edits and is saved at once; unlike
	 * `write`, a dirty tab is not refused. A tab whose path holds `//` (a daily
	 * note under a folder setting ending in `/`) is not found, as with `write`.
	 *
	 * A refused or failed write rejects with an `Error` whose `name` is
	 * `FrontmatterWriteError` and whose
	 * `reason` is one of `unparseable`, `nested`, `comments`, `duplicate-keys`,
	 * `alias-collision`, `anchors` (lossy frontmatter, nothing written),
	 * `save-failed` (the editor already showed a toast; show no other),
	 * `vault-changed` or `missing`. `writeFailureText(err)` from
	 * `@kokobrain/mod-core/errors` turns it into text for the user.
	 *
	 * Concurrent calls on one note race and the last write wins: call it one note
	 * at a time. It is a save, so it fires `onNoteSaved`, the mod's own included
	 * unless it subscribed with `ignoreOwnWrites`: a callback that writes the
	 * note it was told about can loop.
	 */
	updateFrontmatter: (path: string, mutate: (props: ModPropertyV1[]) => ModPropertyV1[]) => Promise<void>;
	/** Renames a file or folder within its parent; newName is one name, including any extension. Resolves to the new relative path. */
	rename: (path: string, newName: string) => Promise<string>;
	/** Moves a file or folder into targetFolder ('' for the vault root). Resolves to its relative path, unchanged if already there. */
	move: (path: string, targetFolder: string) => Promise<string>;
	/** Moves a file or folder to Trash, detecting folders and cleaning up their children automatically. */
	delete: (path: string) => Promise<void>;
}

/** The app's workspace, for a mod */
export interface ModWorkspaceV1 {
	/** Opens the note at a vault-relative path in the editor, or switches to its tab; rejects when the note does not exist */
	openNote: (path: string) => Promise<void>;
}

/** Options for `ctx.ui.alert` */
export interface ModAlertOptionsV1 {
	/** Dialog title */
	title: string;
	/** Text under the title */
	message?: string;
	/** Dialog style; `'info'` when omitted */
	kind?: ModNotifyKindV1;
}

/** Options for `ctx.ui.confirm` */
export interface ModConfirmOptionsV1 {
	/** Dialog title */
	title: string;
	/** Text under the title */
	message?: string;
	/** Label of the confirm button; `'OK'` when omitted */
	confirmLabel?: string;
	/** Label of the cancel button; `'Cancel'` when omitted */
	cancelLabel?: string;
	/** Styles the confirm button as destructive */
	destructive?: boolean;
}

/** Options for `ctx.ui.prompt` */
export interface ModPromptOptionsV1 {
	/** Dialog title */
	title: string;
	/** Text under the title */
	message?: string;
	/** Label above the field */
	label?: string;
	/** Placeholder of the field */
	placeholder?: string;
	/** Initial text of the field; `''` when omitted */
	value?: string;
	/** A multi-line field: Cmd+Enter submits, Enter adds a line */
	multiline?: boolean;
}

/** Options for `ctx.ui.loading` */
export interface ModLoadingOptionsV1 {
	/** Adds a Cancel button that aborts the task's signal */
	cancellable?: boolean;
}

/**
 * The app's dialogs, in its theme, with the mod's name as a caption. One
 * shows at a time; a second call waits until the first is closed. When the mod
 * unloads, its dialogs close as cancelled. Each rejects with
 * `Mod "<id>": ...` on bad arguments and `Mod "<id>" is unloaded` after unload.
 * `ctx.ui` dialogs belong to the mod, not to a run, and do not close on Stop;
 * an action uses `run.ui`.
 */
export interface ModUiV1 {
	/** Shows a message; resolves when it is dismissed */
	alert: (options: ModAlertOptionsV1) => Promise<void>;
	/** Asks yes or no; resolves `true` on confirm (Enter), `false` on cancel (Esc) */
	confirm: (options: ModConfirmOptionsV1) => Promise<boolean>;
	/** Asks for text; resolves to it, or to `null` when cancelled */
	prompt: (options: ModPromptOptionsV1) => Promise<string | null>;
	/** Fuzzy-selects an item; returns the original object, or null on cancel. Duplicate ids reject. */
	pick: <T extends { id: string; title: string; description?: string }>(options: {
		/** Dialog title */
		title: string;
		/** Search field hint; defaults to "Search items..." */
		placeholder?: string;
		/** Items with unique ids; all are searchable, with at most 100 matches rendered */
		items: T[];
	}) => Promise<T | null>;
	/**
	 * Runs `task(signal)` at once while a dialog that cannot be dismissed shows
	 * `label` and a spinner, and resolves or rejects with the task. The signal
	 * aborts on Cancel (with `cancellable`) and when the mod unloads.
	 */
	loading: <T>(label: string, task: (signal: AbortSignal) => T | Promise<T>, options?: ModLoadingOptionsV1) => Promise<T>;
}

/**
 * The theme's Global colors, the mod color contract. Each key is a CSS
 * variable on the document (`cardForeground` is `--card-foreground`), which a
 * mod's DOM can use directly; the values here are the resolved ones, in the
 * color syntax the theme uses (`#rrggbb`, `oklch(...)`).
 */
export interface ModThemeColorsV1 {
	/** `--background` */
	background: string;
	/** `--foreground` */
	foreground: string;
	/** `--card` */
	card: string;
	/** `--card-foreground` */
	cardForeground: string;
	/** `--popover` */
	popover: string;
	/** `--popover-foreground` */
	popoverForeground: string;
	/** `--primary` */
	primary: string;
	/** `--primary-foreground` */
	primaryForeground: string;
	/** `--secondary` */
	secondary: string;
	/** `--secondary-foreground` */
	secondaryForeground: string;
	/** `--muted` */
	muted: string;
	/** `--muted-foreground` */
	mutedForeground: string;
	/** `--accent` */
	accent: string;
	/** `--accent-foreground` */
	accentForeground: string;
	/** `--destructive` */
	destructive: string;
	/** `--destructive-foreground` */
	destructiveForeground: string;
	/** `--border` */
	border: string;
	/** `--input` */
	input: string;
	/** `--ring` */
	ring: string;
	/** `--divider` */
	divider: string;
}

/** The applied theme, as `ctx.theme` reports it */
export interface ModThemeStateV1 {
	/** Whether the applied theme is light or dark */
	mode: 'light' | 'dark';
	/** The contract colors, resolved */
	colors: ModThemeColorsV1;
}

/** The app's theme, for a mod that builds its own UI */
export interface ModThemeV1 {
	/** The applied theme, read when accessed */
	readonly current: ModThemeStateV1;
	/**
	 * Calls `callback` with the new theme after every theme change. Returns a
	 * disposer; it is also removed at unload. A throwing callback goes to the
	 * debug log.
	 */
	onChange: (callback: (theme: ModThemeStateV1) => void) => () => void;
}

/**
 * How `ctx.loadData` rejects when `data.json` is not valid JSON. The file was
 * moved aside first, byte for byte, so the next `loadData` resolves to `null`
 * and a later `saveData` cannot overwrite the only copy.
 */
export interface ModDataCorruptErrorV1 extends Error {
	/** Tells this failure from a file system one, which leaves `data.json` in place */
	name: 'ModDataCorruptError';
	/** Vault-relative path of the kept copy, `.kokobrain/mods/<id>/data.corrupt-<timestamp>.json` */
	corruptPath: string;
}

/**
 * Read-only matching with the filter expressions of views and Auto Organize
 * rules. The expression language is the app's and evolves with it: this
 * promises the function shapes and the rules below, not every function name.
 * Paths in and out are vault-relative, but inside an expression `file.path`
 * and `file.folder` are absolute: write `file.inFolder("Ideas")`, not
 * `file.path == "Ideas/A.md"`. Both reject `Mod "<id>": query.<op>: ...`
 * when the expression is empty, does not parse or calls an unknown function,
 * and before the vault's notes are indexed (retry later). An error while
 * evaluating it on one note (an unknown method, a method on a missing
 * property) counts as no match for that note. Results follow the app's
 * index, which lags a write in file times and sizes and after a move.
 */
export interface ModQueryV1 {
	/** Resolves to whether the indexed note at `path` matches `expression`. Also rejects `Invalid vault path "<path>"`, and `"<path>" is not an indexed note` when the index has no record for it (a non-Markdown file, a missing file, a note just moved) */
	matches: (expression: string, path: string) => Promise<boolean>;
	/** Resolves to the sorted paths of the notes matching `expression`, listed like an inline collection block: no system-folder note, `.view` or type definition, and no archived note unless the expression cites `archived` */
	notes: (expression: string) => Promise<string[]>;
}

/** A rename or move the app made */
export interface ModNoteMovedV1 {
	/** Vault-relative path the file or folder left */
	from: string;
	/** Vault-relative path it landed on */
	to: string;
}

/** A note the app created */
export interface ModNoteCreatedV1 {
	/** Vault-relative path of the new note */
	path: string;
}

/** What a mod's `onload` receives. Every function throws once the mod is unloaded or the vault changed. */
export interface ModContextV1 {
	/** Contract version, `1` */
	apiVersion: 1;
	/** The mod's identity */
	mod: ModInfoV1;
	/** Aborted when the mod unloads */
	signal: AbortSignal;
	/** Adds a cleanup that runs at unload, after `onunload`, in reverse order of registration */
	register: (dispose: () => void) => void;
	/** Shows a toast prefixed with the mod's name */
	notify: (message: string, options?: ModNotifyOptionsV1) => void;
	/** Writes to the debug log under the `MOD:<id>` tag */
	log: (...args: unknown[]) => void;
	/** Adds an action; throws on a duplicate id. Returns a disposer; it is also removed at unload */
	addAction: (action: ModActionV1) => () => void;
	/**
	 * Adds a rail button; throws on a duplicate id. Returns a disposer; it is also
	 * removed at unload. Clicking it for an action that is running opens that live
	 * run instead of starting another.
	 */
	addRailButton: (button: ModRailButtonV1) => () => void;
	/**
	 * Tracks `read` and calls `onChange` only when its value changes by Object.is,
	 * not at subscription. Both failures go to the mod's debug log. The handler
	 * is untracked. Returns a disposer; it is also removed at unload.
	 */
	watch: <T>(read: () => T, onChange: (value: T) => void) => () => void;
	/**
	 * In a later timer, after the synchronous save observers, reports a saved
	 * note's vault-relative path and the text that was saved. Callback failures
	 * go to the mod's debug log. Returns a disposer; unload also unsubscribes and
	 * cancels pending callbacks.
	 *
	 * `content` is a snapshot: by the time the callback runs, a later save may
	 * have replaced it. Read `content` to decide; to write, read the note again
	 * right before writing. On an app older than `content` and
	 * `ignoreOwnWrites`, `content` is `undefined` and the option is ignored
	 * (`minAppVersion` is not enforced), so check `typeof content === 'string'`.
	 *
	 * With `ignoreOwnWrites: true`, saves caused by this mod's own
	 * `ctx.vault.write` and `ctx.vault.updateFrontmatter` are not reported; while
	 * an `updateFrontmatter` call is in flight, any save of that note is skipped,
	 * an editor save included. Edits through `ctx.app` or the editor are saves like any other, including
	 * `editNote` on the open tab, which saves through autosave; `editNote` on
	 * disk goes through `ctx.vault.write` and is skipped. The option filters
	 * only this mod's writes: another mod's write, or an Auto Organize rule
	 * running this mod's action, can still start a loop. Without the option a
	 * callback that writes again with `ctx.vault.write` can loop; either way,
	 * switching off the mod in Labs stops it.
	 */
	onNoteSaved: (
		callback: (path: string, content: string) => void,
		options?: { ignoreOwnWrites?: boolean },
	) => () => void;
	/**
	 * In a later timer, reports a file or folder the app renamed or moved, with
	 * vault-relative paths: from the file explorer, drag and drop, Auto Organize,
	 * or `ctx.vault.rename` and `ctx.vault.move` of any mod, this one included.
	 * Callback failures go to the mod's debug log. Returns a disposer; unload
	 * also unsubscribes and cancels pending callbacks.
	 *
	 * It runs once the move is complete: links in other notes are already
	 * rewritten and the file tree already uses `to`. `ctx.query` may not see the
	 * note at `to` until the app's index refreshes, a few seconds later.
	 *
	 * A folder is reported once, for the folder: every path under `from + '/'`
	 * is now under `to + '/'`. Not called for deletes, for moves made outside
	 * the app (Finder, git, sync), or for a Trash restore.
	 *
	 * A callback that renames or moves again can loop; switching off the mod in
	 * Labs stops it.
	 */
	onNoteMoved: (callback: (event: ModNoteMovedV1) => void) => () => void;
	/**
	 * In a later timer, reports a note made by one of the app's note creators
	 * (the file explorer, the command palette, a wikilink, the quick switcher,
	 * periodic notes and templates), with its vault-relative path. Callback
	 * failures go to the mod's debug log. Returns a disposer; unload also
	 * unsubscribes and cancels pending callbacks.
	 *
	 * It runs once the creator is done, including opening the note's tab when
	 * the creator opens one, so a write from the callback reaches the open tab
	 * and is not lost to its autosave.
	 *
	 * Not reported, because they reach mods through `onNoteSaved`: Quick Capture
	 * captures, deep links, a folder note made by the icon picker, and an empty
	 * template file. Not called for notes created outside the app (Finder, git,
	 * sync), for a Trash restore, or for `ctx.vault.create` of a mod; that write
	 * fires `onNoteSaved` where the app notifies for it.
	 *
	 * Writing to the new note from the callback is a save, so it fires
	 * `onNoteSaved`; subscribe there with `ignoreOwnWrites` to skip this mod's
	 * own write.
	 */
	onNoteCreated: (callback: (event: ModNoteCreatedV1) => void) => () => void;
	/** Reads and writes vault files by vault-relative path */
	vault: ModVaultV1;
	/** Read-only queries over the vault's notes */
	query: ModQueryV1;
	/** Opens notes */
	workspace: ModWorkspaceV1;
	/** The app's alert, confirm, prompt and loading dialogs */
	ui: ModUiV1;
	/** The theme's colors */
	theme: ModThemeV1;
	/**
	 * Resolves to what `saveData` last saved, or to `null` when the file is not
	 * there. Rejects with a `ModDataCorruptErrorV1` when it is not valid UTF-8
	 * JSON, and with an `Error` when it cannot be read or moved aside: `saveData`
	 * then refuses until a later load resolves or reports the file as corrupt, or the mod reloads.
	 */
	loadData: () => Promise<unknown>;
	/**
	 * Saves `data` as `<vault>/.kokobrain/mods/<id>/data.json`, atomically, off the
	 * index, search, file history and Auto Organize. Calls land in order, so the last
	 * one wins; `data` is read at the call. Rejects `Mod "<id>": ...` when JSON
	 * cannot represent it or the last load could not read or move the file, and with an `Error` when the
	 * write fails. A mod that never loads replaces whatever the file held.
	 */
	saveData: (data: unknown) => Promise<void>;
}

/** The default export of a mod's `main.js` */
export interface ModV1 {
	/** Called once when the mod loads; may be async */
	onload: (ctx: ModContextV1) => unknown;
	/** Called once when the mod unloads, before the registered cleanups */
	onunload?: () => unknown;
}

// ===========================================================================
// 2. UNSTABLE: ctx.labs
// Experimental entry points outside contract v1. They can change or go away in
// any app release without an `apiVersion` bump.
// ===========================================================================

/**
 * UNSTABLE. Where `ctx.labs.place` shows an action. Give at least one of
 * `palette` or `menu` (the type cannot say so): `{}` throws
 * `Mod "<id>": labs.place needs palette: true or menu`.
 */
export interface ModPlacement {
	/** Lists the action in the command palette as `<Mod name>: <Action title>`; must be exactly `true` */
	palette?: true;
	/** Adds the action to context menus */
	menu?: {
		/** `'note'`: rows of the rail note list; `'folder'`: folder rows and the vault root of the Files navigator */
		on: ('note' | 'folder')[];
		/** Note rows that show it: `'markdown'` (`.md`, `.markdown`; the default) or `'all'`. Ignored for folders */
		files?: 'markdown' | 'all';
	};
}

/** UNSTABLE. `ctx.labs` */
export interface ModLabs {
	/**
	 * Places an action this mod already added with `ctx.addAction`. Returns a
	 * disposer; removing the action or unloading the mod also removes the
	 * placement. A later placement with `menu` replaces the earlier menu entry.
	 * Throws `Mod "<id>": unknown action id "<actionId>"` for an action that is not registered.
	 */
	place: (actionId: string, options: ModPlacement) => () => void;
}

// ===========================================================================
// 3. RAW: ctx.app and ctx.kb()
// The app's own live objects, typed by hand: only the members a mod usually
// needs, often looser or narrower than the real ones. No compatibility
// promise, and no test checks them against the app. Every path here is
// ABSOLUTE (`${ctx.app.vaultStore.path}/Folder/Note.md`), unlike `ctx.vault`.
// Member by member: help/documentation/mods/09-raw-app.md
// ===========================================================================

/** RAW. An open editor tab */
export interface RawEditorTab {
	/** Absolute path; virtual tabs (tasks, tags, graph, event calendar) start with `__virtual__/` */
	path: string;
	/** Display name (the file name) */
	name: string;
	/** Current text, which may hold unsaved edits */
	content: string;
	/** Last saved text; the tab is dirty when it differs from `content` */
	savedContent: string;
	/** `undefined` for notes and plain text or code files */
	fileType?: 'markdown' | 'collection' | 'tasks' | 'graph' | 'tags' | 'canvas' | 'kanban' | 'event-calendar';
	/** Whether the tab is pinned */
	pinned?: boolean;
}

/** RAW. One line of a CodeMirror document */
export interface RawEditorLine {
	/** Offset of the line start */
	from: number;
	/** Offset of the line end, before the line break */
	to: number;
	/** 1-based line number */
	number: number;
	/** Text of the line, without the line break */
	text: string;
}

/** RAW. A CodeMirror document (`view.state.doc`) */
export interface RawEditorDoc {
	/** Length in characters */
	length: number;
	/** Number of lines */
	lines: number;
	/** The line with a 1-based number */
	line: (n: number) => RawEditorLine;
	/** The line around an offset */
	lineAt: (pos: number) => RawEditorLine;
	/** Text between two offsets */
	sliceString: (from: number, to?: number) => string;
	/** The whole text */
	toString: () => string;
}

/** RAW. One text change: replace `from`..`to` (default `from`) with `insert` (default `''`) */
export interface RawEditorChange {
	from: number;
	to?: number;
	insert?: string;
}

/** RAW. The plain-object part of a CodeMirror transaction spec a mod can build without CodeMirror */
export interface RawEditorTransaction {
	/** Offsets refer to the document before the change */
	changes?: RawEditorChange | readonly RawEditorChange[];
	/** New selection; a caret when `head` is omitted */
	selection?: { anchor: number; head?: number };
	/** Scrolls the selection into view */
	scrollIntoView?: boolean;
	/** Groups the change in the undo history, e.g. `'input'` */
	userEvent?: string;
}

/** RAW. The editor state (`view.state`); read it at use time, it changes with every edit and tab switch */
export interface RawEditorState {
	doc: RawEditorDoc;
	selection: { main: { from: number; to: number; anchor: number; head: number; empty: boolean } };
	/** A CodeMirror transaction spec that replaces the selection with `text`; pass it to `dispatch` unread */
	replaceSelection: (text: string) => RawOpaqueEditorSpec;
}

/** RAW. A CodeMirror-built spec (its `changes` is a `ChangeSet`, not plain objects): only pass it to `dispatch` */
export interface RawOpaqueEditorSpec {
	readonly __codemirrorSpec: never;
}

/**
 * RAW. The CodeMirror `EditorView`, only the members a plain-JS mod can use.
 * One view is shared by the Markdown tabs and replaced after a canvas, kanban,
 * collection or virtual tab: re-read `editorStore.editorView` at each use and
 * check `dom.isConnected`.
 */
export interface RawEditorView {
	dom: HTMLElement;
	contentDOM: HTMLElement;
	scrollDOM: HTMLElement;
	state: RawEditorState;
	/** Applies an edit like typing does: marks the tab dirty, arms autosave, adds an undo step */
	dispatch: (...specs: (RawEditorTransaction | RawOpaqueEditorSpec)[]) => void;
	focus: () => void;
}

/** RAW. `ctx.app.editorStore` (reactive: usable in `ctx.watch`) */
export interface RawEditorStore {
	readonly tabs: RawEditorTab[];
	/** `-1` when no tab is active */
	readonly activeIndex: number;
	readonly activeTab: RawEditorTab | null;
	/** Absolute path of the active tab; the narrowest value to watch */
	readonly activeTabPath: string | null;
	/** Text of the active tab; changes on every keystroke */
	readonly activeTabContent: string | null;
	/** `false` in source mode */
	readonly isLivePreview: boolean;
	/** `null` when no tab is active or the active tab is not shown in the text editor */
	readonly editorView: RawEditorView | null;
	/** Switches to an open tab by index */
	setActiveIndex: (index: number) => void;
}

/** RAW. `ctx.app.vaultStore` */
export interface RawVaultStore {
	/** Absolute vault root, no trailing slash; never null while the mod is loaded */
	readonly path: string;
	/** Vault folder name */
	readonly name: string | null;
	/** Bumped (throttled) when the index changes */
	readonly vaultIndexVersion: number;
	/** `false` until the vault's first index build finished */
	readonly indexReady: boolean;
	/** Makes the next index update refresh `ctx.kb()` and the panels at once, instead of after the throttle; call it before the write */
	requestPromptIndexRefresh: () => void;
}

/** RAW. Where `openNoteAt` puts the caret */
export type RawNoteTarget = { kind: 'line'; line: number } | { kind: 'offset'; offset: number };

/** RAW. One frontmatter property, as `updateNoteFrontmatter` hands them to `mutate` */
export interface RawProperty {
	key: string;
	value: string | number | boolean | string[];
	type: 'text' | 'list' | 'number' | 'date' | 'boolean';
}

/** RAW. How `updateNoteFrontmatter` rejects, apart from read errors of a missing file (which come as they are) */
export interface RawFrontmatterWriteError extends Error {
	name: 'FrontmatterWriteError';
	/** `save-failed`: the editor already showed a toast */
	reason:
		| 'unparseable'
		| 'nested'
		| 'comments'
		| 'duplicate-keys'
		| 'alias-collision'
		| 'anchors'
		| 'save-failed'
		| 'vault-changed'
		| 'missing';
	/** Absolute path of the note */
	path: string;
}

/** RAW. A note type the vault defines */
export interface RawTypeMetadata {
	/** Type name, first letter uppercased, e.g. `Project` */
	name: string;
	/** Absolute path of the definition note */
	path: string | null;
	/** Lucide icon name */
	icon: string;
	color: string;
	order: number;
	sidebarLabel: string;
	/** Vault-relative template path */
	template: string | null;
	/** Vault-relative folder of new notes of the type; `null` is the root */
	folder: string | null;
	sort: string;
	view: string;
	visible: boolean;
	listPropertiesDisplay: string[];
	archiveTo: string | null;
	hub: boolean;
}

/** RAW. `ctx.app.typeDefinitionsStore` */
export interface RawTypeDefinitionsStore {
	/** Exact, case-sensitive name match */
	getTypeMetadata: (name: string) => RawTypeMetadata | undefined;
	/** Only types that have a definition note */
	readonly typeMetadataMap: ReadonlyMap<string, RawTypeMetadata>;
	/** A new array on every read, sorted by `order` */
	readonly sortedTypes: RawTypeMetadata[];
}

/** RAW. A person from the app's 1:1 picker */
export interface RawPerson {
	name: string;
	/** Absolute path of the person's note */
	path: string;
	context: 'work' | 'personal';
}

/** RAW. One registered mod action, from any mod */
export interface RawModCommand {
	/** `mod:<mod id>:action:<action id>` */
	id: string;
	/** `<Mod name>: <Action title>` */
	label: string;
	/** Starts the action like the palette does (input field, or reveals a live run); returns nothing, throws `Mod "<id>" is unloaded` when stale */
	run: () => void;
	/** Whether a `ctx.labs.place({ palette: true })` placement is live */
	palette: boolean;
}

/** RAW. `ctx.app.modCommandsStore` */
export interface RawModCommandsStore {
	/** New objects on every read: never return it from a `ctx.watch` read; look rows up when calling */
	readonly list: readonly RawModCommand[];
}

/** RAW. A rail action button */
export interface RawRailAction {
	/** Unique key; an entry with the same key replaces it */
	key: string;
	label: string;
	/** `pack:name` or a bare lucide name */
	icon: string;
	color?: { light: string; dark: string };
	busy?: () => boolean;
	run: () => void;
}

/** RAW. A note-row or folder context menu item */
export interface RawMenuItem {
	/** Unique id; an entry with the same id replaces it */
	id: string;
	label: string;
	on: readonly ('note' | 'folder')[];
	files?: 'markdown' | 'all';
	/** `path` is vault-relative; `''` is the vault root */
	run: (target: { on: 'note' | 'folder'; path: string }) => void;
}

/**
 * RAW. `ctx.app.railRegistryStore`. Each register function returns an
 * unregister function: pass it to `ctx.register`, unload does not undo raw
 * registrations. Navigators, lens providers, Today sections and folder
 * creators take Svelte components, so they are left untyped here.
 */
export interface RawRailRegistryStore {
	readonly actions: readonly RawRailAction[];
	readonly menuItems: readonly RawMenuItem[];
	registerAction: (entry: RawRailAction) => () => void;
	registerMenuItem: (entry: RawMenuItem) => () => void;
	registerNavigator: (entry: unknown) => () => void;
	registerLensProvider: (entry: unknown) => () => void;
	registerTodaySection: (entry: unknown) => () => void;
	registerFolderCreator: (entry: unknown) => () => void;
}

/**
 * RAW. `ctx.app.settingsStore`, the live app settings. Only a few fields are
 * typed. Writes PERSIST: the app saves every change to the vault's settings
 * file after a short debounce. It also holds secrets (API tokens).
 */
export interface RawSettingsStore {
	readonly templates: { folder: string; systemFolder: string };
	readonly oneOnOne: { peopleFolder: string; workPeopleFolder: string };
	[key: string]: unknown;
}

/** RAW. Options of `ctx.app.createTypedNote` (it also takes a dayjs `contextDate`, which a plain-JS mod does not have) */
export interface RawTypedNoteOptions {
	/** Written as `_type`; selects the type's folder and template. An unknown name is not an error: the note lands in the root */
	typeName: string;
	/** Note title; a taken name gets a unique suffix */
	title: string;
	/** Rewrites the content before it is written; a throw creates nothing */
	buildContent?: (base: string, target: { fileName: string; title: string; path: string }) => string;
}

/** RAW. Options of `ctx.app.openOrCreateNote` (it also takes a dayjs `contextDate`) */
export interface RawNoteCreationOptions {
	/** Absolute path, including the extension */
	filePath: string;
	/** Title for template expansion */
	title: string;
	/** Absolute template path; falls back to `inlineTemplate` when unreadable */
	templatePath?: string;
	inlineTemplate?: string;
	customVariables?: Record<string, string>;
	/** Runs on creation only; a throw creates nothing */
	buildContent?: (content: string) => string;
}

/** RAW. `ctx.app` */
export interface RawApp {
	editorStore: RawEditorStore;
	vaultStore: RawVaultStore;
	/** Opens or switches to a file; never rejects (failures show a toast): check `editorStore.activeTabPath` afterwards */
	openFileInEditor: (absolutePath: string) => Promise<void>;
	/** Opens the note, then moves the caret after the promise resolves; `null` is a no-op */
	openNoteAt: (absolutePath: string | null, target: RawNoteTarget) => Promise<void>;
	/** Resolves to the absolute path created; does not open it. Rejects `no-vault` or `create-failed` */
	createTypedNote: (options: RawTypedNoteOptions) => Promise<string>;
	/** Opens or creates today's 1:1 note with a person */
	createOneOnOneNote: (personName: string) => Promise<void>;
	/** Resolves when the picker opens; with a callback, picking a person calls it instead of creating the note */
	openOneOnOnePicker: (onSelect?: (person: RawPerson) => void | Promise<void>) => Promise<void>;
	/** Absolute path of a day's daily note (today by default); the note may not exist */
	dailyNotePath: (date?: Date) => string;
	/** Opens today's daily note, creating it from its template when missing */
	openOrCreateDailyNote: () => Promise<void>;
	/** `mutate` must be pure (it can run twice). Resolves to the note's text; rejects with a `RawFrontmatterWriteError` */
	updateNoteFrontmatter: (absolutePath: string, mutate: (props: RawProperty[]) => RawProperty[]) => Promise<string>;
	typeDefinitionsStore: RawTypeDefinitionsStore;
	modCommandsStore: RawModCommandsStore;
	railRegistryStore: RawRailRegistryStore;
	settingsStore: RawSettingsStore;
	/** Opens the file when it exists (template ignored), else creates it from the template and opens it; rejects on failure */
	openOrCreateNote: (options: RawNoteCreationOptions) => Promise<void>;
	/** Saves a dirty open tab; `true` on success or nothing to do, `false` when the write failed (toast shown) */
	saveFileByPath: (absolutePath: string) => Promise<boolean>;
	/** Pushes text into an open tab (and the editor when active) without writing the file */
	syncExternalContentToEditor: (
		absolutePath: string,
		content: string,
		markSaved: boolean,
		schedule: 'frontmatter' | 'body' | 'none',
	) => void;
}

/** RAW. A link in the index; `path` is absolute */
export interface RawKbLink {
	path: string;
	display: string;
}

/** RAW. A task of a note */
export interface RawKbTask {
	/** Text without the checkbox */
	text: string;
	/** True for any checkbox character but a space, so `[/]` and `[>]` count */
	completed: boolean;
	/** 1-based line */
	line: number;
	/** Absolute path of the note */
	path: string;
}

/** RAW. A note of the index. Frontmatter keys sit on the page itself (`page.status`), not under a `frontmatter` key */
export interface RawKbPage {
	file: {
		/** Absolute path */
		path: string;
		/** File name with extension */
		name: string;
		basename: string;
		/** Absolute parent folder */
		folder: string;
		link: RawKbLink;
		tags: string[];
		inlinks: RawKbLink[];
		outlinks: RawKbLink[];
		/** Bytes */
		size: number;
		/** Milliseconds */
		ctime: number;
		/** Milliseconds */
		mtime: number;
		tasks: RawKbTask[];
	};
	/** From `_organized` */
	organized: boolean;
	/** From `_archived`; archived notes are pages too */
	archived: boolean;
	/** From `_favorite` */
	favorite: boolean;
	/** Frontmatter properties, plus `tags`, `_type` and the relationship keys */
	[property: string]: unknown;
}

/** RAW. A QueryJS DataArray, the common members only (see help/documentation/13-queryjs.md) */
export interface RawDataArray<T> {
	readonly length: number;
	where: (predicate: (item: T) => boolean) => RawDataArray<T>;
	filter: (predicate: (item: T) => boolean) => RawDataArray<T>;
	map: <U>(fn: (item: T, index: number) => U) => RawDataArray<U>;
	flatMap: <U>(fn: (item: T) => U[]) => RawDataArray<U>;
	sort: <U>(key?: (item: T) => U, direction?: 'asc' | 'desc') => RawDataArray<T>;
	groupBy: <K>(key: (item: T) => K) => RawDataArray<{ key: K; rows: RawDataArray<T> }>;
	limit: (n: number) => RawDataArray<T>;
	find: (predicate: (item: T) => boolean) => T | undefined;
	some: (predicate: (item: T) => boolean) => boolean;
	first: () => T | undefined;
	/** A plain array copy */
	array: () => T[];
	forEach: (fn: (item: T, index: number) => void) => void;
}

/**
 * RAW. What `await ctx.kb()` resolves to: a QueryJS `kb` over the app's
 * current index snapshot, which can lag a write by seconds. Only part of it is
 * typed. Scope every read to a folder or a limit: an unscoped read builds and
 * returns every note of the vault.
 */
export interface RawKb {
	readonly version: 1;
	/** Pages of a source: `'"Folder"'` (quotes required) or `'#tag'`; no source or an unparsed one means every page */
	pages: (source?: string) => RawDataArray<RawKbPage>;
	/** The page at an absolute path */
	page: (absolutePath: string) => RawKbPage | undefined;
	/** The page of the tab that was active when `ctx.kb()` was called */
	current: () => RawKbPage | null;
	/** A detached element the render helpers append to */
	readonly container: HTMLElement;
}

// ===========================================================================
// What onload receives, and the default export
// ===========================================================================

/** What a mod's `onload` receives: the stable contract plus the unstable `labs` and the raw `app` and `kb` */
export interface ModContext extends ModContextV1 {
	/** UNSTABLE. Experimental entry points */
	readonly labs: ModLabs;
	/** RAW. The app's live objects; reading it throws `Mod "<id>" is unloaded` after unload, objects already taken stay usable */
	readonly app: RawApp;
	/** RAW. Resolves to a QueryJS `kb`. Reading it throws `Mod "<id>" is unloaded` after unload; a call rejects with it when the unload comes during the snapshot read */
	readonly kb: () => Promise<RawKb>;
}

/** The default export of a mod's `main.js`, with the full context */
export interface Mod {
	/** Called once when the mod loads; may be async */
	onload: (ctx: ModContext) => unknown;
	/** Called once when the mod unloads, before the registered cleanups */
	onunload?: () => unknown;
}

```

---

## `note-tools/main.js`

```javascript
// Example vault mod. To try it, copy this folder to <vault>/_system/mods/note-tools/
// and turn on Settings > Labs > Vault mods. Guide: help/documentation/28-mods.md,
// reference: help/documentation/mods/README.md
//
// Right-click a note in the rail's note list, or run the actions from the
// command palette on the open note. Uses ctx.app and ctx.labs: raw and
// experimental, with no compatibility promise.

/** The boolean frontmatter property the toggle flips */
const PROPERTY = 'reviewed';
const NOTE_EXTENSION = /\.(md|markdown)$/i;

/** Anything thrown, as text: a Tauri rejection is a bare string, not an Error */
function errorMessage(err) {
	const message = err?.message;
	return typeof message === 'string' ? message : String(err);
}

/**
 * The vault-relative path of the note to act on: the clicked note from a
 * menu, else the active tab. Call it before the first await, so a tab change
 * while a dialog is open cannot redirect the edit to another note.
 */
function targetNote(ctx, run) {
	let path;
	if (run.target) {
		if (run.target.on !== 'note') throw new Error('Pick a note, not a folder');
		path = run.target.path;
	} else {
		const tab = ctx.app.editorStore.activeTab;
		const root = `${ctx.app.vaultStore.path}/`;
		if (!tab || !tab.path.startsWith(root)) throw new Error('Open a note first');
		path = tab.path.slice(root.length);
	}
	if (!NOTE_EXTENSION.test(path)) throw new Error(`${path} is not a Markdown note`);
	return path;
}

/**
 * A title as one safe file name without extension; '' when nothing is left (the caller refuses it).
 * Replaces path separators, ":", the characters that end a [[link]] target (# | ^ [ ]) and control
 * characters; drops leading dots (a dotfile is hidden); caps the name at 200 UTF-8 bytes.
 */
function safeName(title) {
	const MAX_BYTES = 200;
	const cleaned = String(title)
		.replace(/[\\/:#|^[\]]/g, ' ')
		.replace(/\p{Cc}/gu, ' ')
		.replace(/\s+/g, ' ')
		.trim()
		.replace(/^[.\s]+/, '');
	const encoder = new TextEncoder();
	let name = '';
	let bytes = 0;
	for (const char of cleaned) {
		bytes += encoder.encode(char).length;
		if (bytes > MAX_BYTES) break;
		name += char;
	}
	return name.trim();
}

/** Pure, as updateNoteFrontmatter requires: it can run twice for one call */
function toggled(props) {
	const on = props.some((p) => p.key === PROPERTY && p.value === true);
	const rest = props.filter((p) => p.key !== PROPERTY);
	return on ? rest : [...rest, { key: PROPERTY, value: true, type: 'boolean' }];
}

export default {
	onload(ctx) {
		ctx.addAction({
			id: 'toggle-reviewed',
			title: `Toggle "${PROPERTY}"`,
			description: `Sets or removes ${PROPERTY}: true in the note's frontmatter`,
			run: async (_input, run) => {
				const path = targetNote(ctx, run);
				if (run.signal.aborted) return;
				let on = false;
				try {
					await ctx.app.updateNoteFrontmatter(`${ctx.app.vaultStore.path}/${path}`, (props) => {
						const next = toggled(props);
						// The last call is the one written, so its answer is the one reported.
						on = next.some((p) => p.key === PROPERTY);
						return next;
					});
				} catch (err) {
					// The editor already showed a toast for a failed save of an open tab.
					if (err?.reason === 'save-failed') return;
					throw new Error(`Cannot update ${path}: ${errorMessage(err)}`);
				}
				ctx.notify(`${path}: ${PROPERTY} ${on ? 'set' : 'removed'}`, { kind: 'success' });
			},
		});

		ctx.addAction({
			id: 'rename',
			title: 'Rename note',
			description: 'Asks for a new name; links to the note are updated',
			run: async (_input, run) => {
				const path = targetNote(ctx, run);
				const file = path.split('/').pop();
				const extension = file.match(NOTE_EXTENSION)[0];
				const current = file.slice(0, -extension.length);

				const answer = await run.ui.prompt({ title: 'Rename note', label: 'New name', value: current });
				// null is Cancel; '' is an empty submit.
				if (answer === null) return;
				// The toast reports the name actually used.
				const name = safeName(answer);
				if (!name) throw new Error('Type a name with at least one letter or digit');
				if (name === current) return;

				if (run.signal.aborted) return;
				// Renaming a note rewrites [[links]] to it in other notes.
				const renamed = await ctx.vault.rename(path, `${name}${extension}`);
				ctx.notify(`Renamed to ${renamed}`, { kind: 'success' });
			},
		});

		for (const id of ['toggle-reviewed', 'rename']) {
			ctx.labs.place(id, { palette: true, menu: { on: ['note'] } });
		}
		ctx.addRailButton({
			id: 'main',
			title: 'Note tools',
			icon: 'lucide:wrench',
			actions: ['toggle-reviewed', 'rename'],
		});
	},
};

```

---

## `note-tools/manifest.json`

```
{
	"id": "note-tools",
	"name": "Note tools",
	"version": "1.0.0",
	"description": "Example mod: note-menu and palette actions that toggle a frontmatter property and rename a note"
}

```

---

## `status-chip/main.js`

```javascript
// Example vault mod. To try it, copy this folder to <vault>/_system/mods/status-chip/
// and turn on Settings > Labs > Vault mods. Guide: help/documentation/28-mods.md,
// reference: help/documentation/mods/README.md
//
// Adds a chip to the right of the status bar. The app's DOM and ctx.app are
// raw access, with no compatibility promise.

/**
 * The right status-bar group (StatusBar.svelte). App markup, not an API: when
 * the app changes it, the chip finds no place and stays out.
 */
const STATUS_GROUP_SELECTOR = '[data-status-bar] > .status-bar-group:last-child';
/** Updates the clock */
const TICK_MS = 30_000;

const pad2 = (n) => String(n).padStart(2, '0');

/** Anything thrown, as text: a Tauri rejection is a bare string, not an Error */
function errorMessage(err) {
	const message = err?.message;
	return typeof message === 'string' ? message : String(err);
}

/**
 * A chip at the start of the right status-bar group, put back when the app
 * rebuilds the bar. A `<button>` when it has a click handler, else a `<span>`
 * (display only). Fill `node` yourself; `show()` mounts it, `hide()` removes it.
 */
function createStatusChip(onClick) {
	const node = document.createElement(onClick ? 'button' : 'span');
	if (onClick) {
		node.type = 'button';
		node.style.cursor = 'pointer';
		node.addEventListener('click', onClick);
	}
	let observer = null;
	let queued = false;
	const attach = () => {
		queued = false;
		// A frame queued before hide() still runs: without the observer check it would re-add a hidden chip.
		if (observer && !node.isConnected) document.querySelector(STATUS_GROUP_SELECTOR)?.prepend(node);
	};
	// Runs on every DOM change in the app: stay cheap, and attach at most once per frame.
	const onMutation = () => {
		if (queued || node.isConnected) return;
		queued = true;
		requestAnimationFrame(attach);
	};
	return {
		node,
		show() {
			if (!observer) {
				observer = new MutationObserver(onMutation);
				observer.observe(document.body, { childList: true, subtree: true });
			}
			attach();
		},
		hide() {
			observer?.disconnect();
			observer = null;
			// Removed, not display:none: a hidden first child would leave the bar's divider before the next item.
			node.remove();
		},
	};
}

export default {
	onload(ctx) {
		const editor = ctx.app.editorStore;
		let visible = true;

		const onClick = () => {
			ctx.app.openOrCreateDailyNote().catch((err) => {
				if (!ctx.signal.aborted) ctx.notify(`Cannot open today's note: ${errorMessage(err)}`, { kind: 'warning' });
			});
		};
		const chip = createStatusChip(onClick);
		chip.node.dataset.modStatusChip = '';
		// The bar's font and color are inherited; only the layout is the chip's own.
		chip.node.style.cssText += 'display: inline-flex; align-items: center; gap: 6px; font-variant-numeric: tabular-nums;';
		const dot = document.createElement('span');
		dot.style.cssText = 'width: 6px; height: 6px; border-radius: 50%;';
		const label = document.createElement('span');
		chip.node.append(dot, label);

		const render = () => {
			const path = editor.activeTabPath;
			const name = path ? path.split('/').pop() : 'No note';
			const now = new Date();
			// textContent, never innerHTML: a note name is user text.
			label.textContent = `${name} ${pad2(now.getHours())}:${pad2(now.getMinutes())}`;
		};
		/** Resolved colors are for values JavaScript sets; here the dot uses the accent of the current mode */
		const paint = (theme) => {
			dot.style.background = theme.colors.primary;
			chip.node.title = `Open note and time (${theme.mode} theme). Click to open today's note.`;
		};

		render();
		paint(ctx.theme.current);
		chip.show();

		// watch, theme.onChange and the action are removed at unload by the host;
		// the timer, the observer and the node are the mod's own to remove.
		ctx.watch(() => editor.activeTabPath, render);
		ctx.theme.onChange(paint);
		const timer = setInterval(render, TICK_MS);
		ctx.register(() => {
			clearInterval(timer);
			chip.node.removeEventListener('click', onClick);
			chip.hide();
		});

		ctx.addAction({
			id: 'toggle',
			title: 'Show or hide the chip',
			run: () => {
				visible = !visible;
				if (visible) chip.show();
				else chip.hide();
			},
		});
		ctx.labs.place('toggle', { palette: true });
	},
};

```

---

## `status-chip/manifest.json`

```
{
	"id": "status-chip",
	"name": "Status chip",
	"version": "1.0.0",
	"description": "Example mod: a status bar chip with the open note and the time, styled by the theme and removed cleanly at unload"
}

```

---

## `typescript-starter/.gitignore`

```
node_modules/

```

---

## `typescript-starter/LICENSE`

```
BSD Zero Clause License

Copyright (c) 2024-present Diego R.V.

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM
LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR
OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THIS SOFTWARE.


```

---

## `typescript-starter/README.md`

```markdown
# TypeScript mod starter

A mod project to copy: TypeScript sources, [`@kokobrain/mod-core`](https://github.com/diegorv/koko.brain/tree/main/packages/mod-core) for types, helpers and test fakes, an esbuild build that checks each bundle against the loader rules before it installs it, and vitest. [Types, build and test](https://github.com/diegorv/koko.brain/blob/main/help/documentation/mods/12-types-build-and-test.md) explains the build and the guard line by line. The links point to GitHub so they still work in your copy.

## Use it

1. Copy this folder outside your vault, for example to `~/dev/my-mods/`. Inside the vault, `node_modules` would be thousands of files the app indexes.
2. Optionally move the `@kokobrain/mod-core` pin in `package.json` to the latest commit on `main`: `git ls-remote https://github.com/diegorv/koko.brain refs/heads/main`.
3. Install with pnpm (npm cannot install a package from a folder of a Git repository):

   ```sh
   pnpm install
   pnpm test
   pnpm typecheck
   MODS_OUT="$HOME/path/to/vault/_system/mods" pnpm build
   ```

`pnpm build` writes `main.js` and `manifest.json` into `MODS_OUT/<id>/` for every folder under `mods/`, and the app loads them at once. Point `MODS_OUT` at an empty folder for a dry run. `pnpm watch` rebuilds on save.

## Layout

```
package.json
pnpm-workspace.yaml               lets esbuild's install script run
tsconfig.json                     type checking only; esbuild compiles
scripts/loader-rules.mjs          the app's loader rules, checked before install
scripts/check-bundle.mjs          runs those rules on any main.js
scripts/build.mjs                 bundles, checks and installs each mod
mods/daily-log/manifest.json
mods/daily-log/src/index.ts       the mod: one action and a rail button
mods/daily-log/src/log-to-today.ts
test/daily-log.test.ts            fakeCtx and fakeRun from @kokobrain/mod-core/testing
```

A folder under `mods/` is a mod. Its name is the mod id: it must equal the manifest `id`. Add a mod by copying `mods/daily-log/` and renaming it.

## The example mod

`daily-log` adds a "Log to today" action: it asks for a line, opens today's daily note (creating it from the template when missing) and appends `- HH:mm <line>` at the end, through the editor when the note is open there.

It uses `ctx.app.openOrCreateDailyNote` and `ctx.labs.place`, which are outside the stable contract and have no compatibility promise, so it imports `Mod` from `@kokobrain/mod-core/unstable`. A mod that sticks to the contract imports `Mod` from `@kokobrain/mod-core`, and any use of `ctx.app`, `ctx.labs` or `ctx.kb()` becomes a type error.

## License

BSD Zero Clause License, like `@kokobrain/mod-core`: copy it, change it and ship your mods under any license, with or without the notice.

```

---

## `typescript-starter/mods/daily-log/manifest.json`

```
{
	"id": "daily-log",
	"name": "Daily log",
	"version": "0.1.0",
	"description": "Appends a timestamped line to today's daily note",
	"color": {
		"light": "#2563eb",
		"dark": "#60a5fa"
	}
}

```

---

## `typescript-starter/mods/daily-log/src/index.ts`

```
// Appends a timestamped line to today's daily note.

import type { Mod } from '@kokobrain/mod-core/unstable';

import { logToToday } from './log-to-today';

export default {
	onload(ctx) {
		ctx.addAction({
			id: 'log',
			title: 'Log to today',
			description: 'Appends "- HH:mm text" to today\'s daily note',
			input: { placeholder: 'What happened?' },
			run: (input, run) => logToToday(ctx, input, run),
		});
		ctx.labs.place('log', { palette: true });

		ctx.addRailButton({ id: 'main', title: 'Daily log', icon: 'lucide:notebook-pen', actions: ['log'] });
	},
} satisfies Mod;

```

---

## `typescript-starter/mods/daily-log/src/log-to-today.ts`

```
import { localTime } from '@kokobrain/mod-core/dates';
import { appendToDailyNote } from '@kokobrain/mod-core/notes';
import type { ModCtx } from '@kokobrain/mod-core/unstable';
import type { ModRunV1 } from '@kokobrain/mod-core/contract';

/** Appends "- HH:mm text" to the end of today's daily note, opening it first and creating it when missing. */
export async function logToToday(ctx: ModCtx, input: string, run: ModRunV1): Promise<void> {
	const text = input.trim();
	if (!text) return;
	const now = new Date();
	// Open, through the editor: works even when the tab has unsaved edits,
	// which ctx.vault.write refuses. Autosave persists it.
	await ctx.app.openOrCreateDailyNote();
	if (run.signal.aborted) return;
	await appendToDailyNote(ctx, `- ${localTime(now)} ${text}`, now);
	ctx.notify('Logged');
}

```

---

## `typescript-starter/package.json`

```
{
	"name": "my-mods",
	"private": true,
	"type": "module",
	"scripts": {
		"build": "node scripts/build.mjs",
		"watch": "node scripts/build.mjs --watch",
		"check-bundle": "node scripts/check-bundle.mjs",
		"typecheck": "tsc -p tsconfig.json",
		"test": "vitest run"
	},
	"devDependencies": {
		"@kokobrain/mod-core": "github:diegorv/koko.brain#c992040fcde5cf1693b497429dcb260bc35cc5b5&path:/packages/mod-core",
		"@types/node": "26.6.6",
		"esbuild": "0.28.2",
		"typescript": "7.0.2",
		"vitest": "5.1.0"
	}
}

```

---

## `typescript-starter/pnpm-workspace.yaml`

```
# esbuild downloads its platform binary in an install script, which pnpm
# runs only for packages allowed here.
allowBuilds:
  esbuild: true

```

---

## `typescript-starter/scripts/build.mjs`

```
// node scripts/build.mjs [--watch] [id ...]
// MODS_OUT=<vault>/_system/mods (any empty folder works for a dry run)
import { existsSync } from 'node:fs';
import { mkdir, readdir, readFile, rename, writeFile } from 'node:fs/promises';
import { fileURLToPath } from 'node:url';
import { context } from 'esbuild';
import { checkBundle, checkManifest } from './loader-rules.mjs';

const OUT = process.env.MODS_OUT?.trim();
if (!OUT) throw new Error('Set MODS_OUT to <vault>/_system/mods');
const SRC = fileURLToPath(new URL('../mods/', import.meta.url));
const args = process.argv.slice(2);
const watch = args.includes('--watch');
const named = args.filter((a) => a !== '--watch');
const ids = named.length ? named : (await readdir(SRC)).filter((id) => existsSync(`${SRC}${id}/manifest.json`));

/** Writes through a temp file and a rename; skips identical bytes, because every write reloads the mod. */
async function put(file, content) {
	if (existsSync(file) && (await readFile(file, 'utf8')) === content) return;
	const temp = `${file}.tmp-${process.pid}-${Date.now()}`;
	await writeFile(temp, content);
	await rename(temp, file);
}

/** Checks the bundle and the manifest, then installs both, main.js last. */
const install = (id) => ({
	name: 'install',
	setup(build) {
		build.onEnd(async (result) => {
			if (result.errors.length > 0) return;
			try {
				const code = result.outputFiles[0].text;
				const manifest = await readFile(`${SRC}${id}/manifest.json`, 'utf8');
				checkBundle(code, `${id}/main.js`);
				checkManifest(manifest, id);
				await mkdir(`${OUT}/${id}`, { recursive: true });
				await put(`${OUT}/${id}/manifest.json`, manifest);
				// Last, so the app never runs new code with an old manifest.
				await put(`${OUT}/${id}/main.js`, code);
				console.log(`built ${id}`);
			} catch (err) {
				return { errors: [{ text: err.message }] };
			}
		});
	},
});

let failed = false;
for (const id of ids) {
	const ctx = await context({
		entryPoints: [`${SRC}${id}/src/index.ts`],
		bundle: true,
		format: 'iife',
		globalName: '__mod',
		target: 'safari16',
		keepNames: true,
		legalComments: 'none',
		charset: 'utf8',
		write: false,
		logLevel: 'warning',
		// The loader counts lines that start with "export default": the banner must never be one.
		banner: { js: `// Built from mods/${id}/src. Do not edit: the next build overwrites it.` },
		footer: { js: 'export default __mod.default;' },
		plugins: [install(id)],
	});
	if (watch) {
		await ctx.watch();
		continue;
	}
	const result = await ctx.rebuild().catch(() => ({ errors: [1] }));
	if (result.errors.length > 0) failed = true;
	await ctx.dispose();
}
if (watch) console.log('watching; Ctrl+C stops');
else if (failed) process.exitCode = 1;

```

---

## `typescript-starter/scripts/check-bundle.mjs`

```
// node scripts/check-bundle.mjs <main.js> [...]
// Checks hand-written or built files against the app's loader rules.
import { readFileSync } from 'node:fs';
import { checkBundle } from './loader-rules.mjs';

const files = process.argv.slice(2);
if (files.length === 0) throw new Error('Pass one or more main.js files');
for (const file of files) checkBundle(readFileSync(file, 'utf8'), file);
console.log(`${files.length} file(s) follow the loader rules`);

```

---

## `typescript-starter/scripts/loader-rules.mjs`

```
// The app's loader rules for main.js, copied so a bad bundle fails here and
// not in the app: exactly one line starting with "export default", and the
// file must parse as a strict-mode function body. Parse only: nothing runs.
const EXPORT_DEFAULT = /^export\s+default\s+/m;
const EXPORT_DEFAULT_ALL = /^export\s+default\s+/gm;

/** Throws when `source` would not load as a mod's main.js. */
export function checkBundle(source, label) {
	const count = source.match(EXPORT_DEFAULT_ALL)?.length ?? 0;
	if (count !== 1) throw new Error(`${label}: the loader needs exactly one "export default" line, found ${count}`);
	const body = source.replace(EXPORT_DEFAULT, '__kokobrainModExports.default = ');
	try {
		new Function('__kokobrainModExports', `"use strict";${body}`);
	} catch (err) {
		throw new Error(`${label}: ${err.message}`);
	}
}

/** Throws when the manifest would not load (the main rules only). */
export function checkManifest(text, folder) {
	const m = JSON.parse(text);
	if (typeof m.id !== 'string' || m.id.length > 64 || !/^[a-z0-9]+(-[a-z0-9]+)*$/.test(m.id)) throw new Error(`${folder}: manifest id must be lowercase letters and digits, joined by single hyphens`);
	if (m.id !== folder) throw new Error(`${folder}: manifest id "${m.id}" does not match the folder name`);
	if (typeof m.name !== 'string' || m.name === '') throw new Error(`${folder}: manifest name must be a non-empty string`);
	if (typeof m.version !== 'string' || m.version === '') throw new Error(`${folder}: manifest version must be a non-empty string`);
}

```

---

## `typescript-starter/test/daily-log.test.ts`

```
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

import { localDate } from '@kokobrain/mod-core/dates';
import { fakeCtx, fakeRun } from '@kokobrain/mod-core/testing';

import mod from '../mods/daily-log/src/index';
import { logToToday } from '../mods/daily-log/src/log-to-today';

const NOW = new Date(2026, 10, 6, 9, 5);
// fakeCtx keeps daily notes at daily/<YYYY-MM-DD>.md.
const TODAY = `daily/${localDate(NOW)}.md`;
const ENTRY = '- 09:05 shipped it\n';
/** Leaves the editor as it is, so the entry takes the route the test sets up */
const OPEN_NOTHING = { openOrCreateDailyNote: async () => {} };

beforeEach(() => {
	vi.useFakeTimers({ toFake: ['Date'], now: NOW });
});
afterEach(() => {
	vi.useRealTimers();
});

describe('logToToday', () => {
	it('opens the note and appends through the editor, at the end', async () => {
		const ctx = fakeCtx({ files: { [TODAY]: '# Today\n' } });
		await logToToday(ctx, '  shipped it  ', fakeRun());
		expect(ctx.app.editorStore.activeTab?.content).toBe(`# Today\n${ENTRY}`);
		expect(ctx.notices).toEqual([{ message: 'Logged', kind: undefined }]);
	});

	it('creates a missing note from its template', async () => {
		const ctx = fakeCtx({ dailyTemplate: '# Today\n' });
		await logToToday(ctx, 'shipped it', fakeRun());
		expect(ctx.app.editorStore.activeTab?.content).toBe(`# Today\n${ENTRY}`);
	});

	it('writes to disk when the editor does not show the note', async () => {
		const ctx = fakeCtx({ files: { [TODAY]: 'text\n' }, app: OPEN_NOTHING });
		await logToToday(ctx, 'shipped it', fakeRun());
		expect(ctx.files.get(TODAY)).toBe(`text\n${ENTRY}`);
	});

	it('does nothing on blank input', async () => {
		const ctx = fakeCtx({ files: { [TODAY]: 'text\n' } });
		await logToToday(ctx, '   ', fakeRun());
		expect(ctx.files.get(TODAY)).toBe('text\n');
		expect(ctx.notices).toEqual([]);
	});

	it('rejects, writing nothing, when the note has unsaved edits in a tab the editor does not show', async () => {
		const ctx = fakeCtx({ files: { [TODAY]: 'text\n', 'other.md': '' }, app: OPEN_NOTHING });
		ctx.openBackgroundTab(TODAY, { unsaved: 'text\ntyped\n' });
		ctx.openTab('other.md');
		await expect(logToToday(ctx, 'shipped it', fakeRun())).rejects.toThrow('unsaved changes');
		expect(ctx.files.get(TODAY)).toBe('text\n');
	});

	it('writes nothing when stopped while the note opens', async () => {
		const run = fakeRun();
		const ctx = fakeCtx({ files: { [TODAY]: 'text\n' }, app: { openOrCreateDailyNote: async () => run.stop() } });
		await logToToday(ctx, 'shipped it', run);
		expect(ctx.files.get(TODAY)).toBe('text\n');
		expect(ctx.notices).toEqual([]);
	});
});

describe('onload', () => {
	it('registers the action and puts it in the palette', () => {
		const ctx = fakeCtx();
		mod.onload(ctx);
		expect([...ctx.actions.keys()]).toEqual(['log']);
		expect(ctx.placements).toEqual([{ actionId: 'log', options: { palette: true } }]);
	});
});

```

---

## `typescript-starter/tsconfig.json`

```
{
	"compilerOptions": {
		"strict": true,
		"noUncheckedIndexedAccess": true,
		"target": "ES2022",
		"module": "ESNext",
		"moduleResolution": "bundler",
		"lib": ["ES2022", "DOM"],
		"types": ["node"],
		"noEmit": true,
		"verbatimModuleSyntax": true,
		"skipLibCheck": true
	},
	"include": ["mods/*/src", "test"]
}

```

