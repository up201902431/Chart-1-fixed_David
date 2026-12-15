# LogarithmicAxis Module Documentation

## Introduction

The `LogarithmicAxis` module implements a numerical axis in the JFreeChart framework that presents values on a logarithmic scale rather than a linear one. This is critical in data visualization for handling datasets that span several orders of magnitude, enabling clear representation and comparison of both small and large values on the same chart. 

Logarithmic axes are commonly used in scientific, technical, and financial charts—such as frequency plots, pH measurements, and stock price charts—where proportional scaling of the axis (rather than equal steps) reveals the relationships and patterns in the data more effectively.

This module is primarily represented by the [`LogarithmicAxis`](#logarithmicaxis-class) class, which extends the base [`NumberAxis`](../axes/number_axis.md) functionality to support log-scale transformations, tick generation, data value conversion, and range management specific to logarithmic axes.

---

## Core Functionality

### LogarithmicAxis Class

`LogarithmicAxis` extends [`NumberAxis`](../axes/number_axis.md) to represent axes with logarithmic scaling. It provides the following core features:

- **Logarithmic Scaling**: Maps data values onto a logarithmic axis, supporting both positive and (optionally) negative values.
- **Customizable Tick Labeling**: Supports standard labels, scientific "1eN"-style labels, and "10^N"-style labels.
- **Flexible Range Handling**: Offers robust control over axis range adjustment, including options for strict data enforcement, auto-ranging to next log step, and margin handling.
- **Java2D Value Conversion**: Provides mapping between data values and pixel coordinates with log transformations.
- **Tick Calculation**: Generates log-distributed major and minor ticks, label formatting, and dynamic range safety for display.

#### Key Flags/Properties

- `allowNegativesFlag`: Whether negative values are allowed.
- `strictValuesFlag`: Whether non-positive values (≤0) should throw an error (unless negatives are allowed).
- `expTickLabelsFlag`: Use "1eN" scientific tick labels.
- `log10TickLabelsFlag`: Use "10^N" tick labels.
- `autoRangeNextLogFlag`: Whether the axis range always snaps to exact log steps.
- `smallLogFlag`: Optimization for dealing with very small positive ranges.

#### Usage Scenarios

- When representing data values that span several orders of magnitude.
- For charts where proportional visualization (rather than absolute difference) is meaningful.
- When scientific or engineering notation is preferred for axis labels.

---

## Architectural Overview and Component Relationships

The `LogarithmicAxis` class is deeply integrated into the JFreeChart axis and plotting ecosystem. The high-level architecture is illustrated below:

```mermaid
flowchart TD
  Axis["Axis (base class)"]
  NumberAxis["NumberAxis (linear and base for quantitative axes)"]
  LogarithmicAxis["LogarithmicAxis"]
  ValueAxisPlot["ValueAxisPlot (interface)"]
  Plot["Plot (container/manager of axes)"]
  Range["Range (numeric interval utility)"]
  RectangleEdge["RectangleEdge (layout utility)"]
  NumberTick["NumberTick / Tick (labels)"]
  TextAnchor["TextAnchor (label alignment)"]

  Axis --> NumberAxis
  NumberAxis --> LogarithmicAxis
  Plot --> ValueAxisPlot
  Plot -->|Uses| Axis
  LogarithmicAxis -.-> Plot
  LogarithmicAxis --> Range
  LogarithmicAxis --> RectangleEdge
  LogarithmicAxis --> NumberTick
  NumberTick --> Tick
  LogarithmicAxis --> TextAnchor
```

### Component Interactions

- **Plot Integration**: The axis is registered to a [`Plot`](../plot/plot_plot.md) (usually an XY or Category plot), which is responsible for layout, rendering, and accessing data via a [`ValueAxisPlot`](../plot/plot_plot.md) interface.
- **Range Management**: All axis bounds and windowing are managed using the [`Range`](../../../Data_Model_and_Sources/data-core/core_range.md) class.
- **Tick Generation**: Ticks (both labels and marks) are represented using [`NumberTick`](../axes/number_tick_unit.md) and [`Tick`](../axes/tick.md), and their positions/appearances are calculated and formatted by the axis.
- **Label Positioning**: For placing tick labels and adapting to vertical/horizontal presentations, the axis uses the [`TextAnchor`](../text.md) and [`RectangleEdge`](../util/geometry_and_alignment_utilities.md) utilities.

#### Related Modules

- For general axis configuration and rendering: see [base_axis_core.md](base_axis_core.md)
- For information on tick unit calculation and overrides: see [number_axis.md](number_axis.md), [tick_unit.md](tick_unit.md)
- For plot interaction with axes: see [plot_plot.md](../plot/plot_plot.md), [value_axis.md](value_axis.md)

---

## Data Flow and Process Description

### Axis Setup and Data Mapping

1. **Initialization**: The axis is created with a label, and default flags for label formatting, range handling, and data validation.
2. **Axis Range Determination**: When the axis is added to a plot and configured, it queries the associated [`ValueAxisPlot`](../plot/plot_plot.md) for the data range.
3. **Auto-Adjustment**: `autoAdjustRange()` is invoked to fit the axis range to data, respecting the logarithmic scaling constraints and flag settings.
   - Margins are optionally applied to bounds using log-space calculations.
   - If `autoRangeNextLogFlag` is enabled, bounds are adjusted to the next adjacent power-of-ten.
   - Strict mode enforces positive-only ranges unless negative values are enabled.
4. **Coordinate Conversion**: As the plot renders:
   - Data values are mapped to screen coordinates in Java2D space (`valueToJava2D()`), using logarithmic transformations.
   - Conversely, screen locations are mapped back to data values (`java2DToValue()`).

```mermaid
flowchart TD
  Start["Plot requests axis update"] -->|Query data range| RangeCheck["ValueAxisPlot.getDataRange(LogarithmicAxis)"]
  RangeCheck --> AutoRange["LogarithmicAxis.autoAdjustRange()"]
  AutoRange -->|Apply log constraints| ApplyMargin["Adjust bounds, apply log10 if needed"]
  ApplyMargin -->|Set range| RangeSet["axis.setRange()"]
  RangeSet -->|On render| ValueMap["valueToJava2D() / java2DToValue()"]
  ValueMap --> End
```

---

### Tick and Label Generation

- When rendering, the axis dynamically builds a list of tick marks and labels, based on the visible range, log step size, and labeling flags.
- For each major log step (and optionally for smaller intervals), tick values are calculated, formatted, and labeled using the selected style ("1eN", "10^N", or numeric).

```mermaid
flowchart TD
  RangeSet -.->|Calls| BuildTicks["refreshTicksHorizontal/Vertical()"]
  BuildTicks -->|loop per order-of-magnitude| FormatLabel["makeTickLabel()"]
  FormatLabel -->|determine| TickLabel["1eN / 10^N / numeric"]
  TickLabel -->|compose| NumberTick
  NumberTick -->|add to| TickList["tick list"]
```

---

## Integration in the Overall System

`LogarithmicAxis` is a drop-in replacement for numerical axes in any JFreeChart plot supporting value axes:

- Used in most [`XYPlot`](../plot/xy_plot.md) or [`CombinedDomainXYPlot`](../plot/combined_domain_xy_plot.md) charts.
- Can be selected via the `ChartFactory` (see [core_chart](../../core_chart.md)) or directly instantiated/configured in application code.
- Works with data from various sources structured as [XYDatasets](../../../Data_Model_and_Sources/xy-dataset.md), [CategoryDatasets](../../../Data_Model_and_Sources/category-dataset.md), etc.
- Fully compatible with interactive features (zoom, pan) and automatic updating.

For tick labeling and number formatting, `LogarithmicAxis` leverages core classes described in [text.md](../text.md) and [util/formatting_and_parsing_utilities.md](../util/formatting_and_parsing_utilities.md).

---

## Extended Reading

- For base axis API and system design: [base_axis_core.md](base_axis_core.md)
- For linear axis functionality: [number_axis.md](number_axis.md)
- For how plots and axes interact: [plot_plot.md](../plot/plot_plot.md)
- For default coordinate system and rendering concepts: [core_chart.md](../../core_chart.md)

---

## Summary Table: Logarithmic Axis Features

| Feature                      | Description |
|------------------------------|-------------|
| Logarithmic value mapping    | Axis values mapped logarithmically with special handling for small/large/zero values. |
| Negative value control       | Supports negative/zero handling for specific use cases. |
| Scientific/Engineering labels| "1eN" and "10^N" tick label styles selectable. |
| Auto-fitting and bounds      | Options for strict bounds and next-log alignment. |
| Built-in plot integration    | Compatible with all value-based JFreeChart plots. |
| Custom tick formatting       | Leverages number formatting overrides and tick unit infrastructure. |

---

## Example System Integration Diagram

```mermaid
sequenceDiagram
    participant App as Application
    participant Chart as JFreeChart
    participant Plot as XYPlot
    participant Axis as LogarithmicAxis
    participant Data as XYDataset

    App->>Chart: create XYPlot with LogarithmicAxis
    Chart->>Plot: set LogarithmicAxis as range / domain axis
    Plot->>Axis: configure() and autoAdjustRange()
    Axis->>Plot: ValueAxisPlot.getDataRange(Axis)
    Plot->>Data: get min/max data
    Data-->>Plot: returns Range
    Plot-->>Axis: returns Range
    Axis->>Plot: valueToJava2D(), ticks, labels
    Plot->>Chart: render all components
```

---

This documentation provides a comprehensive reference for developers maintaining or extending the `LogarithmicAxis` module within JFreeChart or similar systems. For details on inherited functionality and numerical axis customization, consult the linked resources for related modules.
