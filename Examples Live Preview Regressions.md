# Examples: Live Preview Regressions

Sample files for the **Live Preview Regressions** feature.

---

## `00-README.md`

```markdown
# Live preview regression notes

One note per scenario fixed in `.scratch/live-preview-analysis`. Each note says what to do and what you should see. Expected rule everywhere: the line(s) with the cursor or selection show raw markdown; every other line is rendered; swaps are instant (no sliding text).

- [[01-arrows-bullet-heading]]
- [[02-arrows-with-scroll]]
- [[03-inline-same-line]]
- [[04-blocks-reveal]]
- [[05-callouts-nested]]
- [[06-fenced-code]]
- [[07-multiline-links-images]]
- [[08-links-and-clicks]]
- [[09-mouse-and-drag]]
- [[10-hard-breaks-and-selection]]

```

---

## `01-arrows-bullet-heading.md`

```markdown
# Arrows between bullets and headings

Put the cursor on the first bullet and press ArrowDown / ArrowUp repeatedly. Expect: only the cursor line shows `#` or `-`; text does not slide; the caret lands on a sensible column.

- first bullet with some text
# Heading one right after a bullet
- second bullet
## Heading two
- [ ] a task item
- [x] a done task
### Heading three with **bold** and *italic*
1. ordered item
2. ordered item two
#### Heading four
- nested parent
  - nested child
    - nested grandchild
# Long heading one that wraps if the window is narrow enough to force a wrap here
- bullet after a wrapped heading

```

---

## `02-arrows-with-scroll.md`

```markdown
# Arrows with scroll

Scroll so the bullet/heading pair below sits at the very bottom edge of the window, then press ArrowDown so the editor scrolls. Expect: the new line reveals and the old line hides immediately, not ~150 ms later.

Filler paragraph 1: lorem ipsum dolor sit amet, **bold 1** and [[01-arrows-bullet-heading]].
Filler paragraph 2: lorem ipsum dolor sit amet, **bold 2** and [[01-arrows-bullet-heading]].
Filler paragraph 3: lorem ipsum dolor sit amet, **bold 3** and [[01-arrows-bullet-heading]].
Filler paragraph 4: lorem ipsum dolor sit amet, **bold 4** and [[01-arrows-bullet-heading]].
Filler paragraph 5: lorem ipsum dolor sit amet, **bold 5** and [[01-arrows-bullet-heading]].
Filler paragraph 6: lorem ipsum dolor sit amet, **bold 6** and [[01-arrows-bullet-heading]].
Filler paragraph 7: lorem ipsum dolor sit amet, **bold 7** and [[01-arrows-bullet-heading]].
Filler paragraph 8: lorem ipsum dolor sit amet, **bold 8** and [[01-arrows-bullet-heading]].
Filler paragraph 9: lorem ipsum dolor sit amet, **bold 9** and [[01-arrows-bullet-heading]].
Filler paragraph 10: lorem ipsum dolor sit amet, **bold 10** and [[01-arrows-bullet-heading]].
Filler paragraph 11: lorem ipsum dolor sit amet, **bold 11** and [[01-arrows-bullet-heading]].
Filler paragraph 12: lorem ipsum dolor sit amet, **bold 12** and [[01-arrows-bullet-heading]].
Filler paragraph 13: lorem ipsum dolor sit amet, **bold 13** and [[01-arrows-bullet-heading]].
Filler paragraph 14: lorem ipsum dolor sit amet, **bold 14** and [[01-arrows-bullet-heading]].
Filler paragraph 15: lorem ipsum dolor sit amet, **bold 15** and [[01-arrows-bullet-heading]].
Filler paragraph 16: lorem ipsum dolor sit amet, **bold 16** and [[01-arrows-bullet-heading]].
Filler paragraph 17: lorem ipsum dolor sit amet, **bold 17** and [[01-arrows-bullet-heading]].
Filler paragraph 18: lorem ipsum dolor sit amet, **bold 18** and [[01-arrows-bullet-heading]].
Filler paragraph 19: lorem ipsum dolor sit amet, **bold 19** and [[01-arrows-bullet-heading]].
Filler paragraph 20: lorem ipsum dolor sit amet, **bold 20** and [[01-arrows-bullet-heading]].

- bullet near scroll edge 20
# Heading near scroll edge 20
- bullet after heading 20

Filler paragraph 21: lorem ipsum dolor sit amet, **bold 21** and [[01-arrows-bullet-heading]].
Filler paragraph 22: lorem ipsum dolor sit amet, **bold 22** and [[01-arrows-bullet-heading]].
Filler paragraph 23: lorem ipsum dolor sit amet, **bold 23** and [[01-arrows-bullet-heading]].
Filler paragraph 24: lorem ipsum dolor sit amet, **bold 24** and [[01-arrows-bullet-heading]].
Filler paragraph 25: lorem ipsum dolor sit amet, **bold 25** and [[01-arrows-bullet-heading]].
Filler paragraph 26: lorem ipsum dolor sit amet, **bold 26** and [[01-arrows-bullet-heading]].
Filler paragraph 27: lorem ipsum dolor sit amet, **bold 27** and [[01-arrows-bullet-heading]].
Filler paragraph 28: lorem ipsum dolor sit amet, **bold 28** and [[01-arrows-bullet-heading]].
Filler paragraph 29: lorem ipsum dolor sit amet, **bold 29** and [[01-arrows-bullet-heading]].
Filler paragraph 30: lorem ipsum dolor sit amet, **bold 30** and [[01-arrows-bullet-heading]].
Filler paragraph 31: lorem ipsum dolor sit amet, **bold 31** and [[01-arrows-bullet-heading]].
Filler paragraph 32: lorem ipsum dolor sit amet, **bold 32** and [[01-arrows-bullet-heading]].
Filler paragraph 33: lorem ipsum dolor sit amet, **bold 33** and [[01-arrows-bullet-heading]].
Filler paragraph 34: lorem ipsum dolor sit amet, **bold 34** and [[01-arrows-bullet-heading]].
Filler paragraph 35: lorem ipsum dolor sit amet, **bold 35** and [[01-arrows-bullet-heading]].
Filler paragraph 36: lorem ipsum dolor sit amet, **bold 36** and [[01-arrows-bullet-heading]].
Filler paragraph 37: lorem ipsum dolor sit amet, **bold 37** and [[01-arrows-bullet-heading]].
Filler paragraph 38: lorem ipsum dolor sit amet, **bold 38** and [[01-arrows-bullet-heading]].
Filler paragraph 39: lorem ipsum dolor sit amet, **bold 39** and [[01-arrows-bullet-heading]].
Filler paragraph 40: lorem ipsum dolor sit amet, **bold 40** and [[01-arrows-bullet-heading]].

- bullet near scroll edge 40
# Heading near scroll edge 40
- bullet after heading 40

Filler paragraph 41: lorem ipsum dolor sit amet, **bold 41** and [[01-arrows-bullet-heading]].
Filler paragraph 42: lorem ipsum dolor sit amet, **bold 42** and [[01-arrows-bullet-heading]].
Filler paragraph 43: lorem ipsum dolor sit amet, **bold 43** and [[01-arrows-bullet-heading]].
Filler paragraph 44: lorem ipsum dolor sit amet, **bold 44** and [[01-arrows-bullet-heading]].
Filler paragraph 45: lorem ipsum dolor sit amet, **bold 45** and [[01-arrows-bullet-heading]].
Filler paragraph 46: lorem ipsum dolor sit amet, **bold 46** and [[01-arrows-bullet-heading]].
Filler paragraph 47: lorem ipsum dolor sit amet, **bold 47** and [[01-arrows-bullet-heading]].
Filler paragraph 48: lorem ipsum dolor sit amet, **bold 48** and [[01-arrows-bullet-heading]].
Filler paragraph 49: lorem ipsum dolor sit amet, **bold 49** and [[01-arrows-bullet-heading]].
Filler paragraph 50: lorem ipsum dolor sit amet, **bold 50** and [[01-arrows-bullet-heading]].
Filler paragraph 51: lorem ipsum dolor sit amet, **bold 51** and [[01-arrows-bullet-heading]].
Filler paragraph 52: lorem ipsum dolor sit amet, **bold 52** and [[01-arrows-bullet-heading]].
Filler paragraph 53: lorem ipsum dolor sit amet, **bold 53** and [[01-arrows-bullet-heading]].
Filler paragraph 54: lorem ipsum dolor sit amet, **bold 54** and [[01-arrows-bullet-heading]].
Filler paragraph 55: lorem ipsum dolor sit amet, **bold 55** and [[01-arrows-bullet-heading]].
Filler paragraph 56: lorem ipsum dolor sit amet, **bold 56** and [[01-arrows-bullet-heading]].
Filler paragraph 57: lorem ipsum dolor sit amet, **bold 57** and [[01-arrows-bullet-heading]].
Filler paragraph 58: lorem ipsum dolor sit amet, **bold 58** and [[01-arrows-bullet-heading]].
Filler paragraph 59: lorem ipsum dolor sit amet, **bold 59** and [[01-arrows-bullet-heading]].
Filler paragraph 60: lorem ipsum dolor sit amet, **bold 60** and [[01-arrows-bullet-heading]].

- bullet near scroll edge 60
# Heading near scroll edge 60
- bullet after heading 60

Filler paragraph 61: lorem ipsum dolor sit amet, **bold 61** and [[01-arrows-bullet-heading]].
Filler paragraph 62: lorem ipsum dolor sit amet, **bold 62** and [[01-arrows-bullet-heading]].
Filler paragraph 63: lorem ipsum dolor sit amet, **bold 63** and [[01-arrows-bullet-heading]].
Filler paragraph 64: lorem ipsum dolor sit amet, **bold 64** and [[01-arrows-bullet-heading]].
Filler paragraph 65: lorem ipsum dolor sit amet, **bold 65** and [[01-arrows-bullet-heading]].
Filler paragraph 66: lorem ipsum dolor sit amet, **bold 66** and [[01-arrows-bullet-heading]].
Filler paragraph 67: lorem ipsum dolor sit amet, **bold 67** and [[01-arrows-bullet-heading]].
Filler paragraph 68: lorem ipsum dolor sit amet, **bold 68** and [[01-arrows-bullet-heading]].
Filler paragraph 69: lorem ipsum dolor sit amet, **bold 69** and [[01-arrows-bullet-heading]].
Filler paragraph 70: lorem ipsum dolor sit amet, **bold 70** and [[01-arrows-bullet-heading]].
Filler paragraph 71: lorem ipsum dolor sit amet, **bold 71** and [[01-arrows-bullet-heading]].
Filler paragraph 72: lorem ipsum dolor sit amet, **bold 72** and [[01-arrows-bullet-heading]].
Filler paragraph 73: lorem ipsum dolor sit amet, **bold 73** and [[01-arrows-bullet-heading]].
Filler paragraph 74: lorem ipsum dolor sit amet, **bold 74** and [[01-arrows-bullet-heading]].
Filler paragraph 75: lorem ipsum dolor sit amet, **bold 75** and [[01-arrows-bullet-heading]].
Filler paragraph 76: lorem ipsum dolor sit amet, **bold 76** and [[01-arrows-bullet-heading]].
Filler paragraph 77: lorem ipsum dolor sit amet, **bold 77** and [[01-arrows-bullet-heading]].
Filler paragraph 78: lorem ipsum dolor sit amet, **bold 78** and [[01-arrows-bullet-heading]].
Filler paragraph 79: lorem ipsum dolor sit amet, **bold 79** and [[01-arrows-bullet-heading]].
Filler paragraph 80: lorem ipsum dolor sit amet, **bold 80** and [[01-arrows-bullet-heading]].

- bullet near scroll edge 80
# Heading near scroll edge 80
- bullet after heading 80

Filler paragraph 81: lorem ipsum dolor sit amet, **bold 81** and [[01-arrows-bullet-heading]].
Filler paragraph 82: lorem ipsum dolor sit amet, **bold 82** and [[01-arrows-bullet-heading]].
Filler paragraph 83: lorem ipsum dolor sit amet, **bold 83** and [[01-arrows-bullet-heading]].
Filler paragraph 84: lorem ipsum dolor sit amet, **bold 84** and [[01-arrows-bullet-heading]].
Filler paragraph 85: lorem ipsum dolor sit amet, **bold 85** and [[01-arrows-bullet-heading]].
Filler paragraph 86: lorem ipsum dolor sit amet, **bold 86** and [[01-arrows-bullet-heading]].
Filler paragraph 87: lorem ipsum dolor sit amet, **bold 87** and [[01-arrows-bullet-heading]].
Filler paragraph 88: lorem ipsum dolor sit amet, **bold 88** and [[01-arrows-bullet-heading]].
Filler paragraph 89: lorem ipsum dolor sit amet, **bold 89** and [[01-arrows-bullet-heading]].
Filler paragraph 90: lorem ipsum dolor sit amet, **bold 90** and [[01-arrows-bullet-heading]].
Filler paragraph 91: lorem ipsum dolor sit amet, **bold 91** and [[01-arrows-bullet-heading]].
Filler paragraph 92: lorem ipsum dolor sit amet, **bold 92** and [[01-arrows-bullet-heading]].
Filler paragraph 93: lorem ipsum dolor sit amet, **bold 93** and [[01-arrows-bullet-heading]].
Filler paragraph 94: lorem ipsum dolor sit amet, **bold 94** and [[01-arrows-bullet-heading]].
Filler paragraph 95: lorem ipsum dolor sit amet, **bold 95** and [[01-arrows-bullet-heading]].
Filler paragraph 96: lorem ipsum dolor sit amet, **bold 96** and [[01-arrows-bullet-heading]].
Filler paragraph 97: lorem ipsum dolor sit amet, **bold 97** and [[01-arrows-bullet-heading]].
Filler paragraph 98: lorem ipsum dolor sit amet, **bold 98** and [[01-arrows-bullet-heading]].
Filler paragraph 99: lorem ipsum dolor sit amet, **bold 99** and [[01-arrows-bullet-heading]].
Filler paragraph 100: lorem ipsum dolor sit amet, **bold 100** and [[01-arrows-bullet-heading]].

- bullet near scroll edge 100
# Heading near scroll edge 100
- bullet after heading 100

Filler paragraph 101: lorem ipsum dolor sit amet, **bold 101** and [[01-arrows-bullet-heading]].
Filler paragraph 102: lorem ipsum dolor sit amet, **bold 102** and [[01-arrows-bullet-heading]].
Filler paragraph 103: lorem ipsum dolor sit amet, **bold 103** and [[01-arrows-bullet-heading]].
Filler paragraph 104: lorem ipsum dolor sit amet, **bold 104** and [[01-arrows-bullet-heading]].
Filler paragraph 105: lorem ipsum dolor sit amet, **bold 105** and [[01-arrows-bullet-heading]].
Filler paragraph 106: lorem ipsum dolor sit amet, **bold 106** and [[01-arrows-bullet-heading]].
Filler paragraph 107: lorem ipsum dolor sit amet, **bold 107** and [[01-arrows-bullet-heading]].
Filler paragraph 108: lorem ipsum dolor sit amet, **bold 108** and [[01-arrows-bullet-heading]].
Filler paragraph 109: lorem ipsum dolor sit amet, **bold 109** and [[01-arrows-bullet-heading]].
Filler paragraph 110: lorem ipsum dolor sit amet, **bold 110** and [[01-arrows-bullet-heading]].
Filler paragraph 111: lorem ipsum dolor sit amet, **bold 111** and [[01-arrows-bullet-heading]].
Filler paragraph 112: lorem ipsum dolor sit amet, **bold 112** and [[01-arrows-bullet-heading]].
Filler paragraph 113: lorem ipsum dolor sit amet, **bold 113** and [[01-arrows-bullet-heading]].
Filler paragraph 114: lorem ipsum dolor sit amet, **bold 114** and [[01-arrows-bullet-heading]].
Filler paragraph 115: lorem ipsum dolor sit amet, **bold 115** and [[01-arrows-bullet-heading]].
Filler paragraph 116: lorem ipsum dolor sit amet, **bold 116** and [[01-arrows-bullet-heading]].
Filler paragraph 117: lorem ipsum dolor sit amet, **bold 117** and [[01-arrows-bullet-heading]].
Filler paragraph 118: lorem ipsum dolor sit amet, **bold 118** and [[01-arrows-bullet-heading]].
Filler paragraph 119: lorem ipsum dolor sit amet, **bold 119** and [[01-arrows-bullet-heading]].
Filler paragraph 120: lorem ipsum dolor sit amet, **bold 120** and [[01-arrows-bullet-heading]].

- bullet near scroll edge 120
# Heading near scroll edge 120
- bullet after heading 120


```

---

## `03-inline-same-line.md`

```markdown
# Inline formatting on one line

Move with ArrowLeft/ArrowRight inside each line. Expect: all syntax on the line stays visible while the cursor is anywhere on it; leaving the line hides it.

**one** and **two** and *three* and ~~four~~ and ==five== and `six`

A [markdown link](https://example.com) next to a [[01-arrows-bullet-heading|wikilink alias]] and <https://autolink.example>

Escapes: \*not italic\* and \# not a heading

Inline comment %%hidden note%% then text after it.

Inline math $a^2 + b^2 = c^2$ inside a sentence.

Footnote reference[^1] in a sentence.

[^1]: The footnote text.

Mixed: **bold with [link](https://example.com) inside** and *italic with `code` inside*

```

---

## `04-blocks-reveal.md`

```markdown
# Blocks reveal with the keyboard

Arrow into and out of each block from above and below. Expect: the block shows source while the cursor is inside it and renders again when you leave.

| col a | col b |
| ----- | ----- |
| 1     | 2     |
| 3     | 4     |

```js
const answer = 42;
console.log(answer);
```

$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$

```mermaid
graph TD
  A --> B
  B --> C
```

> [!note] A callout
> Body line one
> Body line two

![[01-arrows-bullet-heading]]

%%
A block comment that should be hidden
%%

Paragraph after all blocks.

```

---

## `05-callouts-nested.md`

```markdown
# Nested callouts

Expect: every callout renders, none disappears, titles are complete.

> [!warning] Outer callout
> Outer body
> > [!note] Inner callout
> > Inner body

> [!note] Title with trailing spaces   
> Body

> [!tip]- Folded callout
> Hidden until expanded

> [!info]+ Expanded foldable
> Visible body

> [!note] Callout with a plain quote inside
> > just a quote, styled as a quote

> > [!tip] Inner-only callout
> > body
>
> tail of the outer plain quote

> [!a] Level A
> > [!b] Level B
> > > a quote three levels deep

> plain quote first line
> [!note] not a callout, it is on line two

- > [!note] callout inside a list item (known: not recognised, renders as a quote)

```

---

## `06-fenced-code.md`

```markdown
# Fenced code is respected

Expect: nothing inside the code fences below is rendered or executed.

```matlab
%% cell one
x = 1;
%% cell two
y = 2;
```

````md
```queryjs
dv.paragraph("THIS MUST NOT RUN")
```
````

````md
```mermaid
graph TD
  X --> Y
```
````

````md
```meta-bind-button
label: should not render
style: primary
action:
  type: command
  command: noop
```
````

```text
Inline comment %%inside code%% and [[wikilink inside code]] and https://example.com
```

Outside the fence: %%this comment is hidden%% and [[01-arrows-bullet-heading]] is a link.

```

---

## `07-multiline-links-images.md`

```markdown
# Multi-line links and images

Expect: no crash on opening; wrapped link text is styled; links/images whose hidden part crosses a line show as source.

[wrapped
link text](https://example.com)

[a](
https://example.com/url-on-next-line)

[title on next line](https://example.com "t
x")

[foo][bar
baz]

![image alt](
https://picsum.photos/200)

![ref image][img
ref]

[img ref]: https://picsum.photos/120

![single line image](https://picsum.photos/160)

```

---

## `08-links-and-clicks.md`

```markdown
# Links and clicks

Try each on a rendered line (cursor elsewhere) and on a revealed line (cursor on it).

- Plain click on [[01-arrows-bullet-heading]]: opens the note when rendered.
- Cmd+click (macOS) / Ctrl+click (Windows/Linux) on [[02-arrows-with-scroll]]: opens the note even when the line is revealed.
- Ctrl+click on macOS on [[03-inline-same-line]]: does not navigate.
- Right click on [[04-blocks-reveal]]: does not navigate.
- Plain click on [an external link](https://example.com): places the cursor.
- Cmd/Ctrl+click on [an external link](https://example.com): opens the browser.
- Bare URL: https://example.com and autolink <https://example.com>

Switch to source mode and back: wikilinks and callouts are colored in source mode and not styled twice in live preview.

> [!note] Callout for the source-mode check
> body

```

---

## `09-mouse-and-drag.md`

```markdown
# Mouse, drag and release

1. Drag-select from this line and release the mouse outside the editor window (sidebar, other app). Then use ArrowDown: lines must keep revealing.
2. Select **this bold text** and drag-and-drop it to the end of this line. Then type or use the arrows: the cursor line must reveal (issue 14, fixed after it lands).
3. Start a drag-select and scroll with the wheel while holding; release. Blocks scrolled into view must be rendered.

- bullet one
# heading
- bullet two

| a | b |
| - | - |
| 1 | 2 |

```js
// code block to drag across
```

```

---

## `10-hard-breaks-and-selection.md`

```markdown
# Hard breaks and selection edges

Line ending with two spaces  
next line after a hard break

Line ending with a backslash\
next line after a backslash break

Checks:
- Cursor on the line after a hard break: the previous line's break stays rendered.
- Triple-click a line: only that line reveals, not the one below.
- Cursor at column 0, Shift+Down: the line the caret lands on stays rendered (known trade-off).

Setext heading
==============

Paragraph after the setext heading.

```

