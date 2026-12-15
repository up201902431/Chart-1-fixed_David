# StandardChartTheme Module Documentation

## Introduction

The `source_org_jfree_chart_4_theme` module is a core component of the JFreeChart rendering system, providing a default and customizable way to define and apply visual themes to charts. The primary class, `StandardChartTheme`, acts as a comprehensive implementation of the [`ChartTheme`](../source_org_jfree_chart_2.md) interface, allowing users to control fonts, paints, styling, and rendering details for all chart elements in a consistent and centralized manner.

This system enables both application-wide and chart-specific styling, encourages consistent visual design, and allows developers to implement custom themes that can be programmatically applied to any `JFreeChart` object.

---

## Core Components

- [`StandardChartTheme`](#standardcharttheme-class)
- (Implements [`ChartTheme`](../source_org_jfree_chart_2.md))

---

## Purpose and Core Functionality

`StandardChartTheme` encapsulates all visual styling attributes commonly used in charts, including:

- Font selections (for titles, labels, axes, legends, etc.)
- Paints/colors for text, backgrounds, outlines, and other components
- Renderer and grid customizations (like shadow visibility, bar/XY bar painter objects, wall and grid band paints)
- Application process for different chart components (main title, subtitles, plot types, axes, renderers, etc.)

It provides a mechanism to:

1. **Define a theme:** Set all relevant fonts, paints, visibility flags, and rendering implementations like bar and XY bar painters.
2. **Apply a theme:** Using the `apply()` method, the theme can be programmatically enforced on any `JFreeChart` instance, ensuring complete and consistent style application.
3. **Extend or customize:** New themes can be created by modifying an instance or by creating subclasses with alternative strategies (e.g., “Darkness”, “Legacy”, custom branding themes).

---

## Architecture and Component Relationships

### High-Level Architecture

```mermaid
flowchart TD
    Theme["StandardChartTheme"]
    Interface["ChartTheme"]
    Chart["JFreeChart"]
    Plot["Plot"]
    Title["Title & Subtitles"]
    Axis["Axis (Value/Category)"]
    Renderer["Renderer (Bar, XY, etc.)"]
    DrawingSupplier["DrawingSupplier"]
    Font["Font"]
    Paint["Paint/Color"]
    
    Theme -- "implements" --> Interface
    Theme -- "applies to" --> Chart
    Chart -- "contains" --> Plot
    Chart -- "contains" --> Title
    Plot -- "contains" --> Axis
    Plot -- "contains" --> Renderer
    Theme -- "wraps" --> DrawingSupplier
    Theme -- "defines" --> Paint
    Theme -- "defines" --> Font
```
*See also: [`JFreeChart`](../source_org_jfree_chart_3.md), [`Plot`](../../plot/plot_plot.md), [`Renderer`](../../renderer/core_renderer_base/abstract_renderer.md), and [`DrawingSupplier`](../../plot/drawing_supplier.md) for details.*

### Theming Process

```mermaid
sequenceDiagram
    participant Developer
    participant Theme as StandardChartTheme
    participant Chart as JFreeChart
    participant Plot
    participant Renderer
    participant Title
    participant Axis

    Developer->>Theme: set fonts, colors, painters...
    Developer->>Theme: apply(Chart)
    Theme->>Chart: setBackgroundPaint(), getTitle(), getSubtitleCount()
    Theme->>Title: setFont(), setPaint()
    Theme->>Plot: applyToPlot()
    alt Each plot type
        Theme->>Plot: setDrawingSupplier(), setPaints()
        Theme->>Axis: applyToAxis()
        Theme->>Renderer: applyToRenderer()
    end
```

---

## Theming Coverage

The theme system in this module impacts almost all aspects of chart presentation. Here’s an overview of what it controls:

- **Fonts:** Main title (extra-large), subtitle (large), regular/axis/legend (regular), small (for XY annotations)
- **Paints (Colors):** Chart/plot/legend backgrounds, outlines, grid lines, axis labels and ticks, item labels, shadows, error indicators, wall (3D), thermometer, grid bands
- **Renderer Attributes:** Bar and XY bar painters, shadow visibility, wall/error/group paints for specific renderers
- **Layout Adjustments:** Axis offsets and insets
- **Grid Bands:** Special styling for `SymbolAxis` grid bands
- **Pie-specific:** Label link style and paint, and auto-population control for section paints and outlines

#### Applying the Theme

The `apply(JFreeChart chart)` method traverses and sets all the styling details within the chart's structure, including:

- `Title` and all `Subtitle`s
- The main `Plot`, and all sub-plots (category, XY, pie, etc.)
- All associated `Axis` objects (domain and range)
- All renderers, including special handling for bar, line, statistical, and min-max renderers
- Annotations where applicable

#### Supported Plot Types

The theme supports and assigns specific attributes for:
- `PiePlot`, `MultiplePiePlot`
- `CategoryPlot`, `XYPlot`, `FastScatterPlot`
- `MeterPlot`, `ThermometerPlot`
- `SpiderWebPlot`, `PolarPlot`

---

## Data Flow and Interaction

```mermaid
flowchart TD
    subgraph "Theme Creation/Configuration"
        ThemeC["StandardChartTheme"]
    end
    subgraph "Chart Construction"
        ChartC["JFreeChart"]
    end
    subgraph "Applying Theme"
        ChartApp["JFreeChart.apply(theme)"]
    end
    ThemeC -- "Configured via setters or predefined creators" --> ChartApp
    ChartC -- "Instance to theme" --> ChartApp
    ChartApp -- "Style properties applied to:\n- Titles\n- Plot\n- Axes\n- Renderers\n- Backgrounds\n- Grid" --> ChartC
```

---

## How the Module Fits into the Overall System

The `source_org_jfree_chart_4_theme` module is the main chart theming backbone within [`Chart_Rendering_Core`](../../Chart_Rendering_Core.md), collaborating directly with:

- Chart instantiation and rendering (`JFreeChart`, [`Plot`](../../plot/plot_plot.md), [`Renderer`](../../renderer/core_renderer_base/abstract_renderer.md))
- Plot type details (pie, category, XY, etc. as described above)
- Axis and legend configuration ([see axes module](../../axes/base_axis_core.md), legend/title modules)
- Utility modules for color, font, and shape ([see util](../../util.md))
- DrawingSupplier for paint/stroke/shape sequences ([see DrawingSupplier](../../plot/drawing_supplier.md))

### Dependency Overview

- **Input**: Developer code or configuration selects and assembles a theme (built-in, e.g., “JFree”, “Darkness”, or custom/modified).
- **Output**: Chart object(s) styled to match the theme, ready for rendering or export.

---

## References

- [ChartTheme Interface](../source_org_jfree_chart_2.md)
- [JFreeChart Class](../source_org_jfree_chart_3.md)
- [Plot System](../../plot/plot_plot.md)
- [Renderers Overview](../../renderer/core_renderer_base/abstract_renderer.md)
- [DrawingSupplier](../../plot/drawing_supplier.md)
- [Axes and Axis Styling](../../axes/base_axis_core.md)
- [Legend and Title Styling](../../title/title_base.md)
- [Utilities (Paint, Font, etc.)](../../util.md)

---

## Typical Usage Example

```java
import org.jfree.chart.StandardChartTheme;
import org.jfree.chart.ChartFactory;
import org.jfree.chart.JFreeChart;

// Create a custom theme
StandardChartTheme theme = new StandardChartTheme("MyTheme");
theme.setExtraLargeFont(new Font("Verdana", Font.BOLD, 22));
theme.setChartBackgroundPaint(Color.lightGray);
// ...set other theme attributes...

// Apply theme to a chart
JFreeChart chart = ChartFactory.createPieChart(...);
theme.apply(chart);
```

---

## Extending and Customizing

- Subclass `StandardChartTheme` or use provided static creators (`createJFreeTheme()`, `createDarknessTheme()`, `createLegacyTheme()`)
- Set custom painters or paints for advanced look-and-feel (e.g., branded themes)
- Combine with other modules for interactive or dynamic theming in user-facing applications

---

## Summary Table

| Aspect                | Customizable via StandardChartTheme | See Also                       |
|-----------------------|:-----------------------------------:|-------------------------------|
| Title/Subtitle Fonts  | ✅                                 | [Title](../../title/title_base.md) |
| Axis Styling          | ✅                                 | [Axes](../../axes/base_axis_core.md) |
| Legend Styling        | ✅                                 | [Legend](../../title/legend_title.md) |
| Plot/Chart Background | ✅                                 | [Plot](../../plot/plot_plot.md) |
| Bar/XY Bar Painters   | ✅                                 | [BarRenderer](../../renderer_category/bar_renderers_and_painters/core_bar_renderers.md) |
| Pie Label Styling     | ✅                                 | [PiePlot](../../plot/pie_plot.md) |
| 3D Walls/Group Paints | ✅                                 | [BarRenderer3D](../../renderer_category/bar_renderers_and_painters/bar_renderer_3d.md) |
| Grid and Shadows      | ✅                                 | [Renderer](../../renderer/core_renderer_base/abstract_renderer.md) |

---

**For additional details on theming's application to chart renderers, axes, titles, or backgrounds, see the relevant linked module documentation.**