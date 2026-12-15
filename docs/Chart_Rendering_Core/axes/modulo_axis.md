# ModuloAxis Module Documentation

## Introduction

The `ModuloAxis` is a specialized numerical axis for charts that "wraps" values around a fixed range using modulo arithmetic. This is particularly useful for visualizing periodic or circular data, such as angles (0° to 360°), time-of-day, or any measurement that repeats after a certain interval. Unlike a conventional axis, the `ModuloAxis` can display a range where the numerical start is greater than the end, visually wrapping around the axis control, and handling the drawing, scaling, and mapping of values accordingly.

> **Source code:**  
> [source/org/jfree/chart/axis/ModuloAxis.java](../../source/org/jfree/chart/axis/ModuloAxis.java)

**Core Class Documented:**  
- ModuloAxis

---

## Core Functionality and Concepts

### Purpose & Problem Addressed

- **Wrap-Around Visualization**: Allows charting of data where values should be displayed within a repeated or circular range (e.g., 0-360°), mapping all values into a fixed interval.
- **Split Display Range**: Supports cases where the displayed range does not start at the fixed range lower bound, and can wrap past the fixed range upper bound back to the lower bound visually.

### Key Features

- Accepts a `fixedRange` (e.g., `[0, 360]`) where all values are projected via modulo into this interval.
- Provides control over display start and end, allowing wrap-around/subset visualization.
- Standard Java2D value translation methods overridden to handle split/wrap logic, as well as resize and pan operations.
- Integrates into the overall chart axis model with display, event, and scaling behaviors similar to other axes.

---

## Architecture and Component Relationships

### Inheritance and Dependency View

```mermaid
flowchart TD
  A[Axis<br/>(base axis)] --> B[ValueAxis]
  B --> C[NumberAxis]
  C --> D[ModuloAxis]
  D -- depends on --> E[Range]
  D -- uses --> F[RectangleEdge]
  D -- notifies --> G[AxisChangeEvent]
```

- **Axis**: Base class for all axes. Provides events, labels, ticks, etc. ([see base axis docs](base_axis_core.md))
- **ValueAxis**: Adds numeric/continuous axis handling.
- **NumberAxis**: Standard implementation of a quantitative axis (see [number_axis.md](number_axis.md)).
- **ModuloAxis**: Extends `NumberAxis`, overrides certain mapping and range logic.
- **Range**: Used for defining bounds of both the axis and the fixed modulo interval.
- **RectangleEdge**: Helps determine axis orientation (top/bottom/left/right).
- **AxisChangeEvent**: Used to notify listeners about changes to the axis configuration.

### Data Flow: Value Mapping and Display

```mermaid
flowchart LR
  subgraph DataInput
    I[Data Value]
  end

  I -->|modulo mapping| M[ModuloAxis::mapValueToFixedRange()]
  M -->|mapped to [fixedRange]| N[display range (displayStart, displayEnd)]

  N -.->|display range controls| O[ModuloAxis::valueToJava2D()]
  O -->|forwards| P[NumberAxis/Axis rendering pipeline]

  N -->|auto scaling| Q[ModuloAxis::autoAdjustRange()]
```

### Component Interaction Sequence

**Value Mapping During Rendering:**
```mermaid
sequenceDiagram
  participant Chart as Chart/Plot
  participant ModuloAxis
  participant Range
  participant RectangleEdge

  Chart->>ModuloAxis: setDisplayRange(start, end)
  ModuloAxis->>ModuloAxis: mapValueToFixedRange(start)
  ModuloAxis->>ModuloAxis: mapValueToFixedRange(end)
  ModuloAxis->>ModuloAxis: setRange(mappedStart, mappedEnd)
  ModuloAxis->>Chart: notifyListeners(AxisChangeEvent)
  Chart->>ModuloAxis: valueToJava2D(value, area, edge)
  ModuloAxis->>ModuloAxis: mapValueToFixedRange(value)
  ModuloAxis->>ModuloAxis: trans/transStart/transEnd(...)
  ModuloAxis-->>Chart: mapped Java2D coord
```

---

## Main API: Class Overview

### ModuloAxis

- **Constructor**:  
  `ModuloAxis(String label, Range fixedRange)`  
  - `label`: Label for the axis
  - `fixedRange`: The immutable range (e.g., [0,360]) for modulo projection

- **Key Methods:**
  - `getDisplayStart()/getDisplayEnd()`: Returns current visual range.
  - `setDisplayRange(start, end)`: Sets the visual window, mapped to the fixed range.
  - `autoAdjustRange()`: Forces axis to use the fixed range.
  - `valueToJava2D(value, Rectangle2D area, RectangleEdge edge)`: Maps a logical/modulo value to display position (supports split ranges/wrap-around).
  - `java2DToValue(java2DValue, area, edge)`: (Partially implemented for wrap-around).
  - `resizeRange(percent[, anchorValue])`: Resize visual window in display space.
  - `lengthToJava2D(length, area, edge)`: Converts a data length interval to Java2D length corresponding to display scale.

- **Supporting Internal Features:**
  - **Modulo Mapping**: All data-to-axis mapping goes through `mapValueToFixedRange()`, projecting values to within the fixed interval.
  - **Display Region Splitting**: Handles non-standard ranges where the window crosses the range boundary.

- **Change Management**:  
  All configuration or range updates notify listeners via `AxisChangeEvent`.

---

## How ModuloAxis Fits in the Overall Chart System

### Usage Context

- Used as an X or Y axis by chart plot implementations where data is circular/repeats.
- Integrated in layouts, tick generation, and event notification just like `NumberAxis` or `ValueAxis`.
- Supports rendering (drawing, scaling, zooming, and panning) with the same hooks as other axes.

### Extension & Customization

- Extends `NumberAxis`, so inherits tick labeling, formatting, scale/zoom, etc.
- Works with all plots (`XYPlot`, etc.) that support a generic `ValueAxis`.

### Integration with Other Modules

- **Rendering**: The axis integrates with the core rendering pipeline ([core_chart.md](../../core_chart.md), [axes.md](../axes.md)).
- **Events**: Notifies change listeners via [AxisChangeEvent](../events.md).
- **Data Handling**: Uses the [Range](../../../Data_Model_and_Sources/data-core/core_range.md) data structure for bounds.
- **Edge/Orientation**: Uses [RectangleEdge](../util/geometry_and_alignment_utilities.md) for graphical edge decisions.

---

## Process Flow Diagram: Display Update

```mermaid
flowchart TD
  A["User sets or pans display range"] --> B["ModuloAxis.setDisplayRange()"]
  B --> C["mapValueToFixedRange for start/end"]
  C --> D["Update axis 'range', notify listeners"]
  D --> E["Chart triggers redraw with new range"]
  E --> F["During rendering: valueToJava2D(dataValue,...)"]
  F --> G["Mapped value in visual range, possibly split"]
  G --> H["Axis drawn correctly with wrap/split"]
```

---

## References

- [Base axis core classes and axis architecture](base_axis_core.md)
- [NumberAxis: Standard number axis from which ModuloAxis inherits](number_axis.md)
- [Range structure: for axis and modulo intervals](../../../Data_Model_and_Sources/data-core/core_range.md)
- [Axis events and change notifications](../events.md)
- [RectangleEdge: Edge/orientation utilities](../util/geometry_and_alignment_utilities.md)

---

## See Also

- [CyclicNumberAxis](cyclic_number_axis.md): Alternate axis for cyclical data.
- [ValueAxis](value_axis.md): Parent class documentation for basic value axis behavior.
- [Plot modules](../../plot.md) for integration in various chart types.
- [Chart_Rendering_Core.md](../../Chart_Rendering_Core.md) for an overview of the overall rendering core.

---

*This documentation is part of the Chart Rendering Core system. For related axis types and the broader axis model, refer to the [axes module page](../axes.md).*

