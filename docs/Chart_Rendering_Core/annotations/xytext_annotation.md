# XYTextAnnotation Module Documentation

The `XYTextAnnotation` module provides the capability to add styled text annotations to XY (numeric domain and range) charts, allowing precise control over their appearance and placement within the chart's data area. As part of the overall annotations framework, it integrates with the chart and plot architecture to enable event-driven updates, serialization, and rich graphical features.

---

## Introduction

The `XYTextAnnotation` class is a specialized type of annotation that can be positioned at specific (x, y) data coordinates in an [`XYPlot`](../plot/xy_plot.md). It supports comprehensive configuration, including:

- Text content and styling (font, color)
- Positioning by data space coordinates
- Text alignment and rotation
- Optional background and outline rendering
- Event-driven updates for dynamic chart interaction

Its main application is to label data points, highlight significant events, or provide context directly within a two-dimensional XY plot.

---

## Architectural Overview

At the heart of the annotation framework is the `Annotation` interface, with increasingly specialized classes culminating in `XYTextAnnotation`:

```mermaid
classDiagram
    AbstractAnnotation <|-- AbstractXYAnnotation
    AbstractXYAnnotation <|-- XYTextAnnotation
    XYTextAnnotation : +String text
    XYTextAnnotation : +Font font
    XYTextAnnotation : +Paint paint
    XYTextAnnotation : +double x
    XYTextAnnotation : +double y
    XYTextAnnotation : +TextAnchor textAnchor
    XYTextAnnotation : +TextAnchor rotationAnchor
    XYTextAnnotation : +double rotationAngle
    XYTextAnnotation : +Paint backgroundPaint
    XYTextAnnotation : +boolean outlineVisible
    XYTextAnnotation : +Paint outlinePaint
    XYTextAnnotation : +Stroke outlineStroke
    XYTextAnnotation : +draw(...)
```

**Relationship to other modules:**
- Inherits annotation base logic from [`AbstractXYAnnotation`](abstract_xy_annotation.md) for XY-plot-specific logic and tooltip support.
- Integrates as an `XYAnnotation` within an `XYPlot`, which orchestrates when and how annotations are drawn [see XYPlot in `../plot/xy_plot.md`].
- Utilizes text layout utilities ([`TextUtilities`](../text.md)) and alignment enumerations ([`TextAnchor`](../text.md)) for graphical accuracy.
- Uses utility classes for cloning, serialization, and painting ([`PublicCloneable`, `SerialUtilities`, `PaintUtilities`]).

---

## Core Functionality

### 1. Annotation Configuration

- **Content**: `setText(String)`, `getText()`
- **Position**: `setX(double)`, `setY(double)`
- **Styling**: `setFont(Font)`, `setPaint(Paint)`
- **Alignment**: `setTextAnchor(TextAnchor)`
- **Rotation**: `setRotationAngle(double)`, `setRotationAnchor(TextAnchor)`
- **Background and Outline**: `setBackgroundPaint(Paint)`, `setOutlineVisible(boolean)`, `setOutlinePaint(Paint)`, `setOutlineStroke(Stroke)`

#### Example Use in a Chart

```java
XYTextAnnotation ann = new XYTextAnnotation("Peak", 5.0, 20.0);
ann.setFont(new Font("Serif", Font.BOLD, 12));
ann.setPaint(Color.RED);
ann.setTextAnchor(TextAnchor.CENTER_LEFT);
ann.setRotationAngle(Math.PI / 4);
```

Add the annotation to a plot:

```java
xyPlot.addAnnotation(ann);
```

### 2. Rendering Mechanism

The core draw method renders the annotation within the display context of an `XYPlot` by:

- Translating (x,y) data coordinates into Java2D space using the plot and axes orientation.
- Calculating text bounds, anchor, and rotation using [`TextUtilities`](../text.md).
- Drawing background and outline (if specified).
- Rendering the text at the computed position and angle.
- Registering chart entities for interactivity (tooltip, URL) if needed.

#### Rendering Flow

```mermaid
sequenceDiagram
    participant Chart as JFreeChart
    participant Plot as XYPlot
    participant Annotation as XYTextAnnotation
    participant G2D as Graphics2D
    Chart->>Plot: draw()
    Plot->>Annotation: draw(g2, plot, dataArea, xAxis, yAxis, ...)
    Annotation->>G2D: Set font, paint
    Annotation->>TextUtilities: calculateRotatedStringBounds(...)
    Note right of Annotation: Draw background (if set)
    Note right of Annotation: Draw rotated string
    Note right of Annotation: Draw outline (if visible)
    Annotation->>Plot: addEntity(...) [if toolTip or URL]
```

### 3. Event and State Handling

- All property setters that affect rendering call `fireAnnotationChanged()`, triggering plot/renderer to update the chart automatically.
- Implements `Cloneable` and [`PublicCloneable`](../util/utility_and_helper_classes.md) for safe copying.
- Implements `Serializable` with custom logic using [`SerialUtilities`](../util/utility_and_helper_classes.md) for robust persistence of transient graphical properties.

### 4. Data Flow and Integration

```mermaid
flowchart TD
    A["XYPlot"] -- addAnnotation --> B["XYTextAnnotation"]
    B -- draw(g2,...) --> C["Graphics2D"]
    B -- text layout via --> D["TextUtilities/TextAnchor"]
    B -- update events --> A
    B -- paint helpers --> E["PaintUtilities/HashUtilities"]
    A -- coordinate transforms --> F["Axes (domain/range)"]
    subgraph "Annotation Framework"
        B
    end
    subgraph "XY Plot System"
        A
        F
    end
```

### 5. Dependencies and Extensibility

- **Extends:** [`AbstractXYAnnotation`](abstract_xy_annotation.md) for common XY annotation logic and entity registration (enabling tooltips and URLs).
- **Used by:** XY-oriented charting modules ([`XYPlot`](../plot/xy_plot.md)), custom chart panels, and third-party chart interaction handlers.
- **Utilities:** [`TextUtilities`](../text.md) (text bounds, rotation), [`TextAnchor`](../text.md) (anchor enumeration), [`RectangleEdge`](../util/geometry_and_alignment_utilities.md), [`PaintUtilities`](../util/paint_and_shape_utilities.md), [`HashUtilities`](../util/utility_and_helper_classes.md), [`SerialUtilities`](../util/utility_and_helper_classes.md).

---

## How XYTextAnnotation Fits In

- **As part of [the annotations module](../annotations.md):**
  - Provides one of several specialized annotations (e.g., lines, shapes, images, other text) for XY plots.
  - Inherits event and property notification, tooltip/URL capabilities, from the broader annotation hierarchy.

- **Within chart rendering:**
  - The plot (see [`XYPlot`](../plot/xy_plot.md)) manages an annotation list and invokes drawing for each registered annotation at render time.
  - Drawing is coordinated in the chart's paint cycle, aligning annotation objects with live chart data and axes.

- **Extensible in custom annotation subclasses**—`XYTextAnnotation` can serve as a base for further specialized text annotations.

---

## References

- [Base annotation framework](abstract_xy_annotation.md)
- [XYPlot integration and axis system](../plot/xy_plot.md)
- [Text layout tools: TextAnchor and TextUtilities](../text.md)
- [Annotation module overview](../annotations.md)
- [Painting and serialization utilities](../util/paint_and_shape_utilities.md), [Utility and helper classes](../util/utility_and_helper_classes.md)

---

## Process Flow

The process through which a text annotation is added and rendered in an XY chart:

```mermaid
flowchart TD
    U["User code"] -- creates --> A["XYTextAnnotation"]
    U -- configures --> A
    U -- plot.addAnnotation() --> P["XYPlot"]
    P -- in draw() --> A
    A -- computes position, layout --> T["TextUtilities"]
    A -- draws text, background, outline --> G["Graphics2D"]
    A -- triggers --> E["AnnotationChangeEvent"]
    E -- notifies --> P
    P -- triggers repaint/update --> Chart
```

---

## See Also

- [AbstractXYAnnotation](abstract_xy_annotation.md) for shared XY annotation APIs and tooltip/URL support.
- [Text handling and alignment (TextAnchor, TextUtilities)](../text.md)

---

**Note:** For more details on chart construction, axis systems, rendering cycles, and painting/serialization helpers, refer to the respective module pages linked above.

---

**Module path:** `Chart_Rendering_Core/annotations/xytext_annotation.md`