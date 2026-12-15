# source_org_jfree_chart_4 Module Documentation

## Introduction and Purpose

The `source_org_jfree_chart_4` module is a fundamental part of JFreeChart’s chart rendering and interaction core. It encapsulates advanced user interaction capabilities, rendering source abstractions, and a comprehensive chart theming mechanism. These functionalities extend chart panels with interactive features, ensure systematic handling of dataset selections and graphics contexts, and enable consistent and reusable styling for all charts via theming infrastructure.

This module is a sibling to other core chart modules (see [core_chart](../core_chart.md)), and works in concert with modules focused on panels, rendering, plot types, axes, and chart data. Its architecture ensures charts are not only visually appealing and consistent, but highly interactive and adaptable to user-driven exploration and editing.

---

## Architecture Overview

```mermaid
flowchart TD
    subgraph User Interface
      ChartPanel
      PolarChartPanel
      MouseWheelHandler
    end
    subgraph Theme Layer
      StandardChartTheme
    end
    subgraph Rendering API
      RenderingSource
    end
    ChartPanel --> MouseWheelHandler
    PolarChartPanel -.->|"extends"| ChartPanel
    ChartPanel ..|> RenderingSource
    ChartPanel -->|"styled by"| StandardChartTheme
    PolarChartPanel -->|"styled by"| StandardChartTheme
    MouseWheelHandler -->|"notifies"| ChartPanel
    ChartPanel -->|"renders"| JFreeChart
    JFreeChart -- "theme applies to" --> StandardChartTheme
```

- **ChartPanel** and **PolarChartPanel** provide the main chart visualization surface and UI, with PolarChartPanel specializing for polar plots.
- **MouseWheelHandler** enables user-driven zooming/panning via mouse wheel actions.
- **RenderingSource** abstracts rendering sources for pluggability and selection support.
- **StandardChartTheme** supplies a rich theming system, offering consistent and centralized styling for all chart elements.

---

## Sub-modules and High-level Functionality

### 1. [source_org_jfree_chart_4_interaction](source_org_jfree_chart_4/source_org_jfree_chart_4_interaction.md)
- **Purpose:** Collects the interactive chart UI components (e.g., `MouseWheelHandler`, `PolarChartPanel`) and the rendering source API used for selection rendering.
- **Contents:**
  - `MouseWheelHandler`: Handles mouse wheel events for zooming and custom plot manipulations. Integrates with plots implementing `Zoomable` and `PiePlot`, and respects axis zoomability settings.
  - `PolarChartPanel`: Extends `ChartPanel` for polar plots, providing polar-specific popup menu actions (zoom, auto range), and type-safety for chart embedding.
  - `RenderingSource`: (Merged here due to module organization) An interface contract for components providing graphics contexts and per-dataset selection within rendering UIs. Used throughout rendering flows of ChartPanel and related components.
- **See sub-module for detailed class diagrams, sequence flows, and integration notes.**

### 2. [source_org_jfree_chart_4_theme](source_org_jfree_chart_4/source_org_jfree_chart_4_theme.md)
- **Purpose:**
  - Provides the `StandardChartTheme` implementation, enabling configurable and reusable styling/themes for charts.
- **Contents:**
  - `StandardChartTheme`: The central theme class, encapsulating fonts, colors, rendering attributes, and enabling both programmatic and pre-defined themes ("JFree", "Darkness", "Legacy"). Interfaces with all major chart structures to apply consistent design, and supplies customizable hooks for developers to craft custom themes.
- **See sub-module for class structure, application flow, theming coverage, and code examples.**

---

## Module Relations and System Fit

- ChartPanel, ChartRenderingInfo, ChartTheme, ChartTransferable and more in [source_org_jfree_chart_2](source_org_jfree_chart_2.md) provide the core panel and interaction scaffolding for charts.
- See [Plot](../../plot/plot_plot.md), [Renderer](../../renderer/core_renderer_base/abstract_renderer.md), [Axes](../../axes.md), and [Legend/Title](../../title.md) for chart structure, rendering, and descriptive styling/logic.
- Data-driven chart interactivity and selection-state flows connect closely with the [Data Model](../../../../Data_Model_and_Sources/data-core.md) and [general-dataset interfaces](../../../../Data_Model_and_Sources/general-dataset/core_dataset_interfaces_and_utilities.md).
- For interactive overlays and region selection see [chart_panel](../../chart_panel.md).
- Theming utilizes utilities and enums from the [util](../../util.md) module.

---

## Visual Documentation

### Sub-module and Component Structure

```mermaid
flowchart LR
    source_org_jfree_chart_4
      -->|"Interaction & Rendering Source"| source_org_jfree_chart_4_interaction
      -->|"Theming"| source_org_jfree_chart_4_theme
```

### Example - Mouse Wheel Interaction Sequence

```mermaid
sequenceDiagram
    participant User
    participant ChartPanel
    participant MouseWheelHandler
    participant JFreeChart
    participant Plot
    participant Zoomable
    participant PiePlot

    User->>ChartPanel: mouse wheel event
    ChartPanel->>MouseWheelHandler: mouseWheelMoved(e)
    MouseWheelHandler->>JFreeChart: getChart()
    JFreeChart->>Plot: getPlot()
    alt plot instanceof Zoomable
        MouseWheelHandler->>Zoomable: zoomDomainAxes()/zoomRangeAxes()
    else plot instanceof PiePlot
        MouseWheelHandler->>PiePlot: handleMouseWheelRotation(e.getWheelRotation())
    end
```

### How Theming is Applied

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Theme as StandardChartTheme
    participant Chart as JFreeChart
    participant Plot
    participant Renderer
    participant Title
    participant Axis

    Dev->>Theme: set fonts, colors, painters...
    Dev->>Theme: apply(Chart)
    Theme->>Chart: setBackgroundPaint(), getTitle(), getSubtitleCount()
    Theme->>Title: setFont(), setPaint()
    Theme->>Plot: applyToPlot()
    alt Each plot type
        Theme->>Plot: setDrawingSupplier(), setPaints()
        Theme->>Axis: applyToAxis()
        Theme->>Renderer: applyToRenderer()
    end
```

---

## Further Reading

- [Interactive Handlers & RenderingSource Sub-module](source_org_jfree_chart_4/source_org_jfree_chart_4_interaction.md)
- [Theming Sub-module (StandardChartTheme)](source_org_jfree_chart_4/source_org_jfree_chart_4_theme.md)
- [ChartPanel, Chart Rendering Info, and Related Core APIs](source_org_jfree_chart_2.md)
- [Plot Architecture](../../plot/plot_plot.md)
- [Renderer Base](../../renderer/core_renderer_base/abstract_renderer.md)
- [Data Model](../../../../Data_Model_and_Sources/data-core.md)
- [Chart Panel Extensions](../../chart_panel.md)
- [Utility Library](../../util.md)
