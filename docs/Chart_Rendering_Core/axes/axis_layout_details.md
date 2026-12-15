# Axis Layout Details (`AxisSpace`)

## Introduction

The **axis layout details** module, represented by the `AxisSpace` class, is responsible for managing the amount of space required around a chart's plot area to accommodate axes. In charts, axes (like domain and range axes) often require space for ticks, labels, and titles. Proper calculation and management of this reserved space are crucial to ensure the visual correctness and consistency of the rendered charts.

`AxisSpace` is a utility class in the chart rendering pipeline, encapsulating the margins needed at each edge (top, bottom, left, right) for axis-related components. It is used by chart plots to reserve, expand, or shrink areas as needed during rendering.

## Core Functionality

- Tracks space (in Java2D units) for all four sides of a chart plot: top, bottom, left, and right.
- Provides methods to get, set, and augment these space values.
- Supports expanding and shrinking rectangles by the reserved axis space.
- Can ensure that the reserved space is at least as large as that required by another `AxisSpace` instance.
- Used throughout chart layout (especially in plot and axis rendering) to determine drawable regions.

## Application within the Chart System

`AxisSpace` is used anytime the rendering pipeline needs to:
- Determine the available region for plotting data, after allocating room for axes (`shrink`).
- Compute where axes, axis labels, and ticks will appear.
- Guarantee that space requirements for all axes (including those managed by dynamic plots with multiple axes) are met by comparing or combining `AxisSpace` objects.
- Translate between plot area and full chart area when rendering.

## Dependencies and Relationships

- **RectangleEdge**: Used to identify which edge (top, bottom, left, right) to operate on. See [geometry and alignment utilities](../util/geometry_and_alignment_utilities.md).
- **PublicCloneable**: Supports deep cloning for use in chart duplication or parallel rendering scenarios ([order and sorting constants](../util/order_and_sorting_constants.md)).
- **Rectangle2D** (from AWT): Used for area calculations.
- Integrated into various chart plots and axes, helping bridge the gap between plot size computations and axis rendering logic.

## Architecture Diagram

```mermaid
flowchart TD
    Chart["Chart"]
    Plot["Plot"]
    AxisSpace["AxisSpace"]
    Axis["Axis"]
    RectangleEdge["RectangleEdge"]
    Rectangle2D["Rectangle2D"]
    
    Chart --> Plot
    Plot --> Axis
    Plot --> AxisSpace
    Axis --> AxisSpace
    AxisSpace --> RectangleEdge
    AxisSpace --> Rectangle2D
```

## Data Flow and Interactions

### Reserving and Calculating Space

```mermaid
sequenceDiagram
    participant Plot
    participant Axis
    participant AxisSpace
    participant Area as Rectangle2D
    
    Plot->>Axis: Query required axis space
    Axis->>AxisSpace: setTop/setBottom/setLeft/setRight
    Plot->>AxisSpace: shrink(area, result)
    AxisSpace->>Area: returns shrunken Rectangle2D
    Plot->>Axis: Draw using shrunken Area
```

### Combining Space Requirements

```mermaid
sequenceDiagram
    participant AxisSpace1 as AxisSpace (current)
    participant AxisSpace2 as AxisSpace (other)
    
    AxisSpace1->>AxisSpace2: ensureAtLeast(AxisSpace2)
    Note right of AxisSpace1: AxisSpace1 grows to match each side in AxisSpace2
```

## Major API Surface

- `getTop()/getBottom()/getLeft()/getRight()`: Access current space settings.
- `setTop()/setBottom()/setLeft()/setRight()`: Configure space values.
- `add(space, edge)`: Increase space at a specific edge.
- `ensureAtLeast(space)` and `ensureAtLeast(double, edge)`: Guarantee minimum space.
- `shrink(area, result)`: Returns a rectangle reduced by axis space (for plotting).
- `expand(area, result)`: Returns a rectangle enlarged by the axis space (for full chart).
- `reserved(area, edge)`: Returns the portion of an area reserved at a given edge.
- `clone()`: Supports object duplication.
- `equals()` and `hashCode()`: For object comparison and collections.

## Component Role in Visualization Pipeline

`AxisSpace` is a foundational data structure in the chart rendering process, used by:
- All concrete plot and axis implementations (see [Axes Module](../axes.md)), including `Axis`, `CategoryAxis`, `ValueAxis`, and the various chart plot types.
- Rendering logic in `Plot` to allocate and manage drawable surfaces.

For more about axis rendering state and collections, please refer to:
- [Axis Rendering State](axis_rendering_state.md)
- [Base Axis Core](base_axis_core.md)

## Process Flow

### Plot Area Calculation

```mermaid
flowchart TB
    Start["Start layout"]
    ComputeReq["Compute Space for Each Axis"]
    EnsureMin["Combine AxisSpace, ensureAtLeast for all axes"]
    AreaRect["Original Rectangle2D for Plot"]
    Shrink["AxisSpace.shrink(AreaRect)"]
    Render["Render Plot using shrunken area"]

    Start --> ComputeReq --> EnsureMin --> AreaRect --> Shrink --> Render
```

## See Also

- [Axes Overview](../axes.md)
- [Base Axis Core](base_axis_core.md)
- [Geometry and Alignment Utilities (RectangleEdge)](../util/geometry_and_alignment_utilities.md)
- [Axis Rendering State](axis_rendering_state.md)

---

*Last updated: 2024-06*
