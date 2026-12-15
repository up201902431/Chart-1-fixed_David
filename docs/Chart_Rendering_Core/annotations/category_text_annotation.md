# CategoryTextAnnotation

## Introduction

`CategoryTextAnnotation` is a core component for annotating category-based charts (such as bar charts) in the JFreeChart library. This annotation class is designed to display arbitrary, optionally rotated and aligned, user-specified text attached to specific data points within a chart's category plot. It enables developers to add context, commentary, or highlight specific values directly within the chart visualization.

Typical use-cases include marking threshold values, identifying categories of interest, or providing inline textual explanations within the data area of a category plot.

---

## Core Concepts and Functionality

### Key Capabilities

- **Precise Attachment:** Annotates a specific category (by key) and numeric value within a `CategoryPlot`.
- **Flexible Positioning:** Uses a `CategoryAnchor` (START, MIDDLE, END) to decide where along the category the annotation is anchored.
- **Text Rendering:** Inherits text alignment, rotation, paint, and font features from its superclass ([TextAnnotation](text_annotation.md)).
- **Change Tracking:** Notifies listeners about changes to anchor or value properties, ensuring the chart view always reflects the annotation state.

### Core API Overview

- `CategoryTextAnnotation(String text, Comparable category, double value)`: Constructor for a new annotation with specified text, category, and value.
- **Category/Value handling:**  
  - `getCategory()`, `setCategory(Comparable)`: Manage which category (column key) the annotation pins to.
  - `getCategoryAnchor()`, `setCategoryAnchor(CategoryAnchor)`: Positioning within the category.
  - `getValue()`, `setValue(double)`: Y-axis (range value) the annotation aligns to.
- `draw(Graphics2D, CategoryPlot, Rectangle2D, CategoryAxis, ValueAxis, int, PlotRenderingInfo)`: Core rendering logic; translates domain/range coordinates, aligns based on plot orientation, and draws the text.

### Main Dependencies

- [TextAnnotation](text_annotation.md): Inherited text appearance and placement.
- [CategoryAnnotation](abstract_annotations.md): Identification as an annotation for category plots.
- [CategoryAxis, ValueAxis](../axes/category_axis.md, ../axes/value_axis.md): Coordinate translation and axis position reference.
- [CategoryAnchor](../axes/category_anchor_enum.md): Enum specifying anchor point within a category.
- [CategoryPlot](../plot/category_plot.md): Annotation is drawn within this plot type.
- [TextUtilities](../text.md): Used for rendering rotated/anchored text.

---

## Architecture and Component Relationships

The diagram below illustrates where `CategoryTextAnnotation` fits within the annotations subsystem and its architectural context in chart rendering:

```mermaid
flowchart TD
    subgraph Annotations
        TAnn["TextAnnotation"]
        CatAnn["CategoryAnnotation"]
        CatTxtAnn["CategoryTextAnnotation"]
    end
    subgraph CategoryPlot
        Plot["CategoryPlot"]
        CAxis["CategoryAxis"]
        VAxis["ValueAxis"]
        CAnchor["CategoryAnchor"]
    end
    subgraph Utilities
        TUtil["TextUtilities"]
    end

    CatTxtAnn --|extends| TAnn
    CatTxtAnn --|implements| CatAnn
    CatTxtAnn -- "uses" --> CAnchor
    CatTxtAnn -- "draws on" --> Plot
    CatTxtAnn -- "uses for coord." --> CAxis
    CatTxtAnn -- "uses for coord." --> VAxis
    CatTxtAnn -- "uses for text" --> TUtil
    Plot -- "contains" --> CatTxtAnn

    %% Sibling relationships
    CatAnn -- "interface for category plot annotations" --> CatTxtAnn
    Plot -- "uses" --> CAxis
    Plot -- "uses" --> VAxis
```

---

## Data and Rendering Flow

To illustrate how `CategoryTextAnnotation` interacts at runtime within the chart rendering pipeline:

```mermaid
sequenceDiagram
    participant App as Application
    participant Plot as CategoryPlot
    participant CatTxtAnn as CategoryTextAnnotation
    participant Axes as CategoryAxis/ValueAxis
    participant G2D as Graphics2D

    App->>Plot: addAnnotation(CategoryTextAnnotation)
    Plot->>CatTxtAnn: set plot, axes, data area, renderer idx, info
    Plot->>CatTxtAnn: call draw(...)
    CatTxtAnn->>Axes: get Java2D coordinates for category/value
    CatTxtAnn->>G2D: set font/paint
    CatTxtAnn->>G2D: drawRotatedString(...) (via TextUtilities)
    Note right of CatTxtAnn: Changes to anchor/value fire update events
    App->>Plot: plot refreshes on changes
```

---

## Module Structure and System Integration

- **Placement**: Part of the [annotations](../annotations.md) submodule of the Chart Rendering Core.
    - Sits alongside other annotation types such as [CategoryLineAnnotation](category_line_annotation.md), [CategoryPointerAnnotation](category_pointer_annotation.md), and base [TextAnnotation](text_annotation.md).
    - Implements [CategoryAnnotation](abstract_annotations.md) interface to ensure consistent use within [CategoryPlot](../plot/category_plot.md).
- **Lifecycle**: Typically created by application code, attached to a plot, and managed by the plot's annotation infrastructure.
- **Related Concepts**:
    - Changing any property (category, anchor, value) emits an annotation change event (see [events](../../events.md)) ensuring live updates in the chart view.
    - Relies on axis position calculation and orientation handling; see [CategoryAxis](../axes/category_axis.md) and [PlotOrientation](../plot/plot_orientation.md).

---

## Technical Notes

- **Thread safety:** Not inherently thread-safe. Modifications should be done on the event dispatch thread if used in GUI applications.
- **Serialization/Cloning:** Fully serializable and supports deep cloning (see also [PublicCloneable in util](../../util/order_and_sorting_constants.md)).
- **Equality/Hashing:** Provides stable `equals()` and `hashCode()` for reliable identity-based operations.

---

## See Also

- [TextAnnotation](text_annotation.md): Base class for all text-based annotations.
- [CategoryAnnotation](abstract_annotations.md): Interface for all category plot annotations.
- [CategoryPlot and CategoryAxis](../plot/category_plot.md), [../axes/category_axis.md): Where and how category annotations are visualized.
- [Other annotation types](../annotations.md): For additional ways to annotate category and XY plots.

---
