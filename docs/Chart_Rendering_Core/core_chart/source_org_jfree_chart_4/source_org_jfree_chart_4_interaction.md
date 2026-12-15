# source_org_jfree_chart_4_interaction Module

## Introduction

The `source_org_jfree_chart_4_interaction` module forms a key part of the interactive charting experience in the JFreeChart library. It provides core classes that handle chart user interactions, especially those specific to mouse events (such as mouse wheel zooming and panning) and specialized panels for polar plots. This module enhances the capabilities introduced at the [source_org_jfree_chart_4](../source_org_jfree_chart_4.md) module level by enabling user-driven navigation and selection on charts.

### Main Components
- **MouseWheelHandler**: Handles mouse wheel zoom functionality for chart panels, integrating seamlessly with both general `Zoomable` plots and `PiePlot` charts.
- **PolarChartPanel**: A specialized version of `ChartPanel` designed for polar plots, with custom interactions such as tailored zoom and auto range popup menu actions.
- **RenderingSource**: Defines a contract for providing graphical contexts and managing per-dataset selection state during rendering (supporting selection and editing features in interactive charts).

---

## Comprehensive Documentation

### Module Structure & Purpose

This module augments the interactive and rendering aspects of charts, especially in Swing-based UIs. It is responsible for:
- Managing mouse wheel events to intuitively zoom/pan charts (`MouseWheelHandler`).
- Offering an enhanced, context-aware UI component for polar charts (`PolarChartPanel`).
- Supporting rendering pipelines with selection state and custom graphics contexts (`RenderingSource`).

### How This Fits with the Overall System
- Integrates with the [ChartPanel](../source_org_jfree_chart_2.md) and `JFreeChart` ecosystem.
- Interacts with plot types, including `Zoomable` and `PiePlot`, extending their interactive capabilities.
- Provides interfaces (`RenderingSource`) used by renderers in the charting system for advanced selection and interaction (see also datasets, renderers, and core plotting [here](../../../../Data_Model_and_Sources/data-core.md), [here](../../../renderer.md), and [here](../../../plot.md)).

### Class Relationships & Key Interactions

#### Class Diagram
```mermaid
classDiagram
  ChartPanel <|-- MouseWheelHandler
  ChartPanel <|-- PolarChartPanel
  class MouseWheelHandler {
    +MouseWheelHandler(ChartPanel)
    +double zoomFactor
    +getZoomFactor()
    +setZoomFactor(double)
    +mouseWheelMoved(MouseWheelEvent)
  }
  class PolarChartPanel {
    +PolarChartPanel(JFreeChart, boolean)
    +setChart(JFreeChart)
    +createPopupMenu(...)
    +actionPerformed(ActionEvent)
  }
  class RenderingSource {
    <<interface>>
    +createGraphics2D()
    +getSelectionState(Dataset)
    +putSelectionState(Dataset, DatasetSelectionState)
  }

  class ChartPanel {
    +getChart()
    +addMouseWheelListener(MouseWheelListener)
    +isDomainZoomable()
    +isRangeZoomable()
    +translateScreenToJava2D(Point)
    +getChartRenderingInfo()
  }

  ChartPanel ..|> RenderingSource
  MouseWheelHandler ..> ChartPanel : interacts with
  PolarChartPanel ..|> ChartPanel
  MouseWheelHandler ..> Zoomable : uses for zoom logic
  MouseWheelHandler ..> PiePlot : uses for wheel rotate
```

#### Component Interaction (Sequence)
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

#### Data & Process Flow for Selection Rendering
```mermaid
flowchart TD
  RS["RenderingSource"] --> G2D["Graphics2D Context"]
RS --> SS["DatasetSelectionState"]
G2D --> Renderer
SS --> Renderer
```

---

## Main Class Responsibilities

### MouseWheelHandler
- Attaches to a `ChartPanel` and listens for mouse wheel events.
- Interprets wheel movement as zoom in/out commands when the plot supports zooming (`Zoomable`).
- Delegates mouse wheel rotation to `PiePlot` when showing a pie chart.
- Respects domain/range zoomability flags of the panel, ensuring user-intuitive behaviour.
- Ensures zooming only occurs within the data display region.

**Used by:**
- Chart interaction logic, specifically for [ChartPanel](../source_org_jfree_chart_2.md) and related UIs.
- Zoomable and PiePlot chart types ([see plot module](../../../plot.md)).

### PolarChartPanel
- A specialized panel for displaying `PolarPlot` charts, enhancing interaction.
- Customizes the popup menu, providing actions like "Polar Zoom In/Out" and "Polar Auto Range".
- Ensures only valid polar plots are embedded; throws if used with other plot types.
- Delegates zoom and range reset commands to the underlying `PolarPlot`.

**Used for:**
- Applications requiring polar coordinate chart visualization and interaction.
- Overriding general ChartPanel behaviour for polar-specific needs.
- Integration in UIs where polar charts are presented.

### RenderingSource
- Interface providing a way for rendering sources (like ChartPanel) to:
  - Supply a graphics context (`createGraphics2D`) for advanced interactions or selection visuals.
  - Track and set `DatasetSelectionState` objects on a per-dataset basis.
- Enables user-interactive chart editors, brushing, or selection highlighting.
- Supported by multiple chart rendering and editing components – see connections in [ChartPanel](../source_org_jfree_chart_2.md) and dataset/selection models in [the data model](../../../../Data_Model_and_Sources/data-core.md).

---

## Integration in System Architecture

### Architectural Overview
```mermaid
flowchart TD
  subgraph UI Layer
    ChartPanel
    PolarChartPanel
  end
  subgraph Interaction Layer
    MouseWheelHandler
  end
  subgraph Rendering Layer
    RenderingSource
  end
  ChartPanel -.-> |"implements"| RenderingSource
  ChartPanel --> MouseWheelHandler
  PolarChartPanel -.-> |"extends"| ChartPanel
  MouseWheelHandler --> |"updates via events"| ChartPanel
  ChartPanel --> |"renders"| JFreeChart
```

- **ChartPanel** is the main rendering/view container and acts as a `RenderingSource`.
- **MouseWheelHandler** augments the interaction capabilities by handling mouse wheel events and delegating zooming and panning.
- **PolarChartPanel** is a specialized view focused on polar charts, adapting standard zoom and range behaviour for `PolarPlot`.
- **RenderingSource** abstractly supports selection and rendering logic for any chart panel or custom view.

---

## Relations to Other Modules
- For general rendering logic, see [ChartPanel, ChartRenderingInfo, ChartTheme, ChartTransferable in source_org_jfree_chart_2](../source_org_jfree_chart_2.md).
- For basic plot and axis types, see [plot module](../../../plot.md) and [axes module](../../../axes.md).
- For chart and dataset structure, see [JFreeChart, ChartFactory, core chart classes](../source_org_jfree_chart.md) and [data-core](../../../../Data_Model_and_Sources/data-core.md).
- For advanced interaction such as selection overlays or brushing, see [chart_panel](../../../chart_panel.md).
- For detailed dataset/selection state handling, refer to [DatasetSelectionState and related data interfaces](../../../../Data_Model_and_Sources/general-dataset/core_dataset_interfaces_and_utilities.md).

---

## See Also
- [source_org_jfree_chart_4_theme](source_org_jfree_chart_4_theme.md) for chart theme handling.
- [ChartPanel and basic user interaction](../source_org_jfree_chart_2.md)
- [Plot and Renderers modules](../../../plot.md), (../../../renderer.md)
- [Data Model and Datasets](../../../../Data_Model_and_Sources/data-core.md)
