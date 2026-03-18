# Anki HTML Table Converter — Project Reference

This file documents the architecture, decisions, and history of `index.html`.
Update this file whenever a significant change is made to the project.

---

## What This Project Is

A single-file local web app (`index.html`) for creating HTML tables with
Anki cloze deletion syntax (`{{c1::answer}}`). No server, no build step —
runs by double-clicking the file.

**Target user:** Someone studying with Anki who wants to build formatted
tables with cloze deletions and copy the result directly into Anki cards.

---

## File Structure

```
Conversor HTML/
  index.html    ← the entire app (HTML + CSS + JS, ~1300 lines)
  CLAUDE.md     ← this file
```

Everything lives in `index.html`. Do not split into separate files — the
local `file://` protocol makes loading external resources unreliable.

---

## Tech Stack

- **Vanilla JS** — no frameworks, no build step
- **TailwindCSS** — loaded via CDN (used only for resets; most UI is custom CSS)
- **CSS custom properties** — VS Code dark theme palette defined in `:root`
- **localStorage** — autosave/restore on page reload
- **File API + Blob downloads** — save/load JSON, export HTML

---

## Architecture

### State Model

All data lives in a single `state` object. The DOM is a view of state.

```js
state = {
  rows: Number,
  cols: Number,
  cells: Array[rows][cols],   // 2D array — source of truth for all cell data
  clozeCounter: Number        // next cloze number to assign
}
```

Each cell:
```js
{
  id: "r0c0",          // stable ID string (never changes on re-render)
  html: "",            // innerHTML — source of truth for cell content
  tag: "th" | "td",   // header or data cell (per-cell, any row/col)
  rowspan: 1,          // >= 1
  colspan: 1,          // >= 1
  hidden: false,       // true = absorbed by a merge, skipped in render
  align: "left"        // "left" | "center" | "right" — cell-level property
}
```

**Merge representation:** stored directly on each cell (`hidden + rowspan + colspan`)
rather than in a separate merges array. This simplifies render, export, import,
and row/col deletion.

### Selection State (UI only — not serialized)

```js
selectionState = {
  anchor: { r, c } | null,
  cells: Set("r,c" strings)    // keys of currently selected visible cells
}
```

Selection is never written to `state` and never appears in the output HTML.

### Two Render Paths

1. **Structural changes** (add/remove row/col, merge, import, load, setCellTag, setCellAlign):
   - `syncAllCells()` first (DOM → state)
   - Rebuild entire `<table>` DOM from state
   - Call `updateOutput()`

2. **Typing within a cell** (`input` event):
   - `syncCellToState(cellEl)` — update only the one cell in state
   - Debounced `updateOutput()` — no re-render

### Key Functions

| Function | Purpose |
|---|---|
| `initState(rows, cols)` | Create a fresh state with empty cells |
| `makeCell(r, c, overrides)` | Create a cell object with defaults |
| `renderTable()` | Rebuild `<table>` DOM from state |
| `syncCellToState(el)` | Copy one cell's innerHTML → state |
| `syncAllCells()` | Sync all cells DOM → state |
| `updateOutput()` | Regenerate raw HTML + preview |
| `generateOutputHTML()` | Build the final Anki-compatible HTML string |
| `canonicalizeHTML(html)` | Normalize `<b>→<strong>`, `<i>→<em>`, strip empty spans |
| `clozeSpansToText(html)` | Replace cloze spans with `{{cN::innerHTML}}` |
| `selectCell(r, c)` | Single-cell selection |
| `extendSelection(r, c)` | Rectangle selection from anchor |
| `clearSelection()` | Clear selection state + CSS classes |
| `applySelectionVisuals()` | Apply/remove `.cell-selected` CSS class |
| `mergeCells()` | Merge selected rectangle |
| `unmergeCells()` | Split selected merged cell(s) |
| `setCellTag(tag)` | Set th/td on selected visible cells |
| `setCellAlign(align)` | Set text-align on selected visible cells |
| `wrapSelectionAsCloze()` | Wrap text selection in a cloze span |
| `resetClozeNumbering()` | Re-sequence all cloze numbers in DOM order |
| `importHTMLTable(html)` | Parse pasted HTML table into state |
| `saveJSON()` | Download state as .json |
| `loadJSON(file)` | Load state from .json file |
| `exportSnippet()` | Download `<style>+<table>` fragment for Anki |
| `exportFullHTML()` | Download complete .html document |
| `autosave()` | Save state to localStorage |
| `restoreAutosave()` | Restore state from localStorage on load |

---

## UI Layout

```
┌─────────────────────────────────────────────────────────────┐
│ TOOLBAR: +Row -Row +Col -Col | {{c}} Reset# | Import | File  │
├─────────────────────────────────────────────────────────────┤
│ FORMAT BAR: B I U S | ⇤ ≡ ⇥ | →th →td | Merge Unmerge      │
├────────────────────────┬────────────────────────────────────┤
│                        │ [Preview] [Raw HTML]               │
│  TABLE EDITOR          │                                    │
│  (contenteditable)     │  Preview or Raw HTML output        │
│                        │                                    │
└────────────────────────┴────────────────────────────────────┘
```

Left panel: 55% width. Right panel: flex 1.

---

## Cloze System

### In the Editor (DOM)

Cloze deletions are stored as `<span>` elements inside cell contenteditable divs:

```html
<span class="cloze" data-cloze-id="abc123" data-cloze-n="1">answer text</span>
```

- `data-cloze-id` — stable UUID, used for delete/renumber operations
- `data-cloze-n` — display number (can be reset without changing identity)
- CSS colors cloze spans 1–9 via attribute selector; numbers >9 get inline style

### In the Output (Anki format)

`clozeSpansToText()` replaces each span with:
```
{{c1::answer text}}
```

**Important:** uses `span.innerHTML` (not `textContent`) so formatting inside
cloze is preserved:
```html
<!-- Editor -->
<span data-cloze-n="1"><strong>bold answer</strong></span>

<!-- Output -->
{{c1::<strong>bold answer</strong>}}
```

### Keyboard Shortcut

`Ctrl+K` — wrap current text selection as cloze. Selection must be within
a single cell. Uses `extractContents()` + manual `insertNode()` (not
`surroundContents()` which fails on partial node selections).

---

## Formatting

### Text Format (Bold, Italic, Underline, Strikethrough)

- Applied via `document.execCommand()` (deprecated but functional in all browsers)
- Format buttons use `mousedown` + `preventDefault()` so the cell doesn't lose
  focus and the text selection is preserved
- `canonicalizeHTML()` normalizes output: `<b>→<strong>`, `<i>→<em>`
- Active state on buttons via `document.queryCommandState()` (best-effort)

### Cell Alignment

- Stored as `cell.align = "left"|"center"|"right"` in state
- NOT applied via execCommand — it's a cell-level property
- Rendered in editor via `el.style.textAlign`
- Exported as `style="text-align:center"` attribute on `<td>`/`<th>`
- "left" is the default and omitted from output to keep HTML clean

---

## Multi-Cell Selection

- **Click** on a cell: select single cell, set as anchor, allow normal cursor focus
- **Shift+click**: extend rectangle from anchor to clicked cell (`preventDefault()`)
- No Ctrl+click (would conflict with text editing; not needed for merge)
- Visual: `.cell-selected` CSS class on `<td>`/`<th>` elements
- Selection is cleared on every `renderTable()` call

Cell operations that use the selection:
- `setCellTag()` — →th / →td
- `setCellAlign()` — align left/center/right
- `mergeCells()` — requires complete rectangle, rejects partial selection
- `unmergeCells()` — operates only on visible master cells (rowspan>1 or colspan>1)

---

## Merge / Unmerge

### Merge Rules
- Selection must be a complete rectangle (every cell in the bounding box must be selected)
- None of the selected cells may be `hidden` (already absorbed by another merge)
- Content from all non-empty cells is concatenated with `<br>`
- Top-left cell becomes the master (keeps its `tag` and `align`)
- All other cells in the rectangle become `hidden: true`

### Unmerge Rules
- Only operates on visible cells with `rowspan > 1` or `colspan > 1`
- Restores absorbed cells as empty `td` cells with `align: 'left'`
- Hidden cells are ignored silently

---

## Output HTML Format

The output (`generateOutputHTML`) produces:
1. A `<style>` block with basic table CSS (Anki-compatible, no external deps)
2. A `<table>` built from state

```html
<style>
table { border-collapse: collapse; width: 100%; max-width: 600px; }
th, td { border: 1px solid #ccc; padding: 8px 12px; text-align: left; vertical-align: top; }
th { background-color: #f0f0f0; font-weight: bold; }
</style>
<table>
  <tr>
    <th>Term</th>
    <th>Definition</th>
  </tr>
  <tr>
    <td>Mitosis</td>
    <td>Cell division producing {{c1::two identical}} daughter cells</td>
  </tr>
</table>
```

Attributes emitted per cell (only when non-default):
- `rowspan="N"` if N > 1
- `colspan="N"` if N > 1
- `style="text-align:center"` if align ≠ 'left'

---

## Save / Load Format

JSON save files (version 2):
```json
{
  "version": 2,
  "savedAt": "2026-03-18T12:00:00.000Z",
  "state": { ...state object... }
}
```

Version 1 files are automatically migrated (adds `align: 'left'` to cells
that don't have it).

LocalStorage key: `"anki-converter"` — same format, same versioning.

---

## Paste Behavior

All `paste` events on cell editors are intercepted:
```js
e.preventDefault()
const text = e.clipboardData.getData('text/plain')
document.execCommand('insertText', false, text)
```

This strips all rich formatting from pasted content. Plain text only.
This is intentional — prevents dirty HTML from Word/Notion/browsers.

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Ctrl+K` | Wrap selection as cloze |
| `Ctrl+B` | Bold (native browser) |
| `Ctrl+I` | Italic (native browser) |
| `Ctrl+U` | Underline (native browser) |
| `Enter` | Insert `<br>` (does not exit cell) |
| `Shift+Enter` | Insert `<br>` (same, Enter is intercepted) |
| `Tab` | Move to next cell |
| `Shift+Tab` | Move to previous cell |
| `Escape` | Blur cell / close popups |
| `Shift+click` | Extend cell selection rectangle |

---

## Known Constraints & Decisions

- **execCommand is deprecated** but still works in Chrome, Firefox, Safari.
  If it breaks in a future browser version, replace with Selection API + manual
  `<strong>`/`<em>` wrapping (same approach as cloze wrapping).

- **No undo/redo** — the contenteditable native undo works within a cell,
  but structural changes (add row, merge, etc.) are not undoable.

- **Cloze on multi-cell text** is not supported — the selection must be
  within a single cell. This is intentional to avoid DOM complexity.

- **Import HTML** takes only the first `<table>` found. If multiple tables
  exist, a warning is shown.

- **Paste is always plain text** — rich paste is stripped. This is
  intentional to keep cell HTML clean and predictable.

- **No iframe for preview** — the preview uses a `<div>` with `innerHTML`.
  Tailwind styles could theoretically bleed into the preview, but in practice
  the inline `<style>` block in the output overrides correctly.

---

## Change History

### v1 — Initial Build
- Single-file app with VS Code dark theme
- Visual table editor (contenteditable cells)
- Add/remove rows and columns
- Header row toggle (row 0 only)
- Cloze wrapping (Ctrl+K), colored highlights per cloze number
- Cloze popup (click to delete/renumber)
- Reset cloze numbering
- Preview panel (light/dark theme toggle)
- Raw HTML output panel
- Copy for Anki button (clipboard API + fallback)
- Save/Load JSON
- Export as HTML snippet or full .html
- LocalStorage autosave
- Import HTML table (paste raw HTML)
- Tab/Shift+Tab navigation between cells
- Paste sanitization (plain text only)

### v2 — Merge, Per-Cell Header, Multi-Select, Formatting
- **Multi-cell selection**: Click = single, Shift+click = rectangle
- **Merge cells**: Merge any rectangular selection; content concatenated with `<br>`
- **Unmerge cells**: Split merged cell, restore absorbed cells as empty `td`
- **Per-cell header**: `→th` / `→td` buttons replace global header toggle;
  works on any cell in any row/column
- **Format bar**: Bold, Italic, Underline, Strikethrough via execCommand
- **Cell alignment**: Left/Center/Right stored as cell property (`cell.align`),
  not via execCommand; emitted as `style="text-align:..."` in output
- **Cloze fix**: Now uses `innerHTML` instead of `textContent` when serializing
  cloze spans — preserves `<strong>`, `<em>`, etc. inside `{{cN::...}}`
- **Output canonicalization**: `<b>→<strong>`, `<i>→<em>`, empty spans removed
- **JSON version bump**: v1→v2, backward-compatible migration for `align` field
- **Format bar buttons**: use `mousedown+preventDefault` to avoid blurring
  the cell when clicking toolbar buttons
- Removed global "Header" toggle button (replaced by `→th`/`→td`)
