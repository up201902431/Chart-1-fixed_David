# XYPointerAnnotation

## Introduction

The `XYPointerAnnotation` module defines a specialized annotation for XY plots within the JFreeChart core rendering system. This annotation presents a pointer (arrow) with a label, pointing at a specific (X, Y) location on an XY plot. Designed for clarity and utility, it is commonly used to highlight noteworthy data points, peaks, anomalies, or analytical results directly on charts.

This module is part of the [Chart_Rendering_Core/annotations](../annotations.md) subpackage and extends the annotation stack through inheritance and composability. By leveraging JFreeChart's flexible annotation architecture, `XYPointerAnnotation` integrates seamlessly with custom plotting, rendering, and interactive chart panels.

---

## Purpose and Core Functionality

### Primary Responsibilities

- **Visual Highlighting**: Places a text label and an arrow to mark a specific coordinate `(x, y)` on a chart.
- **Flexible Styling**: Allows users to control the pointer's angle, length, width, colors, stroke, and label offset.
- **Rotated Labels**: Supports rotation and placement of the label with respect to the annotation's anchor.
- **Interactivity**: Optional tooltip and hyperlink support for interactive chart panels and image maps.
- **Event Notification**: Notifies registered listeners on any property change for immediate graphical updates.

### Main Features

- Configurable **arrow (pointer)**: angle, tip/base radius, length, width, stroke, and color.
- Configurable and **rotatable label**: text, font, paint, background, outline, anchor, and rotation.
- **Highlight Mechanism**: Arrow originates at a base radius, points towards a tip radius, visually highlighting a specific chart data point.
- Serialization with proper (de)serialization of paint and stroke.
- Fully integrated into plot rendering info for tooltips and hyperlinks.

---

## Architecture and Component Relationships

### Inheritance and Class Hierarchy

```mermaid
classDiagram
    class AbstractAnnotation {
      +addChangeListener()
      +removeChangeListener()
      +fireAnnotationChanged()
      +setNotify()
      +getNotify()
    }
    class AbstractXYAnnotation {
      -toolTipText: String
      -url: String
      +draw()
      +getToolTipText()
      +setToolTipText()
      +getURL()
      +setURL()
      +addEntity()
    }
    class XYTextAnnotation {
      -text: String
      -x, y: double
      -font: Font
      -paint: Paint
      -textAnchor: TextAnchor
      -rotationAnchor: TextAnchor
      -rotationAngle: double
      ...
      +draw()
      +getText()
      +setText()
      ...
    }
    class XYPointerAnnotation {
      -angle: double
      -tipRadius: double
      -baseRadius: double
      -arrowLength: double
      -arrowWidth: double
      -arrowStroke: Stroke
      -arrowPaint: Paint
      -labelOffset: double
      +draw()
      ...
    }
    AbstractAnnotation <|-- AbstractXYAnnotation
    AbstractXYAnnotation <|-- XYTextAnnotation
    XYTextAnnotation <|-- XYPointerAnnotation
```

### Component Interactions

- **XYPointerAnnotation**
  - Extends [`XYTextAnnotation`](xytext_annotation.md), inheriting label and text properties.
  - Relies on [`AbstractXYAnnotation`](abstract_xy_annotation.md) for entity info (tooltips, URLs) and rendering logic.
  - Uses JFreeChart axes, plots, and rendering info for positioning.
  - Utilizes event/listener mechanisms from [`AbstractAnnotation`](abstract_annotations.md).
  - Interacts with chart rendering (`XYPlot`) to convert (x, y) data coordinates to screen coordinates.

#### Main Dependency Map

```mermaid
flowchart TD
  XYP["XYPointerAnnotation"]
  XYT["XYTextAnnotation"]
  AXYA["AbstractXYAnnotation"]
  AA["AbstractAnnotation"]
  PlotRenderingInfo --> XYP
  XYPlot --> XYP
  ValueAxis --> XYP
  "EventListenerList" --> AA
  AXYA --> XYT --> XYP
  AA --> AXYA
```

---

## Data Flow and Drawing Process

### Data to Screen Flow

```mermaid
sequenceDiagram
  participant User
  participant Chart as Chart/XYPlot
  participant XYP as XYPointerAnnotation
  participant Plot as XYPlot
  participant Axes as ValueAxis
  participant Graphics as Graphics2D

  User->>Chart: Add XYPointerAnnotation (x, y, label, angle)
  Chart->>XYP: draw(g2, plot, dataArea, domainAxis, rangeAxis, rendererIndex, info)
  XYP->>Axes: domainAxis.valueToJava2D(x)
  XYP->>Axes: rangeAxis.valueToJava2D(y)
  XYP->>Graphics: Draw line and arrow at (x, y) (converted to screen coords)
  XYP->>Graphics: Draw label at offset position
  XYP->>Plot: Add interactivity (tooltip, URL) via addEntity if needed
```

### Drawing/Rendering Logic

- Chart invokes the `draw()` method during rendering.
- Data coordinates are converted via axis-mapping to Java2D coordinates.
- Arrow geometry is calculated (base/tip radii, angle, arrowhead).
- Arrow and label are drawn using Graphics2D commands.
- If tooltips/URLs are configured, an entity is added to the plot rendering info.

---

## How This Module Fits into the Overall System

### Placement within JFreeChart

- The `XYPointerAnnotation` is part of the JFreeChart core annotation suite. See [annotations.md](../annotations.md).
- It is a sibling to other XY annotation classes, such as [`XYTextAnnotation`](xytext_annotation.md) and [`XYLineAnnotation`](xyline_annotation.md).
- Used typically by higher-level plotting modules (e.g., `XYPlot` from [plot/xy_plot.md](../plot/xy_plot.md)), often in response to user interaction or programmatic highlighting.
- It interacts with axes modules ([axes.md](../axes.md)) for data-to-screen coordinate transformation.
- Interactivity is enhanced when used in annotated chart panels ([chart_panel.md](../chart_panel.md)).

---

## Reference and Related Modules

- [AbstractAnnotation](abstract_annotations.md): General change notification and listener mechanism for annotations.
- [AbstractXYAnnotation](abstract_xy_annotation.md): Base class for XY annotations with tooltip, URL, and entity handling.
- [XYTextAnnotation](xytext_annotation.md): Provides text label rendering at an XY location.
- [axes.md](../axes.md): Axis system for mapping data to screen coordinates.
- [plot/xy_plot.md](../plot/xy_plot.md): Core rendering and invocation context.
- [chart_panel.md](../chart_panel.md): Mouse interactivity and tooltips.
- [xyline_annotation.md](xyline_annotation.md): For line-based annotations.
- [xyimage_annotation.md](xyimage_annotation.md), [xybox_annotation.md](xybox_annotation.md): For image or box mark annotations.

---

## Mermaid Diagram: End-to-End Annotation Rendering Flow

```mermaid
flowchart TD
  user["User Application"]
  chartpanel["ChartPanel\n(mouse, tooltips, etc.)"]
  xyplot["XYPlot"]
  annotation["XYPointerAnnotation"]
  axes["ValueAxis (Domain/Range)"]
  graphics["Graphics2D"]
  info["PlotRenderingInfo"]
  
  user --"add annotation"--> xyplot
  chartpanel --> xyplot
  xyplot --"render"--> annotation
  annotation --"lookup coordinate"--> axes
  axes --"Java2D coordinates"--> annotation
  annotation --"draw\n(arrow+label)"--> graphics
  annotation --"addEntity"--> info
  info --> chartpanel
```

---

## Summary Table: Key Properties and Methods

| Property/Method          | Description                             |
|-------------------------|-----------------------------------------|
| `angle`                 | Direction of the arrow (radians)        |
| `tipRadius` / `baseRadius` | Distance from (x, y) to arrow tip/base |
| `arrowLength`/`arrowWidth` | Arrowhead geometry                    |
| `arrowPaint`/`arrowStroke` | Stylization properties                 |
| `labelOffset`           | Space between arrow base and label      |
| `draw()`                | Main rendering method                   |
| `get/setTipRadius()`    | Arrow geometry control                  |
| `setArrowPaint()`       | Arrow color                             |
| `setToolTipText()`      | Tooltip for interactivity               |
| `setURL()`              | Hyperlink support (image maps)          |

---

## See Also

- [XYTextAnnotation](xytext_annotation.md)
- [AbstractXYAnnotation](abstract_xy_annotation.md)
- [axes.md](../axes.md)
- [plot/xy_plot.md](../plot/xy_plot.md)
- [chart_panel.md](../chart_panel.md)

---

*This documentation describes the design, responsibilities, and relationships of the XYPointerAnnotation module in the context of the JFreeChart annotation infrastructure. For detailed usage examples, advanced rendering, or interactive extensions, refer to the core plotting and chart panel documentation.*
