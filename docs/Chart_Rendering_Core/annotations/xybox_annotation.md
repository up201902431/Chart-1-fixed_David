# XYBoxAnnotation Module Documentation

## Introduction

The `XYBoxAnnotation` module provides a way to add rectangular "box" annotations to XY plots in Java-based charts, with box positions defined in data coordinates. As part of the JFreeChart library's annotation system, it enables developers to highlight specific regions of interest within XY charts, such as marking ranges, drawing attention to intervals, or emphasizing subsets of data.

The `XYBoxAnnotation` class is a concrete annotation type and leverages the abstract annotation infrastructure provided by the core annotations API. This ensures consistency of annotation behavior and integration with chart panels, rendering, events, and tooltips.

---

## Core Functionality

### Purpose

- Draws a rectangle (box) over an `XYPlot`.
- Coordinates for the box (`x0`, `y0`, `x1`, `y1`) are specified in **data space** (the axes' coordinate system).
- Supports:
  - Custom outline (`Stroke` and outline `Paint`) and fill (`Paint`).
  - Optional tooltip and URL mapping for interactive usage.
  - Serialization and cloning for persistence and chart duplication.

### Key Components and Relationships

- **XYBoxAnnotation**
  - Inherits: [`AbstractXYAnnotation`](abstract_xy_annotation.md) (implements XYAnnotation)
  - Used by: `XYPlot` during chart rendering.
  - Dependencies: chart drawing (`Graphics2D`), axis transformation (`ValueAxis`), plot info (`PlotRenderingInfo`), shape utilities, and event notification.

- **AbstractXYAnnotation**
  - Provides: core XY annotation structure, including tooltip and URL support.
  - Supplies methods used by `XYBoxAnnotation`, like `addEntity` for interactivity.

- **Integration with XYPlot**
  - An instance is added as an annotation to an [`XYPlot`](../plot/xy_plot.md).
  - Rendering uses current axis transforms and orientation (horizontal/vertical).

---

## Architecture and Component Interactions

### UML-style Inheritance & Usage

```mermaid
classDiagram
    class AbstractXYAnnotation {
        - String toolTipText
        - String url
        + getToolTipText()
        + setToolTipText(text)
        + getURL()
        + setURL(url)
        + draw(...)
        # addEntity(...)
    }

    class XYBoxAnnotation {
        - double x0, y0, x1, y1
        - Stroke stroke
        - Paint outlinePaint
        - Paint fillPaint
        + draw(...)
        + equals(obj)
        + hashCode()
        + clone()
    }

    AbstractXYAnnotation <|-- XYBoxAnnotation
    XYBoxAnnotation ..> "uses" XYPlot
    XYBoxAnnotation ..> "uses" ValueAxis
    XYBoxAnnotation ..> "uses" PlotRenderingInfo
```

### Data Flow and Drawing Process

```mermaid
sequenceDiagram
    participant "Chart Panel"
    participant "XYPlot"
    participant "XYBoxAnnotation"
    participant "Graphics2D"
    participant "Axes (ValueAxis)"
    participant "PlotRenderingInfo"

    "Chart Panel"->>"XYPlot": render()
    "XYPlot"->>"XYBoxAnnotation": draw(g2, plot, dataArea, domainAxis, rangeAxis, rendererIdx, info)
    "XYBoxAnnotation"->>"ValueAxis": valueToJava2D(x0, dataArea, domainEdge)
    "XYBoxAnnotation"->>"ValueAxis": valueToJava2D(x1, ...)
    "XYBoxAnnotation"->>"ValueAxis": valueToJava2D(y0, ...)
    "XYBoxAnnotation"->>"ValueAxis": valueToJava2D(y1, ...)
    "XYBoxAnnotation"->>"Graphics2D": fill(box) [if fillPaint!=null]
    "XYBoxAnnotation"->>"Graphics2D": draw(box) [if outlinePaint,stroke!=null]
    "XYBoxAnnotation"->>"PlotRenderingInfo": addEntity(box, rendererIdx, toolTip, URL)
```

---

## How XYBoxAnnotation Fits Into the Overall System

- **Annotations Subsystem:**  
  XYBoxAnnotation is one of several annotation classes (see [annotations overview](../annotations.md)). It works seamlessly with others (lines, pointers, polygons, text, etc.) and is managed within the chart annotation lifecycle.
- **Usage:**  
  - Attach to [`XYPlot`](../plot/xy_plot.md) via plot's `addAnnotation()` method.
  - During plot rendering, the annotation's `draw` method is called.
  - Chart interactivity is enriched with tooltips and clickable areas (mapped via annotation entities).
- **Serialization & Cloning:**  
  Implements `Serializable` and `PublicCloneable` to support saving/restoring chart state and chart duplication.

---

## Diagram: Module Context

```mermaid
flowchart TD
  AA["AbstractXYAnnotation"]
  BA["XYBoxAnnotation"]
  XP["XYPlot"]
  VA["ValueAxis"]
  PI["PlotRenderingInfo"]
  G2["Graphics2D"]

  AA --> BA

  BA --"added to"--> XP
  BA --"uses"--> VA
  BA --"uses"--> G2
  BA --"feeds entity to"--> PI
  XP --"contains"--> BA
```

---

## Related Modules and Further References

- [General Annotations Overview](../annotations.md)
- [AbstractXYAnnotation](abstract_xy_annotation.md)
- [XYPlot](../plot/xy_plot.md)
- [ValueAxis](../axes/value_axis.md)
- [PlotRenderingInfo](../plot/plot_rendering_info.md)

---

## Example Usage

```java
XYBoxAnnotation box = new XYBoxAnnotation(
    2.0, 3.0, 5.0, 6.0,                // x0, y0, x1, y1 (data coordinates)
    new BasicStroke(2.0f), Color.RED,   // Outline stroke/paint
    new Color(255, 200, 200, 128)       // Fill paint (semi-transparent)
);
xyPlot.addAnnotation(box);
```
(For more usage, see the documentation for [`XYPlot`](../plot/xy_plot.md) and [adding annotations](../annotations.md))

---

## Summary

- **XYBoxAnnotation** makes it easy to highlight rectangular regions in XY plots.
- It provides full customization, integrates with the annotation/event/rendering pipeline, and supports interactivity.
- As part of the annotation submodule, it leverages a robust infrastructure for chart enhancement, presentation, and user interaction.

For underlying annotation principles, tooltip/URL usage, and programmatic integration, see [AbstractXYAnnotation](abstract_xy_annotation.md) and [annotations overview](../annotations.md).
