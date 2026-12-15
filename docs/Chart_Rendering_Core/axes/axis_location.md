# Axis Location Module

## Introduction

The **Axis Location** module (`AxisLocation`) defines how axes are positioned around a chart in JFreeChart, independently of how the plot is oriented. This capability allows chart axes to be flexibly linked to locations such as "top or left", "top or right", "bottom or left", and "bottom or right" in a way that abstracts away from the final rendering direction. This abstraction is particularly useful during plot construction and in dynamic GUI environments.

`AxisLocation` is fundamental for laying out axes in composite or orientation-agnostic plots, and for easily determining or flipping the sides on which axes appear.

## Core Functionality

The core features of the Axis Location module are as follows:

- **Axis Positions:** Four fixed positions: `TOP_OR_LEFT`, `TOP_OR_RIGHT`, `BOTTOM_OR_LEFT`, `BOTTOM_OR_RIGHT`.
- **Symmetry Support:** Ability to get the *opposite* location of any AxisLocation instance.
- **Immutability and Identity:** Singleton pattern ensures there is only one unique instance for each location.
- **Serialization Support:** Ensures correct instance restoration on deserialization.
- **Abstraction of Orientation:** Fully decouples logical axis placement from rendering orientation, simplifying layout logic elsewhere.

#### Example Usage

Axis locations are used, for example, in chart plot configuration:
```java
CategoryPlot plot = chart.getCategoryPlot();
plot.setDomainAxisLocation(AxisLocation.TOP_OR_RIGHT);
```
This flexibility is leveraged in both 2D and 3D plot layouts.

---

## Architecture and Component Relationships

The AxisLocation module is a simple but critical part of the axis subsystem. It is used directly by:
- Axis configuration components (see [`base_axis_core`](base_axis_core.md))
- Layout managers and plot classes ([examples](../plot/category_plot.md), [`CategoryAxis`](category_axis.md), etc.)

### Class Diagram

```mermaid
classDiagram
    class AxisLocation {
        - String name
        + static TOP_OR_LEFT
        + static TOP_OR_RIGHT
        + static BOTTOM_OR_LEFT
        + static BOTTOM_OR_RIGHT
        - AxisLocation(String name)
        + getOpposite(): AxisLocation
        + toString(): String
        + equals(Object obj): boolean
        + static getOpposite(AxisLocation location): AxisLocation
        - readResolve(): Object
    }
```

- Each predefined constant is a singleton instance of `AxisLocation`.
- `AxisLocation.getOpposite(AxisLocation)` allows algorithms to easily compute mirrored axis positions, greatly simplifying plot inversion or dual-axis layouts.

### Relationship to the Axes Module

AxisLocation is one of the core building blocks for the axes system. For full usage context, see the [Axes overview](../axes.md). The value of AxisLocation is mostly realized via:
- [`Axis`](base_axis_core.md) and subclasses for logical placement
- Plot layout algorithms when arranging axes relative to the chart area

---

## Data Flow and Interactions

Typical process flows involving AxisLocation:

```mermaid
sequenceDiagram
    participant Plot as "Plot (e.g. CategoryPlot)"
    participant AxisLocation
    participant Axis as "Axis"
    Plot->>AxisLocation: setDomainAxisLocation(AxisLocation.TOP_OR_LEFT)
    Plot->>Axis: assign location
    Axis->>AxisLocation: getOpposite() (when flipping or mirroring axes)
```

- A Plot assigns an AxisLocation to an Axis
- The Axis may use `getOpposite()` to position a secondary axis or to adapt when the plot orientation is changed

---

## Dependency Graph

```mermaid
flowchart TD
    AxisLocation["AxisLocation"]
    Axis["Axis"]
    Plot["Plot Components"]
    AxisLocation --> Axis
    Axis --> Plot
```

- AxisLocation is consumed by Axis and plot layout logic.
- Changing the axis locations affects how plot and axes modules interact, but AxisLocation itself has no external dependencies.

For detailed behavior of the axis and plot system, refer to:
- [Base Axis Core](base_axis_core.md)
- [Plot overview](../plot.md)

---

## How Axis Location Fits Into the Overall System

- **Chart Rendering:** Used by plotting components to determine where axes should be rendered before orientation is finalized.
- **Layout Decoupling:** Supports configurable and responsive chart layouts, especially when orientation or side-flipping logic is necessary (such as when placing secondary axes).
- **Reusability:** The fixed set of locations means most general-purpose chart layouts can be covered without custom code.

Typical consumers and collaborators include:
- Axis definition and management: [Axis](base_axis_core.md)
- Chart plot management: [CategoryPlot](../plot/category_plot.md), [XYPlot](../plot/xy_plot.md)
- Editing tools: [DefaultAxisEditor](../../chart_editors.md)

---

## Summary

The **Axis Location** module is a critical infrastructural piece in the axes subsystem of JFreeChart, enabling consistent and abstract axis placement in charts and plots. It promotes orientation-agnostic configuration and reduces logic complexity throughout the chart rendering core.

For further information about the axis system or its integration with other charting subsystems, see additional modules under [Axes](../axes.md).

