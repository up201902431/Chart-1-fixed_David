# LogAxis Module Documentation

## Introduction

The `LogAxis` module provides an axis implementation for rendering numerical axes with a logarithmic scale in JFreeChart. Logarithmic axes are essential for displaying data that covers several orders of magnitude, enabling data visualization for scenarios where values grow exponentially or span a wide range. This module is a concrete implementation of the axis framework and is part of the broader set of axis classes under the [axes](../axes.md) module within Chart Rendering Core.

---

## Core Functionality

**Key class:** `LogAxis` (`source/org/jfree/chart/axis/LogAxis.java`)

### What does LogAxis do?

- Represents a numerical axis where data values are rendered according to their logarithm for a specified base (default base 10).
- Provides all the features expected of a chart axis (label, range, ticks, margins, panning, zooming), but all computations (spacing, conversion, labels) are carried out in logarithmic space.
- Configurable for tick units, base, number formatting, and smallest allowed value.
  
### Key Features

- **Base and Scaling**: Supports arbitrary logarithm base (>1), defaulting to 10.
- **Tick Unit Management**: Major and minor ticks support, with automatic (or manual) tick sizing and label formatting.
- **Auto-adjusting Range**: Dynamically adapts the display range to match underlying data, always respecting a configurable minimum value.
- **Number Formatting**: Standard or custom formatting via `LogFormat` and related number formatters.
- **Integration with Chart/Plot**: Designed for use in value-based plots, with conversion helpers for integrating with Java2D graphics and edge/corner detection.

---

## LogAxis in the System Architecture

```mermaid
flowchart TD
    subgraph Chart_Rendering_Core
      AXES["axes/"]
      AXIS["Axis"]
      VALUE_AX["ValueAxis"]
      LOGAX["LogAxis"]

      AXES --> AXIS
      AXIS --> VALUE_AX
      VALUE_AX --> LOGAX

      LOGAX -.-> TICKUNIT["NumberTickUnit"]
      LOGAX -.-> TICKTYPESRC["TickUnitSource"]
      LOGAX -.-> TICKUNITS["TickUnits"]
      LOGAX -.-> NUMTICK["NumberTick"]
      LOGAX -.-> TICKTYPE["TickType"]
      LOGAX -.-> LOGFMT["LogFormat"]
      LOGAX -.-> RECTEDGE["RectangleEdge"]
      LOGAX -.-> RECTINSETS["RectangleInsets"]
      LOGAX -.-> RANGE["Range"]
      LOGAX -.-> AXCHG["AxisChangeEvent"]
    end
```

### Component and Dependency Overview

| **Dependency**      | **Purpose**                                    | **Documentation**                  |
|---------------------|------------------------------------------------|------------------------------------|
| `ValueAxis`         | Inherited core axis features (range, margin, auto-scale, tick units, inversion, etc.) | [value_axis.md](value_axis.md) |
| `NumberTickUnit`    | Represents units for tick marks on the axis, including size and minor tick information | [number_tick_unit.md](number_tick_unit.md) |
| `TickUnitSource` & `TickUnits` | Holds collections of standard tick units and provides appropriate sizing | [tick_units.md](tick_units.md) |
| `NumberTick`        | Individual tick marks (major/minor) with label and visual anchoring | [number_tick_unit.md](number_tick_unit.md) |
| `TickType`          | Defines tick types (MAJOR/MINOR)               | [tick.md](tick.md)                 |
| `LogFormat`         | Specialized formatter for logarithmic numbers   | [formatting_and_parsing_utilities.md](../../util/formatting_and_parsing_utilities.md) |
| `RectangleEdge`     | Defines chart edge locations (top/bottom/left/right) | [geometry_and_alignment_utilities.md](../../util/geometry_and_alignment_utilities.md) |
| `RectangleInsets`   | Handles insets/margins for axis layout         | [geometry_and_alignment_utilities.md](../../util/geometry_and_alignment_utilities.md) |
| `Range`             | Data range utility                             | [core_range.md](../../../Data_Model_and_Sources/data-core/core_range.md) |
| `AxisChangeEvent`   | Notifies listeners when axis parameters change | [events.md](../../events.md)       |

---

## Component Relationships and Data Flow

### LogAxis Class Structure

```mermaid
classDiagram
    class LogAxis {
        - double base
        - double baseLog
        - double smallestValue
        - NumberTickUnit tickUnit
        - NumberFormat numberFormatOverride
        + getBase()
        + setBase(double)
        + getSmallestValue()
        + setSmallestValue(double)
        + getTickUnit()
        + setTickUnit(NumberTickUnit)
        + getNumberFormatOverride()
        + setNumberFormatOverride(NumberFormat)
        + calculateLog(double)
        + calculateValue(double)
        + valueToJava2D(double,...)
        + java2DToValue(double,...)
        + autoAdjustRange()
        + refreshTicks(...)
        + selectAutoTickUnit(...)
        + createTickLabel(double)
        ...
    }
    LogAxis --|> ValueAxis
    LogAxis o-- NumberTickUnit
    LogAxis o-- NumberFormat
    LogAxis ..> TickType
    LogAxis ..> NumberTick
    LogAxis ..> TickUnitSource
    LogAxis ..> LogFormat
    LogAxis ..> RectangleEdge
    LogAxis ..> RectangleInsets
    LogAxis ..> Range
    LogAxis ..> AxisChangeEvent
```

**Inheritance:**  
- Directly extends [`ValueAxis`](value_axis.md), inheriting all range/tick/auto behaviors.
- Indirectly extends [`Axis`](base_axis_core.md).

**Aggregates/Uses:**  
- Tick and unit selection/management via `NumberTickUnit`, collection via `TickUnitSource`/`TickUnits`.
- Formatting via `NumberFormat` (can be overridden) and `LogFormat` for exponent notation.
- Layout/margin via `RectangleInsets` and `RectangleEdge`.
- Communicates state changes using `AxisChangeEvent`.

---

### LogAxis: Rendering and Logic Flow

```mermaid
sequenceDiagram
    participant Plot
    participant LogAxis
    participant Java2D
    participant Listener

    Plot->>LogAxis: set as axis, configure()
    LogAxis->>LogAxis: autoAdjustRange()
    LogAxis->>ValueAxisPlot: getDataRange(this)
    ValueAxisPlot-->>LogAxis: Range (min/max)
    LogAxis->>LogAxis: setRange(...), margins, notifyListeners
    Plot->>Java2D: render chart
    Java2D->>LogAxis: draw(..., dataArea, edge)
    LogAxis->>LogAxis: refreshTicks(..., edge)
    LogAxis->>LogAxis: selectAutoTickUnit (if enabled)
    LogAxis->>Java2D: drawTickMarksAndLabels(...)
    LogAxis->>Java2D: drawLabel(...)
    LogAxis->>Listener: notifyListeners(AxisChangeEvent)
```

**Main Workflows:**
- **Auto Range Finding**: On configure or when data changes, `autoAdjustRange()` gets invoked, querying the associated plot for current data bounds and ensuring valid display limits on a logarithmic scale.
- **Tick/Label Refresh**: When the graphics system draws or updates the axis, `refreshTicks(...)` computes where and how ticks (major/minor) are placed and labeled, considering logarithmic placement.
- **Unit Selection**: Through `selectAutoTickUnit`, the axis may switch tick steps automatically so tick labels are clear and non-overlapping.
- **Rendering**: `draw()` coordinates all marking, labeling, and layout with Java2D.
- **Change Propagation**: Calls to setters cause `AxisChangeEvent` notifications for downstream chart re-rendering.

---

## Module API Usage Patterns

#### Example: Creating and Configuring a LogAxis

```java
// Create a base-10 logarithmic axis labeled "Y (log scale)"
LogAxis logAxis = new LogAxis("Y (log scale)");
logAxis.setBase(10.0); // Optionally set another base (must be > 1)
logAxis.setRange(0.1, 1000.0); // Set the min/max values for display
logAxis.setNumberFormatOverride(new LogFormat()); // Log-style exponent notation
```

---

## When to Use

- Required when your dataset covers multiple orders of magnitude.
- Useful in scientific, financial, and engineering plots where “log-log” or “semi-log” scaling improves visualization.
- To avoid misleading visual trends when exponential growth is expected.

---

## How LogAxis Fits into the Broader Chart System

- LogAxis can be used as either an X or Y axis in value-based plots, such as those handled by [`XYPlot`](../../plot/xy_plot.md).
- It integrates seamlessly with tick units, tick labeling, formatters, and axis event systems.
- The axis depends on standard chart area/edge layout conventions and is compatible with all chart and plot types that use `ValueAxis` variants.
- Events triggered by LogAxis (e.g., range changes) propagate up to listeners, ensuring the chart display always reflects the current configuration and data.

---

## Further References

- [ValueAxis](value_axis.md): Base class with inherited behaviors and settings.
- [Tick and Unit Handling](tick_unit.md), [Tick Units Collections](tick_units.md): For details on how axes compute and display tick marks.
- [Formatting and Parsing Utilities](../../util/formatting_and_parsing_utilities.md): Includes information about `LogFormat`.
- [Plot Orientation and Usage](../../plot/xy_plot.md), [Range Utilities](../../../Data_Model_and_Sources/data-core/core_range.md)
- [Axis Events](../../events.md): To understand how changes propagate.

---

## Summary Process and Interaction Flow

```mermaid
flowchart TD
    subgraph "Chart Rendering Pipeline"
      A["Chart/Plot"]
      AX["LogAxis"]
      TICK["Tick Units & Ticks"]
      DRAW["Java2D Graphics"]
      EV["Change Listeners"]

      A --> AX
      AX -- "configure/autoAdjustRange" --> AX
      AX -- "select tick units" --> TICK
      AX -- "convert/log transform" --> DRAW
      AX -- "render ticks/labels" --> DRAW
      AX -- "on config change" --> EV
    end
```

---

This documentation provides an in-depth understanding of the `LogAxis` module, its integration with chart rendering, and its relationships with other axis and rendering components. For more information about axes in general, see the [axes module documentation](../axes.md).
