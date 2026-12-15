# XYTitleAnnotation Module

## Introduction

The `XYTitleAnnotation` module introduces a flexible mechanism to overlay arbitrary titles or blocks (e.g., legends, labels, textual explanations) at user-specified coordinates within the data area of an XYPlot. Unlike static chart titles or axis labels, this annotation allows developers to attach graphical blocks (any `Title` instance) anywhere in the data space of an XY chart, facilitating dynamic and context-aware chart annotations.

**Key class:** [`XYTitleAnnotation`](#xytitleannotation-class-overview)

**Core dependency graph:**
- Relies on the pluggable annotation infrastructure ([see AbstractXYAnnotation](abstract_xy_annotation.md)),
- Integrates with the `XYPlot` rendering and data model ([see XYPlot](../plot/xy_plot.md)),
- Renders blocks based on alignment ([see RectangleAnchor](../util/geometry_and_alignment_utilities.md)),
- Allows arbitrary blocks via the [Title contract](../title/title_base.md),
- Employs the coordinate semantics provided by [XYCoordinateType](../util/rotational_and_axis_constants.md).

## Functional Overview

- **Purpose:** To enable the flexible placement of block-type annotations (e.g., legends, text boxes, custom graphical panels) at specific locations in the data area of a chart based on either relative or absolute (data) coordinates.
- **Usage Scenario:** Annotating highlighted regions, explanations, legends, or secondary titles at specific spots on XYPlots, all without disturbing the primary axes, main title, or overall chart layout.
- **Integration:** Works as a standard XYAnnotation, so it can be managed using add/remove calls on `XYPlot`'s annotation lists ([see AbstractXYAnnotation](abstract_xy_annotation.md) and [XYPlot](../plot/xy_plot.md)).

## Component Relationships and Architecture

```mermaid
flowchart TD
    A["XYPlot"] -- manages / draws --> B["XYTitleAnnotation"]
    B -- inherits XYAnnotation interface from --> C["AbstractXYAnnotation"]
    B -- composes --> D["Title"]
    B -- uses for anchoring --> E["RectangleAnchor"]
    B -- coordinates specified by --> F["XYCoordinateType"]
    D -- is base class for<br>any block title (e.g.<br>LegendTitle, TextTitle, ImageTitle) --> G["Block Title Types"]
    B -- invokes drawing via --> A
```

### Component Details

- **XYPlot** ([see XYPlot](../plot/xy_plot.md))
    - The chart plot responsible for rendering the primary data overlay and managing chart annotations.
    - Holds a list of XYAnnotation objects, invoking their `draw()` method as part of the rendering pipeline.
- **XYTitleAnnotation** (this module)
    - Implements the `XYAnnotation` and `PublicCloneable` interfaces.
    - Contains positional logic (x/y, coordinate type) and a block instance (`Title`).
    - Handles alignment relative to the anchor defined by `RectangleAnchor`.
    - Supports maximum width/height and tooltip/URL metadata (via `AbstractXYAnnotation`).
- **Title** ([see Title](../title/title_base.md))
    - Abstract superclass for anything that can be drawn as a block on a chart (e.g., `LegendTitle`, `TextTitle`, `ImageTitle`).
    - The encapsulated block drawn at the annotation location.
- **RectangleAnchor** ([see RectangleAnchor](../util/geometry_and_alignment_utilities.md))
    - Used to determine how the `Title` block aligns to the specified coordinate (e.g., CENTER, TOP_RIGHT).
- **XYCoordinateType** ([see XYCoordinateType](../util/rotational_and_axis_constants.md))
    - Specifies whether annotation coordinates are interpreted as RELATIVE (fractional, 0–1 within axis range) or DATA (absolute data space).

## XYTitleAnnotation Class Overview

**Fields:**
- `coordinateType` (`XYCoordinateType`): Determines interpretation of x, y as relative or absolute.
- `x`, `y` (`double`): Target location in plot coordinates.
- `maxWidth`, `maxHeight` (`double`): Sizing constraints on the annotation block.
- `title` (`Title`): The block/label to draw.
- `anchor` (`RectangleAnchor`): How to anchor the block relative to (x, y).

**Key Methods:**
- `draw(Graphics2D, XYPlot, Rectangle2D, ValueAxis, ValueAxis, int, PlotRenderingInfo)`
    - Computes the annotation position in Java2D, applies sizing, calls `title.arrange()` and `title.draw()`.
    - Handles mouse/interaction entities for tooltips and URLs.
- `setMaxWidth(double)`, `setMaxHeight(double)` — to impose maximum block size limits.
- `getTitle()`, `getX()`, `getY()`, `getCoordinateType()`, `getTitleAnchor()` — accessors.

## Data Flow and Rendering Process

```mermaid
sequenceDiagram
    participant P as XYPlot\n(render loop)
    participant A as XYTitleAnnotation
    participant T as Title
    participant G as Graphics2D
    P->>A: draw(...)
    A->>T: arrange(G, RectangleConstraint)
    A->>T: draw(G, Rectangle2D, BlockParams)
    T-->>A: Block may provide interactivity info
    A->>P: Add entity (tooltip/URL) if needed
```

- **Coordinate transformation**: Depending on `coordinateType`, (x, y) is transformed via axes and plot orientation to final (Java2D) position for annotation rendering.
- **Block arrangement:** The `Title` object is arranged (potentially resized to fit maxWidth/maxHeight) before being drawn at the computed rectangle.
- **Anchoring**: Alignment is adjusted based on the specified `RectangleAnchor`.

## Placement and Usage Patterns

To place a custom title at a specific relative position:
```java
Title legend = ...; // e.g., new LegendTitle(...)
XYTitleAnnotation annotation = new XYTitleAnnotation(0.5, 0.9, legend, RectangleAnchor.CENTER);
plot.addAnnotation(annotation);
```

- For absolute positioning (in data units), set the coordinateType to DATA using the corresponding constructor or by subclassing/modifying the instance.

## Example: Annotating a Chart

```java
// Assume 'plot' is an XYPlot
LegendTitle legend = new LegendTitle(renderer);
XYTitleAnnotation legendAnnotation = new XYTitleAnnotation(0.97, 0.97, legend, RectangleAnchor.TOP_RIGHT);
legendAnnotation.setMaxWidth(0.18); // constrain legend size to 18% of plot width
plot.addAnnotation(legendAnnotation);
```

## Process Flow with Interactions

```mermaid
flowchart LR
    start([User adds XYTitleAnnotation to plot]) --> add[plot.addAnnotation(XYTitleAnnotation)]
    add --> loop["XYPlot render loop"]
    loop --> call[XYTitleAnnotation.draw(graphics, plot, dataArea, ...)]
    call --> arrangeTitle[Title.arrange(...)]
    arrangeTitle --> placeBlock[Calculate coordinates, anchor, and bounds]
    placeBlock --> renderTitle[Title.draw(...)]
    renderTitle --> end([Annotation and block are visible, interactive])
```

## Related Modules and References

- [Annotations Overview](../annotations.md)
- [AbstractXYAnnotation Base](abstract_xy_annotation.md)
- [XYPlot Structure](../plot/xy_plot.md)
- [Title Interface and Concrete Titles](../title/title_base.md)
- [Geometry Utilities (RectangleAnchor)](../util/geometry_and_alignment_utilities.md)
- [Coordinate Types](../util/rotational_and_axis_constants.md)

## Summary

`XYTitleAnnotation` is the bridge between the general block title framework and the flexible, coordinate-aware annotation architecture for XYPlots. It plays a vital role in high-quality scientific, engineering, and business charting by enabling precise, dynamic block placement anywhere in chart data space.
