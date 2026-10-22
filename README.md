# TerminalGraph

[![Coverage](https://titanomachy.github.io/terminal-graph/coverage.svg)](https://github.com/titanomachy/terminal-graph/actions/workflows/docs.yml)

> [!NOTE]
> The animated line graph examples may appear less fluid than the actual terminal
> output because of an unresolved issue in the automatic media rendering process.
> All line graphs render fluidly when run directly in a terminal.

Pure-Nim terminal charts: connected lines, horizontal bars, static and live
OHLC candles, irregular XY and scatter plots, responsive multiplot dashboards,
2D surfaces, filled contours, and sparklines.

The package renders strings with Unicode and ANSI styling—there is no Python
runtime or external plotting backend. Importing `terminal_graph` has no side
effects and does not change terminal state.

<p align="center">
  <a href="examples/live_graph.nim"><img src="examples/images/live_graph2.gif" alt="Animated live service metrics graph" height="150"></a>
  <a href="examples/streaming_line_graph.nim"><img src="examples/images/streaming_line_graph2.gif" alt="Animated streaming API latency graph" height="150"></a>
  <a href="examples/streaming_candle_graph.nim"><img src="examples/images/streaming_candle_graph.gif" alt="Animated streaming OHLC candle chart" height="150"></a>
</p>

## Platform support

`terminal_graph` has been tested on Linux and Windows. On Windows I tested with the Terminal app which comes with Windows, other terminals may or may not work. It should also work on macOS through its standard POSIX terminal and ANSI/VT support, but macOS has not yet been tested directly.

## Requirements

- Nim 2.0.0 or newer
- [`terminal_style`](https://github.com/titanomachy/terminal-style) 0.1.1 or newer
- No runtime dependencies beyond `terminal_style`

## TerminalDeck

TerminalGraph is the output component library for visual data in [TerminalDeck](https://github.com/titanomachy/terminal-deck):

![TerminalDeck ecosystem: Foundations, Output components, and Interaction.](docs/diagrams/terminal-deck.svg)

## Contents

- [TerminalGraph](#terminalgraph)
  - [Platform support](#platform-support)
  - [Requirements](#requirements)
  - [TerminalDeck](#terminaldeck)
  - [Contents](#contents)
  - [Installation](#installation)
  - [Quick start](#quick-start)
  - [API overview](#api-overview)
    - [Connected lines](#connected-lines)
    - [Horizontal bars](#horizontal-bars)
    - [OHLC candles](#ohlc-candles)
    - [XY and scatter](#xy-and-scatter)
    - [Static graphs](#static-graphs)
    - [Sparklines](#sparklines)
    - [Surfaces and contours](#surfaces-and-contours)
    - [Multiplot layouts](#multiplot-layouts)
    - [Live displays](#live-displays)
      - [Live and streaming examples](#live-and-streaming-examples)
    - [Terminal styling](#terminal-styling)
  - [Examples](#examples)
  - [Development and documentation](#development-and-documentation)
  - [Attribution and license](#attribution-and-license)

## Installation

Install the current version with Nimble:

```sh
nimble install terminal_style
nimble install terminal_graph
```

Or if you prefer directly via Github:
```sh
nimble install https://github.com/titanomachy/terminal-style
nimble install https://github.com/titanomachy/terminal-graph
```

Then import the complete core API:

```nim
import terminal_graph
```

The main module also re-exports `terminal_style`, its palette API, and a modern
dark-terminal graph palette, so colors, reusable styles, ANSI stripping, and
display-width helpers do not need a second import.

## Quick start

One façade import is enough to render a chart:

```nim
import terminal_graph

echo plot(
  [3, 4, 9, 6, 2, 4, 5, 8],
  graphWidth(40),
  graphHeight(8),
  graphCaption("Request latency"),
  graphSeriesColors(ModernGraphSeriesColors)
)
```

## API overview

| Graph family | Main API | Highlights |
| --- | --- | --- |
| [Connected lines](#connected-lines) | `plot`, `plotMany`, `AsciiGraphConfig` | Interpolation, labeled axes, formatters, legends, custom glyphs, gradients, thresholds, and NaN gaps |
| [Horizontal bars](#horizontal-bars) | `plotBars`, `BarGraphOptions` | Single-series, grouped, and stacked positive/negative bars around a shared zero axis |
| [OHLC candles](#ohlc-candles) | `plotCandles`, `CandlePlotOptions`, `LiveCandleGraph` | Ordered periods, fixed or automatic price ranges, streaming history, and in-progress candle updates |
| [XY and scatter](#xy-and-scatter) | `plotXY`, `plotXYMany`, `plotScatter`, `plotScatterMany` | Explicit coordinates, fixed or automatic viewports, clipping, labels, markers, and legends |
| [Static graphs](#static-graphs) | `StaticGraph`, `initStaticGraph`, `render` | Bounded histories, line/fill series, statistics, automatic or fixed ranges, and deterministic dimensions |
| [Sparklines](#sparklines) | `sparkline`, `SparklineOptions` | Shared or automatic ranges, gaps, custom ticks, and ANSI-256 palettes |
| [Surfaces and contours](#surfaces-and-contours) | `plotSurface`, `plotContour`, `plot2D` | Matrix or flat data, resampling, fixed ranges, palettes, scales, and plain-text output |
| [Multiplot layouts](#multiplot-layouts) | `multiplot`, `multiplotResponsive` | ANSI/Unicode-aware grids, auto-fit columns, breakpoints, alignment, and deferred width-aware renderers |
| [Live displays](#live-displays) | `LiveGraph`, `LiveLineGraph`, `LiveCandleGraph`, `LiveDashboard` | Bounded streaming data, frame rendering, in-place redraws, alternate-screen dashboards, and resize-safe composition |
| [Terminal styling](#terminal-styling) | Re-exported `terminal_style` API and `ModernGraphPalette` | Standard, bright, ANSI-256, RGB, and hex colors; a shared graph palette; plus ANSI-aware measuring, slicing, padding, and wrapping |

Most applications should import `terminal_graph`. Focused imports such as
`terminal_graph/sparkline_graphs` are also supported. Rendering is string-based
and side-effect free; explicit dimensions and options make snapshots
deterministic.

### Connected lines

`plot` renders one sample-indexed series; `plotMany` places several series on
the same axes. Option builders configure dimensions, labels, formatters,
colors, gradients, thresholds, and X-axis ticks.

`graphWidth` sets the interpolated sample count; axis labels add to the total
output width. `graphHeight` sets vertical intervals, so `graphHeight(8)` usually
produces nine plot rows for varying data. Automatic height is capped at 20
intervals (21 plot rows); pass a positive `graphHeight` or `AsciiGraphConfig.height`
to request a larger chart. X-axis ticks, captions, and legends add rows outside
the plot area.

```nim
echo plot(
  [18.0, 21.0, 19.0, 26.0, 34.0, 31.0],
  graphWidth(40),
  graphHeight(8),
  graphCaption("Request latency"),
  graphSeriesColors(ModernGraphSeriesColors)
)
```

<p><a href="examples/line_graph.nim"><img src="examples/images/line_graph.png" alt="Connected line chart example output" height="640"></a></p>

```sh
nim r --path:src examples/line_graph.nim
```

### Horizontal bars

Bar charts use a shared zero baseline, so positive and negative values remain
directly comparable. Multiple series may be grouped or stacked.

```nim
var options = initBarGraphOptions()
options.caption = "Regional change"
options.unit = "%"
options.seriesLegends = @["current", "previous"]

echo plotBars(
  ["North", "South"],
  @[@[18.0, -7.0], @[12.0, 5.0]],
  options
)
```

<p><a href="examples/bar_graph.nim"><img src="examples/images/bar_graph.png" alt="Grouped and stacked horizontal bar chart output" height="240"></a></p>

```sh
nim r --path:src examples/bar_graph.nim
```

### OHLC candles

`Candle` represents one ordered OHLC interval. Automatic ranges use visible
lows and highs without forcing zero into the viewport; explicit ranges clip
the candle geometry. Static rendering requires every candle to fit the canvas.

```nim
var options = initCandlePlotOptions()
options.caption = "Daily OHLC"
options.unit = "USD"

echo plotCandles(
  ["Mon", "Tue", "Wed"],
  [
    candle(101, 106, 99, 104),
    candle(104, 108, 102, 103),
    candle(103, 109, 101, 108)
  ],
  options
)
```

<p><a href="examples/candle_graph.nim"><img src="examples/images/candle_graph.png" alt="Static colored OHLC candle chart output" height="240"></a></p>

```sh
nim r --path:src examples/candle_graph.nim
```

### XY and scatter

XY charts use explicit numeric coordinates rather than sample indices. A
series can be connected in its supplied order or rendered as independent
scatter points, with fixed viewports and clipping when needed.

```nim
var options = initXYPlotOptions()
options.caption = "Latency samples"
options.xLabel = "time"
options.yLabel = "ms"

echo plotScatter([
  xyPoint(-2.0, 3.0),
  xyPoint(0.0, 5.0),
  xyPoint(3.0, 4.0)
], options)
```

<p><a href="examples/xy_graph.nim"><img src="examples/images/xy_graph.png" alt="Irregular XY line and scatter chart output" height="240"></a></p>

```sh
nim r --path:src examples/xy_graph.nim
```

### Static graphs

`StaticGraph` owns bounded series data and renders a complete deterministic
frame with optional statistics. Series may use markers or filled columns.

Here, `width` and `height` include the title, statistics, axes, and footer.
Explicit dimensions must be at least 24 columns by eight rows; zero uses the
detected terminal size. Over-wide lines are truncated with `…` at ANSI- and
Unicode-aware column boundaries. The same sizing applies to `LiveGraph` frames.
Use `statistics(seriesIdx)` to retrieve the complete statistics for retained
samples when their display line is truncated, or `showStats = false` to give
the plot an extra row.

```nim
var graph = initStaticGraph("Weekly requests", unit = "requests")
let requests = graph.addSeries("requests", style = psFill, marker = "▄")
graph.push(requests, [12.0, 18.0, 15.0, 27.0, 35.0, 31.0, 42.0])

echo graph.render(width = 64, height = 14, useColor = false)
```

<p><a href="examples/static_graph.nim"><img src="examples/images/static_graph.png" alt="Deterministic static graph output" height="240"></a></p>

```sh
nim r --path:src examples/static_graph.nim
```

### Sparklines

Sparklines embed compact trends in ordinary text. Options provide shared
ranges, custom tick glyphs, gap handling, and ANSI-256 palettes.

```nim
echo "Latency  ", sparkline([18, 21, 19, 26, 34, 31, 45]), " ms"

var shared = initSparklineOptions()
shared.setSparklineRange(0.0, 100.0)
echo "Load     ", sparkline([10, 25, 40, 75, 100], shared)
```

<p><a href="examples/sparkline_graph.nim"><img src="examples/images/sparkline_graph.png" alt="Compact sparkline examples" height="240"></a></p>

```sh
nim r --path:src examples/sparkline_graph.nim
```

### Surfaces and contours

Surface plots pack two sampled rows into each terminal row. Contours render the
same matrix as discrete filled bands; both support resampling, palettes, and
fixed value ranges.

```nim
let field = @[
  @[0.0, 0.5, 1.0],
  @[0.5, 1.0, 0.5],
  @[1.0, 0.5, 0.0]
]

var options = initSurfacePlotOptions()
options.caption = "Service heatmap"
echo plotContour(field, options)
```

<p><a href="examples/advanced_graphs.nim"><img src="examples/images/advanced_graphs.png" alt="Surface and filled contour chart output" height="240"></a></p>

```sh
nim r --path:src examples/advanced_graphs.nim
```

### Multiplot layouts

Multiplot combines already-rendered strings into ANSI- and Unicode-aware grids.
Responsive render callbacks receive their assigned width before rendering, so
dashboards can reflow without wrapping individual charts.

```nim
let
  latency = plot([18, 24, 21, 29], graphWidth(24), graphHeight(6))
  load = plot([40, 55, 48, 63], graphWidth(24), graphHeight(6))

echo multiplot([latency, load], columns = 2, horizontalGap = 4)
```

<p><a href="examples/multiplot_graph.nim"><img src="examples/images/multiplot_graph.png" alt="Responsive multiplot dashboard output" height="325"></a></p>

```sh
nim r --path:src examples/multiplot_graph.nim
```

### Live displays

`LiveGraph`, `LiveLineGraph`, and `LiveCandleGraph` retain bounded streaming
state. Their `renderFrame()` methods are side-effect free; `startLive`, `draw`,
and `stopLive` provide in-place terminal output. Always restore terminal state
in a `finally` block.

`LiveLineGraph.draw()` and `LiveCandleGraph.draw()` detect the output terminal's
column count on each redraw and account for wrapped rows, including when a
resize rewraps the previous frame. For a known output width, call
`draw(width = 80)`. This width controls cursor movement; set `config.width` or
`options.width` to change the chart canvas. `renderFrame()` uses those chart
options and keeps terminal output in `draw()`.

```nim
var options = initCandlePlotOptions()
options.caption = "Live OHLC"
var graph = initLiveCandleGraph(maxCandles = 80, options = options)
graph.push(candle(101, 106, 99, 104), "09:30")

graph.startLive()
try:
  graph.updateLatest(candle(101, 108, 98, 107))
  graph.draw()
finally:
  graph.stopLive()
```

The interactive examples also install a temporary Ctrl+C hook backed by an
atomic stop flag. Signal handling remains an application responsibility;
renderers stay side-effect free, while the live-session API owns cursor,
screen, and text-attribute restoration.

Use `LiveDashboard` for resize-safe full-screen redraws of arbitrary frames,
including responsive multiplot output. On supported Windows consoles, live
sessions enable virtual-terminal processing and restore the original mode.

The focused [`streaming_candle_graph.nim`](examples/streaming_candle_graph.nim)
example appends completed periods and repeatedly replaces the newest forming
candle. Its `renderFrame()` output can also be placed beside another graph in a
`LiveDashboard`.

#### Live and streaming examples

<table>
  <tr>
    <td width="50%">
      <a href="examples/streaming_candle_graph.nim"><img src="examples/images/streaming_candle_graph.gif" alt="Animated streaming OHLC candle chart" height="180"></a><br>
      <strong><a href="examples/streaming_candle_graph.nim"><code>streaming_candle_graph.nim</code></a></strong> · <a href="docs/recordings/streaming_candle_graph.cast"><code>.cast</code></a><br>
      <code>nim r --path:src examples/streaming_candle_graph.nim</code><br>
      Completed periods with a repeatedly updated in-progress candle.
    </td>
    <td width="50%">
      <a href="examples/live_graph.nim"><img src="examples/images/live_graph2.gif" alt="Animated live service metrics graph" height="180"></a><br>
      <strong><a href="examples/live_graph.nim"><code>live_graph.nim</code></a></strong> · <a href="docs/recordings/live_graph.cast"><code>.cast</code></a><br>
      <code>nim r --path:src examples/live_graph.nim</code><br>
      Generated service metrics redrawn fluidly as a full terminal frame.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="examples/streaming_line_graph.nim"><img src="examples/images/streaming_line_graph2.gif" alt="Animated streaming connected line graph" height="180"></a><br>
      <strong><a href="examples/streaming_line_graph.nim"><code>streaming_line_graph.nim</code></a></strong> · <a href="docs/recordings/streaming_line_graph.cast"><code>.cast</code></a><br>
      <code>nim r --path:src examples/streaming_line_graph.nim</code><br>
      Two connected series in bounded streaming windows.
    </td>
    <td width="50%">
      <a href="examples/streaming_sparklines.nim"><img src="examples/images/streaming_sparklines.gif" alt="Animated streaming CPU and memory sparklines" height="180"></a><br>
      <strong><a href="examples/streaming_sparklines.nim"><code>streaming_sparklines.nim</code></a></strong> · <a href="docs/recordings/streaming_sparklines.cast"><code>.cast</code></a><br>
      <code>nim r --path:src examples/streaming_sparklines.nim</code><br>
      A compact CPU and memory dashboard from reusable sparklines.
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <a href="examples/streaming_multiplot_graph.nim"><img src="examples/images/streaming_multiplot_graph2.gif" alt="Animated responsive streaming multiplot dashboard" height="180"></a><br>
      <strong><a href="examples/streaming_multiplot_graph.nim"><code>streaming_multiplot_graph.nim</code></a></strong> · <a href="docs/recordings/streaming_multiplot_graph.cast"><code>.cast</code></a><br>
      <code>nim r --path:src examples/streaming_multiplot_graph.nim</code><br>
      Two live graphs in a wide, resize-aware full-screen dashboard.
    </td>
  </tr>
</table>

### Terminal styling

The façade re-exports `terminal_style`, including standard, indexed, RGB, and
hex colors; text attributes; and ANSI-aware measuring, slicing, padding, and
wrapping. It also provides a true-color palette designed for dark terminal
backgrounds:

- `ModernGraphPalette` provides named TerminalStyle color roles.
- `ModernGraphSeriesColors` is an eight-color categorical sequence.
- `ModernGraphGradient` is a seven-stop cool-to-warm value gradient.
- `ModernGraphHeadingStyle` and `ModernGraphMutedStyle` style surrounding UI.

```nim
var options = initBarGraphOptions()
options.seriesColors = @ModernGraphSeriesColors

var surfaceOptions = initSurfacePlotOptions()
surfaceOptions.palette = @ModernGraphGradient

echo styled(ModernGraphHeadingStyle, "Service overview")
echo plotBars(["API", "Worker"], [42, 31], options)
```

## Examples

Each screenshot above links to its focused runnable example. For a finite tour
of every graph family, run:

```sh
nim r --path:src examples/all_graphs.nim
```

<details>
<summary><a href="examples/all_graphs.nim"><code>all_graphs.nim</code></a> — finite tour of every graph family</summary>
<p><a href="examples/images/all_graphs.png"><img src="examples/images/all_graphs.png" alt="Complete output of the all graphs example" height="480"></a></p>
</details>

Compile-check every example at once with:

```sh
nimble examples
```

## Development and documentation

```sh
nimble test       # run all test suites
nimble examples   # compile-check all examples
nimble docs       # generate htmldocs/ from public API comments
./scripts/regenerate_media.sh  # rebuild README images, casts, and GIFs
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for development rules and
[docs/public-api.md](docs/public-api.md) for the example coverage map. The
[generated API documentation](https://titanomachy.github.io/terminal-graph/)
is published from the default branch.

## Attribution and license

The connected line renderer is a Nim port inspired by
[`guptarohit/asciigraph`](https://github.com/guptarohit/asciigraph). Other API
and visualization ideas were inspired by
[`OFThomas/drawIt`](https://gitlab.com/OFThomas/drawIt),
[`Luteva-ssh/nivot`](https://github.com/Luteva-ssh/nivot), and
[`sindresorhus/sparkly`](https://github.com/sindresorhus/sparkly). See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the required notice.

`terminal_graph` is released under the [MIT License](LICENSE).
