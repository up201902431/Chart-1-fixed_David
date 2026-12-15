# Category Label Positions (CategoryLabelPositions)
This document provides comprehensive developer-oriented documentation for the `CategoryLabelPositions` class (and related concepts), as found in the **Chart_Rendering_Core/axes** module of JFreeChart.

---

## Overview

**Category Label Positions** (via the `CategoryLabelPositions` class) encapsulate the strategies and configuration for positioning category axis labels in chart plots. They define how labels are placed—depending on axis location (top, bottom, left, right)—including details such as anchoring, rotation, and maximum width. This enables customizable, clear, and attractive rendering for axis tick labels in category plots such as bar charts and line charts.

- **Core Class**: `CategoryLabelPositions`
- **Closely Related Classes**: 
  - [`CategoryLabelPosition`](category_label_positioning.md) (label geometry details)
  - [`CategoryAxis`](category_axis.md) (renders axes and uses label positions)
  - [`RectangleAnchor`, `TextBlockAnchor`, `TextAnchor`](../util/geometry_and_alignment_utilities.md)
  - [`CategoryLabelWidthType`](category_label_width_type.md)

---

## Core Functionality

- **Immutability**: Every `CategoryLabelPositions` instance is immutable; new configurations are created via static factories or by "replace" methods.
- **Positioning for All Edges**: Each instance holds a `CategoryLabelPosition` for every possible axis location: _top_, _bottom_, _left_, _right_.
- **Common Layouts** (provided statically):
  - `STANDARD`: horizontal, bottom/top/left/right anchoring.
  - `UP_90`, `DOWN_90`: label rotated 90° for vertical space efficiency.
  - `UP_45`, `DOWN_45`: 45° label rotations.
  - Custom rotations via `createUpRotationLabelPositions(angle)` and `createDownRotationLabelPositions(angle)`.

---

### Example: Using with `CategoryAxis`

When rendering a category plot, the axis fetches the relevant `CategoryLabelPosition` from its current `CategoryLabelPositions` (see [`CategoryAxis`](category_axis.md)).  
For example, labels at the bottom use `getLabelPosition(RectangleEdge.BOTTOM)`.

---

## Key Classes and Relationships

#### `CategoryLabelPositions`
- Holds label position policies for all four axis locations.
- Provides static “presets” and utilities to replace any one of the four positioning configurations.

#### `CategoryLabelPosition`
- Details a single location’s label placement: anchors, rotation, maximum width, and type ([details here](category_label_positioning.md)).
- Uses anchors/enums from [`RectangleAnchor`](../util/geometry_and_alignment_utilities.md), [`TextBlockAnchor`](../util/geometry_and_alignment_utilities.md), [`TextAnchor`](../util/geometry_and_alignment_utilities.md).
- Specifies width as either proportion of category width or axis range via [`CategoryLabelWidthType`](category_label_width_type.md).

#### `CategoryAxis`
- Consumes a `CategoryLabelPositions` instance to determine how and where to render category tick labels ([details here](category_axis.md)).

#### Supporting Enums
- **Anchoring**: [`RectangleAnchor`, `TextBlockAnchor`, `TextAnchor`](../util/geometry_and_alignment_utilities.md)
- **WidthType**: [`CategoryLabelWidthType`](category_label_width_type.md)—proportion of category or of entire axis range.

---

## Architecture and System Fit

### High-Level Layout

```mermaid
flowchart TD
  CLP["CategoryLabelPositions"]
  CLPZ["CategoryLabelPosition"]
  CA["CategoryAxis"]
  RECTANCHOR["RectangleAnchor / <br>TextBlockAnchor / <br>TextAnchor"]
  WIDTHTYPE["CategoryLabelWidthType"]

  CA -- "uses" --> CLP
  CLP -- "holds for each axis edge" --> CLPZ
  CLPZ -- "uses" --> RECTANCHOR
  CLPZ -- "uses" --> WIDTHTYPE
```
- *CategoryAxis* owns a *CategoryLabelPositions*, which provides a *CategoryLabelPosition* per axis edge.
- *CategoryLabelPosition* defines anchors/rotations/width.

---

### Data & Process Flow

```mermaid
sequenceDiagram
  participant User as User/Developer
  participant Axis as CategoryAxis
  participant LabelPolicy as CategoryLabelPositions
  participant LabelPos as CategoryLabelPosition

  User->>Axis: Set CategoryLabelPositions (preset or custom)
  Axis->>LabelPolicy: getLabelPosition(edge)
  LabelPolicy->>LabelPos: return CategoryLabelPosition for edge
  Axis->>LabelPos: Query anchors, angle, width type/ratio
  Axis->>Axis: Render label block at (computed anchor/angle/width)
```

---

## Key API Outline

### Preset Instances
```java
// Common preset layouts
CategoryLabelPositions.STANDARD
CategoryLabelPositions.UP_90
CategoryLabelPositions.DOWN_90
CategoryLabelPositions.UP_45
CategoryLabelPositions.DOWN_45
```

### Static Factory Methods
```java
CategoryLabelPositions.createUpRotationLabelPositions(angleRadians)
CategoryLabelPositions.createDownRotationLabelPositions(angleRadians)
```

### Component Replacement
```java
CategoryLabelPositions.replaceTopPosition(base, newTop)
CategoryLabelPositions.replaceBottomPosition(base, newBottom)
CategoryLabelPositions.replaceLeftPosition(base, newLeft)
CategoryLabelPositions.replaceRightPosition(base, newRight)
```

### Querying for a Position
```java
CategoryLabelPosition pos = positions.getLabelPosition(RectangleEdge.BOTTOM);
```

### Example: Custom Position Policy
```java
CategoryLabelPositions customPolicy =
    new CategoryLabelPositions(
        new CategoryLabelPosition(...),  // TOP
        new CategoryLabelPosition(...),  // BOTTOM
        new CategoryLabelPosition(...),  // LEFT
        new CategoryLabelPosition(...)   // RIGHT
    );
axis.setCategoryLabelPositions(customPolicy);
```
(Replace `...` with appropriate anchor/angle/width type—see [CategoryLabelPosition](category_label_positioning.md))

---

## Component Interactions

- **Rendering**: `CategoryAxis` queries its `CategoryLabelPositions` to determine layout for each tick label.
- **Anchor choices**: Affect where each text block is positioned relative to tick and axis.
- **Rotation**: Enables readable labels for dense or angled layouts.

---

## Dependencies & Extensibility

- Anchoring and alignment use shared enums/utilities ([geometry and alignment utilities](../util/geometry_and_alignment_utilities.md)).
- Label positioning logic collaborates with axis layout, label generation ([see `CategoryAxis`](category_axis.md) and [label positioning](category_label_positioning.md)).
- Custom positions or advanced layouts can be implemented via the factory methods, or by subclassing.

---

## Related Documentation

- [Category Axis core](category_axis.md)
- [Label positioning details](category_label_positioning.md)
- [CategoryLabelWidthType explanation](category_label_width_type.md)
- [Geometry & anchor utilities](../util/geometry_and_alignment_utilities.md)
- [Base Axis core](base_axis_core.md)

---

## Summary

The `CategoryLabelPositions` class is fundamental to JFreeChart's flexible and robust axis label rendering. By externalizing label placement strategy, it allows clear, customizable, and context-sensitive axis labeling—crucial for effective and attractive chart visualizations.

For details on applying or customizing label positions in your chart, see [Category Axis core](category_axis.md).

---
