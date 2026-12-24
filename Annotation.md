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
MTEXT: Type in the box — Ctrl+Enter or click outside to place | Esc cancel
```

1. **Two corners** define the frame.
2. The rich-text editor opens **in place** on the drawing, with the contextual **Text Editor**
   ribbon tab, the draggable **Text Formatting** toolbar (with title bar and close button), and the
   **Ruler**.
3. Type. **Enter** breaks a line; **Ctrl+Enter**, **OK** / **Close Text Editor**, or clicking
   outside the box keeps the edit; **Esc** cancels.

**Double-click an existing MTEXT** (or single-line **TEXT**) to reopen the in-place editor on it.

### The Text Editor ribbon tab & floating Text Formatting toolbar

| Group / Control | What it does |
|---|---|
| **Style** | Text style, **Annotative** toggle, and **Height** (selection height or whole-object height) |
| **Formatting** | **Bold** (`Ctrl+B`), **Italic** (`Ctrl+I`), **Strikethrough**, **Underline** (`Ctrl+U`), **Overline**, **Superscript** / **Subscript**, **Stack** (`1/2`, `1#2`, `1^2`), **Type in uppercase**, **Font**, **Color** (Select Color / `ByLayer`), **Oblique**, **Tracking**, and **Width** factor |
| **Paragraph** | **Justification** (9 attachment points), **Bullets and Numbering**, and paragraph alignment (**Default**, **Left**, **Center**, **Right**, **Justify**, **Distribute**) |
| **Insert / Tools** | **Symbol** menu and **Find and Replace…** (`Ctrl+R`) |
| **Options / Close** | **More** (Remove Formatting, Combine Paragraphs, Show Text Formatting Toolbar), **Ruler** toggle (with right-end width drag handle), **Undo** / **Redo**, and **Close Text Editor** / **OK** |

> Select characters first to apply character formatting to **just them**. With no selection, the
> setting applies to what you type next. Formatting round-trips through DWG and DXF MTEXT codes.

### Editing keys

| Key | Effect |
|---|---|
| `Enter` | New paragraph or next list item. On an empty list item, end the list |
| `Ctrl+Enter` | Keep edit and close editor |
| `Ctrl+B` / `Ctrl+I` / `Ctrl+U` | Bold / Italic / Underline |
| `Ctrl+R` | Find and Replace |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo **inside the text box** |
| `Ctrl+C` / `Ctrl+X` | Copy / cut **inside the text box** |
| `Esc` | Save or discard pending changes, or continue editing |

A dash, asterisk, or number followed by a space starts a list at the beginning of a paragraph.
Use **Tab** to indent the current list item and **Shift+Tab** to move it back one level.
**Type in uppercase** applies to new keystrokes and is remembered between editor sessions.

### Grips

Selected TEXT and MTEXT show one move grip at the insertion point. Clicking anywhere on the drawn
characters selects the text, including single-line TEXT in an SHX font. Use the MTEXT ruler's width
handle when editing to adjust the wrap width. Press **Esc** during a grip move to cancel it.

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
   the orientation. Typing **`H`** locks it horizontal and **`V`** locks it vertical, wherever the
   cursor goes, until you place the dimension, type the other letter, or type `R`.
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

A dimension from an AutoCAD drawing can carry its own **text**, **dimension line** and **extension line**
colors and its own **angle format and precision** over its style. GoSurvey shows them, plots them, and
writes them back to DWG. Giving the dimension another style in [[Properties]] clears them.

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
4. **Arc position** — sets the radius of the dimension arc, and which side of the rays is measured

### Text and angle size

Linear and aligned dimension text reads upright whichever way the extension points are picked. Angular
dimension text is always horizontal. An angular dimension measures the side of its rays the arc is put on, so an arc
outside them reads over 180 degrees.

### Editing dimensions

Select a dimension and drag its grips to move the dimension line or the text. Dragging a measured point leaves the
dimension line running through the end it had at the second point, as in AutoCAD, and leaves text you placed yourself
where you put it. Properties shows its
layer, colour, label position, and optional one-off **Text height** and **Arrow size** overrides in
**model units** (leave blank to follow the dimension style). Overrides stay fixed in model units at
every annotation scale, and undo restores any override change. See [[Properties]].

Directional arrowheads keep their resolved size. On short spans, they move outside the extension
lines if they cannot fit inside.

> **DXF note** — standard DXF exports show dimensions as **lines plus text** in other CAD
> applications. GoSurvey restores editable dimensions when the file still contains its
> dimension definitions. See [[Import and Export]].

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

## Line labels

**Ribbon:** Annotate → Labels & Tables → Add Labels. **Command:** `ADDLINELABELS`.

The **Add Labels** window labels lines and straight polyline segments in one of twelve Civil 3D line
label styles: bearing, distance, grid or geodetic direction, grade or slope. A label follows its line
when the line moves or changes, and is erased with it. See [[Commands/addlinelabels]].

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
