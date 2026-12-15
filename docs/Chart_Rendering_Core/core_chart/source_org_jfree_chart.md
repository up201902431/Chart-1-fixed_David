# Core Chart Module: source_org_jfree_chart

This document provides the system-level overview and architectural documentation for the `source_org_jfree_chart` module within the JFreeChart chart rendering core. It links together foundational components responsible for chart instantiation, display integration, color/palette management, and event handling in the Java charting infrastructure.

---

## Purpose and Scope

The purpose of this module is to provide the essential chart creation, presentation, and event-handling primitives required for interactive and exportable Java charts.

Key functions include:
- Creating and configuring all standard chart types (via `ChartFactory`)
- Standardizing color palette usage (`ChartColor`)
- Providing frames and panels for chart display (`ChartFrame` and siblings)
- Facilitating event-driven interactivity (mouse listeners/events)
- Supporting image-based rendering and selection state management

> **Note:** This module is part of a larger charting system that integrates with Plot/Renderer APIs, axis systems, the [core dataset model](../../../../Data_Model_and_Sources/data-core.md), and UI containers such as `ChartPanel`. 

---

## Architecture Overview

```mermaid
flowchart TD
  subgraph Core_Chart_Module [source_org_jfree_chart]
    ChartFactory
    ChartColor
    ChartFrame
    ChartMouseEvent
    ChartMouseListener
    BufferedImageRenderingSource
  end
  ChartFactory -- "creates, configures" --> JFreeChart
  ChartColor -- "provides palettes to" --> ChartFactory
  ChartFrame -- "displays" --> JFreeChart
  ChartMouseEvent -- "propagates user interaction from" --> ChartPanel
  ChartMouseListener -- "receives" --> ChartMouseEvent
  BufferedImageRenderingSource -- "renders/export selection to" --> ChartImage
  JFreeChart -- "shown in" --> ChartPanel
  ChartPanel -- "is contained in" --> ChartFrame
  JFreeChart -- "manages" --> Plot
  Plot -- "uses" --> Renderer
  ChartEntity -- "represent targets in" --> ChartMouseEvent
```

---

## High-Level Functional Areas / Submodules

The module is separated into the following primary submodules (see referenced pages for details):

- **[Chart Creation & Color Utilities](source_org_jfree_chart/source_org_jfree_chart_factory_and_color.md):**
  - `ChartFactory`: The primary factory for standard chart types and theme management.
  - `ChartColor`: Provides the default palette for charts and color utilities for renderers.

- **[Event, Frame, and Rendering Infrastructure](source_org_jfree_chart/source_org_jfree_chart_events.md):**
  - `ChartMouseEvent`, `ChartMouseListener`: Provide event infrastructure for interactive chart panels and real-time GUI features.
  - `ChartFrame`: Swing frame for displaying charts in windows or panels.
  - `BufferedImageRenderingSource`: Enables off-screen rendering and maintains selection state in image exports.

> **View submodule pages above for detailed descriptions, class breakdowns, and component diagrams.**


---

## Relationships to Other System Modules

This module underpins most of the public-facing and UI-centric operations in the JFreeChart rendering pipeline and tightly integrates with:

- [Rendering, Theming, and Plotting](../source_org_jfree_chart_4.md)
- [JFreeChart class and plot structure](../source_org_jfree_chart_3.md)
- [Panel Integration](../source_org_jfree_chart_2.md)
- [Dataset sources and models](../../../../Data_Model_and_Sources/data-core.md)
- [Entity and Data selection APIs](../../entities.md), [General dataset utilities](../../../../Data_Model_and_Sources/general-dataset/core_dataset_interfaces_and_utilities.md)

---

## Example Usage Flow

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant Factory as ChartFactory
  participant Chart as JFreeChart
  participant UI as ChartPanel/ChartFrame
  participant Obs as ChartMouseListener
  Dev->>Factory: createBarChart(...)
  Factory->>Chart: configures new chart
  Factory->>ChartColor: applies palette/theme
  Chart->>UI: shown via ChartPanel / ChartFrame
  UI->>Obs: propagates ChartMouseEvent on user action
  UI->>BufferedImageRenderingSource: request rendering/export
```

---

## See Also / Deeper Dives

- [ChartFactory & Color utilities](source_org_jfree_chart/source_org_jfree_chart_factory_and_color.md)
- [Event/Frame/Image rendering infrastructure](source_org_jfree_chart/source_org_jfree_chart_events.md)
- [ChartPanel interaction and live rendering](../source_org_jfree_chart_2.md)
- [JFreeChart object, plots, and hierarchy](../source_org_jfree_chart_3.md)
- [Dataset model and selection state](../../../../Data_Model_and_Sources/data-core.md)

---
