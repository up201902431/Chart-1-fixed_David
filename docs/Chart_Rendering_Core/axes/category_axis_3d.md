# CategoryAxis3D

## Introduction

The `CategoryAxis3D` module provides a 3D-effect extension of the category axis used in chart rendering, specifically for bar and line charts in a three-dimensional context. As part of the [Chart_Rendering_Core/axes.md](../axes.md) family, it enables category-oriented charts to simulate depth perception through graphical adjustments, ensuring that axes, tick marks, and labels appear correctly when a renderer applies a 3D visual effect.

This documentation describes the module's design, responsibilities, integration within chart rendering, and its interplay with dependent components, including diagrammatic summaries.

---

## Purpose and Core Functionality

- **Purpose:**  
  The class `CategoryAxis3D` extends [CategoryAxis](category_axis.md), implementing a 3D visual offset for axes, tick marks, and category label rendering.
- **Usage Context:**  
  Designed for 3D bar/line charts, as used in e.g. `BarRenderer3D` within a `CategoryPlot`.
- **Core Features:**
  - Detects if a renderer implements the `Effect3D` interface, to determine the depth offset for axis rendering.
  - Adjusts drawing of the axis line, tick marks, and labels to account for 3D offsets and orientation.
  - Provides category position calculations in Java2D space consistent with the 3D illusion.

**Key API:**
- `draw(...)` – Draws the axis with 3D adjustments.
- `getCategoryJava2DCoordinate(...)` – Computes the coordinate for a category, factoring in 3D effects.

---

## Architecture and Component Relationships

### Class Inheritance & Dependencies

```mermaid
classDiagram
    Axis <|-- CategoryAxis
    CategoryAxis <|-- CategoryAxis3D

    class CategoryAxis3D {
      +draw(...)
      +getCategoryJava2DCoordinate(...)
    }

    class CategoryAxis {
      +getCategoryStart(...)
      +getCategoryMiddle(...)
      +getCategoryEnd(...)
    }

    CategoryAxis3D ..> CategoryPlot
    CategoryAxis3D ..> CategoryAnchor
    CategoryAxis3D ..> RectangleEdge
    CategoryAxis3D ..> Effect3D
    CategoryPlot ..> CategoryItemRenderer
    CategoryItemRenderer <|.. Effect3D
```

- **CategoryAxis3D** is a subclass of [`CategoryAxis`](category_axis.md), inheriting all label layout, tick mark, and label management.
- **Effect3D** is an interface implemented by certain renderers (e.g., `BarRenderer3D`) to expose X and Y depth offsets for visual 3D effects.
- **CategoryPlot**: The axis is typically attached to a `CategoryPlot`, which coordinates its renderers, datasets, and axes.
- **CategoryItemRenderer**: The renderer determines whether the axis should adjust for a 3D effect.
- **RectangleEdge**: Determines the edge (top, bottom, left, right) where the axis is placed.
- **CategoryAnchor**: Used to align category coordinates (start, middle, end).

### Integration in Chart Rendering

```mermaid
flowchart TD
  A["JFreeChart"]
  B["CategoryPlot"]
  C["BarRenderer3D<br/>(implements Effect3D)"]
  D["CategoryAxis3D (this module)"]
  E["draw(Graphics2D, ...)"]
  F["calculate 3D offset"]
  G["adjust axis & label positions"]
  H["draw axis, tick marks, labels"]

  A --> B
  B --> C
  B --> D
  D --calls--> E
  E -->|checks for renderer Effect3D| F
  F -->|applies offset to data area| G
  G --> H

  click B "../plot/category_plot.md" "See CategoryPlot"
  click C "../../renderer_category/bar_renderers_and_painters/bar_renderer_3d.md" "See BarRenderer3D"
  click D "./category_axis_3d.md"
```

- The `CategoryPlot` coordinates rendering, attaching the axis and renderer.
- If the renderer supports `Effect3D`, `CategoryAxis3D` uses its offset values to shrink/adjust the data area, and shifts the axis/labels accordingly.
- This ensures tick marks and labels visually align with the 3D-rendered bars/lines.

---

## Data and Control Flow

### Axis Drawing with 3D Adjustment

```mermaid
sequenceDiagram
  actor User
  participant "CategoryPlot" as CP
  participant "CategoryAxis3D" as CA3D
  participant "Effect3D Renderer" as E3D

  User->>CP: chart.draw()
  CP->>CA3D: draw(g2, ...)
  CA3D->>CP: getPlot() // returns CategoryPlot
  CA3D->>CP: getRenderer()
  CP-->>CA3D: returns Renderer (possibly Effect3D)
  CA3D->>E3D: getXOffset(), getYOffset() (if Effect3D)
  E3D-->>CA3D: offset values
  CA3D->>CA3D: adjust dataArea for 3D
  CA3D->>CA3D: draw axis, tick marks, labels (adj. pos)
```

### Category Position Calculation (getCategoryJava2DCoordinate)

```mermaid
flowchart TD
    start["Input: anchor, category index,&nbsp;category count, area, edge"]
    checkfx["Check plot's renderer"]
    is3d["Is Effect3D?"]
    offset["Apply x/y offset to area"]
    catcalc["Call getCategoryStart/End/Middle (CategoryAxis, with adj. area)"]
    result["Return Java2D coordinate"]

    start --> checkfx
    checkfx --> is3d
    is3d --yes--> offset
    is3d --no--> catcalc
    offset --> catcalc
    catcalc --> result
```

---

## Module Responsibilities

- **Rendering 3D Axis:**  
  Modifies the coordinate system so that axes and tick marks visually align with 3D-rendered items, using the `Effect3D` offsets.
- **Delegation:**  
  Delegates tick and label drawing logic to `CategoryAxis`, but with adjusted areas.
- **Compatibility:**  
  Fully compatible with category plots and renderers (especially those implementing `Effect3D` like `BarRenderer3D` or similar).
- **Coordinate Calculation:**  
  Provides 3D-aware Java2D coordinate mapping for category positions (e.g. used for drawing grid lines in the correct place).

---

## Component Interactions

- **`CategoryAxis3D` ←→ `CategoryPlot`**: Axis retrieves the plot and its renderer for contextual rendering.
- **`CategoryAxis3D` ←→ `Effect3D`**: If renderer supports `Effect3D`, uses its offsets.
- **`CategoryAxis3D` ←→ `CategoryAxis`**: Inherits tick, label, and axis base calculation logic.
- **`CategoryAxis3D` ←→ `CategoryItemRenderer`**: Only applies 3D offsets if renderer supports it.

---

## Related and Referenced Modules

- [CategoryAxis](category_axis.md): 2D axis base, source of all core logic for tick and label calculation.
- [BarRenderer3D](../../renderer_category/bar_renderers_and_painters/bar_renderer_3d.md): Example of a 3D renderer that interacts with `CategoryAxis3D`.
- [CategoryPlot](../plot/category_plot.md): Plot containing this axis.
- [Base Axis Types](base_axis_core.md): Fundamental axis infrastructure.
- [RectangleEdge](../util/geometry_and_alignment_utilities.md): Describes edge location for axis and label positioning.

---

## Typical Usage Example

A typical usage context graphically:

```mermaid
graph TD;
   A["JFreeChart"] --> B["CategoryPlot"];
   B --> C["CategoryAxis3D"];
   B --> D["BarRenderer3D (Effect3D)"];
   B --> E["CategoryDataset"];
   C --calls--> D;
   click B "../plot/category_plot.md" "CategoryPlot"
   click D "../../renderer_category/bar_renderers_and_painters/bar_renderer_3d.md" "BarRenderer3D"
   click C "./category_axis_3d.md"
   click E "../../../Data_Model_and_Sources/category-dataset.md" "CategoryDataset"
```

---

## See Also

- [CategoryAxis (2D Axis base)](category_axis.md)
- [BarRenderer3D (3D Bar Renderer)](../../renderer_category/bar_renderers_and_painters/bar_renderer_3d.md)
- [CategoryPlot (Chart plot container)](../plot/category_plot.md)
- [Effect3D (3D Offset Interface)](../../core_chart/source_org_jfree_chart_3/source_org_jfree_chart_3_core_interfaces_and_chart.md)

---

*This page is part of the [Chart_Rendering_Core/axes.md](../axes.md) documentation.*
