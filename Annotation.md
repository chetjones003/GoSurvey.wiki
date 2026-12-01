# Annotation

Text, multiline text, dimensions, and text styles. Survey point labels are covered in
[[Survey Points]].

---

## TEXT

**Ribbon:** Annotate → Text **Command:** `TEXT`

Single-line text at an insertion point.

```
TEXT — pick insertion, then height / rotation / string on command line (defaults from plot scale).
TEXT: Insertion — click or X,Y | ESC cancel
TEXT: Height — Enter for plot-scale default | ESC cancel
TEXT: Rotation ° CW from north — decimal/DMS or Enter=0 | ESC cancel
TEXT: Enter content | ESC cancel
```

1. **Insertion** — click or type `X,Y`.
2. **Height** — type a model height, or press **Enter** to use the plot-scale default.
3. **Rotation** — degrees clockwise from north, decimal or DMS. **Enter** gives 0.
4. **Content** — type the text and press Enter.

### The plot-scale default height

New TEXT and MTEXT get their model height from two things:

```
model height = default text height (inches on the sheet) × model units per plotted inch
```

- **Default text height (in)** — Properties panel → General, with nothing selected.
- **Model units per plotted inch** — the annotation-scale dropdown on the status bar, or
  `PLOTSCALE` / `PSCALE`.

So at `1" = 50'` with a 0.10 in default height, new text is 5 model units tall — and it plots at
0.10 in regardless of scale. See [[Plotting]].

---

## MTEXT (`MT`)

**Ribbon:** Annotate → Mtext **Command:** `MTEXT`, `MT`

Multiline text inside a frame, edited **on the drawing** in a WYSIWYG editor.

```
MTEXT: First corner | ESC cancel
MTEXT: Opposite corner | ESC cancel
MTEXT: Edit in drawing box — Ctrl+Enter reformats | Save to place | Esc cancel
```

1. **Two corners** define the frame.
2. The rich-text editor opens **in place** on the drawing.
3. Type. **Enter** breaks a line; **Ctrl+Enter** reformats; **Save** places the text; **Esc**
   cancels.

**Double-click an existing MTEXT** to reopen the editor on it.

### The Text Formatting toolbar

Above the editing box:

| Control | What it does |
|---|---|
| **Font** | Font for the selection, or for what you type next |
| **Height** | Text height |
| **B / I / U** | Bold, italic, underline |
| **Colour** | Text colour |
| **Justification** | Top/Middle/Bottom × Left/Center/Right — nine positions |

> Select characters first to apply a font, colour, or B/I/U to **just them**. With no selection, the
> setting applies to what you type next.

Two optional rows are toggled from **Options ▸ Editor Settings**: **Show Options Row** and
**Show Ruler**.

### The Options menu

| Item | Shortcut | Notes |
|---|---|---|
| **Import Text…** | — | Inserts the contents of a text file at the caret |
| **Find and Replace…** | `Ctrl+R` | Within the MTEXT being edited |
| **Change Case ▸ UPPERCASE / lowercase** | — | Applies to the selection |
| **All CAPS** | — | Type new ASCII in all capitals |
| **Autocorrect cAPS Lock** | — | Fixes a word typed with Caps Lock inverted — `hELLO` becomes `Hello` |
| **Character Set ▸** | — | Choose the character set |
| **Remove Formatting ▸ From selected text / From the whole MTEXT** | — | Strips styling |
| **Editor Settings ▸ Show Options Row / Show Ruler** | — | Editor chrome |
| **Help** | `F1` | — |

### Items present but not functional

These appear on the Options menu and do nothing yet — the editor says so when you use them:

| Item | Message |
|---|---|
| **Insert Field…** (`Ctrl+F`) | *Fields are not supported yet* |
| **Background Mask…** | *Background masking is not supported yet* |
| **Paragraph…**, **Paragraph Alignment**, **Bullets and Lists**, **Columns**, **Combine Paragraphs** | *Paragraph and column properties are not stored yet* |

### Editing keys

| Key | Effect |
|---|---|
| `Enter` | New line |
| `Ctrl+Enter` | Reformat |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo **inside the text box** |
| `Ctrl+C` / `Ctrl+X` | Copy / cut **inside the text box** |
| `Esc` | Cancel the edit |

### Grips

A selected MTEXT shows a grip at each corner of its frame and one at its insertion point. The corner
grips sit on the frame as drawn, so they follow the text's rotation and, for annotative text, the
annotation scale. Drag a corner to change the wrap width along the text's own direction; the opposite
corner stays put and the rotation is kept. The frame's height always follows the wrapped text, as in
AutoCAD, so the grips enclose everything that is drawn. Drag the insertion grip to move the text. `Esc` during a
drag cancels it.

MOVE, ROTATE, MIRROR, SCALE, STRETCH and ALIGN keep the insertion point, attachment, rotation and
frame together. MIRROR keeps the text readable: the insertion point is mirrored, the text is not.

---

## Text styles

**Ribbon:** Annotate → **Text style** flyout **Command:** `STYLE`, `ST`, `DDSTYLE`

A named text style bundles a font and its effects, so all your annotation matches.

### The ribbon flyout

Click the style name on the Annotate section for a grid of **thumbnail previews** — each card
renders `AaBb123` in that style. Click a card to make it current. **Manage Text Styles…** at the
bottom opens the full dialog.

### The Text Style dialog

![Text Style manager](https://raw.githubusercontent.com/wiki/chetjones003/GoSurvey/images/05-text-style.png)

| Area | Fields |
|---|---|
| **Styles:** | The list of styles, with **All styles** filtering |
| **Font** | Font Name (`(default)` unless set), **Use Big Font**, Font Style (Regular / Bold / Italic / Bold Italic) |
| **Size** | Height, **Annotative** (on unless you untick it: new text made with an annotative style is annotative and follows the annotation scale; text already drawn keeps its own setting) |
| **Effects** | Backwards, Oblique Angle |
| **Preview** | Live `AaBb12` sample |
| **Buttons** | **New…**, **Set Current**, **Apply**, **Delete**, **Cancel**, **Help** |

### Modify Text Style

**Modify…** (and **New…**) opens the style editor: the same Font, Size and Effects groups, without
the style list, plus a live preview. It follows the application theme.

![Modify Text Style](https://raw.githubusercontent.com/wiki/chetjones003/GoSurvey/images/modify-text-style.png)

Rules the dialog enforces:

- `Standard` **cannot be deleted**.
- A style **in use by existing text cannot be deleted** — *"Style is in use by existing text —
  cannot delete."*
- Names must be unique — *"A style with that name already exists."*

### Fonts

GoSurvey ships a large set of **SHX** fonts (`romans.shx`, `GENISO.shx`, symbol fonts, and more) in
`resources/fonts`, and can also use system TrueType fonts.

---

## Dimensions

Three dimension commands. All of them are created from picks and carry their own extension lines
and text.

### DIMALIGNED (`DAL`)

**Ribbon:** Inquiry → Aligned

Measures the true distance between two points, parallel to the line joining them.

```
DIMALIGNED — extension 1, extension 2, then offset (point away from measured line). ESC cancels.
```

1. **First extension point**
2. **Second extension point** — accepts `@dx,dy` from the first
3. **Dimension line position** — pick a point away from the measured line

### DIMLINEAR (`DLI`)

**Ribbon:** Annotate → Dimensions → Linear

Measures the **horizontal, vertical or rotated** component between two points, as AutoCAD does.

```
DIMLINEAR — distance between extension points along the dimension line; third pick sets the line
```

1. **First extension point**
2. **Second extension point**
3. **Dimension line position** — a live dimension preview follows the cursor. Moving the cursor chooses
   the orientation. Typing **`H`** locks it horizontal and **`V`** locks it vertical; moving the cursor
   again unlocks.
   Typing **`R`** (Rotated) asks for the **angle of the dimension line**; the dimension then measures
   the distance along that angle, wherever you place the line.

A linear dimension keeps its line's angle as AutoCAD does: `ROTATE` turns it (a horizontal dimension
rotated 30° measures along 30°), `MIRROR` turns it to the mirrored direction, `SCALE` keeps it, and the
measurement stays the distance along that angle.

### Dimension styles

Type `DIMSTY` (or choose **Manage Dimension Styles…** in the Annotate style gallery) to open the
drawing-wide dimension style manager. Set a listed style current, create one, or modify it. **Modify…**
and **New…** open a seven-tab editor with a preview on every tab: **Lines**, **Symbols and Arrows**,
**Text**, **Fit**, **Primary Units**, **Alternate Units** and **Tolerances**.

![Modify Dimension Style - Lines](https://raw.githubusercontent.com/wiki/chetjones003/GoSurvey/images/modify-dimension-style-lines.png)

![Modify Dimension Style - Text](https://raw.githubusercontent.com/wiki/chetjones003/GoSurvey/images/modify-dimension-style-text.png)

Named styles are saved with the drawing and mapped to DWG `DIMSTYLE` records. Each dimension is measured
and redrawn with its own style, not the current one. Verify units, fit, tolerance and override behavior
in AutoCAD.

### Multileader styles

Type `MSTY` or choose **Manage Multileader Styles…** to list, create, modify, delete and set current the
drawing's multileader styles. The editor has three tabs - **Leader Format**, **Leader Structure** and
**Content** - with a preview.

![Modify Multileader Style](https://raw.githubusercontent.com/wiki/chetjones003/GoSurvey/images/modify-multileader-style.png)

### Table styles

Type `TABLESTYLE` (alias `TSTY`) or choose **Manage Table Styles…** in the Annotate style gallery to open
the table style manager. The editor shows the starting table, the **General** table direction, a table
preview, and a **Cell styles** list (**Data**, **Header**, **Title**) whose **General**, **Text** and
**Borders** tabs have their own cell-style preview. Table styles are stored in the GoSurvey drawing data.

![Modify Table Style](https://raw.githubusercontent.com/wiki/chetjones003/GoSurvey/images/modify-table-style.png)

### DIMANGULAR (`DAN`)

**Ribbon:** — **Command:** `DIMANGULAR`, `DAN`

Measures the angle between two rays from a vertex. The text is degrees, minutes, and seconds.

```
DIMANGULAR: Vertex | X,Y | ESC cancel
DIMANGULAR: First ray point | X,Y | @ from vertex | ESC
DIMANGULAR: Second ray point | X,Y | @ from vertex | ESC
DIMANGULAR: Arc radius (bisector) | click | X,Y | @ from vertex | ESC
```

1. **Vertex**
2. **First ray point**
3. **Second ray point**
4. **Arc position** — sets the radius of the dimension arc along the bisector

### Text and angle size

Linear and aligned dimension text reads upright whichever way the extension points are picked. Angular
dimension text is always horizontal, and an angular dimension measures up to 180 degrees. See
[[Known Limitations]].

### Editing dimensions

Select a dimension and drag its grips to move the dimension line or the text. Properties shows its
layer, colour, label position, and optional one-off **Text height** and **Arrow size** overrides in
**model units** (leave blank to follow the dimension style). Overrides stay fixed in model units at
every annotation scale, and undo restores any override change. See [[Properties]].

Directional arrowheads keep their resolved size. On short spans, they move outside the extension
lines if they cannot fit inside.

> **DXF note** — aligned dimensions are written to DXF as **exploded lines plus text**, not as
> associative `DIMENSION` entities. They will look right in another CAD program but will not be
> live dimensions there. See [[Import and Export]].

---

## Annotation scale

The status-bar plot-scale dropdown (and `PLOTSCALE` / `PSCALE`) sets **model units per plotted
inch**. Changing it:

- changes the model height new TEXT and MTEXT are created at;
- repositions **survey point labels**, which are laid out in plotted inches around their point.

Existing text is not resized. See [[Plotting]].

### Annotation scale in model space

The **annotation scale** list on the status bar sizes annotative objects in model space, as in AutoCAD.
Choosing a scale resizes them and never moves the view. Annotative objects are:

- **survey points**, their markers and their labels (annotative by default);
- **position markers**;
- dimensions (when the dimension or its dimension style is marked **Annotative** — text, arrows,
  lines, offsets, and unplaced labels all scale together on screen, in PDF, DXF, and DWG; per-dimension
  model-unit overrides in [[Properties]] stay fixed across scales), multileaders, and text marked
  **Annotative**.

New TEXT and MTEXT is annotative unless its text style has **Annotative** unticked, so it is drawn at
the scale shown on the status bar.

Objects that are not annotative keep the plot scale above (times the style's **Overall scale** for
non-annotative dimension styles). Paper space keeps its own viewport annotation scale. See
[[Views and Navigation]].

**Annotative model-space text in DWG files** opens at the size AutoCAD shows. GoSurvey reads the
stored TEXT or MTEXT size using the object's default annotation scale when available, and otherwise
uses the drawing's active annotation scale. GoSurvey saves the size at the annotation scale shown
on the status bar and sizes MTEXT frames for each scale assigned to the object. Imported model-space
MTEXT keeps its paragraph breaks and text style font, such as `romans.shx`.

---

## LEADER (`LE`) / MLEADER (`ML`)

Draws a leader from clicked or typed points, then annotation (`Mtext` or `None`). Tolerance, Copy,
and Block annotation are not supported. Works in model space and on a paper layout. On a sheet the
Mtext box is sized in paper inches; in model space it is sized in drawing units from the plot scale.

Type `MSTY` (`MLEADERSTYLE`, `MLSTY`) to edit the active multileader's text height, arrow size, landing
gap and annotative default. Named `MLEADERSTYLE` records and references on new multileaders round-trip
through DWG. The editor currently edits the active style only; managing and editing the full named
collection is not yet available.

---

## Tables

**Ribbon:** Annotate → Tables. **Commands:** `TABLE`, `ADDPOINTTABLE`, `DATAEXTRACTION`.

- `TABLE` opens Insert Table to choose style, row/column counts, dimensions and cell-style defaults, then
  previews the table before prompting for its insertion point. **Double-click** an in-app table cell to
  type its text.
- `ADDPOINTTABLE` makes a table of survey points, chosen in a dialog.
- `DATAEXTRACTION` writes the selected objects to an Excel or CSV file.

GoSurvey currently exports tables as visible line and text geometry; it does not write an AutoCAD-native
`TABLE` entity or native `TABLESTYLE` records. Survey label settings persist in GoSurvey drawings, but
Civil 3D native point and point-label style objects are not written to or read from DWG.

## Related

[[Properties]] · [[Layers]] · [[Survey Points]] · [[Plotting]] · [[Drawing Tools]]
