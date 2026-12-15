# XYPolygonAnnotation Module Documentation

## Introduction

The `XYPolygonAnnotation` module provides the capability to display arbitrary polygon annotations on XY plots within the JFreeChart charting library. These annotations are particularly useful for highlighting regions, overlaying shapes to indicate areas of interest, or visualizing custom markers that cannot be expressed as simple boxes, lines, or points. This module is a part of the broader [annotations system for JFreeChart](../annotations.md), which allows developers to augment their charts with flexible, interactive, and informative markup.

## Core Functionality

At its core, `XYPolygonAnnotation` allows developers to define a polygon in data space—using coordinates relative to the dataset—then renders this region with customizable fill and outline properties on the chart. The annotation supports:

- Arbitrary, closed polygons (with any number of vertices, at least three).
- Independent customization of fill and outline (paint and stroke).
- Automatic support for mouse interaction via tooltips and clickable (URL) image map areas.
- Adaptation to both horizontal and vertical plot orientations.

### Key Class

- **XYPolygonAnnotation** (`source/org/jfree/chart/annotations/XYPolygonAnnotation.java::XYPolygonAnnotation`):  
  Implements the annotation, manages its data (vertex coordinates, paints, strokes), and handles rendering and entity (interactive) integration.

## Architecture and Integration

### Class Hierarchy and Module Relationships

```mermaid
flowchart TD
  A["AbstractAnnotation"] -.-> B["AbstractXYAnnotation"]
  B --> C["XYPolygonAnnotation"]
  subgraph "XY Annotations"
    B
    C
  end
```

- `XYPolygonAnnotation` inherits from `AbstractXYAnnotation` ([details](abstract_xy_annotation.md)), gaining core infrastructure such as tooltips, URLs, and integration with the chart’s interactive entity system.
- `AbstractXYAnnotation` in turn derives from `AbstractAnnotation` (see [abstract_annotations.md](abstract_annotations.md)), which provides the generic annotation base for any chart annotation across JFreeChart.

Other related annotation modules for XY plots include:
- [`XYLineAnnotation`](xyline_annotation.md)
- [`XYBoxAnnotation`](xybox_annotation.md)
- [`XYTextAnnotation`](xytext_annotation.md)
- [`XYShapeAnnotation`](xyshape_annotation.md)

### Component Interaction & Data Flow

When an `XYPolygonAnnotation` is added to an `XYPlot` (see [`XYPlot`](../plot/xy_plot.md)), the following process occurs during rendering:

```mermaid
sequenceDiagram
  participant App as Application Code
  participant Plot as XYPlot
  participant Ann as XYPolygonAnnotation
  participant G2 as Graphics2D
  participant Info as PlotRenderingInfo

  App->>Plot: addAnnotation(Ann)
  Plot->>Ann: draw(G2, Plot, dataArea, domainAxis, rangeAxis, idx, Info)
  Ann->>G2: Set fillPaint, g2.fill(area)
  Ann->>G2: Set outlinePaint+stroke, g2.draw(area)
  Ann->>Info: addEntity(Info, area, idx, toolTip, url)
```

- The application adds the annotation to the plot.
- On each redraw, the plot invokes the annotation’s `draw()` method, supplying all necessary context (axes, orientation, data region, etc.).
- The annotation projects its data coordinates through the domain and range axes to compute Java2D polygon vertices, adapting for plot orientation.
- The annotation fills and/or outlines the shape as specified.
- Finally, the annotation registers an interactive entity if applicable (for tooltips, selection, or image maps).

### Fill and Outline Handling

`XYPolygonAnnotation` supports both filled and outlined polygons. Developers can specify either or both:
- **Fill paint** (`fillPaint`): Fills the interior of the polygon.
- **Outline paint & stroke** (`outlinePaint`, `stroke`): Draws the boundary.

If both are supplied, fill appears below the outline. If neither is given, the annotation will not be visible.

### Serialization & Cloning

The annotation:
- Supports Java Serialization (handles custom serialization of paints and strokes).
- Supports cloning, making it safe to reuse or dynamically replicate annotations.

## Placement in the System

The `XYPolygonAnnotation` module is one of several provided in the [annotations package](../annotations.md), and works exclusively on XY plots ([XYPlot](../plot/xy_plot.md)), which are plots rendered against numeric x/y axes ([ValueAxis](../axes/value_axis.md)). It is not directly used for category or pie plots.

Annotations must be added to the plot object, and are drawn in the overlay rendering step. Interactive features (tooltip, URL) are supported if the chart panel has interactivity enabled.

## Dependencies

- **Superclasses**:  
  - [`AbstractXYAnnotation`](abstract_xy_annotation.md)  
  - [`AbstractAnnotation`](abstract_annotations.md)
- **Related classes for rendering and geometry**:  
  - [`ValueAxis`](../axes/value_axis.md): used to project polygon’s data space coordinates into screen (Java2D) space.
  - [`PlotRenderingInfo`](../plot/plot_rendering_info.md) and `XYAnnotationEntity`: support for interactive regions.
  - Java2D types: `Graphics2D`, `Paint`, `Stroke`, `GeneralPath`, etc.
- **Plot Infrastructure**:  
  - [`XYPlot`](../plot/xy_plot.md): responsible for managing annotation lifecycles and invoking their rendering.

## Example Usage

```java
double[] polygon = {1.0, 2.0, 4.0, 5.0, 8.0, 2.0};
XYPolygonAnnotation ann = new XYPolygonAnnotation(
    polygon,
    new BasicStroke(2.0f), Color.RED, new Color(255,200,200,120)
);
plot.addAnnotation(ann);
ann.setToolTipText("Critical Region");
ann.setURL("https://example.com/details");
```

## XYPolygonAnnotation Draw Lifecycle

```mermaid
flowchart TD
   Start([Start draw()])
   ValidCheck{"polygon.length >= 4 and even?"}
   Project["Project data-space coordinates -> screen/Java2D"]
   Area["Build GeneralPath area"]
   FillCheck{fillPaint?}
   OutlineCheck{"stroke & outlinePaint?"}
   Fill["Fill area"]
   Outline["Draw outline"]
   Entity["Add entity for interactivity"]
   End([Finish])

   Start --> ValidCheck
   ValidCheck -- No --> End
   ValidCheck -- Yes --> Project
   Project --> Area
   Area --> FillCheck
   FillCheck -- Yes --> Fill
   Fill --> OutlineCheck
   FillCheck -- No --> OutlineCheck
   OutlineCheck -- Yes --> Outline
   Outline --> Entity
   OutlineCheck -- No --> Entity
   Entity --> End
```

## See Also

- [AbstractXYAnnotation and core mechanisms](abstract_xy_annotation.md)
- [XYPlot integration](../plot/xy_plot.md)
- [Other annotation types](../annotations.md)

---

*For the broader design of chart annotations and interactivity, refer to* [Chart Rendering Core: Annotations](../annotations.md) *and* [Plot Documentation](../plot/xy_plot.md).
