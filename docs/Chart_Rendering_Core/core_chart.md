# Core Chart Module (`core_chart`) Overview

The `core_chart` module is the heart of the JFreeChart library, providing essential structures and APIs required for creating, rendering, displaying, and interacting with Java charts. This module orchestrates chart instantiation, rendering, theming, user events, display integration, and export capabilities, forming the central backbone around which the rest of the charting ecosystem is built.

---

## Purpose

- **Chart Creation:** Defines factories and utilities to instantiate all standard chart types, consistent palette management, and theme support.
- **Rendering & Export:** Implements engines for rendering charts, exporting and saving images, and collecting rendering metadata vital for embedding and automation.
- **Theming:** Supplies comprehensive facilities for color and style consistency through palettes and reusable chart themes.
- **Interactivity & Events:** Provides interactive panels, event and selection models, mouse/keyboard handlers, and clipboard/export integration.
- **UI Integration:** Connects chart logic to Swing containers (frames, panels), enabling application-level embedding and manipulation.

---

## Architecture Overview

The diagram below visualizes the structure and flow among `core_chart`'s principal components and their relationships to broader JFreeChart systems:

```mermaid
flowchart TD
    subgraph CoreChart["core_chart"]
        CF["ChartFactory / ChartColor"]
        EVT["Chart Events\n(Mouse/Listener)"]
        FRM["ChartFrame,\nChartPanel"]
        REND["Rendering, Export,\nImage Utilities"]
        JF["JFreeChart Core\n(Chart, Plot, Legend, Interfaces)"]
        THEME["Theming & Style"]
        INT["Interactivity &\nClipboard"]
    end

    %% Factory and color flow
    CF -- "creates/configures" --> JF
    CF -- "provides palettes to" --> JF

    %% UI
    FRM -- "contains/displays" --> JF
    FRM -- "manages" --> INT

    %% Rendering and export
    REND -- "exports images/metadata of" --> JF
    REND -- "provides info to" --> FRM

    %% Events flow
    EVT -- "propagates user interaction" --> INT
    INT -- "notifies listeners via" --> EVT
    INT -- "selects/export via" --> REND

    %% Theming
    THEME -- "applies style/theme to" --> JF
    THEME -- "provides style config for" --> FRM

    %% Data model/other modules
    JF -- "obtains data from" --- DM["Data Model (external)"]
    JF -.->|"uses"| EXT["Plot, Renderer, Axes, etc. (external)"]
```

---

## Submodule Structure and Key Components

For focused documentation and technical detail, refer to the following major segments:

- **[Chart Creation & Core Features, Factory, Palette, Events](core_chart/source_org_jfree_chart.md):**  
  Covers chart instantiation, palette management, event mechanisms, and frame integration.

- **[ChartPanel, Rendering Info, Theming, Clipboard Integration](core_chart/source_org_jfree_chart_2.md):**  
  Discusses interactive panels, rendering metadata, theming application, and clipboard/chart transfer.

- **[JFreeChart API, Interfaces, Image and Legend Utilities](core_chart/source_org_jfree_chart_3.md):**  
  Explains orchestration via `JFreeChart`, drawable/legend interfaces, and image export routines.

- **[Interactivity, Rendering Abstractions, StandardChartTheme](core_chart/source_org_jfree_chart_4.md):**  
  Details advanced interaction APIs, rendering sources for selection, and comprehensive theming.

---

## System Relationships

`core_chart` is tightly integrated with:

- **Rendering Systems:** (Plots, Renderers, Axes, Titles)
- **Dataset Models:** [See Data Model](../Data_Model_and_Sources/data-core.md)
- **Swing and GUI Containers:** Embeddable panels, frames, and UI integrations
- **Event & Interaction Frameworks:** For extensible, user-driven chart exploration

It connects all essential elements of chart rendering, display, and interactivity, acting as the keystone in the chart pipeline and UI system.

---

## Example Usage Flow

Here's a typical sequence of chart creation, theming, display, and interaction/export:

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant Factory as ChartFactory
  participant Chart as JFreeChart
  participant UI as ChartPanel/ChartFrame
  participant Theme as ChartTheme
  participant User as User/Mouse
  participant Clipboard

  Dev->>Factory: createBarChart(...)
  Factory->>Chart: configures chart instance
  Factory->>Theme: apply theme/palette
  Chart->>UI: embedded in ChartPanel/ChartFrame
  User->>UI: interacts (mouse, wheel, menu)
  UI->>Chart: forwards events (update/selection)
  UI->>Clipboard: export/copy chart image
```

---

## Further Reading / Documentation References

Explore these sub-sections for in-depth technical detail and architectural diagrams:

- [ChartFactory & Color/Events infrastructure](core_chart/source_org_jfree_chart.md)
- [Panel, Rendering Info, Theme, Clipboard](core_chart/source_org_jfree_chart_2.md)
- [JFreeChart class, interfaces, image and legend utilities](core_chart/source_org_jfree_chart_3.md)
- [User interaction, rendering abstractions, and StandardChartTheme](core_chart/source_org_jfree_chart_4.md)
- [Dataset and Model Integration (external)](../Data_Model_and_Sources/data-core.md)

---