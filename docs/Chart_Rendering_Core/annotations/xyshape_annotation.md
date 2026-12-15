# XYShapeAnnotation
**Module:** `Chart_Rendering_Core/annotations/xyshape_annotation.md`

---

## Introduction

The `XYShapeAnnotation` class provides a mechanism for adding arbitrary shapes as annotations to XY plots in JFreeChart. By allowing geometric shapes (e.g., rectangles, ellipses, polygons) to be rendered at specific coordinates in data space, it enables enhanced visualization capabilities such as highlighting regions, marking specific points, or overlaying custom indicators on a chart. Shapes are rendered with customizable outlines and fills and can be made interactive with tooltips and hyperlinks.

---

## Core Functionality

`XYShapeAnnotation` enables:

- **Annotation with Arbitrary Shapes**: Place any Java2D `Shape` on an [`XYPlot`](../plot/xy_plot.md), with coordinates mapped from data to plot space.
- **Customizable Rendering**:
  - Outline drawing: Specify `Stroke` and `Paint` for the shape's outline.
  - Shape filling: Optionally fill the shape with a given `Paint`.
- **Interactivity**:
  - Tooltips and HTML image map hyperlinks are supported via properties on the annotation.
- **Serialization and Cloning**: Supports Java serialization and deep cloning, integrating with chart persistence mechanisms.
- **Orientation-aware Placement**: Handles both vertical and horizontal plot orientations.
- **Equality and Hashing**: Implements `equals` and `hashCode` for robust use in collections or persistence.

---

## Class Structure and Key Methods

```mermaid
classDiagram
    class AbstractAnnotation
    class XYAnnotation {
        <<interface>>
    }
    class AbstractXYAnnotation {
        - String toolTipText
        - String url
        + getToolTipText()
        + setToolTipText(String)
        + getURL()
        + setURL(String)
        + addEntity()
        + equals(Object)
        + hashCode()
    }
    class XYShapeAnnotation {
        - Shape shape
        - Stroke stroke
        - Paint outlinePaint
        - Paint fillPaint
        + draw(Graphics2D, XYPlot, Rectangle2D, ValueAxis, ValueAxis, int, PlotRenderingInfo)
        + equals(Object)
        + hashCode()
        + clone()
        - writeObject(ObjectOutputStream)
        - readObject(ObjectInputStream)
    }
    AbstractAnnotation <|-- AbstractXYAnnotation
    XYAnnotation <|.. AbstractXYAnnotation
    AbstractXYAnnotation <|-- XYShapeAnnotation
```

---

### Dependencies and Component Relationships

#### Inheritance and Interactions

- **Superclass:** `XYShapeAnnotation` extends [`AbstractXYAnnotation`](abstract_xy_annotation.md) and (through it) [`AbstractAnnotation`](abstract_annotations.md). These superclasses manage common annotation properties (e.g., tooltips, URLs) and utility methods (such as `addEntity` for interactivity).
- **Interfaces:** Implements `Cloneable`, `PublicCloneable` (see [utility interfaces](../util/order_and_sorting_constants.md)), and `Serializable` for object copying and persistence.
- **Rendering Dependencies:**
  - Uses Java2D's `Graphics2D`, `Shape`, `Stroke`, `Paint`, and AffineTransform for all graphical operations.
  - Requires references to:
    - [`XYPlot`](../plot/xy_plot.md): Plot to annotate.
    - [`ValueAxis`](../axes/value_axis.md): Axes for coordinate transformations.
    - [`PlotRenderingInfo`](../plot/plot_rendering_info.md): For hit testing and interactive feedback.

#### Coordinate Mapping and Transformation

- Converts shape coordinates (in data space) into view coordinates for accurate rendering on plots, considering the orientation and axis scaling of the chart.
- Handles both horizontal and vertical chart configurations.

#### Serialization and Utilities

- Employs `SerialUtilities` and `HashUtilities` ([see utility documentation](../util/utility_and_helper_classes.md)) for serializing graphics objects and calculating hash codes respectively.

#### Tooltips and URLs

- Interactive features (tooltips, links) rely on inherited mechanisms (see [`AbstractXYAnnotation`](abstract_xy_annotation.md)).

---

## Data Flow and Process Sequence

### Shape Annotation Rendering Process

```mermaid
sequenceDiagram
    participant Client
    participant ChartPanel
    participant XYPlot
    participant XYShapeAnnotation
    participant Graphics2D

    Client->>ChartPanel: triggers repaint()
    ChartPanel->>XYPlot: draw(...)
    XYPlot->>XYShapeAnnotation: draw(g2, plot, dataArea, domainAxis, rangeAxis, ...)
    XYShapeAnnotation->>Graphics2D: setPaint(fillPaint) (if present)
    XYShapeAnnotation->>Graphics2D: fill(transformedShape) (if fillPaint present)
    XYShapeAnnotation->>Graphics2D: setPaint(outlinePaint) (if present)
    XYShapeAnnotation->>Graphics2D: setStroke(stroke) (if present)
    XYShapeAnnotation->>Graphics2D: draw(transformedShape)
    XYShapeAnnotation->>XYShapeAnnotation: addEntity(...) (for tooltips/URL)
```

---

## Architecture Overview and Module Placement

### Position in Chart Rendering System

```mermaid
flowchart TD
    A["XYPlot"] -- "uses" --> B["XYShapeAnnotation"]
    B -- "has" --> C["Shape, Stroke, Paint"]
    B -- "interacts" --> D["PlotRenderingInfo"]
    B -- "converts coordinates using" --> E["ValueAxis"]
    A -- "inherits from" --> F["Plot"]
```

### Related Annotation Types

Within the `annotations` module, this class is closely related to:

- [`AbstractXYAnnotation`](abstract_xy_annotation.md): Base logic (tooltips, event hooks).
- [`XYBoxAnnotation`](xybox_annotation.md), [`XYPolygonAnnotation`](xypolygon_annotation.md), [`XYLineAnnotation`](xyline_annotation.md): Specialized geometric annotation types.

See the [annotations module documentation](../annotations.md) for a comprehensive list and guidance on when to use each annotation type.

---

## Usage Context

- **Primary Usage:** Add custom shapes to XY-area charts for highlighting, selection, or enhanced visualization.
- **Typical Consumers:** Chart configuration code, user-interactive chart editors, dynamic data annotation modules.

**Example:**
```java
XYShapeAnnotation annot = new XYShapeAnnotation(
    new Rectangle2D.Double(x, y, w, h),     // shape in data space
    new BasicStroke(2.0f),                  // outline stroke
    Color.RED,                              // outline color
    new Color(255, 0, 0, 64));              // fill color with alpha

plot.addAnnotation(annot);
```
See [JFreeChart plotting APIs](../plot/xy_plot.md) for more on adding annotations.

---

## References

- [AbstractXYAnnotation](abstract_xy_annotation.md) — base annotation class with interactivity support.
- [XYAnnotation](abstract_annotations.md) — annotation interfaces and hierarchy.
- [ShapeUtilities, PaintUtilities, SerialUtilities, HashUtilities](../util/paint_and_shape_utilities.md), [utility and helper classes](../util/utility_and_helper_classes.md) — serialization and utility support.
- [XYBoxAnnotation](xybox_annotation.md), [XYPolygonAnnotation](xypolygon_annotation.md), [XYLineAnnotation](xyline_annotation.md) — other XY annotation types.

---

## See Also

- [Chart_Rendering_Core/annotations.md](../annotations.md) for overview and guidance on annotation features.
- [Chart_Rendering_Core/plot/xy_plot.md](../plot/xy_plot.md) for usage details in XY plots.
- [Chart_Rendering_Core/util/paint_and_shape_utilities.md](../util/paint_and_shape_utilities.md) for utilities supporting this module.

---

*Last Updated: 2024-06*
