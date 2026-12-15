# Category Anchor & TickType Enumerations

## Introduction

The `category_anchor_enum` module in the Chart Rendering Core's axes package provides enumerations and utility classes for handling key location logic within categories on axes, as well as tick type classification. 

This module defines:
- **`CategoryAnchor`**: an enumeration used to reference the start, middle, or end of a category interval along a categorical axis.
- **`TickType`**: an enumeration used to mark whether a tick is major or minor, commonly used in rendering axes with differentiated tick marks.

Both enumerations underpin category and tick computations in chart rendering, including label placement and tick formatting. Their influence is most visible in rendering logic for category axes, tick generation, and related chart drawing pipelines.

---

## CategoryAnchor

### Purpose and Core Functionality

- **`CategoryAnchor`** allows code to specify an anchor point within a category, impacting where labels, tick marks, and structural guides (like grid lines) are placed relative to categorical data.
- Choices are:
  - `START` – the start of the category interval,
  - `MIDDLE` – the midpoint of the category,
  - `END` – the end of the category interval.

Unlike regular Java enums, `CategoryAnchor` is a serializable singleton pattern (with `START`, `MIDDLE`, `END` as static instances), ensuring consistent references even during serialization.

### Example Usage

When drawing or calculating positions for labels or grid lines in a plot, the axis rendering logic computes x/y coordinates based on the specified `CategoryAnchor`, as seen in:

```java
public double getCategoryJava2DCoordinate(CategoryAnchor anchor,
                                          int category,
                                          int categoryCount,
                                          Rectangle2D area,
                                          RectangleEdge edge)
```
*(from [CategoryAxis](category_axis.md))*

---

## TickType

### Purpose and Core Functionality

- **`TickType`** is used throughout axis tick-generation code to distinguish between major and minor ticks, which often carry different styling and significance in chart rendering.
- Instances:
  - `MAJOR` – main ticks, generally labeled and prominent.
  - `MINOR` – interstitial ticks, typically smaller/unlabeled.

Like `CategoryAnchor`, follows the singleton pattern for correct serialization.

---

## Architecture & Component Relationships

```mermaid
flowchart TD
    CategoryAxis["CategoryAxis"]
    CategoryAnchor["CategoryAnchor\n(START/MIDDLE/END)"]
    TickType["TickType\n(MAJOR/MINOR)"]
    Tick["Tick"]
    CategoryTick["CategoryTick"]

    CategoryAxis -- uses anchor for position calc --> CategoryAnchor
    CategoryAxis -- generates ticks of type --> TickType
    CategoryAxis -- creates --> CategoryTick
    CategoryTick --|extends|--> Tick
```

- **CategoryAxis**: Consumes both `CategoryAnchor` and `TickType`; the core class interacting with these enums.
    - [Details on CategoryAxis](category_axis.md)
- **Tick** and **CategoryTick**: Ticks are managed by CategoryAxis, often referencing `TickType` and (for category axes) corresponding anchor positions.

---

## Data Flow and Usage in Rendering

### High-level Process

```mermaid
sequenceDiagram
    participant Plot as CategoryPlot
    participant Axis as CategoryAxis
    participant Renderer as ChartRenderer
    participant Anchor as CategoryAnchor

    Plot->>Axis: Request tick/label positions
    Axis->>Anchor: Use START/MIDDLE/END to determine coordinates
    Axis->>Renderer: Provide positions for drawing lines/labels
    Renderer->>Axis: Query Tick list with TickType
    Axis-->>Renderer: Return major/minor Tick objects
```

### Process Flow for Label Positioning

```mermaid
flowchart TD
    A["Start axis rendering"]
    B{"For each category"}
    C["Compute anchor position\n(CategoryAnchor)"]
    D["Create Tick (TickType)"]
    E["Render label/tick at coordinate"]

    A --> B
    B -- yes --> C
    C --> D
    D --> E
    B -- no --> F["Finish axis rendering"]
```

---

## How This Module Fits Into the System

- Both `CategoryAnchor` and `TickType` are fundamental utility enumerations, referenced by core axis classes. They do **not** provide business logic, but are **crucial for axis configurability and consistent rendering**.
- They are consumed most heavily in CategoryAxis ([see documentation](category_axis.md)), which utilizes them for:
    - Calculating positions for category labels and ticks
    - Handling varying tick types for customizable rendering

Other modules, including renderer and plot classes, will indirectly use these via the axes pipeline.

## Related Documentation

- [CategoryAxis](category_axis.md): Details how anchors and tick types are used in layout and drawing
- [Tick](tick.md) and [CategoryTick](../axes/number_tick_unit.md): Overview of tick representation
- [axes overview](../axes.md): See the complete axis subsystem

---

## Summary Table

| Class           | Purpose                                             | Used By         |
|-----------------|-----------------------------------------------------|-----------------|
| CategoryAnchor  | Specifies start, middle, or end within a category   | CategoryAxis, category label logic  |
| TickType        | Classifies tick as MAJOR or MINOR                   | All axis classes, particularly CategoryAxis  |
