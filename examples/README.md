# Examples

Synthetic data (made up, not real car data), a showcase project and six style files that demonstrate what the tool can do.

## Try it (2 minutes)

1. Open `CSVPlotTool.html` and **Load CSVs**: select the five files `Run01`, `Run02`, `Run03`, `Suspension_sweep_soft` and `Suspension_sweep_stiff` in `examples/data/` (keep `Run04` for the Replace step below).
2. **Open Project** → `examples/showcase_project.json`. The 8 graphs link to the files automatically. Or drag the five CSVs and the project onto the window in one go.
3. Click through the graphs in the left rail, or switch the plot toolbar to **All graphs** to see them as tiles. Each graph combines several features **and** has its own style.
4. Try **Replace**: select `Run02_new_logger.csv` in the CSV files list, click **Replace** and pick `Run04_new_logger.csv`. Every graph keeps its colours, filters, axes and layout, now showing the new lap. The showcase legends were typed by hand ("Run 02"), so they stay as they are; rename them in the Curves tab. Legends left at the file name follow the new file by themselves. Replace it again with `Run02_new_logger.csv` to go back.
5. To change the look: select one or more graphs (Ctrl/Shift-click in the Graphs list), then **Style tab → Import style…** → pick a file in `examples/styles/`. **Reset to default** brings back the default look.

## The data

| File | What it is | Format |
|---|---|---|
| `Run01_new_logger.csv`, `Run02_new_logger.csv` | Two simulated laps at 50 Hz: speed, accelerations, throttle, brake, steering, motor rpm, battery temp | Comma-separated, units row, SI units (`Speed` m/s, `SteerAngle` rad, `Time` s) |
| `Run03_old_logger.csv` | A third lap from an "older logger" | Semicolon-separated with decimal commas, no units row, **different channel names and units** (`vCar` km/h, `ay` g, `steer_deg` deg, `t` ms) |
| `Suspension_sweep_soft.csv`, `Suspension_sweep_stiff.csv` | Quarter-car ride transmissibility, 0.5 to 100 Hz | Comma-separated, units row |
| `Run04_new_logger.csv` | A fourth, slightly faster lap from a "later event", for trying **Replace** (not used by the project) | Same format as Run01/Run02 |

## What each graph shows

| # | Graph | Features shown | Style |
|---|---|---|---|
| 1 | Speed & throttle vs distance | **Alt channels** (`Speed`/`vCar`, `Distance`/`dist`) so both logger formats plot together; per-curve **unit conversion** (m/s → km/h); **two channels per file** (**+ Y curve** adds `Throttle`) on a **secondary Y axis** with its own manual limits (0–250 %, so throttle sits under the speed traces; Run 03 has no `Throttle` channel, so it only gets a speed curve); reference lines at corner entries; marker spacing | **Classic MATLAB**: the built-in default (Arial, boxed axes, light grid, MATLAB colours, markers) |
| 2 | Lateral accel: raw vs filtered | Noisy **raw** data next to a **Butterworth 2 Hz** and an **automatic** filter; g → m/s² and ms → s conversion on the old logger only; **manual limits** zoomed to 5–20 s; horizontal reference line | **Grey panel**: Helvetica, grey plot area with white grid, no box, ticks out, Set1 colours, legend in a row above |
| 3 | g-g diagram | X–Y plot of two channels (not time-based); Run 01 as **markers only** (no line) with the Y filter, Runs 02 and 03 as lines with the **X and Y low-pass filters** both on; fixed square axes; crosshair reference lines | **Filled markers**: Calibri, square figure, marker shapes filled with the curve colour (viridis), dotted minor grid |
| 4 | Steering angle | One curve converted rad → deg, another already in deg, same axis | **Wide strip chart**: short and wide figure, tight margins, minor ticks, faint grid, Tableau colours |
| 5 | Vertical accel spectrum | **FFT** (Hann window) on a log axis: 2.2 Hz body bounce and 14 Hz wheel-hop peaks, marked with reference lines | **Oscilloscope**: black background, green text, axes and dotted grid, neon traces, Consolas |
| 6 | Battery temperature | Automatic axis label follows the conversion (°C → **degF**); a file without the channel is simply left out | **Minimal**: no grid, no box, grey axes, thick lines, solid vs dashed, A4-ish figure |
| 7 | Suspension transmissibility | **Log–log** axes with minor grid | **Black & white print**: Times, all black, runs told apart by solid vs dashed lines |
| 8 | Lap overview | A **2 × 2 subplot** of graphs 1, 2, 4 and 3. The slots show those graphs live: change graph 1 and the subplot follows. Exports as one figure | Each slot keeps its own graph's style; the subplot sets the overall size and title |

Every style above is saved in the project: **a project stores each graph's own style**. Change any of them in the Style tab (and per-curve colours and line styles in the Curves tab), or import a style file, then save, and the project reopens exactly that way. Export DPI is the one setting shared by the whole project (Advanced → Export).

Previews (rendered by the tool itself):

| | |
|---|---|
| ![Classic MATLAB](previews/01-speed-throttle-vs-distance-classic-matlab.png) | ![Grey panel](previews/02-lateral-accel-raw-vs-filtered-grey-panel.png) |
| ![Filled markers](previews/03-g-g-diagram-filled-markers.png) | ![Wide strip chart](previews/04-steering-angle-wide-strip-chart.png) |
| ![Oscilloscope](previews/05-vertical-accel-spectrum-oscilloscope.png) | ![Minimal](previews/06-battery-temperature-minimal.png) |
| ![Black & white print](previews/07-suspension-transmissibility-black-white-print.png) | ![Lap overview subplot](previews/08-lap-overview-2-x-2-subplot.png) |

## Style files

A style file stores the **look only**: fonts, colours, figure size, grid, legend, line width, palette and export DPI. It never changes channels, limits or titles, so you can apply it to any graph. Curves that still use their default colour switch to the style's palette; colours you picked yourself are kept. **Undo** reverts it.

To get the showcase back exactly as shipped, just **Open Project** → `showcase_project.json` again. (When you reopen the app, **Restore last session** brings back your edits instead.) If you save your own version, give it a new name so the original stays untouched.

Each preview below is graph 2 with the style file applied and its curves in the style's palette.

| Style file (`examples/styles/`) | Use it for | Preview |
|---|---|---|
| `presentation_dark.json` | Slides on a dark background: 16:9, large text, Tableau colours, 150 DPI | [preview](previews/style-presentation-dark.png) |
| `journal_single_column.json` | Print papers: 8.8 cm wide, Times 9 pt, greyscale with markers, legend on top, 600 DPI | [preview](previews/style-journal-single-column.png) |
| `report_colourblind_safe.json` | Reports: Okabe–Ito colour-blind-safe palette, minor grid, legend above the plot, 300 DPI | [preview](previews/style-report-colourblind-safe.png) |
| `engineering_notebook.json` | Lab notes: Consolas, open axes (no box), ticks out, dashed grid, thin Dark2-coloured lines, legend above | [preview](previews/style-engineering-notebook.png) |
| `two_axis_report.json` | Graphs with a secondary Y axis: Calibri, bold title, pale blue-grey plot area, dotted grid, legend in one row above | [preview](previews/style-two-axis-report.png) |
| `clean_lines.json` | Square X–Y plots: Helvetica, navy text and axes, light solid grid, boxed legend | [preview](previews/style-clean-lines.png) |

Want one of the hand-made styles from graphs 1–7 as a file? Select that graph and use **Style tab → Export style…**. The file captures the graph's look (fonts, backgrounds, grid, ticks, legend, size, line width). It does not capture each curve's own colour: style files colour curves from the graph's palette (Advanced tab), so pick the palette closest to that graph's colours before exporting. Each showcase graph already has its own palette, and changing it in Advanced only affects the selected graph(s). To copy a look exactly, including curve colours, use **Copy style** / **Paste style…** with "Curve colours, lines & markers" ticked.
