# AbstractXYAnnotation

The `AbstractXYAnnotation` is a core abstract class in the JFreeChart annotation system for XY (domain/range) plots. It provides a foundation for creating graphical annotations associated with specific data points or regions in `XYPlot` charts—common in scatter, line, and time series graphs. This class adds support for tooltips and HTML mapping (clickable annotations) and ensures all child XY annotations conform to a common interface and event-handling model.

---

## Purpose and Core Functionality

- **Purpose:**  
  To provide a base implementation for annotations that are attached to XY plots, equipping them with tooltip, URL, and interactivity infrastructure, along with the abstract method needed for custom drawing on plots.

- **Core features:**
  - **Tooltip and URL support:** Tooltips appear when the user hovers over an annotation; URLs are used when the plot is exported as an image map for web interactivity.
  - **Annotation entity integration:** A utility to register annotation regions for later identification (e.g., mouse interactions on a chart panel).
  - **Equality and hash code:** Enables proper annotation comparison and use in collections.
  - **Standardized drawing:** Establishes the contract for concrete XY annotation classes to draw their content.

---

## Key API and Relationships

### Inheritance and Interfaces

```mermaid
classDiagram
    AbstractAnnotation <|-- AbstractXYAnnotation
    XYAnnotation <|.. AbstractXYAnnotation

    class AbstractAnnotation {
        +addChangeListener()
        +removeChangeListener()
        +setNotify()
        #fireAnnotationChanged()
        #notifyListeners()
        #clone()
        ...
    }
    class XYAnnotation {
        <<interface>>
        +draw(g2, plot, dataArea, domainAxis, rangeAxis, rendererIndex, info)
    }
    class AbstractXYAnnotation {
        -String toolTipText
        -String url
        +getToolTipText()
        +setToolTipText()
        +getURL()
        +setURL()
        +addEntity()
        +equals()
        +hashCode()
        +draw()*
    }
```

- Inherits core change-listening and cloneability from `AbstractAnnotation`
- Implements the XY plot annotation interface: `XYAnnotation`
- Typically interacts with `XYPlot`, `ValueAxis`, and `PlotRenderingInfo`

---

### Component Responsibilities

- **AbstractAnnotation**  
  Provides event subscription, notification, cloneability, and basic state.
- **XYAnnotation interface**  
  Declares the `draw` method, aligning all XY annotations with a standard painter contract.
- **AbstractXYAnnotation**  
  Adds tooltip, URL, and entity support; provides an abstract `draw` method for subclasses to implement custom graphical logic.

---

## Internal and System Interactions

### How AbstractXYAnnotation is Used

1. **Annotation is Added**
   - A concrete annotation class (e.g., a line or shape marker) derived from `AbstractXYAnnotation` is created and added to an `XYPlot`.
2. **Plot Rendering**
   - During chart rendering, JFreeChart iterates through annotations, calling `draw()` on each one.
   - The annotation uses axes (`ValueAxis`), data area, and rendering info to paint itself.
   - The annotation can call `addEntity()` to register interactive regions for tooltips/URLs.

#### Data Flow and Lifecycle

```mermaid
sequenceDiagram
    participant User as Chart User
    participant ChartPanel
    participant XYPlot
    participant Annotation:AbstractXYAnnotation

    User->>ChartPanel: Hover/Click event at (x, y)
    ChartPanel->>XYPlot: Determine annotation at (x, y)?
    XYPlot->>Annotation: draw(g2, plot, dataArea, axes, rendererIdx, info)
    Annotation->>XYPlot: addEntity(info, hotspot, rendererIdx, toolTip, url)
    ChartPanel-->>User: Show tooltip/URL or perform navigation
```

---

### Relations to Other Modules

- **AbstractAnnotation, Annotation, XYAnnotation**  
  See [abstract_annotations](../abstract_annotations.md) for base annotation and event concepts.
- **XYPlot, ValueAxis, PlotRenderingInfo**  
  See [xy_plot](../../../plot/xy_plot.md) and [value_axis](../../../axes/value_axis.md) for plot and axis definitions and [plot_rendering_info](../../../plot/plot_rendering_info.md) for rendering context.
- **EntityCollection, XYAnnotationEntity**  
  Maintains interactive chart elements—for details on user interactivity, refer to [entities](../../../entities.md).
- **Concrete XY Annotations**  
  Annotatable shapes/text/images (e.g., XYLineAnnotation, XYTextAnnotation) extend AbstractXYAnnotation for specific visualizations.

---

## Module-Level Architecture

```mermaid
flowchart TD
    XYP("XYPlot")
    AA("AbstractAnnotation")
    AXA("AbstractXYAnnotation")
    XA("XYAnnotation Interface")
    CC(["Concrete XY\nAnnotation Types"])
    VAX("ValueAxis")
    PRI("PlotRenderingInfo")
    EC("EntityCollection")

    XYP -->|Manages| AXA
    AXA --|Implements|--> XA
    AXA --|Extends|--> AA
    CC -->|Extends| AXA
    AXA -->|Uses| VAX
    AXA -->|Uses| PRI
    AXA -->|Registers entity in| EC
```

- `XYPlot` aggregates and manages annotations, coordinates their rendering with axes and graphics context.
- `AbstractXYAnnotation` and its subclasses handle their own rendering, interactivity, and entity registration, using services from parent annotation and plot infrastructure.

---

## Example: Extending AbstractXYAnnotation

Concrete annotation classes, such as `XYLineAnnotation` or `XYTextAnnotation`, extend `AbstractXYAnnotation`:

```java
public class XYLineAnnotation extends AbstractXYAnnotation {
    @Override
    public void draw(Graphics2D g2, XYPlot plot, Rectangle2D dataArea,
                     ValueAxis domainAxis, ValueAxis rangeAxis,
                     int rendererIndex, PlotRenderingInfo info) {
        // Convert data coordinates to Java2D, draw line, optionally register entity
    }
}
```

---

## Process Flow: Annotation Rendering in an XYPlot

```mermaid
graph LR
    A["Chart draws XYPlot"]
    B["XYPlot iterates annotation list"]
    C["AbstractXYAnnotation.draw() called"]
    D["Annotation renders to Graphics2D, uses axes"]
    E["Annotation optionally registers interactive entity"]
    F["ChartPanel receives hover/click, queries entities for tooltip/URL"]

    A --> B --> C --> D --> E
    E --> F
```

---

## Further Reading and References

- [abstract_annotations.md](../abstract_annotations.md) – For the generalized annotation framework
- [xy_plot.md](../../../plot/xy_plot.md) – Understanding plots and annotation context
- [value_axis.md](../../../axes/value_axis.md) – For axis and coordinate mapping
- [entities.md](../../../entities.md) – Chart entity model, tooltips, and user interaction

---

This design ensures that all XY annotations share a consistent interface for rendering, event propagation, and interactivity, forming a robust, extensible framework for rich chart annotation in JFreeChart.
