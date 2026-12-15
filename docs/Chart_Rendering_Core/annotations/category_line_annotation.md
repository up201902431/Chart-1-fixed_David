# CategoryLineAnnotation

## Introduction

The `CategoryLineAnnotation` module defines a line annotation for category-based plots in JFreeChart. It allows developers to add custom-styled lines connecting two points defined by category/value pairs onto a `CategoryPlot`, enhancing the expressiveness and interactivity of charts. This can be used for highlighting trends, marking thresholds, or any scenario where visual cues between data points are beneficial.

---

## Core Functionality

The main class provided by this module is:

- **CategoryLineAnnotation**  
  Represents an annotation comprised of a straight line between two (category, value) pairs on a `CategoryPlot`. It is customizable in terms of color (paint) and stroke (line style), and integrates with the event system for updates and interactivity.

### Main Responsibilities

- Store and manage the two endpoints of the annotation (category and value for each).
- Store styling information (paint and stroke).
- Render the annotation on a `CategoryPlot` via the `draw()` method.
- Notify listeners of changes for responsive update and serialization.
- Support equality and hash code calculations, and provide cloneable/serializable capabilities.

---

## Architecture and Component Relationships

The `CategoryLineAnnotation` is located within the [`annotations`](../annotations.md) package and extends and interacts with several components within the chart rendering core:

### Inheritance and Interface Implementation

- **Inherits:** [`AbstractAnnotation`](abstract_annotations.md)
  - Provides basic mechanisms for event notification, cloning, and serialization for annotation types.
- **Implements:**  
  - [`CategoryAnnotation`](abstract_annotations.md)
    - Declares the `draw()` method for rendering annotations on category plots.
  - `Cloneable`, [`PublicCloneable`](../../util/object_collections.md), `Serializable`
- **Aggregates:**  
  - `Paint` (for color), `Stroke` (for line style)

### Interacting Components

- **CategoryPlot** ([see details](../../plot/category_plot.md))
  - The plot area to which the annotation is added; manages domain (category) and range (value) axes and organizes rendering.
- **CategoryAxis** ([see details](../../axes/category_axis.md))
  - Used to convert the category index to Java2D coordinates.
- **ValueAxis**
  - Used to map value to coordinate for the second dimension.
- **CategoryDataset** ([see details](../../../Data_Model_and_Sources/category-dataset.md))
  - Provides the category keys for index lookup and value mapping.
- **PlotOrientation** ([see details](../../plot/plot_orientation.md))
  - Determines whether axes should be interpreted horizontally or vertically.
- **PlotRenderingInfo**
  - Optional rendering context info passed during drawing.

### Data/Rendering Flow

The following UML-style component diagram illustrates the main relationships:

```mermaid
flowchart TD
  PLA["CategoryLineAnnotation"]
  AA["AbstractAnnotation"]
  CA["CategoryAnnotation"]
  CP["CategoryPlot"]
  CAxis["CategoryAxis"]
  VAxis["ValueAxis"]
  CD["CategoryDataset"]
  PO["PlotOrientation"]

  PLA -- "extends" --> AA
  PLA -- "implements" --> CA
  PLA -- "Rendered on" --> CP
  CP -- "uses" --> CD
  CP -- "uses" --> CAxis
  CP -- "uses" --> VAxis
  PLA -.draw()-.-> CAxis
  PLA -.draw()-.-> VAxis
  PLA -.draw()-.-> CD
  CP -- "has" --> PO
```

---

## Data Flow & Annotation Rendering

The rendering process involves mapping the specified categories and values to their respective 2D coordinates and drawing the line with the specified style. The noteworthy steps are:

1. Convert each category key to its column index via `CategoryDataset`.
2. Obtain x/y coordinates from `CategoryAxis` and `ValueAxis`, considering plot orientation.
3. Set graphics context paint and stroke.
4. Draw the line between calculated coordinates on the plot's data area.

**Render Process Sequence:**

```mermaid
sequenceDiagram
  participant UserCode
  participant CP as CategoryPlot
  participant CLA as CategoryLineAnnotation
  participant CAxis as CategoryAxis
  participant VAxis as ValueAxis
  participant G2D as Graphics2D
  participant CD as CategoryDataset

  UserCode->>CP: addAnnotation(CategoryLineAnnotation)
  CP->>CLA: draw(g2, plot, dataArea, domainAxis, rangeAxis, ...)
  CLA->>CD: getColumnIndex(category1/category2)
  CLA->>CAxis: getCategoryJava2DCoordinate(catIndex, ...)
  CLA->>VAxis: valueToJava2D(value1/value2, ...)
  CLA->>G2D: setPaint and setStroke
  CLA->>G2D: drawLine(x1, y1, x2, y2)
```

---

## Serialization, Cloning, and Update Mechanisms

- **Serialization:**  
  Custom handling ensures that transient fields like Paint and Stroke are correctly persisted/restored (using [`SerialUtilities`](../../util/utility_and_helper_classes.md)).
- **Cloning:**  
  Deep copy through `clone()` for use in duplicating annotations.
- **Change Notification:**  
  Utilizes the `fireAnnotationChanged()` (from `AbstractAnnotation`) to ensure the UI and listeners are up-to-date with property changes.

---

## Usage within a System

This annotation is intended to be added to any `CategoryPlot` (such as those for bar charts, line charts with categorial axes, etc.) for drawing reference lines between discrete category points. It is part of the annotation system ([see annotation overview](../annotations.md)) and complements other annotation types (e.g., text or pointer annotations).

**Typical usage:**
```java
CategoryLineAnnotation annotation =
    new CategoryLineAnnotation(
        "Q1", 120.0,
        "Q4", 144.0,
        Color.RED, new BasicStroke(2.0f));
categoryPlot.addAnnotation(annotation);
```

---

## Related Modules

- [CategoryPlot](../../plot/category_plot.md): The main context for category-based chart rendering.
- [CategoryTextAnnotation, CategoryPointerAnnotation](category_text_annotation.md), (category_pointer_annotation.md): Other annotation types for category plots.
- [AbstractAnnotation, CategoryAnnotation](abstract_annotations.md): Annotation framework and contract.
- [CategoryAxis, ValueAxis](../../axes/category_axis.md), (../../axes/value_axis.md): Axis utilities.
- [Data Models - CategoryDataset](../../../Data_Model_and_Sources/category-dataset.md)

---

## Summary: How This Module Fits in the System

`CategoryLineAnnotation` is a concrete annotation plug-in for category charts in the JFreeChart rendering architecture. It extends the event-driven, serializable, and pluggable annotation system, supporting enhanced charting use-cases with customizable line references. As such, it is a building block for domain-specific chart overlays, supporting both developers and end-users in communicating insights on category-based plots.

---

## Further Reading

- [JFreeChart Annotations Overview](../annotations.md)
- [CategoryPlot Documentation](../../plot/category_plot.md)
- [Base Annotation Contracts](abstract_annotations.md)

