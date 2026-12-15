# CategoryAxis Module Documentation

## Introduction

The `CategoryAxis` module is a core component of the JFreeChart library, responsible for rendering and managing categorical axes in chart visualizations (primarily used in `CategoryPlot` charts such as bar charts, line charts, etc.). Unlike value axes that represent numerical or date-time ranges, a `CategoryAxis` divides the axis into discrete categories determined by the dataset.

This module is crucial for positioning, rendering, and customizing category labels, tick marks, and their associated features such as tooltips and per-category styles. It handles label layout, margins, and coordinates transformations from categorical values to screen coordinates.

For an overview of the entire axis package, see the [Axes module documentation](../axes.md).

---

## Core Functionality

The central class in this module is [`CategoryAxis`](source/org/jfree/chart/axis/CategoryAxis.java). It extends the abstract [`Axis`](base_axis_core.md) and implements mechanisms to:

- Reserve space and render the axis within a plot
- Generate and render tick marks for each category
- Manage category label formatting and positioning (including multi-line support)
- Support per-category font, paint (color), and tooltips
- Compute Java2D coordinates for categories and series within categories (critical for drawing bars or markers)
- Respond to axis configuration and layout changes

### Key Properties

- **Category Margins**: Controls spacing before the first, between, and after the last categories.
- **Label Customization**: Supports maximum lines per label, label width ratio, offsets, and per-category style overrides.
- **Category Label Tooltip**: Set per-category tooltips for enhanced interactivity.
- **Label Positioning**: Managed via [`CategoryLabelPositions`](category_label_positions.md) and [`CategoryLabelPosition`](category_label_positioning.md).

---

## Architecture and Component Relationships

The diagram below illustrates the main components and their relationships within the `CategoryAxis` module and their interaction with the broader chart rendering system:

```mermaid
flowchart TD
    A["CategoryAxis"] -->|extends| B["Axis"]
    A --> C["CategoryLabelPositions"]
    A --> D["CategoryLabelPosition"]
    A --> E["Plot (CategoryPlot)"]
    E --> F["CategoryDataset"]
    A --> G["AxisState"]
    A --> H["PlotRenderingInfo"]
    A --> I["CategoryLabelEntity"]
    A --> J["PaintUtilities"]
    A --> K["TextBlock"]

    subgraph Core Data/Renderer
        F
    end

    subgraph Tick & Layout
        G
        C
        D
        K
    end

    subgraph Rendering Support
        J
        I
        H
    end

    subgraph Plot Integration
        E
    end
```

**Component Summary**:
- **Axis**: [base_axis_core.md] - Abstract base for all axis types; provides core properties and methods for axis rendering.
- **CategoryLabelPositions/CategoryLabelPosition**: [category_label_positions.md], [category_label_positioning.md] - Specify how labels are placed and aligned.
- **AxisState**: Tracks layout and tick metrics during rendering.
- **Plot (especially CategoryPlot)**: [../../plot/category_plot.md] - The host for axes and orchestrator for drawing; provides access to `CategoryDataset`.
- **CategoryLabelEntity**: Enables mouse event support for tooltips and interactivity.
- **PaintUtilities**: [../../util/paint_and_shape_utilities.md] - Utility for style equality and color management.
- **TextBlock**: Handles multi-line text and font alignment in labels.

---

## Data Flow and Process Overview

Below is a high-level view of how `CategoryAxis` collaborates with other system components during the chart rendering lifecycle:

```mermaid
sequenceDiagram
    participant App as Application
    participant Plot as CategoryPlot
    participant Axis as CategoryAxis
    participant Dataset as CategoryDataset
    participant Renderer as Renderer
    participant G2 as Graphics2D

    App->>Plot: Configure axes/dataset/renderer
    Plot->>Axis: setPlot(Plot) / configure()
    Plot->>Axis: draw(g2, cursor, plotArea, dataArea, edge, info)
    Axis->>Axis: reserveSpace(), refreshTicks(), drawTickMarks()
    Axis->>Axis: drawCategoryLabels()
    Axis->>Dataset: getCategoriesForAxis(this)
    Axis->>G2: draw axis line, tick marks, labels
    Axis->>Renderer: getCategorySeriesMiddle() for item positioning
    Axis-->>Plot: Return updated AxisState
    Plot->>Renderer: draw data items (bars, lines, etc.) at axis-provided locations
    Plot->>G2: Render full chart
```

---

## Component and API Highlights

### Main API Methods (CategoryAxis)

| Method | Description |
|--------|-------------|
| `setLowerMargin(double)` / `setUpperMargin(double)` | Set space before first and after last category |
| `setCategoryMargin(double)` | Set space between categories |
| `setMaximumCategoryLabelLines(int)` | Multi-line label support |
| `setCategoryLabelPositions(CategoryLabelPositions)` | Control label placement for each axis location |
| `setTickLabelFont(Comparable, Font)` / `setTickLabelPaint(Comparable, Paint)` | Style for individual category labels |
| `addCategoryLabelToolTip(Comparable, String)` | Attach tooltips to category labels (interactive charts) |
| `getCategoryJava2DCoordinate()` | Compute screen coordinates for a specific category |
| `getCategorySeriesMiddle()` | Compute center position for a series within a category (critical for bar/clustered plots) |

For more details and complete API, see the Javadoc and [CategoryAxis source code](source/org/jfree/chart/axis/CategoryAxis.java).

### Related Types

- [Axis](base_axis_core.md) – core axis functionality (visibility, labeling, event dispatch)
- [CategoryLabelPositions / CategoryLabelPosition](category_label_positions.md), (category_label_positioning.md) – all aspects of label positioning/orientation
- [CategoryPlot](../../plot/category_plot.md) – hosts the axis, organizes rendering and data assignment

---

## Example: Process Overview for Drawing a Category Axis

```mermaid
flowchart TD
    Start["Start: CategoryAxis.draw()"] --> Tick["Refresh Ticks"]
    Tick --> TickMark["Draw Tick Marks"]
    TickMark --> Labels["Draw Category Labels"]
    Labels --> AxisLabel["Draw Axis Label"]
    AxisLabel --> End["Finish"]
    Tick -->|fetch categories| Categories["Fetch Categories from Plot"]
    Labels -->|tooltips, style| Entities["Add CategoryLabelEntity"]
```

---

## How CategoryAxis Fits Into the Overall System

Category axes are typically rendered as the domain (x, "horizontal") axes in charts that visualize grouped or discrete data (bar charts, categorical line charts, Gantt, etc.). Each category corresponds to a group in the dataset; the axis manages all aspects of their spacing, labeling, and interaction.

A `CategoryAxis` always belongs to a [CategoryPlot](../../plot/category_plot.md), which assigns datasets ([Data_Model_and_Sources/category-dataset.md]), manages renderers ([renderer_category.md]), and invokes the axis's methods at various stages during layout and rendering.

For the overall rendering pipeline, see [Chart Rendering Core](../../core_chart.md) and [Plot module](../../plot/plot_plot.md).

---

## Further References

- [Base Axis Core Documentation](base_axis_core.md)
- [Category Plot Documentation](../../plot/category_plot.md)
- [Category Label Positions](category_label_positions.md)
- [Category Dataset Structure](../../../Data_Model_and_Sources/category-dataset.md)
- [Paint Utilities](../../util/paint_and_shape_utilities.md)

---

*This documentation provides a concise yet comprehensive guide to the CategoryAxis module in JFreeChart. For more advanced usage, see examples and additional feature modules in the repository.*
