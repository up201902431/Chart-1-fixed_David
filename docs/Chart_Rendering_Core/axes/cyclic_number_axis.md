# CyclicNumberAxis (Chart_Rendering_Core/axes/cyclic_number_axis.md)

## Introduction

`CyclicNumberAxis` is a specialized axis type in the JFreeChart library, designed to handle cyclic or periodic data on chart axes. Unlike a standard `NumberAxis` (see [number_axis](number_axis.md)), which represents data in a linear range, a `CyclicNumberAxis` repeats after a defined period, making it ideal for domains such as time-of-day, angles (degrees/radians), or any data measured modulo a fixed period.

This documentation will explain the core concepts, architecture, process flows, and component interfaces around `CyclicNumberAxis`, making clear its place within the JFreeChart axis and rendering ecosystem.

---

## 1. Purpose and Core Functionality

The main goal of `CyclicNumberAxis` is to represent data that wraps around after a set interval—the *period*. Instead of the typical linear axis:

```
|-------------------------|
x0                       x1
```

A cyclic axis instead visualizes as:

```
|-------------|----------------|
previous cycle current cycle   next cycle
```

Features:
- **Periodicity:** Only a single period fits in one cycle of the axis view.
- **Cycle Bound:** Marks the start of a new cycle; can be offset.
- **Advance Line:** Optionally draws a line to indicate the transition from the previous cycle to the current.
- **Cyclic Ticks & Labels:** Handles overlapping tick labels at the cycle boundary.
- **Custom Mapping:** Supports mapping cycle bounds to the current or previous cycle.

Typical use-cases include clocks, angles, or modular data where values wrap.

---

## 2. Architecture and Component Relationships

### Key Properties/Fields

- `period`: Interval after which the axis "wraps around".
- `offset`: Optional start shift for the first cycle.
- `boundMappedToLastCycle`: Controls if the endpoint cycle bound is associated with the current or last cycle.
- `advanceLineVisible`, `advanceLinePaint`, `advanceLineStroke`: Controls visibility/style for the advance line at the cycle boundary.

### Relationship to Other Axis Types

`CyclicNumberAxis` is a subclass of `NumberAxis`, inheriting its behavior and adding periodic logic.

- **Parent Class**: `NumberAxis` ([number_axis](number_axis.md))  
  - Provides base rendering and tick/label management

#### Subcomponent — CycleBoundTick

- Specialized tick label to represent the cycle bound tick and manage anchor-point calculation at boundaries.

### Major Interactions

- **Rendering Subsystem**: Used in plots to draw cyclic axes and handle custom ticks and range mapping
- **Renderers**: Cyclic-aware renderers (like `CyclicXYItemRenderer`) use the axis to interpret and draw periodic data segments.
- **Data Range**: Always constrained so that the chart window's data range is no more than a period.

---

### Mermaid Diagrams

#### Class Hierarchy and Core Relationships

```mermaid
classDiagram
    NumberAxis <|-- CyclicNumberAxis
    CyclicNumberAxis o-- CycleBoundTick
    NumberAxis <|-- ValueAxis
    class NumberAxis {
        +tickUnit
        +range
        +isAutoTickUnitSelection()
        +setTickUnit()
        +setRange()
        +getRange()
        ...
    }
    class CyclicNumberAxis {
        +period
        +offset
        +advanceLineVisible
        +advanceLinePaint
        +advanceLineStroke
        +boundMappedToLastCycle
        +getCycleBound()
        ...
    }
    class CycleBoundTick {
        +mapToLastCycle
    }
```

#### Data Flow: Tick and Range Handling

```mermaid
flowchart LR
    A["Set period/offset"] --> B["setFixedAutoRange()/setPeriod()/setOffset()"]
    B --> C["Display axis"]
    C --> D{"Data in range [x0, x1]?"}
    D -- No --> E["Range truncated/expanded to period"]
    D -- Yes --> F["Compute cycleBound"]
    F --> G["Draw ticks via refreshTicksHorizontal/Vertical"]
    G --> H{"Tick at cycle boundary?"}
    H -- Yes --> I["Create CycleBoundTick with special anchors"]
    H -- No --> J["Create standard tick"]
```

#### Component Interaction in Rendering

```mermaid
sequenceDiagram
    participant Plot as Plot
    participant Axis as CyclicNumberAxis
    participant Renderer as CyclicXYItemRenderer
    Note over Plot,Axis: Plot uses CyclicNumberAxis as its ValueAxis
    Plot->>Axis: setRange() / setPeriod()
    Plot->>Axis: draw() with plot/data area
    Axis->>Renderer: getTickUnit(), getCycleBound()
    Axis->>Axis: refreshTicksHorizontal / Vertical()
    Axis->>Axis: valueToJava2D(), java2DToValue()
    Renderer->>Axis: map data points (data value --> Java2D, modulo period)
    Axis->>Plot: Provide tick positions & labels
```

---

## 3. Integration: How CyclicNumberAxis Fits in the System

- **Axes Module:**  
  Part of advanced axis types in [Chart_Rendering_Core/axes.md](axes.md), alongside [ModuloAxis](modulo_axis.md) and [NumberAxis](number_axis.md).
- **Plots:**  
  Used in any plot type that requires cyclic scaling, often paired with a renderer that recognizes and visually manages cycling data (e.g., highlight new/old cycles).
- **Renderers**:  
  Cyclic-aware renderers, such as `CyclicXYItemRenderer` ([renderer_xy/cyclic_xy_item_renderer.md](../renderer_xy/cyclic_xy_item_renderer.md)), utilize `CyclicNumberAxis` to interpret and correctly render data that wraps.
- **UI/Editors:**  
  Axis configuration UIs and editors may expose period/offset properties.
- **Serialization:**  
  Supports custom serialization to store paint and stroke settings.

---

## 4. Process Flows

### Setting Up a CyclicNumberAxis

1. Instantiate with period and (optionally) offset.
2. Configure axis properties (labels, advance line, formatting).
3. Assign to a plot as its value axis.
4. (Optionally) Use with a cyclic-aware renderer.
5. On data/plot updates, axis recomputes tick positions and cyclic mapping.
6. Drawing of the axis automatically draws special tick labels at the cycle boundary and, if enabled, the advance line.

---

## Further Reading / Related Modules

- [NumberAxis](number_axis.md): Base numeric axis functionality
- [ValueAxis](value_axis.md): General axis utilities and methods shared by all value axes
- [ModuloAxis](modulo_axis.md): Another approach to modulo-wrapped data, but with different semantics
- [CyclicXYItemRenderer](../renderer_xy/cyclic_xy_item_renderer.md): Renderer designed for use with cyclic axes
- [axes.md](../axes.md): Overview of all axis types in JFreeChart

---

## Summary

`CyclicNumberAxis` enhances the JFreeChart axis system by enabling modular, periodic axis behavior—essential for accurate visualization of cyclic data. By subclassing `NumberAxis` and adding period/offset, custom tick and label management, and rendering features like the advance line and boundary ticks, it fits seamlessly into JFreeChart’s extensible charting architecture. 

For interface details, usage examples, and advanced configuration scenarios, consult the related documentation pages listed above.
