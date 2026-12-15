# Chart Factory and Color Utilities

This module (`source_org_jfree_chart_factory_and_color`) contains the foundational utilities for chart color definitions and chart construction in JFreeChart:
- **ChartColor** (`ChartColor.java`): Centralizes and extends colors for use throughout the charting library.
- **ChartFactory** (`ChartFactory.java`): Provides static utilities for creating a broad range of standard charts with flexible configuration and default styling.

> **Related:** This module works in conjunction with [chart panels, rendering, and dataset sources](../../../../Data_Model_and_Sources/data-core.md) to build full-featured charting solutions. See its parent [core chart module overview](../source_org_jfree_chart.md) for context, or [JFreeChart class details](../source_org_jfree_chart_3.md) for chart instance structure.

---

## Module Architecture

This module defines two tightly integrated, yet independent utilities:

```mermaid
flowchart TD
  A["ChartColor (Color extensions)"] -- "Used for palette generation" --> B["ChartFactory (Standard Chart Creation)"]
  B -- "Creates" --> C["JFreeChart Instances"]
  B -- "Configures" --> D["Plots, Axes, Renderers, Themes"]
  C -- "Displays in" --> E["ChartPanel, ChartFrame, etc"]
```

### Component Overview

| Class        | Purpose                                                                                        |
|--------------|------------------------------------------------------------------------------------------------|
| `ChartColor` | Defines a suite of static color constants and utilities for consistent palette management.     |
| `ChartFactory` | Central entry point for creating all standard chart types, applying themes and defaults.     |

---

## ChartColor: Color Management and Palettes

`ChartColor` extends the standard Java `Color` class and defines a rich palette of statically-accessible color constants. These cover a gradient of shades (very dark, dark, light, very light) for primary colors (red, yellow, green, cyan, blue, magenta). This palette ensures visual distinction and consistency across all chart types.

It also provides a utility method:
- **`ChartColor.createDefaultPaintArray()`**: Returns an array of `Paint` objects representing the default sequence of colors for chart series and items.

```mermaid
flowchart LR
  subgraph ColorConstants
    A1[VERY_DARK_RED] --extends--> A2[DARK_RED] --extends--> A3[LIGHT_RED] --extends--> A4[VERY_LIGHT_RED]
    B1[VERY_DARK_YELLOW] --> B2[DARK_YELLOW] --> B3[LIGHT_YELLOW] --> B4[VERY_LIGHT_YELLOW]
    C1[VERY_DARK_GREEN] --> C2[DARK_GREEN] --> C3[LIGHT_GREEN] --> C4[VERY_LIGHT_GREEN]
    D1[VERY_DARK_CYAN] --> D2[DARK_CYAN] --> D3[LIGHT_CYAN] --> D4[VERY_LIGHT_CYAN]
    E1[VERY_DARK_BLUE] --> E2[DARK_BLUE] --> E3[LIGHT_BLUE] --> E4[VERY_LIGHT_BLUE]
    F1[VERY_DARK_MAGENTA] --> F2[DARK_MAGENTA] --> F3[LIGHT_MAGENTA] --> F4[VERY_LIGHT_MAGENTA]
  end
  G["createDefaultPaintArray()"] --uses--> ColorConstants
```

---

## ChartFactory: Standardized Chart Creation

`ChartFactory` is the central utility class in JFreeChart for instantiating and configuring a wide variety of standard chart types, including:
- Pie, Ring, Multiple Pie (2D and 3D)
- Bar, Stacked Bar, Line, Area, Gantt, Waterfall (2D and 3D)
- XY/Scatter, Bubble, Histogram, Candlestick, High-Low
- Polar, Wafer Map, Box-and-Whisker, Wind, etc.

All methods are static, returning a fully-configured `JFreeChart` object. Most methods accept key parameters:
- Chart title
- Category/Value axis labels
- Legend inclusion flag
- Datasets (from the [Data Model modules](../../../../Data_Model_and_Sources/data-core.md))
- Optionally: locale, subtitles, configuration flags

It manages the current visual theme, automatically applying it to all new chart instances:
- `getChartTheme()` / `setChartTheme()` for global style
- Transparent handling of legacy and contemporary theme types

### Example Chart Creation Flow

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant Factory as ChartFactory
  participant Chart as JFreeChart
  participant Theme as ChartTheme
  participant UI as ChartPanel/ChartFrame
  Dev->>Factory: createBarChart(title, xLabel, yLabel, dataset, legend)
  Factory->>Chart: new JFreeChart(...)
  Factory->>Theme: apply(chart)
  Chart->>UI: shown in a ChartPanel, ChartFrame, etc.
```

**Supported Output:**
- All standard charts (see [core chart module](../source_org_jfree_chart.md) for plot/component details)
- Consistent themes and painting (including `ChartColor` palettes)

### Example: Changing and Using the Theme
```java
ChartFactory.setChartTheme(new StandardChartTheme("DarkTheme"));
JFreeChart chart = ChartFactory.createLineChart("Example", "X", "Y", dataset, true);
```

---

## Interactions and Dependencies

- `ChartFactory` relies on:
    - Chart plot and renderer classes (see [related modules](../source_org_jfree_chart.md), [renderer](../../renderer.md), [plot](../../plot.md))
    - Axes and Dataset definitions ([axes](../../axes.md), [data](../../../../Data_Model_and_Sources/data-core.md))
    - Utilizes `ChartColor` palette for item coloring (via default paint arrays and renderers)
    - Applies `ChartTheme`, which may use or override color/palette sources

- `ChartColor` is independent but widely used by chart components for standard colors, and its palettes are incorporated into default chart series coloring.

---

## Module Fit in System

This module serves as the universal entry point for chart creation in JFreeChart:
- Simplifies complex chart configuration to single-line instantiation
- Unifies color standards and palette availability for all downstream chart rendering
- Enables consistent theming and painter selection system-wide

See also:
- [Core Chart Overview](../source_org_jfree_chart.md)
- [Rendering and Theme Mechanisms](../source_org_jfree_chart_4.md)
- [Chart Panel Integration](../source_org_jfree_chart_2.md)
- [Dataset Definitions](../../../../Data_Model_and_Sources/data-core.md)

---

