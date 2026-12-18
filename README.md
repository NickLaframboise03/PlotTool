# CSV Plot Tool

An offline tool for comparing CSV data logs, such as simulation or test runs, and exporting clean MATLAB-style figures. The whole app is one file, **`CSVPlotTool.html`**. There is nothing to install, it needs no internet, and your data never leaves your computer.

## Get started

1. Download or clone this repository and open `CSVPlotTool.html` in Chrome or Edge (Firefox works too).
2. Click **Load CSVs** (or press Ctrl+O, or drag files onto the window). Each file becomes one curve on every graph.
3. In the **Channels** list on the left, select a channel and click **Set X**, then another and click **Set Y** (double-click also sets Y).
4. Adjust the look in the **Style** and **Curves** tabs, then click **Export PNG** or **Export SVG**.
5. Click **Save Project…** (Ctrl+S) to keep your graphs and settings.

**Quickest tour:** load the five `Run01`–`Run03` and `Suspension_sweep_*` CSVs in [`examples/data/`](examples/data), then **Open Project** → `examples/showcase_project.json`. Its 8 graphs combine most features, each in its own style: alt channels, unit conversion, filters on X and Y, FFT, log axes, two channels on two Y axes and a 2 × 2 subplot. Six more looks come as style files in `examples/styles/`. `Run04_new_logger.csv` is there to try **Replace**. See [`examples/README.md`](examples/README.md).

![Lap overview subplot from the showcase project](examples/previews/08-lap-overview-2-x-2-subplot.png)

## What it can do

- **Compare many runs:** every loaded file is plotted on every graph, with its own legend name, colour, line and marker.
- **Many graphs per project:** create, duplicate, reorder and delete graphs in the left rail, and view one at a time or all as tiles.
- **Subplots:** **⊞ Subplot** under the Graphs list makes a 2 × 2 grid with the active graph in the first slot (Ctrl-click more graphs first to fill more slots); change its rows and columns in the Graph tab. Pick a graph for any slot and drag slots to reorder them. Slots show their graphs live, so edits to a graph show up in every subplot that uses it; each slot is sized by the grid and keeps its graph's axis limits. Subplots are saved in projects and export as one figure.
- **Mixed file formats:** `.csv`, `.tsv`, `.txt` or `.dat`; comma, semicolon or tab delimiters; an optional units row; decimal commas; `#` comment lines and Excel's `sep=;` line at the top; UTF-8 or UTF-16. ISO 8601 date-times and times of day are read as seconds from the first row, and a file with a single column gets a **Row** column to plot it against. If formats name the same signal differently (`Speed` vs `vCar`), add the other name as an **alt channel** (**+ X alt** / **+ Y alt**) and both plot together.
- **Several channels per graph:** **+ Y curve** plots another channel of the same CSV as its own curve, and an optional **secondary Y axis** (off by default) puts chosen curves on a right-hand axis with its own scale and limits.
- **Per-curve processing:** trim start/end rows, convert units, scale, offset (typed, then fine-tuned with a slider spanning 25% of the signal), apply a low-pass filter to Y and/or X (automatic noise removal or zero-phase Butterworth; a denoised X is still used as the X axis), or read X or Y from a different column for just that curve (**Channel** in the curve editor). Switch **Show → Spectrum (FFT)** in the Curves tab to see frequency content.
- **Axes:** MATLAB-style native, padded, tight or manual limits, log scales, tick steps, and a ⇅ button that swaps X and Y along with all their settings. **Use Current View** turns the current zoom into manual limits, and **Calculate Auto Limits** fills the manual fields from the data.
- **Measuring:** Shift-click (or the **⌖ Cursor** mode) places cursors A and B on the data for ΔX, ΔY and slope. Add vertical or horizontal reference lines by clicking in **│ V-line** / **─ H-line** mode, at a cursor, or by typing values in Advanced → Reference lines. Cursors can be included in exports.
- **Styles:** fonts, figure size, grid, ticks, legend and colour palettes (each graph keeps its own palette). Copy and paste a style between graphs, or save it as a style file to reuse. Ctrl- or Shift-click graphs to restyle several at once.
- **Export:** PNG at any DPI, vector SVG, copy PNG to the clipboard, the processed data as CSV, or **Export All** graphs (and subplots) in one ZIP as PNG, SVG and/or data CSV. Exports are decimated by default (visually the same, far smaller and faster); turn off **Decimate exports** in the Advanced tab for every data point, and the tool asks before a very large full-resolution export.

## The screen

| Area | Use it for |
|---|---|
| **Left rail** | Loaded files (**Details**, **Reload**, **Replace**, **Remove**), the list of graphs (new, duplicate, reorder, delete, **⊞ Subplot**), and the channel list with search and **Group by files**. |
| **Graph tab** | Title, X/Y channels and their alts, extra Y curves and the secondary Y axis, axis labels, limits, log scales. For a subplot: rows, columns, figure size and the graph in each slot. **Notes** at the bottom: free text kept with each graph (and subplot) in the project file; it never appears on the plot or in exports, and style copy/paste leaves it alone. |
| **Style tab** | The graph's look, plus copy/paste, import/export of styles, and **Reset to default**. |
| **Curves tab** | Per-curve settings: visibility, legend name, colour, line, markers, left or right Y axis, rows, units, scale, offset, X and Y filters, FFT. |
| **Advanced tab** | Light or dark interface theme, reference lines, palettes, cursors, X-zoom sync across graphs, export DPI and batch formats, preview mode (fit the figure or fill the pane), CSV parsing options, session restore. |
| **Messages button** (top right, next to Compare) | Warnings, such as a file missing a channel, plus the activity log. |
| **◧ Files / ◨ Properties** (toolbar) | Hide or show the left rail or the properties pane to give the plot more room (Ctrl+Alt+1 / Ctrl+Alt+2). |

## Mouse and keyboard

- **Wheel** zooms (Shift for X only, Alt for Y only), **drag** pans, **Ctrl+drag** box-zooms, **Shift+click** places cursors, **double-click** resets the view.
- **Ctrl+Z / Ctrl+Y** undo and redo, **Ctrl+O** loads CSVs, **Ctrl+S** saves the project.
- In **V-line** / **H-line** mode, click on an existing line to remove it (Alt+click always adds). Right-click also offers removal, and Advanced → Reference lines lists every line with a ✕.
- In the channel list, **Enter** sets Y, **Shift+Enter** sets X and **Ctrl+Enter** adds a Y curve.
- **←/→** switch between the property tabs when a tab has focus.

## Projects and data

- A project (`.json`) saves every graph, its style and its curve settings, but **not the CSV data**. When you reopen a project in Chrome or Edge, its CSVs load by themselves from where you last opened them, once the browser allows reading them again (pick **Allow on every visit** and it never asks). If any are missing, **Relink Files** offers one **Reconnect** button, **Choose folder…** (finds every missing file in a folder and its subfolders by name, in any browser) and **Choose files…**. You can also drop the project and its CSVs onto the window together.
- **Reload** (under the CSV files list) re-reads the selected file after it changed on disk, e.g. a log that is still being written. New rows and channels appear and the file's curve settings on every graph are kept; Shift-click reloads all files. Chrome and Edge re-read the file directly; other browsers ask you to pick it again.
- **Replace** (next to Reload) swaps the selected file for a different CSV you pick in the file browser, keeping every graph's formatting for it; legends that showed the old file name follow the new one. With it, a saved project works as a shareable template: open it, Replace each CSV with the new event's file, and save under a new name.
- The browser also autosaves your session. If you close without saving, the next start offers **Restore last session**.

## Good to know

- **Help** (top right) explains filters, FFT, limit modes and all shortcuts. **Self Tests** checks the maths, and **Compare** overlays a MATLAB-exported PNG on the tool's own render.
- Date formats other than ISO 8601 and time of day are read as empty, decimal commas need `;` or tab delimiters, and all data must fit in browser memory.
