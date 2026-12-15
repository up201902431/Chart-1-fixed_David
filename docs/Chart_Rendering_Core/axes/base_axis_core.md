---
# Base Axis Core

This document provides comprehensive documentation for the *Base Axis Core* module of the Chart Rendering Core, focusing on the `Axis` abstract class (`source/org/jfree/chart/axis/Axis.java`). The base axis functionality is fundamental to how charts represent and render axes, and is extended by type-specific axes throughout the charting system.

---

## Introduction

The base axis core centers around the abstract `Axis` class, which defines the essential properties, event mechanisms, and abstract drawing/layout contracts for all axes in JFreeChart. All axes—both value-based and category-based—derive from this abstraction, ensuring uniformity and extensibility across the chart library.

Key subclasses of `Axis` include [`ValueAxis`](value_axis.md) (for numerical/time axes) and [`CategoryAxis`](category_axis.md) (for category-based axes), each implementing domain-specific functionality atop the foundation established by `Axis`.

---

## Core Functionality and Responsibilities

`Axis` encapsulates the following responsibilities:

- **Visual Properties:** Axis label text, font, color, insets, angle, and visibility.
- **Axis Line:** Determines if the axis line is visible and how it should be drawn (paint/stroke).
- **Tick Labels and Marks:** Visual style and control over tick labels (visibility, font, paint, insets) and tick marks (visibility, stroke, paint, lengths for major and minor ticks).
- **Dimension Control:** Option to set a fixed dimension for layout in multi-pane/chart configurations.
- **Interaction Contracts:** Change event handling for UI and rendering logic.
- **Link to Plot:** Reference to the parent [`Plot`](../plot/plot_plot.md) and coordination via the `configure()` contract.
- **Rendering Contracts (Abstract):** 
  - `configure()`: Setup behavior specific to axis and subplot context.
  - `reserveSpace(...)`: Compute space needed for axis rendering.
  - `draw(...)`: Render the axis to a target graphics context.
  - `refreshTicks(...)`: Calculate the tick positions and labels.

---

## Architecture and Component Relationships

Below is the high-level architectural context of the base axis core in the chart rendering system:

```mermaid
flowchart TD
    Axis["Axis (abstract base)\n(this module)"]
    ValueAxis["ValueAxis\n(extends Axis)"]
    CategoryAxis["CategoryAxis\n(extends Axis)"]
    Plot["Plot"]
    PlotRenderingInfo["PlotRenderingInfo"]
    AxisChangeListener["AxisChangeListener (event)"]
    AxisEntity["AxisEntity (entity)"]

    Axis -.->|Extends| ValueAxis
    Axis -.->|Extends| CategoryAxis
    Axis -- "attached to" --> Plot
    Axis -.->|Change events| AxisChangeListener
    Axis ==> PlotRenderingInfo
    Axis ==> AxisEntity

    subgraph Related Types
      Plot
      PlotRenderingInfo
      AxisChangeListener
      AxisEntity
    end
```

**Notes:**
- The `Axis` base is extended by type-specific axis implementations.
- The parent plot manages its axes and their configuration.
- The module interacts with event and entity systems for UI/rendering integration.

---

## Data Flow: From Configuration To Rendering

The lifecycle and data flow of an `Axis` during rendering can be visualized as follows:

```mermaid
sequenceDiagram
    participant Chart as JFreeChart
    participant Plot as Plot
    participant Axis as Axis (Base)
    participant AxisSub as Axis (Sub - Value/Category)
    participant UI as Chart Panel/UI

    Chart->>Plot: Set up axes, delegate to Axis
    Plot->>Axis: setPlot(Plot)
    Axis->>Axis: configure()
    UI->>Axis: User changes property (e.g., label, visibility)
    Axis->>Axis: fireChangeEvent()
    Axis->>Plot: AxisChangeEvent
    Plot->>Chart: Chart updated

    Plot->>Axis: During rendering
    Axis->>AxisSub: reserveSpace(...)
    AxisSub->>Axis: draw(...)
    Axis->>UI: (optionally) createAndAddEntity(...)
```

---

## Main Abstract API and Events

The abstract methods implemented by all axis subclasses are:

- `void configure()`
- `AxisSpace reserveSpace(Graphics2D g2, Plot plot, Rectangle2D plotArea, RectangleEdge edge, AxisSpace space)`
- `AxisState draw(Graphics2D g2, double cursor, Rectangle2D plotArea, Rectangle2D dataArea, RectangleEdge edge, PlotRenderingInfo plotState)`
- `List refreshTicks(Graphics2D g2, AxisState state, Rectangle2D dataArea, RectangleEdge edge)`

#### Event System

`Axis` supports a listener mechanism via `AxisChangeListener`, firing `AxisChangeEvent` notifications whenever a property change occurs (see [events module](../events.md)).

#### Rendering Entities

Supports the creation of interactive axis entities (hotspots, tooltips, URLs) for applications with interactive charting needs (see [entities module](../entities.md)).

---

## Relationships to Other Modules

- **Axes module organization:** The base axis is extended by modules such as [`category_axis.md`](category_axis.md), [`number_axis.md`](number_axis.md), and [`value_axis.md`](value_axis.md). See their respective pages for details on axis type implementations.
- **Plot interaction:** See the [Plots module](../plot.md) for coordination of axes within different plot types.
- **Events and Entities:** See the [Events](../events.md) and [Entities](../entities.md) modules for details on interactive and dynamic features.

---

## Component Interaction Diagram

When a chart is rendered, the axis interacts with its parent plot and the rendering pipeline. This is captured below:

```mermaid
flowchart TD
  Plot["Plot"]
  Axis["Axis (base and subclasses)"]
  AxisSpace["AxisSpace"]
  AxisState["AxisState"]
  PlotRenderingInfo["PlotRenderingInfo"]
  Entities["EntityCollection"]

  Plot --> Axis
  Axis --> AxisSpace["reserveSpace(...)"]
  Axis --> AxisState["draw(...)"]
  Axis --> AxisState["refreshTicks(...)"]
  Axis --> Entities["createAndAddEntity(...)"]
  Axis --> PlotRenderingInfo
```

---

## Summary

The base axis core provides the foundation for all axis rendering and configuration within the JFreeChart system. It encapsulates all essential axis properties, change propagation, and rendering contracts, ensuring extensibility and system-wide consistency.

For more details on axis subclasses and rendering, see related module documents:

- [Value Axis](value_axis.md)
- [Category Axis](category_axis.md)
- [Axis Location](axis_location.md)
- [Plot](../plot/plot_plot.md)
- [Events](../events.md)
- [Entities](../entities.md)

---
