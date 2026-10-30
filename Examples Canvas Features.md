# Examples: Canvas Features

Sample files for the **Canvas Features** feature.

---

## `README.md`

```markdown
# Canvas examples

Open `product-brainstorm.canvas` in Kokobrain to see all five canvas node
types in a single board:

| Node | Where in the example |
|------|----------------------|
| `text` | "Driving question", "Hypothesis", "Experiment", "Risk" cards |
| `file` | The "interview-notes" card (renders the markdown inline) |
| `link` | The "JSON Canvas 1.0 spec" card (opens the URL) |
| `image` | The dashboard mockup on the right |
| `group` | The blue "Research" container around the three left-column cards |

The edges demonstrate:

- Preset colors (`color: "1"`, `"4"`, `"6"`) and a custom hex (`#d62828`).
- Labels (`supports`, `tested by`, `watch out for`).
- Sided connections (`fromSide`, `toSide`) for clean routing.
- A no-arrow edge (`fromEnd: "none"`, `toEnd: "none"`) between the spec
  link and the mockup.

The `image` node references `dashboard-mockup.png` — drop any PNG/JPG at
that path to see the image render. If the file is missing, the node still
loads (just empty) so the rest of the canvas is browsable.

## Inside a large vault

A canvas reads only the files its nodes name, so this board never lists or
reads your other notes. File and image paths in a `.canvas` are
vault-relative (JSON Canvas stores them that way):
`help/examples/canvas-features/interview-notes.md` only resolves when this
folder sits at `help/examples/canvas-features/` from the vault root, that
is, only when the vault root is the folder that contains `help/`. Copied anywhere else, the "interview-notes" card shows
"Could not load file" and the image node stays empty; the text, link and
group nodes and the edges still render. Edit the `file` paths in the
`.canvas` to point at the copy.

See [Canvas](../../documentation/11-canvas.md) for the full feature guide
and [JSON Canvas 1.0](https://jsoncanvas.org) for the file format spec.

```

---

## `interview-notes.md`

```markdown
---
type: research
status: synthesized
tags: [research, interview, offline-first]
date: 2026-03-04
---

# Interview synthesis — offline-first tools

Five 30-minute calls with engineers and product managers who recently
considered or rejected a self-hosted / offline note tool.

## Patterns

- Every interviewee mentioned **data portability** as the deciding factor.
- Four out of five had previously left a tool because they couldn't easily
  export. None wanted to repeat that.
- Three explicitly described "drop my markdown back into a folder" as the
  benchmark they used to decide.

## Quotes

> "I'm not switching tools again until I can pop the data out as easily as
> I put it in." — P2

> "If the format is markdown, my fallback plan is just `ls`." — P4

## Implications

- Lead with import → edit → export, not with the feature surface.
- Make the export shape literally visible in marketing — folder tree
  screenshot beats a 50-feature checklist.

This note is embedded in [[product-brainstorm.canvas]] as the source for the
"Driving question → Hypothesis" edge.

```

---

## `product-brainstorm.canvas`

```
{
  "nodes": [
    {
      "id": "group-research",
      "type": "group",
      "x": -700,
      "y": -350,
      "width": 700,
      "height": 480,
      "label": "Research",
      "color": "5"
    },
    {
      "id": "text-question",
      "type": "text",
      "x": -660,
      "y": -300,
      "width": 280,
      "height": 80,
      "text": "## Driving question\nWhat blocks teams from adopting offline-first tools?",
      "color": "1"
    },
    {
      "id": "file-interview",
      "type": "file",
      "x": -660,
      "y": -180,
      "width": 280,
      "height": 120,
      "file": "help/examples/canvas-features/interview-notes.md",
      "color": "4"
    },
    {
      "id": "link-jsoncanvas",
      "type": "link",
      "x": -660,
      "y": -40,
      "width": 280,
      "height": 100,
      "url": "https://jsoncanvas.org",
      "label": "JSON Canvas 1.0 spec"
    },
    {
      "id": "image-mockup",
      "type": "image",
      "x": -360,
      "y": -300,
      "width": 320,
      "height": 380,
      "file": "help/examples/canvas-features/dashboard-mockup.png"
    },
    {
      "id": "text-hypothesis",
      "type": "text",
      "x": 80,
      "y": -260,
      "width": 320,
      "height": 100,
      "text": "**Hypothesis**\nUsers stay on cloud-only tools because *moving the data* feels lossy. Show a one-click roundtrip to disarm that fear.",
      "color": "3"
    },
    {
      "id": "text-experiment",
      "type": "text",
      "x": 80,
      "y": -120,
      "width": 320,
      "height": 100,
      "text": "**Experiment**\nLanding page A/B with an animated import → edit → export loop. Track sign-up rate vs control.",
      "color": "6"
    },
    {
      "id": "text-risk",
      "type": "text",
      "x": 80,
      "y": 20,
      "width": 320,
      "height": 100,
      "text": "**Risk**\nAnimation looks slick but obscures the actual data shape — could over-promise.",
      "color": "#d62828"
    }
  ],
  "edges": [
    {
      "id": "edge-interview-hypothesis",
      "fromNode": "file-interview",
      "fromSide": "right",
      "toNode": "text-hypothesis",
      "toSide": "left",
      "label": "supports"
    },
    {
      "id": "edge-question-hypothesis",
      "fromNode": "text-question",
      "fromSide": "right",
      "toNode": "text-hypothesis",
      "toSide": "left",
      "color": "4"
    },
    {
      "id": "edge-hypothesis-experiment",
      "fromNode": "text-hypothesis",
      "fromSide": "bottom",
      "toNode": "text-experiment",
      "toSide": "top",
      "label": "tested by",
      "color": "6"
    },
    {
      "id": "edge-experiment-risk",
      "fromNode": "text-experiment",
      "fromSide": "bottom",
      "toNode": "text-risk",
      "toSide": "top",
      "label": "watch out for",
      "color": "1"
    },
    {
      "id": "edge-spec-mockup",
      "fromNode": "link-jsoncanvas",
      "fromSide": "right",
      "toNode": "image-mockup",
      "toSide": "left",
      "fromEnd": "none",
      "toEnd": "none"
    }
  ]
}

```

