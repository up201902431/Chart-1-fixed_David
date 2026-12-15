# XYDataImageAnnotation

## Introduction

`XYDataImageAnnotation` is a JFreeChart annotation class that enables placement of an image inside a specified rectangle in data space within an XY plot. This annotation is particularly useful for visualizing heatmaps, image overlays, or other bitmap data that must be aligned with the chart's axes. It differs from related annotations in that the rectangle's bounds are strictly specified in data coordinates, enabling the overlay of images such as raster data on scatter plots, time-series charts, or any XYPlot.

This page documents the design, architecture, and interaction patterns for `XYDataImageAnnotation`, providing clarity for both users who wish to add image overlays to their charts and developers maintaining or extending the JFreeChart annotation infrastructure.

---

## Core Components and Relationships

The `XYDataImageAnnotation` class is defined in  
`source/org/jfree/chart/annotations/XYDataImageAnnotation.java`  
and is part of the broader **Chart_Rendering_Core/annotations** subsystem. Its inheritance and interface structure is as follows:

- Extends: [`AbstractXYAnnotation`](abstract_xy_annotation.md)
- Implements: `Cloneable`, `PublicCloneable`, [`XYAnnotationBoundsInfo`](abstract_annotations.md)

### Fields and Parameters

- `Image image`  
  The image to be rendered.
- `double x, y, w, h`  
  The data-space (domain/range axis) coordinates for the rectangle into which the image is drawn.
- `boolean includeInDataBounds`  
  Controls whether this annotation expands the plot's axis auto-range (included via `getXRange()` and `getYRange()`).

### Core Methods

- **draw(Graphics2D, XYPlot, Rectangle2D, ValueAxis, ValueAxis, int, PlotRenderingInfo)**  
  Handles translation of data-space coordinates to Java2D space and renders the image appropriately on the chart, respecting plot orientation (vertical or horizontal).
- **getXRange() / getYRange()**  
  Returns the data-space interval covered by this annotation, for axis bounds calculation if included.
- **equals(Object), hashCode(), clone()**  
  Standard object contract methods, with support for chart and annotation management.
- **Serialization**  
  (Not fully implemented; not recommended to use with serializable charts.)

---

## Architectural Diagram

```mermaid
classDiagram
    class AbstractAnnotation
    class XYAnnotationBoundsInfo
    class AbstractXYAnnotation {
        - toolTipText : String
        - url : String
    }
    class XYDataImageAnnotation {
        - image : Image
        - x : double
        - y : double
        - w : double
        - h : double
        - includeInDataBounds : boolean
    }
    AbstractAnnotation <|-- AbstractXYAnnotation
    AbstractXYAnnotation <|-- XYDataImageAnnotation
    XYAnnotationBoundsInfo <|.. XYDataImageAnnotation
```

- Refer to [abstract_annotations.md](abstract_annotations.md) and [abstract_xy_annotation.md](abstract_xy_annotation.md) for details on the superclass and annotation interface hierarchy.

---

## Data Flow: Adding an XYDataImageAnnotation to a Chart

```mermaid
sequenceDiagram
    participant User
    participant Chart
    participant XYPlot
    participant XYDataImageAnnotation

    User->>Chart: addAnnotation(new XYDataImageAnnotation(...))
    Chart->>XYPlot: register annotation
    XYPlot->>XYDataImageAnnotation: draw(g2, plot, ...)
    XYDataImageAnnotation->>XYDataImageAnnotation: map (x, y, w, h) to Java2D rectangle
    XYDataImageAnnotation->>XYDataImageAnnotation: render image within mapped rectangle
    XYDataImageAnnotation->>XYPlot: report getXRange()/getYRange() if includeInDataBounds
```

- At chart render time, the plot invokes the annotation's `draw` method, which maps the data rectangle into screen coordinates according to axis transforms and handles plot orientation.

---

## Component Interactions

```mermaid
flowchart TD
    User["User Code"] -->|Creates and configures| XYDataImageAnnotation
    XYDataImageAnnotation -->|Attached to| XYPlot
    XYPlot -->|Uses| ValueAxis
    XYPlot -->|Uses| PlotOrientation
    XYDataImageAnnotation -.->|getXRange(), getYRange()| ValueAxis
    XYDataImageAnnotation -->|Renders on| Graphics2D
    XYDataImageAnnotation -->|(optional tooltip, url)| ChartPanel
    XYDataImageAnnotation -->|Extends| AbstractXYAnnotation
    XYDataImageAnnotation -->|Implements| XYAnnotationBoundsInfo
```

- See the [XYPlot](../plot/xy_plot.md), [ValueAxis](../axes/value_axis.md), and [AbstractXYAnnotation](abstract_xy_annotation.md) modules for supporting details.

---

## How It Fits into the Chart Rendering System

- `XYDataImageAnnotation` is one of several XY annotation types, differing from [`XYImageAnnotation`](xyimage_annotation.md) in that its width and height are in data units, not Java2D.
- It is typically managed by an [`XYPlot`](../plot/xy_plot.md) as part of a chart (often a [`JFreeChart`](../core_chart/source_org_jfree_chart_3/source_org_jfree_chart_3_core_interfaces_and_chart.md#jfreechart)).
- The axis range calculations honor its bounding box only if `includeInDataBounds` is true (see [`XYAnnotationBoundsInfo`](abstract_annotations.md)).
- Tooltips and image map URLs are supported through inherited annotation fields/methods.

---

## Process Flow: Image Rendering by Data Rectangle

```mermaid
flowchart TD
    start([start]) --> getInput["Accept image, x, y, w, h"]
    getInput --> orientation["Determine plot orientation"]
    orientation --> mapRect["Map (x, y, w, h) to Java2D rectangle"]
    mapRect --> renderImage["drawImage(image, ... )"]
    renderImage --> addEntity["Add entity for tooltip/url (optional)"]
    addEntity --> end([done])
```

---

## Related Modules

- [AbstractXYAnnotation](abstract_xy_annotation.md): Base class for XY annotations, supplies configuration for tooltips, URLs, and hit-testing.
- [XYImageAnnotation](xyimage_annotation.md): Related annotation that draws an image centered at a data point (with pixel-based size).
- [XYPlot](../plot/xy_plot.md): The typical host for this annotation.
- [ValueAxis](../axes/value_axis.md): Used for mapping data coordinates to display coordinates.
- [PlotOrientation](../plot/plot_orientation.md): Affects coordinate axis mappings.
- [XYAnnotationBoundsInfo](abstract_annotations.md): Interface controlling annotation influence over axis ranges.

---

## Notes & Limitations

- Serialization of this annotation is not supported out-of-the-box (see documentation notes in code), due to image serialization complexity.
- For use in interactive charts, support for tooltips and URLs is inherited via [`AbstractXYAnnotation`](abstract_xy_annotation.md).

---

## Summary

`XYDataImageAnnotation` enables powerful overlay capabilities for images defined in data coordinates within XY plots. Its contribution to axis bounds, interactivity (tooltips, URLs), and support for different plot orientations make it an essential tool for scientific visualization and chart customization within the JFreeChart ecosystem. For setup, maintenance, and extension, refer to the related annotation and plotting modules linked above.

---

**References:**
- [Chart_Rendering_Core/annotations.md](../annotations.md) (Overview of annotation classes)
- [Chart_Rendering_Core/annotations/abstract_xy_annotation.md](abstract_xy_annotation.md) (XY annotation base class)
- [Chart_Rendering_Core/annotations/abstract_annotations.md](abstract_annotations.md) (Annotation and bounds info interfaces)
- [Chart_Rendering_Core/annotations/xyimage_annotation.md](xyimage_annotation.md) (Pixel-based image annotation)
- [Chart_Rendering_Core/plot/xy_plot.md](../plot/xy_plot.md) (XYPlot rendering architecture)
- [Chart_Rendering_Core/axes/value_axis.md](../axes/value_axis.md) (Axis mapping infrastructure)
- [Chart_Rendering_Core/plot/plot_orientation.md](../plot/plot_orientation.md) (Plot orientation behavior)
