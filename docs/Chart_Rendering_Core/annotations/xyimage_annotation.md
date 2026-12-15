# XYImageAnnotation Module Documentation

## Introduction

The `XYImageAnnotation` module provides support for annotating XY charts with images at specific data coordinates. This allows developers to overlay bitmap images anywhere within the chart area, placing them precisely according to the plot's data axes. As part of the JFreeChart annotation framework, `XYImageAnnotation` enables both static and interactive chart presentations with custom graphical markers, logos, or icons for enhanced data visualization.

---

## Core Component: `XYImageAnnotation`

`XYImageAnnotation` is a concrete annotation class designed to render a `java.awt.Image` at a specified (x, y) data position within an `XYPlot`. The underlying functionality is built on top of the abstract annotation hierarchy, gaining tooltip and hyperlink support, hit-testing for interactivity, and flexible anchoring for image placement.

### Main Features

- **Precise Image Placement:** Associates an image with (x, y) coordinates in data space.
- **Custom Anchoring:** Supports specifying the anchor point on the image (e.g., center, top-left), governing how the image is positioned relative to the data point.
- **Interactive Support:** Optional tooltips and URLs can be attached to annotations for HTML image maps or interactive UIs.
- **Integration with Chart Interactions:** Annotations participate in entity collection for hit detection in the chart panel.

---

## Architecture and Relationships

### Component Hierarchy

The main relationships are:

- **XYImageAnnotation** _extends_ **AbstractXYAnnotation**
- **AbstractXYAnnotation** _extends_ **AbstractAnnotation** and implements **XYAnnotation**
- Uses: `Plot`, `XYPlot`, `ValueAxis`, `RectangleAnchor`, `RectangleEdge`, etc.

### Simplified Inheritance Diagram

```mermaid
flowchart TD
    A["AbstractAnnotation"] --> B["AbstractXYAnnotation"]
    B --> C["XYImageAnnotation"]
    B -.->|implements| D["XYAnnotation"]
```
_See also:_ [AbstractXYAnnotation module](abstract_xy_annotation.md)

### Annotation Placement and Rendering

- The draw routine transforms data coordinates to Java2D coordinates using the plot's axes and orientation, determines the final image bounds based on the specified anchor, and draws the image at the calculated position.
- Tooltip text and URL support are inherited, simplifying entity management and interaction.

### Data Flow and Rendering Process

```mermaid
sequenceDiagram
    participant User as Chart User/API
    participant Chart as Chart System
    participant Plot as XYPlot
    participant Annotation as XYImageAnnotation
    participant Graphics as Graphics2D

    User->>Chart: add XYImageAnnotation(x, y, image)
    Chart->>Plot: registerAnnotation(Annotation)
    Plot->>Graphics: during render()
    Plot->>Annotation: draw(g2, plot, dataArea, axes, info)
    Annotation->>Graphics: drawImage(image, xy-coords, anchor)
    Annotation-->>Plot: (optional) addEntity for tooltip/URL
```

---

## XYImageAnnotation in the Chart Rendering Core

### Placement in Module Ecosystem

- **Module:** `Chart_Rendering_Core/annotations/xyimage_annotation.md`
- **Siblings**: Other annotation types (e.g., [XYTextAnnotation](xytext_annotation.md), [XYLineAnnotation](xyline_annotation.md))
- **Supports:** Features in `XYPlot` and user-level chart construction

### Related Components

- **XYPlot:** The target plot type for the annotation—see [Chart_Rendering_Core/plot/xy_plot.md](../plot/xy_plot.md)
- **ValueAxis:** Used for coordinate conversion—see [axes module documentation](../axes.md)
- **RectangleAnchor:** Determines anchor point for image alignment—see [geometry and alignment utilities](../util/geometry_and_alignment_utilities.md)
- **EntityCollection:** For hit detection and interactivity—see [entities module](../entities.md)
- **Tooltips/URLs:** Mechanism provided by [AbstractXYAnnotation](abstract_xy_annotation.md)

### Example Workflow

1. The developer constructs an `XYImageAnnotation` with (x, y), an image, and optionally an anchor.
2. The annotation is added to an `XYPlot`.
3. During rendering, the annotation's `draw` method:
    - Converts (x, y) from data to pixel (Java2D) coordinates.
    - Adjusts the position according to the anchor.
    - Draws the image at the calculated position using the provided `Graphics2D` context.
    - Optionally registers a hit-testable entity for tooltips and URLs.

---

## Detailed Design: Placement and Interactivity

### Rendering Placement

```mermaid
flowchart TD
    subgraph Render Step
        DataPoint["XY (data space)"]
        Axes["ValueAxis (domain/range)"]
        ToJava2D["valueToJava2D()"]
        Anchor["RectangleAnchor.coordinates()"]
        ImageOffset["Position offset by anchor"]
        Draw["drawImage() on Graphics2D"]
    end

    DataPoint -->|use| Axes
    Axes --> ToJava2D
    ToJava2D --> Anchor
    Anchor --> ImageOffset
    ImageOffset --> Draw
```

### Interactivity and Entity Management

- Tooltip and URL assignment are handled via `addEntity()`, inherited from `AbstractXYAnnotation` ([see base class](abstract_xy_annotation.md)). This enables enriched user experience in environments such as `ChartPanel`.

---

## Serialization Note

- **Warning:** The image is marked as `transient` and is not serialized by default. The current implementation disables image serialization/commented code for it. Custom solutions or post-deserialization image loading may be necessary.

---

## References & Further Reading

- [Annotations Module Overview](../annotations.md)
- [AbstractXYAnnotation Base Class](abstract_xy_annotation.md)
- [XYPlot Documentation](../plot/xy_plot.md)
- [Axis & Coordinate Framework](../axes.md)
- [Entity Collection & Interactivity](../entities.md)
- [Geometry & Alignment Utilities](../util/geometry_and_alignment_utilities.md)

---

## Summary

`XYImageAnnotation` enables powerful, flexible image marking on XY plots within JFreeChart, providing a composable and interactive way to enhance data charts. It fits into the broader annotation framework, supporting advanced user interfaces and presentation requirements with minimal custom code. For more about base annotation capabilities, see the [AbstractXYAnnotation documentation](abstract_xy_annotation.md).
