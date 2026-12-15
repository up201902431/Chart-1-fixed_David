# XYDrawableAnnotation

## Introduction

The `XYDrawableAnnotation` module provides a powerful mechanism to allow arbitrary Java2D drawings to be embedded as annotations on XY plots within the JFreeChart charting system. This annotation type enables the placement of any object implementing the `Drawable` interface at a given (x, y) data coordinate in a chart, rendered to a specified display size and optionally drawn at a different scale and scaled down for smooth output.

This capability is essential for creating custom graphical annotations, such as icons, pictograms, or even complex miniature charts, that are directly bound to data coordinates in an XY plot.

## Core Functionality

- **Arbitrary Drawing Annotation**: Allows any `Drawable` to be positioned at a specified (x, y) point in data space, sized and scaled as desired.
- **Scalable Rendering**: Drawing can be performed at a multiple of the display size (for anti-aliasing or high-resolution rendering) and then rasterized to the screen space.
- **Integration with Chart Interactivity**: Supports tooltip and URL mapping, enabling interactive annotations compatible with image maps and GUI panels.
- **Clonable and Serializable**: `XYDrawableAnnotation` instances can be cloned and safely serialized for persistent or distributed chart states.

## Architecture and Component Relationships

### Inheritance & Interface Diagram

```mermaid
classDiagram
    Annotation <|.. XYAnnotation
    XYAnnotation <|-- AbstractXYAnnotation
    AbstractXYAnnotation <|-- XYDrawableAnnotation
    Drawable <.. XYDrawableAnnotation : <<uses>>
    PublicCloneable <|.. XYDrawableAnnotation
    Cloneable <|.. XYDrawableAnnotation
```

- **[Annotation](abstract_annotations.md)**: Generic change-listenable interface for annotation components.
- **[XYAnnotation](abstract_annotations.md)**: Specialized interface for annotations on XY plots; mandates the `draw(...)` method.
- **[AbstractXYAnnotation](abstract_xy_annotation.md)**: Abstract base providing tooltip, URL, and entity management.
- **Drawable**: Interface marking any object that can be rendered with Graphics2D to a Rectangle2D area.
- **PublicCloneable**: Standard interface for publicly-cloneable objects.

### Core Data Fields

- `x`, `y`: Data coordinates (in plot's domain/range axis space).
- `displayWidth`, `displayHeight`: Target display area for the annotation on the chart.
- `drawScaleFactor`: Multiplier for drawing at higher/lower resolution.
- `drawable`: The Java2D Drawable object.

### Component/Dependency Overview

The following Mermaid diagram illustrates how `XYDrawableAnnotation` interacts with other subsystems (simplified):

```mermaid
flowchart TD
    A["XYPlot"]
    B["XYDrawableAnnotation"]
    C["Drawable"]
    D["AbstractXYAnnotation"]
    E["Java2D Graphics2D"]
    F["PlotRenderingInfo"]
    A ---|"addAnnotation()"| B
    B -->|uses| C
    B --> D
    B -->|draws with| E
    B -- "interacts for tooltip/URL" --> F
```

- Registered via `XYPlot.addAnnotation(XYDrawableAnnotation)`.
- When the chart renders, the XYPlot invokes `draw()` on the annotation.
- The annotation transforms from data space to Java2D coordinates and calls the `Drawable`'s `draw()` method.
- Integrates with the plotting infrastructure for interaction (`PlotRenderingInfo`).

### Data and Rendering Flow

```mermaid
sequenceDiagram
    participant App as Application/ChartCreator
    participant Plot as XYPlot
    participant Annot as XYDrawableAnnotation
    participant Draw as Drawable
    participant G2 as Graphics2D

    App->>Plot: addAnnotation(XYDrawableAnnotation)
    Plot->>Annot: draw(g2, plot, dataArea, domainAxis, rangeAxis, rendererIndex, info)
    Annot->>G2: Transform coordinates (data -> Java2D)
    Annot->>Draw: draw(g2, drawArea)
    Annot-->>Plot: Optional: add entity for tooltip/URL
```

- **User code** registers the annotation on a plot.
- **XYPlot** triggers `draw()` during chart rendering.
- **XYDrawableAnnotation**:
  - Calculates on-screen location and area from data domain and axes.
  - Applies scaling/transform to Graphics2D.
  - Delegates drawing to the `Drawable` object.
  - Restores the original Graphics2D transform.

## Using XYDrawableAnnotation

1. **Implement the Drawable**: Any Java2D object can be annotated if it implements the [`Drawable`](../core_chart/source_org_jfree_chart_3/source_org_jfree_chart_3_core_interfaces_and_chart.md#drawable) interface.
2. **Construct the Annotation**: Instantiate with desired data coordinates, display size, (optional) scale, and the Drawable.
   ```java
   XYDrawableAnnotation annotation =
       new XYDrawableAnnotation(x, y, width, height, scale, myDrawable);
   ```
3. **Add to Plot**:
   ```java
   xyPlot.addAnnotation(annotation);
   ```

## How XYDrawableAnnotation Fits into the System

- **Module Location**: This annotation is part of the [annotations](../annotations.md) subsystem in the Chart Rendering Core.
- **Plot Compatibility**: Designed specifically for [XYPlot](../plot/xy_plot.md), but leverages abstract infrastructure used by all annotations.
- **Interactive Features**: Supports tool tips and URLs for integration with chart panels and image maps.
- **Cloning and Serialization**: Utilizes common cloning/equality utilities (`PublicCloneable`, [`ObjectUtilities`](../util/utility_and_helper_classes.md#objectutilities)) for compatibility with the broader chart export and manipulation features.

## Reference Links

- [Abstract Annotation system](abstract_annotations.md)
- [AbstractXYAnnotation base class](abstract_xy_annotation.md)
- [Drawable interface and usage](../core_chart/source_org_jfree_chart_3/source_org_jfree_chart_3_core_interfaces_and_chart.md#drawable)
- [XYPlot and annotation rendering](../plot/xy_plot.md)
- [Chart utilities and cloning support](../util/utility_and_helper_classes.md#objectutilities)

---

*For further details, see the JFreeChart library documentation and referenced module pages.*
