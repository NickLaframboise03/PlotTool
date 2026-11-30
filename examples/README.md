# Examples

Synthetic data (made up, not real car data), a showcase project and three style files that demonstrate what the tool can do.

## Try it (2 minutes)

1. Open `CSVPlotTool.html` and **Load CSVs**: select all five files in `examples/data/`.
2. **Open Project** → `examples/showcase_project.json`. The 11 graphs link to the files automatically. Or drag the five CSVs and the project onto the window in one go.
3. Click through the graphs in the left rail, or switch the plot toolbar to **All graphs** to see them as tiles. Each graph shows a different set of features **and** a different style.
4. To change the look: select one or more graphs (Ctrl/Shift-click in the Graphs list), then **Style tab → Import style…** → pick a file in `examples/styles/`. **Reset to default** brings back the default look.

## The data

| File | What it is | Format |
|---|---|---|
| `Run01_new_logger.csv`, `Run02_new_logger.csv` | Two simulated laps at 50 Hz: speed, accelerations, throttle, brake, steering, motor rpm, battery temp | Comma-separated, units row, SI units (`Speed` m/s, `SteerAngle` rad, `Time` s) |
| `Run03_old_logger.csv` | A third lap from an "older logger" | Semicolon-separated with decimal commas, no units row, **different channel names and units** (`vCar` km/h, `ay` g, `steer_deg` deg, `t` ms) |
| `Suspension_sweep_soft.csv`, `Suspension_sweep_stiff.csv` | Quarter-car ride transmissibility, 0.5 to 100 Hz | Comma-separated, units row |

## What each graph shows

| # | Graph | Features shown | Style |
|---|---|---|---|
| 1 | Speed vs distance | **Alt channels** (`Speed`/`vCar`, `Distance`/`dist`) so both logger formats plot together; per-curve **unit conversion** (m/s → km/h); reference lines at corner entries; marker spacing | **Classic MATLAB**: the built-in default (Arial, boxed axes, light grid, MATLAB colours, markers) |
| 2 | Lateral accel (raw) | Noisy raw data; g → m/s² conversion on the old logger only; horizontal reference line | **Engineering notebook**: Consolas, open axes (no box), ticks out, dashed grid, thin Dark2-coloured lines, legend above |
| 3 | Lateral accel (filtered) | **Automatic filter** vs **Butterworth 2 Hz**; X conversion (ms → s); **manual limits** zoomed to 5–20 s | **Grey panel**: Helvetica, grey plot area with white grid, no box, ticks out, Set1 colours, legend in a row above |
| 4 | g-g diagram | X–Y plot of two channels (not time-based); markers only (no line); fixed square axes; crosshair reference lines | **Filled markers**: Calibri, square figure, marker shapes per run filled with the curve colour (viridis), dotted minor grid |
| 5 | Steering angle | One curve converted rad → deg, another already in deg, same axis | **Wide strip chart**: short and wide figure, tight margins, minor ticks, faint grid, Tableau colours |
| 6 | Vertical accel spectrum | **FFT** (Hann window) on a log axis: 2.2 Hz body bounce and 14 Hz wheel-hop peaks, marked with reference lines | **Oscilloscope**: black background, green text, axes and dotted grid, neon traces, Consolas |
| 7 | Battery temperature | Automatic axis label follows the conversion (°C → **degF**); a file without the channel is simply left out | **Minimal**: no grid, no box, grey axes, thick lines, solid vs dashed, A4-ish figure |
| 8 | Suspension transmissibility | **Log–log** axes with minor grid | **Black & white print**: Times, all black, runs told apart by solid vs dashed lines |
| 9 | Style: presentation (dark) | Copy of graph 3 | The `presentation_dark` **style file** |
| 10 | Style: journal (greyscale) | Copy of graph 1 | The `journal_single_column` **style file** (8.8 cm wide) |
| 11 | Style: report (colour-blind safe) | Copy of graph 5 | The `report_colourblind_safe` **style file** |

Every style above is saved in the project: **a project stores each graph's own style**. Change any of them in the Style tab (and per-curve colours and line styles in the Curves tab), or import a style file, then save, and the project reopens exactly that way. Export DPI is the one setting shared by the whole project (Advanced → Export).

Previews (rendered by the tool itself):

| | |
|---|---|
| ![Classic MATLAB](previews/01-speed-vs-distance-classic-matlab.png) | ![Engineering notebook](previews/02-lateral-accel-raw-engineering-notebook.png) |
| ![Grey panel](previews/03-lateral-accel-filtered-grey-panel.png) | ![Filled markers](previews/04-g-g-diagram-filled-markers.png) |
| ![Wide strip chart](previews/05-steering-angle-wide-strip-chart.png) | ![Oscilloscope](previews/06-vertical-accel-spectrum-oscilloscope.png) |
| ![Minimal](previews/07-battery-temperature-minimal.png) | ![Black & white print](previews/08-suspension-transmissibility-black-white-print.png) |
| ![Presentation dark](previews/09-style-presentation-dark.png) | ![Journal greyscale](previews/10-style-journal-greyscale.png) |
| ![Colour-blind-safe report](previews/11-style-report-colour-blind-safe.png) | |

## Style files

A style file stores the **look only**: fonts, colours, figure size, grid, legend, line width, palette and export DPI. It never changes channels, limits or titles, so you can apply it to any graph. Graphs 9–11 of the showcase each have one applied. Curves that still use their default colour switch to the style's palette; colours you picked yourself are kept. **Undo** reverts it.

To get the showcase back exactly as shipped, just **Open Project** → `showcase_project.json` again. (When you reopen the app, **Restore last session** brings back your edits instead.) If you save your own version, give it a new name so the original stays untouched.

| Style file (`examples/styles/`) | Use it for | Preview |
|---|---|---|
| `presentation_dark.json` | Slides on a dark background: 16:9, large text, Tableau colours, 150 DPI | [graph 9](previews/09-style-presentation-dark.png) |
| `journal_single_column.json` | Print papers: 8.8 cm wide, Times 9 pt, greyscale with markers, legend on top, 600 DPI | [graph 10](previews/10-style-journal-greyscale.png) |
| `report_colourblind_safe.json` | Reports: Okabe–Ito colour-blind-safe palette, minor grid, legend above the plot, 300 DPI | [graph 11](previews/11-style-report-colour-blind-safe.png) |

Want one of the hand-made styles from graphs 1–8 as a file? Select that graph and use **Style tab → Export style…**. The file captures the graph's look (fonts, backgrounds, grid, ticks, legend, size, line width). It does not capture each curve's own colour: style files colour curves from the graph's palette (Advanced tab), so pick the palette closest to that graph's colours before exporting. Each showcase graph already has its own palette, and changing it in Advanced only affects the selected graph(s). To copy a look exactly, including curve colours, use **Copy style** / **Paste style…** with "Curve colours, lines & markers" ticked.