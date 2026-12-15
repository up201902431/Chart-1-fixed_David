# Axis Rendering State

## Introduction

The **Axis Rendering State** module encapsulates data structures and mechanisms to manage the state and lifecycle of axis rendering operations in chart plotting. It provides foundational classes that track rendering metadata, facilitate thread-safe axis drawing, and organize axes by plot edges for accurate placement and rendering within chart plots.

This module is a key part of the [Axes subsystem](../axes.md) in the chart rendering architecture, providing state containers used internally during the complex process of axis layout and drawing.

---

## Core Components

This module contains two core classes:

- **AxisCollection** (`source/org/jfree/chart/axis/AxisCollection.java`): Manages groupings of axes assigned to different edges (TOP, BOTTOM, LEFT, RIGHT) of a chart’s plot area.
- **AxisState** (`source/org/jfree/chart/axis/AxisState.java`): Captures and manipulates the state of a single axis during the drawing process (e.g., ticks, cursor position, max space usage).

---

## Detailed Documentation

### AxisCollection

**Purpose:**  
Organizes axes by the edge of the chart where they are to be rendered. This is used internally during chart drawing (mainly within chart plots) to ensure axes are grouped and drawn in the correct order and position.

**Core Responsibilities:**
- Maintains four lists corresponding to axes at each edge: top, bottom, left, and right.
- Provides accessors (`getAxesAtTop`, `getAxesAtBottom`, etc.) to retrieve axes for a given edge.
- Allows adding axes to a specific edge.

**Typical Usage:**  
AxisCollection is used internally by chart rendering subsystems, primarily in the plot layout and rendering phases. It is not typically used directly by end-users.

---

### AxisState

**Purpose:**  
Stores the rendering state for a single axis during a drawing operation, including tick marks, cursor position, and maximum size information needed for layout calculations.

**Core Responsibilities:**
- Tracks the *cursor position*, which represents the current logical position as the axis lays out its components (labels, tick marks, etc.).
- Maintains a list of *ticks*, holding label and tick mark metadata for the rendered axis.
- Records the *maximum width or height* consumed by elements of the axis during rendering, which can be used for subsequent layout adjustments.
- Provides cursor manipulation methods (move up, down, left, right) that are invoked as the rendering progresses through elements aligned to various plot edges.
- Ensures all axis state is safely encapsulated, allowing the same logical axis to be drawn in different threads (e.g., multiple chart outputs) without state collision.

**Thread Safety:**  
By storing axis state in a distinct object during rendering, it is possible to simultaneously render the same axis model to different outputs without data races or cross-thread contamination.

---

## Architecture & Component Relationships

Axis rendering in JFreeChart involves interactions across several modules:

- The [Axis](../axes/base_axis_core.md) model provides abstract API for all axis types.
- [Plots](../plot.md) and charts utilize `AxisCollection` to manage the axes attached to various edges.
- During rendering, each axis creates an `AxisState` instance to encapsulate its drawing state for the current operation.
- Axis tick marks, label calculations, and layout adjustments are coordinated through the `AxisState` as the chart output progresses.

---

### Diagram: Axis Rendering State in the Chart Rendering Pipeline

```mermaid
flowchart TD
  PA["Plot Area"] --> AC["AxisCollection"]
  AC -- "group axes by edge" --> ATOP["Axes @ TOP"]
  AC -- "group axes by edge" --> ABOT["Axes @ BOTTOM"]
  AC -- "group axes by edge" --> ALEFT["Axes @ LEFT"]
  AC -- "group axes by edge" --> ARIGHT["Axes @ RIGHT"]
  subgraph RENDER["Axis Rendering Thread"]
    direction TB
    AX["Axis instance"]
    AST["AxisState"]
  end
  ATOP -.-> AX
  ABOT -.-> AX
  ALEFT -.-> AX
  ARIGHT -.-> AX
  AX -- "create AxisState" --> AST
  AX -- "perform drawing; update state" --> AST
  AST -- "layout info (cursor, ticks, max)" --> PA
```

---

### Diagram: Component Interaction in Axis Rendering State

```mermaid
sequenceDiagram
  participant Plot as Plot/PlotArea
  participant AxisCollection
  participant Axis
  participant AxisState

  Plot->>AxisCollection: add(Axis, RectangleEdge)
  Plot->>AxisCollection: getAxesAt*( )
  AxisCollection->>Axis: returns relevant axes
  Axis->>AxisState: AxisState state = new AxisState()
  Axis->>AxisState: state.setCursor(...)
  Axis->>AxisState: state.setTicks(...)
  Axis->>AxisState: state.moveCursor(...)
  Axis->>AxisState: state.setMax(...)
  Note right of AxisState: Stores all per-render state
```

---

## Integration in the Overall System

- Used as a *utility/state* subsystem within the [Axes module](../axes.md).
- Supports all [Plot](../plot.md) and [Chart](../../core_chart/source_org_jfree_chart_3/core_interfaces_and_chart.md#jfreechart) types that utilize axes for rendering.
- Closely interacts with tick mark objects (`Tick`, `ValueTick`, etc.), which are stored in `AxisState.ticks`.
- Can be customized/extended for new axis layout policies or rendering behaviors.

For more details on how axes themselves are implemented and rendered, refer to:
- [Base Axis Core](../axes/base_axis_core.md)
- [Plot](../plot/plot_plot.md)
- [Tick and TickType](../axes/tick.md)

---

## Process Flow of Axis Rendering State

```mermaid
flowchart LR
  A["Begin Axis Rendering"] --> B["Create AxisState per Axis"]
  B --> C["Layout/Calculate Tick Positions"]
  C --> D["Update AxisState (cursor, ticks, max)"]
  D --> E["Draw Axis & Labels"]
  E --> F["Read AxisState for final positioning"]
  F --> G["Integrate with Plot Area for layout"]
```

---

## References

- [Axes module overview](../axes.md)
- [Base Axis Core](../axes/base_axis_core.md)
- [Plot module](../plot.md)
- [Tick types and tick management](../axes/tick.md)

---
