---
# CategoryPointerAnnotation

## Introduction

`CategoryPointerAnnotation` is a specialized annotation for category plots in the JFreeChart framework. It displays a textual label with an arrow pointing towards a user-defined location specified by a category and value on the chart. The arrow is rendered with customizable orientation, length, and style, allowing developers to create informative and visually precise annotations for data points or areas of interest on category charts.

This annotation is commonly used to highlight significant events or explain specific data regions in bar charts or other category-based plots.

---

## Core Functionality

- **Type:** Concrete annotation for category plots
- **Location:** `source/org/jfree/chart/annotations/CategoryPointerAnnotation.java`
- **Extends:** [`CategoryTextAnnotation`](category_text_annotation.md)  
- **Implements:** `Cloneable`, `PublicCloneable`, `Serializable`

### Key Features

- Renders an arrow and label at a specific (category, value) location.
- Arrow direction is controlled by an angle (in radians).
- Arrow and label placement is controlled by configurable radii and offsets.
- Supports full customization of line and fill style for the arrow (stroke and paint).
- Integrated with event notification so that property changes trigger chart updates.
- Serialization and deep cloning support.

### Diagram: High-level Usage in Category Plot Annotation

```mermaid
flowchart TD
    CP["CategoryPlot"]
    CA["CategoryAnnotation"]
    CPN["CategoryPointerAnnotation"]
    RenderCtx["Graphics2D"]

    CP -- uses --> CA
    CA -- extended by --> CPN
    CPN -- draw() --> RenderCtx
    CPN -- "annotates" --> CP
```

---

## API and Architectural Details

### Construction and Parameters

```java
public CategoryPointerAnnotation(String label,
                                Comparable key,
                                double value,
                                double angle)
```
- `label`: The annotation text (nullable).
- `key`: The target category (x-axis position).
- `value`: The numeric value (y-axis position).
- `angle`: Arrow direction in radians (relative to base/center).

### Customization Fields

- `angle`: Arrow direction (radians), can be changed with getter/setter.
- `tipRadius`: Distance from the anchor point to the tip of the arrow.
- `baseRadius`: Distance to start of the arrow shaft.
- `arrowLength`, `arrowWidth`: Arrowhead geometry.
- `arrowStroke`: Style of the arrow shaft (width, dash, etc.)
- `arrowPaint`: Paint for arrow (color, gradient, etc.)
- `labelOffset`: Distance from the arrow base to label anchor.

All properties (except `labelOffset`) can be changed at runtime, triggering an annotation change event for chart redrawing.

### Usage in Chart Rendering

The core rendering is performed using the `draw(...)` method. This method:

- Calculates the base and tip of the arrow based on radii, the specified angle, and the position of the annotation target.
- Draws the arrow shaft and head at the computed location.
- Places and draws the label with the given offset and anchor.
- Utilizes the plot's orientation to ensure the annotation adapts between horizontal and vertical layouts.
- All graphical operations use the `Graphics2D` API, integrated into JFreeChart's rendering pipeline.

#### Data Flow and Drawing Logic

```mermaid
sequenceDiagram
    participant Plot as CategoryPlot
    participant CPN as CategoryPointerAnnotation
    participant G2D as Graphics2D

    Plot->>CPN: draw(g2, plot, dataArea, domainAxis, rangeAxis)
    CPN->>CPN: Resolve orientation and axis locations
    CPN->>CPN: Convert (category, value) to Java2D coordinates
    CPN->>CPN: Compute arrow geometry (start, end, head)
    CPN->>G2D: Draw arrow (line and head)
    CPN->>G2D: Draw label text
```

---

## Component and System Relationships

### Inheritance and Interaction

```mermaid
flowchart TD
    A["TextAnnotation"]
    B["CategoryTextAnnotation"]
    C["CategoryPointerAnnotation"]
    D["Annotation"]
    E["CategoryAnnotation"]
    F["CategoryPlot"]

    A --> B --> C
    D --> E --> B
    E -- attach --> F
    C -- specialized annotation --> F
```

#### See also:
- [CategoryTextAnnotation](category_text_annotation.md) – for core text positioning and annotation properties.
- [CategoryLineAnnotation](category_line_annotation.md) – for line-based annotations on category plots.
- [CategoryAnnotation](abstract_annotations.md) – interface and base class for all category plot annotations.

### Dependencies

- **Axis Calculation:** Uses [`CategoryAxis`](../axes/category_axis.md) and [`ValueAxis`](../axes/value_axis.md) for translating data coordinates to Java2D space.
- **Rendering:** Utilizes AWT `Graphics2D`, `Stroke`, `Paint`.
- **Utilities:** Uses [`TextUtilities`](../text.md#textutilities) for text alignment, and utility classes (`HashUtilities`, `ObjectUtilities`) for equality, hashing, and cloning.
- **Event Handling:** Fires `AnnotationChangeEvent` for live chart updates (see [AnnotationChangeEvent and Listeners](../events.md)).

---

## Process Flow: Annotation Lifecycle

```mermaid
flowchart TD
    Init[Create CategoryPointerAnnotation]
    Set[Set/calculate arrow and label parameters]
    AddAnnot[Add annotation to CategoryPlot]
    Render["Plot rendering triggers draw()"]
    Update[User modifies annotation properties]
    Notify[AnnotationChangeEvent fires]
    Redraw[Chart redraw/refit annotation]

    Init --> Set --> AddAnnot --> Render
    Update --> Notify --> Redraw
    Notify --> Render
```

---

## Module Role in System

- **Scope:** CategoryPointerAnnotation is part of the [`annotations`](../annotations.md) module within Chart Rendering Core.
- **Purpose:** Provides an advanced annotation for adding arrows with text labels to category plots, improving chart interpretability.
- **Consumers:** Used primarily by charting applications that need to highlight, comment on, or direct user attention to specific data points in a category chart.

---

## References

- [CategoryTextAnnotation](category_text_annotation.md)
- [CategoryAnnotation](abstract_annotations.md)
- [CategoryPlot](../plot/category_plot.md)
- [CategoryAxis](../axes/category_axis.md)
- [ValueAxis](../axes/value_axis.md)
- [TextUtilities](../text.md#textutilities)
- [AnnotationChangeEvent and Listener](../events.md)

---
