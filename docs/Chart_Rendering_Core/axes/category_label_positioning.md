# Category Label Positioning in JFreeChart

## Introduction

The Category Label Positioning module, centered around the `CategoryLabelPosition` class, defines how category axis labels are positioned, aligned, rotated, and sized within a chart. This module enables flexible, precise placement and rendering of category labels, which is essential for producing visually clear and aesthetically pleasing categorical charts such as bar charts and line charts.

## Core Functionality

At the heart of this module is the immutable `CategoryLabelPosition` class. It encapsulates the properties controlling the visual arrangement of category labels along a [`CategoryAxis`](category_axis.md):

- **Anchor Points**:  
  - `categoryAnchor`: The reference point on the category axis where a label is anchored (e.g., CENTER, TOP, BOTTOM).  
  - `labelAnchor`: The anchor point within the text block used for positioning.
- **Rotation**:  
  - `rotationAnchor`: The pivot point in the label for rotation.  
  - `angle`: The rotation angle (in radians).
- **Width Calculation**:  
  - `widthType`: Strategy for calculating label width ([see details](category_label_width_type.md)).  
  - `widthRatio`: Maximum label width as a percentage of available space.

These settings allow axis labels to be centered, rotated (for example, vertical labels), shrunk to fit compact chart layouts, and aligned with complex axes arrangements (including 3D axes).

### Key Component: CategoryLabelPosition

```mermaid
classDiagram
    class CategoryLabelPosition {
        - RectangleAnchor categoryAnchor
        - TextBlockAnchor labelAnchor
        - TextAnchor rotationAnchor
        - double angle
        - CategoryLabelWidthType widthType
        - float widthRatio

        + CategoryLabelPosition(...)
        + getCategoryAnchor()
        + getLabelAnchor()
        + getRotationAnchor()
        + getAngle()
        + getWidthType()
        + getWidthRatio()
    }
    CategoryLabelPosition ..> RectangleAnchor
    CategoryLabelPosition ..> TextBlockAnchor
    CategoryLabelPosition ..> TextAnchor
    CategoryLabelPosition ..> CategoryLabelWidthType
```

#### Construction and Immutability

To ensure reliability in rendering, every `CategoryLabelPosition` is immutable and fully initialized at construction.  
Constructors check for non-null arguments and handle a variety of use cases:

- Default positioning (`CENTER` anchor, no rotation, 95% of space)
- Custom anchors
- Custom width strategies and ratios
- Completely customized (anchors, rotation, angle, and sizing)

### How CategoryLabelPosition Works in the Chart Lifecycle

Category label positioning occurs during axis rendering, as part of the chart drawing process. The rendering engine retrieves the `CategoryLabelPosition` instance and uses its parameters to compute where and how each label is painted.

```mermaid
sequenceDiagram
    participant Chart as JFreeChart
    participant Axis as CategoryAxis
    participant Position as CategoryLabelPosition
    participant Drawer as ChartRenderer

    Chart->>Axis: render()
    Axis->>Position: getCategoryAnchor(), getAngle(), etc.
    Axis->>Drawer: paint label (using position parameters)
    Drawer-->>Axis: done
    Axis-->>Chart: axis rendered with labels
```

## Architecture and Relationships

This module is a part of the [Chart Rendering Core / Axes](../axes.md) hierarchy and works in concert with several other types:

- RectangleAnchor, TextBlockAnchor, TextAnchor (for geometric/text alignment): see [Chart_Rendering_Core/util/geometry_and_alignment_utilities.md](../util/geometry_and_alignment_utilities.md)
- CategoryLabelWidthType (for width calculations): see [category_label_width_type.md](category_label_width_type.md)
- Used by [`CategoryAxis`](category_axis.md) and [`CategoryLabelPositions`](category_label_positions.md) for overall label positioning logic

### Data Flow and Component Collaboration

```mermaid
flowchart LR
    categoryLabel["CategoryLabelPosition"]
    catAxis["CategoryAxis"]
    labelCalc["CategoryLabelWidthType"]
    geomUtils["Alignment/Geometry Utilities"]
    renderer["Category Plot Renderer"]

    renderer -->|paintLabels(...)| catAxis
    catAxis -->|getLabelPosition| categoryLabel
    categoryLabel -- "uses" --> geomUtils
    categoryLabel -- "getWidthType()" --> labelCalc
```

- The renderer delegates axis label painting to the axis.
- The axis queries the `CategoryLabelPosition`, which in turn uses geometry/alignment and width calculation utilities before rendering a label.

### Integration Points

- **Primary Consumer**: [`CategoryAxis`](category_axis.md)  
  It maintains one or more `CategoryLabelPosition` instances, typically via [`CategoryLabelPositions`](category_label_positions.md), and applies them while rendering tick labels.
- **Label Width Calculation**:  
  [CategoryLabelWidthType](category_label_width_type.md) is used to select between width computations relative to category/plot dimensions.

## How This Module Fits in the Overall System

- **User Configuration**: Chart creators select or customize category label positions by configuring axes (via the chart API or theme).
- **Immutability & Thread Safety**: Guarantees safe sharing across charts, themes, and renderers.
- **Extensibility**: New label positioning strategies can be introduced without breaking core axis logic.

### Typical Usage Workflow

```mermaid
graph TD
    Start[Start] --> SetPositions[Configure CategoryLabelPosition(s)]
    SetPositions --> AxisAttach[Attach to CategoryAxis or CategoryLabelPositions]
    AxisAttach --> RenderChart[Chart Rendering]
    RenderChart --> AxisRender[Render Category Axis]
    AxisRender --> PositionLabels[Apply CategoryLabelPosition settings (anchor, rotation, width...)]
    PositionLabels --> Done[Chart with positioned & sized axis labels]
```

## Related Modules and Documentation

- See [CategoryAxis](category_axis.md) for category axis rendering logic.
- See [CategoryLabelPositions](category_label_positions.md) for managing multiple positions (e.g., top/bottom axes).
- See [CategoryLabelWidthType](category_label_width_type.md) for width calculation strategies and behaviors.
- For underlying geometry and alignment logic: [Geometry and Alignment Utilities](../util/geometry_and_alignment_utilities.md)
- For a general overview of axes: [Chart Rendering Core / Axes](../axes.md)

---

_Category Label Positioning_ is a foundational component for all categorical plot types in JFreeChart. It ensures that, no matter the chart complexity or orientation, label clarity and legibility are preserved through customizable anchor, rotation, and sizing strategies.
