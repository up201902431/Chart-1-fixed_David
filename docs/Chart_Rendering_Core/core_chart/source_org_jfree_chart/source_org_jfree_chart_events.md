# Chart Rendering Core – Events Submodule

This page documents the `source_org_jfree_chart_events` submodule of the Chart Rendering Core, which focuses on core event interaction and rendering support classes commonly used in event-driven chart rendering and interactivity.

---

## Overview

This module covers core infrastructure for event-driven chart rendering in the JFreeChart framework. It includes:

- Mouse event handling and propagation for charts (`ChartMouseEvent`, `ChartMouseListener`)
- Utility classes for managing chart displays in GUI frames (`ChartFrame`)
- Rendering source management for buffered image exporting and selection state association (`BufferedImageRenderingSource`)

These classes serve as the "glue" that lets interactive panels, chart frames, and export features participate in a consistent event and rendering ecosystem. They provide foundational event propagation and state management building blocks used throughout the chart rendering pipelines and user interface elements.

---

## Component Summary

| Class | Summary |
|-------|---------|
| [`ChartFrame`](#chartframe) | Swing frame for displaying charts, embedding a `ChartPanel` and supporting scrolling. |
| [`ChartMouseEvent`](#chartmouseevent) | Event indicating mouse activity in a chart-aware component, with references both to the chart and the affected entity. |
| [`ChartMouseListener`](#chartmouselistener) | Interface for listening to chart mouse events in a `ChartPanel`. |
| [`BufferedImageRenderingSource`](#bufferedimagerenderingsource) | Rendering source targeting a `BufferedImage`, supporting selection state management for datasets. |

This module is tightly integrated with sibling components such as `ChartPanel`, `JFreeChart`, and chart entity infrastructure.

---

## Architectural Context

```mermaid
flowchart TB
  subgraph A["Application UI"]
    CF["ChartFrame"]
    CP["ChartPanel"]
  end
  subgraph B["Rendering and Event Core"]
    BI["BufferedImageRenderingSource"]
    CME["ChartMouseEvent"]
    CML["ChartMouseListener"]
  end
  subgraph C["Chart Model"]
    JC["JFreeChart"]
    DE["Dataset"]
    DAS["DatasetAndSelection"]
    DSS["DatasetSelectionState"]
    CE["ChartEntity"]
  end

  CF --embeds--> CP
  CP --contains--> JC
  CP --notifies--> CML
  CP --fires--> CME
  CME --references--> JC
  CME --references--> CE
  BI --manages--> DSS
  BI --references--> DE
  BI --uses--> DAS

  classDef highlight fill:#eee,stroke:#999,stroke-width:2px;
  class BI,CME,CML highlight;
```

---

## Data Flow & Component Interaction

```mermaid
sequenceDiagram
  participant User as User
  participant ChartFrame
  participant ChartPanel
  participant JFreeChart
  participant ChartMouseListener
  participant ChartMouseEvent
  participant ChartEntity

  User->>ChartFrame: Display new chart
  ChartFrame->>ChartPanel: Embed chart panel
  ChartPanel->>JFreeChart: Set chart model
  User->>ChartPanel: Mouse event (click, move, etc.)
  ChartPanel->>ChartEntity: Determine affected entity
  ChartPanel->>ChartMouseEvent: Create event (w/ chart & entity)
  ChartPanel->>ChartMouseListener: Notify listeners (chartMouseClicked, chartMouseMoved)
  ChartPanel->>JFreeChart: Drawing / exporting requests
```

---

## Component Documentation

### ChartFrame

**Purpose:**  
Swing `JFrame` providing standalone chart display. Encapsulates a `ChartPanel` for rendering (`JFreeChart`) and optionally embeds it in a scrollpane.

**Key Responsibilities:**
- Host charts as windows in desktop applications
- Provide access to the live `ChartPanel`
- Control basic window management (e.g., close on dispose)

**Dependencies:**  
- [`ChartPanel`](../source_org_jfree_chart_2.md) (main chart viewer component)
- [`JFreeChart`](../source_org_jfree_chart_3.md) (visual/plot model)

**References:**  
See [ChartPanel](../source_org_jfree_chart_2.md) for a detailed breakdown of the embedded chart viewer.

---

### ChartMouseEvent

**Purpose:**  
Represents a mouse event occurring within a chart, carrying information about the chart, Java mouse event, and underlying chart entity (such as a data point, axis, or legend entry).

**Key Responsibilities:**
- Encapsulate chart-specific mouse interactions (click, hover, etc.)
- Provide context (chart, triggering event, affected chart entity)
- Serializable for event frameworks

**Dependencies:**  
- [`ChartEntity`](../../entities.md) (target of mouse action)
- [`JFreeChart`](../source_org_jfree_chart_3.md) (chart under interaction)

**Typical Usage:**  
Automatically fired by [`ChartPanel`](../source_org_jfree_chart_2.md) when the user interacts with a chart visual.

---

### ChartMouseListener

**Purpose:**  
Event listener interface for receiving `ChartMouseEvent` notifications from a chart-aware UI (e.g., a `ChartPanel`).

**Methods:**
- `chartMouseClicked(ChartMouseEvent event)`
- `chartMouseMoved(ChartMouseEvent event)`

**Implementation note:**  
A class interested in chart mouse events implements this interface and registers with a chart viewer (such as `ChartPanel`). Each method receives a `ChartMouseEvent` detailing the interaction.

---

### BufferedImageRenderingSource

**Purpose:**  
Provides rendering operations onto a `BufferedImage`, managing dataset selection states to track user or application-driven selections in exported or analyzed images.

**Key Responsibilities:**
- Wrap/hold a `BufferedImage` for renderer use
- Offer a method to create a `Graphics2D` from the contained image
- Manage selection state per `Dataset` (for interactive features, even in non-GUI contexts)

**Dependencies:**  
- `Dataset`, `DatasetAndSelection`, `DatasetSelectionState` from the data model
- Links rendering output back to the chart model and selection states

**Typical usage:**
- Used internally by `JFreeChart`'s image export methods
- Allows downstream modules to associate selection highlights/annotations with chart image exports

---

## Module Fit in Overall System

This module bridges the display-independent (data/model) and display-dependent (user interface) segments of the JFreeChart ecosystem:

- It abstracts interaction (`ChartMouseEvent`, `ChartMouseListener`) so that both interactive GUIs and exported outputs can propagate or respond to events in a uniform way.
- It manages selection and rendering source mechanics, making it possible to keep track of user or programmatic selections, even outside of real-time GUIs (e.g., during batch exports).
- It enables reusable, compositional user interfaces for charts.

This forms the core eventing and rendering backbone underlying the chart panel, mouse/interaction handling, and graphics/image backends within the framework.

---

## Related Documentation

- For details on chart entity identification, see [entities](../../entities.md).
- For data model and selection state infrastructure, see [general dataset documentation](../../../../Data_Model_and_Sources/general-dataset/core_dataset_interfaces_and_utilities.md).
- For details about the core chart panel, see [source_org_jfree_chart_2](../source_org_jfree_chart_2.md).
- For main chart visual and plot mechanics, see [source_org_jfree_chart_3](../source_org_jfree_chart_3.md).

---
