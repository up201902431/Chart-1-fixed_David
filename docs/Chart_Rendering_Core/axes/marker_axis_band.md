# MarkerAxisBand (Chart_Rendering_Core/axes/marker_axis_band.md)

## Introduction

The `MarkerAxisBand` module provides a mechanism for visually highlighting regions along a numerical axis by rendering colored bands (interval markers) beneath the axis. This feature is particularly useful in emphasizing specific data ranges or event intervals, such as business hours, risk levels, or other categorized spans, within a chart. Bands can display both graphical fill and text labels, offering rich and informative context for viewers.

The band is typically used with a `NumberAxis` and is designed so that multiple markers (intervals) can be shown, each potentially with its own paint and label. This capability is vital for charts where additional context about ranges is needed, such as Gantt charts, time-based plots, or scientific visualizations.

---

## Core Functionality

### Main Class: `MarkerAxisBand`

- **Purpose:** To represent and render a band below a number axis, consisting of one or more interval markers, each with visual styling and optional labels.
- **Ownership:** The band is associated with an instance of [`NumberAxis`](number_axis.md).
- **Markers:** Each marker is an instance of `IntervalMarker`, which defines a bounded range, paint (color), label, and outline.

#### Key API

- `addMarker(IntervalMarker marker)` — Adds a marker (interval) to the band.
- `getHeight(Graphics2D g2)` — Calculates the vertical space required for the band (dependent on font, markers, and configured gaps).
- `draw(Graphics2D g2, Rectangle2D plotArea, Rectangle2D dataArea, double x, double y)` — Renders all the interval markers in the band according to the axis scale, positioning, and appearance.

---

## Architecture and Component Relationships

### Component Structure

The following diagram illustrates how `MarkerAxisBand` fits into the axis rendering subsystem and relates to other components:

```mermaid
flowchart TD
  A["NumberAxis"] -- "owns/uses" --> B["MarkerAxisBand"]
  B -- "contains" --> C["IntervalMarker"]
  B -- "utilizes" --> D["Font"]
  B -- "uses rendering helpers" --> E["TextUtilities"]
  B -- "uses utilities" --> F["ObjectUtilities"]
  B -- "uses" --> G["RectangleEdge"]
```

#### Related Modules

- [`number_axis.md`](number_axis.md): Details about `NumberAxis`, the core type of axis for which bands are rendered.
- Plot marker types: See the plot markers ([marker.md](../plot/marker.md); [interval_marker.md](../plot/interval_marker.md)), as `MarkerAxisBand` specifically relies on `IntervalMarker`.
- Rendering helpers: See [TextUtilities](../../text.md) and utility classes in [util.md](../../util.md) for text and object comparison logic.

### Data Flow and Rendering Process

When a chart containing a banded axis is rendered:

```mermaid
sequenceDiagram
  participant Chart as Chart Rendering
  participant Axis as NumberAxis
  participant Band as MarkerAxisBand
  participant G2 as Graphics2D
  participant Data as DataArea

  Chart->>Axis: Render axis
  Axis->>Band: Call draw()
  Band->>Band: Compute band height
  Band->>Band: Iterate over IntervalMarkers
  Band->>G2: Fill and draw intervals
  Band->>G2: Draw labels in each interval
  Band->>Axis: Notify on updates (not shown)
```

---

## Process Flow

### Rendering Steps

1. **Band Height Calculation:**  
   `MarkerAxisBand` computes the total height of the band using font metrics and specified gap values (inner/outer, top/bottom).

2. **Interval Mapping and Clipping:**  
   For each `IntervalMarker`, its start and end values are restricted to the axis data range. These values are mapped into pixel coordinates for drawing.

3. **Drawing the Band:**  
   For each marker:
   - The interval is filled with the marker's specified paint and alpha compositing.
   - An outline is drawn.
   - The label string is rendered centered within the interval, using specified font and alignment helpers.

4. **Label Rendering:**  
   `TextUtilities` (see [text.md](../../text.md)) is used for accurate string bounds measurement and drawing inside rectangles.

---

## Module Integration

`MarkerAxisBand` is an integral part of the axis rendering infrastructure provided in the [axes.md](../axes.md) module. Its core goal is to augment `NumberAxis` with a feature-rich mechanism for marking contextual information visually aligned with the axis scale.

- **Dependency on Axis:** The band needs a `NumberAxis` for scaling and value-pixel transformations. All intervals are expressed in axis value coordinates.
- **Usage in Plots:** Plots (such as [`CategoryPlot`](../plot/category_plot.md) and [`XYPlot`](../plot/xy_plot.md)) can incorporate axes with bands to enhance data expressiveness.
- **Paint and Labeling:** Individual `IntervalMarker` objects configure the color, outline, alpha, and label for each region in the band.

Refer to related axis types in the [axes.md](../axes.md) documentation for more about axis and band combinations.

---

## Sample Diagram: Band and Marker Composition

```mermaid
flowchart LR
  axis["NumberAxis"]
  band["MarkerAxisBand"]
  marker1["IntervalMarker 1"]
  marker2["IntervalMarker 2"]

  axis --|owns| band
  band --|contains| marker1
  band --|contains| marker2
```

---

## Additional References

- **Detailed NumberAxis documentation:** [number_axis.md](number_axis.md)
- **Plot interval marker usage:** [interval_marker.md](../plot/interval_marker.md)
- **Text rendering:** [../../text.md](../../text.md)
- **Other axis band types and layout details:** [axes.md](../axes.md)

---

## Summary

The `MarkerAxisBand` module brings visual depth and contextual annotation to number axes in JFreeChart by allowing developers to define, manage, and render colored and labeled intervals directly on the axis. Through tight integration with `NumberAxis`, interval markers, and utility helpers, it offers a flexible and powerful means to accentuate key ranges in your charts.

---

**See also:**  
- [Category Axis Bands and Variants](category_axis.md)  
- [Plot Markers and Intervals](../plot/marker.md)  
- [General Axis Layout and Rendering](axes.md)
