# CSV Plot Tool

An offline tool for comparing CSV data logs, such as simulation or test runs, and exporting clean MATLAB-style figures. The whole app is one file, **`CSVPlotTool.html`**. There is nothing to install, it needs no internet, and your data never leaves your computer.

## Get started

1. Download or clone this repository and open `CSVPlotTool.html` in Chrome or Edge (Firefox works too).
2. Click **Load CSVs** (or press Ctrl+O, or drag files onto the window). Each file becomes one curve on every graph.
3. In the **Channels** list on the left, select a channel and click **Set X**, then another and click **Set Y** (double-click also sets Y).
4. Adjust the look in the **Style** and **Curves** tabs, then click **Export PNG** or **Export SVG**.
5. Click **Save Project…** (Ctrl+S) to keep your graphs and settings.

**Quickest tour:** load the five CSVs in [`examples/data/`](examples/data), then **Open Project** → `examples/showcase_project.json`. Its 11 graphs show most features, each in a different style. See [`examples/README.md`](examples/README.md).

## What it can do

- **Compare many runs:** every loaded file is plotted on every graph, with its own legend name, colour, line and marker.
- **Many graphs per project:** create, duplicate, reorder and delete graphs in the left rail, and view one at a time or all as tiles.
- **Mixed file formats:** comma, semicolon or tab delimiters, optional units row, and decimal commas. If formats name the same signal differently (`Speed` vs `vCar`), add the other name as an **alt channel** (**+ X alt** / **+ Y alt**) and both plot together.
- **Per-curve processing:** trim start/end rows, convert units, scale, offset (typed, then fine-tuned with a slider spanning 25% of the signal), and apply a low-pass filter (automatic noise removal or zero-phase Butterworth). Switch **Show → Spectrum (FFT)** in the Curves tab to see frequency content.
- **Axes:** auto, tight or manual limits, log scales, tick steps, and a ⇅ button that swaps X and Y along with all their settings.
- **Measuring:** cursors A/B give ΔX, ΔY and slope, and you can add vertical or horizontal reference lines.
- **Styles:** fonts, figure size, grid, ticks, legend and colour palettes. Copy and paste a style between graphs, or save it as a style file to reuse. Ctrl- or Shift-click graphs to restyle several at once.
- **Export:** PNG at any DPI, vector SVG, copy PNG to the clipboard, the processed data as CSV, or **Export All** graphs in one ZIP.

## The screen

| Area | Use it for |
|---|---|
| **Left rail** | Loaded files, the list of graphs, and the channel list with search and **Group by files**. |
| **Graph tab** | Title, X/Y channels and their alts, axis labels, limits, log scales. |
| **Style tab** | The graph's look, plus copy/paste, import/export of styles, and **Reset to default**. |
| **Curves tab** | Per-file settings: visibility, name, colour, line, rows, units, scale, offset, filter, FFT. |
| **Advanced tab** | Light or dark interface theme, reference lines, palettes, cursors, X-zoom sync across graphs, export DPI, CSV parsing options, session restore. |
| **Messages button** (top right, next to Compare) | Warnings, such as a file missing a channel, plus the activity log. |

## Mouse and keyboard

- **Wheel** zooms (Shift for X only, Alt for Y only), **drag** pans, **Ctrl+drag** box-zooms, **double-click** resets the view.
- **Ctrl+Z / Ctrl+Y** undo and redo, **Ctrl+O** loads CSVs, **Ctrl+S** saves the project.
- Right-click near a reference line to remove it.

## Projects and data

- A project (`.json`) saves every graph, its style and its curve settings, but **not the CSV data**. When you reopen a project, load the same CSVs and they are matched automatically by name, size and headers. **Relink Files** lets you match them by hand. You can also drop the project and its CSVs onto the window together.
- The browser also autosaves your session. If you close without saving, the next start offers **Restore last session**.

## Good to know

- **Help** (top right) explains filters, FFT, limit modes and all shortcuts. **Self Tests** checks the maths, and **Compare** overlays a MATLAB-exported PNG on the tool's own render.
- Date/time text columns are read as empty, decimal commas need `;` or tab delimiters, and all data must fit in browser memory.
