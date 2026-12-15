# Date Tick Mark Position

## Introduction

The `DateTickMarkPosition` module in JFreeChart's chart rendering core defines where tick marks are placed within each time period on a date axis. This is critical for precise and customizable rendering of temporal data, as it allows developers to determine whether tick marks should appear at the start, middle, or end of each date interval (e.g., for days, months, years).

Tick mark positioning helps control the exact temporal reference of axis labels and improves the readability and accuracy of time-based charts. The module is used primarily by classes that handle date-based axes, ensuring consistency and configurability across the charting framework.

---

## Core Functionality

### 1. The `DateTickMarkPosition` enumeration class

**File**: `source/org/jfree/chart/axis/DateTickMarkPosition.java`

- Represents options for aligning tick marks in relation to the time period they represent.
- There are three singleton constants:
  - `START`: The tick mark is placed at the beginning of the period.
  - `MIDDLE`: The tick mark is placed at the midpoint.
  - `END`: The tick mark is placed at the end of the period.
- Implements value-based equality, custom string representation, and serialization logic to preserve singleton identity.

#### Example Use-case

A chart developer using a `DateAxis` (see [date_axis.md](date_axis.md)) can specify whether labels like "January 2024" appear beside the first, middle, or last day of January, adapting axis semantics to user expectations or data meaning.

---

## Architecture and Component Relationships

### Component Structure

- **DateTickMarkPosition**: Core enumerated "option" class for tick positions.
- **NumberTick** ([number_tick_unit.md](number_tick_unit.md)): Used for numeric axes; included as this module might be referenced by general tick mark logic.
- **TickUnitSource** ([tick_unit.md](tick_unit.md)): Abstract source of tick units, provided for interface completeness—DateTicks use similar infrastructure as NumberTicks.

> **Note:** Additional logic for date axis behavior, tick calculation, and rendering is implemented in [date_axis.md](date_axis.md) and [date_tick_unit.md](date_tick_unit.md).

---

### Dependency Diagram

```mermaid
flowchart TD
  A["DateTickMarkPosition"] -.->|Used for tick alignment| B["DateAxis"]
  B -.->|Uses| C["TickUnitSource"]
  B -.->|Creates| D["DateTick"]
  C -.->|Interface for| E["TickUnit"]
  D -.->|May interact with| F["NumberTick"]
  style A fill:#F8F2E5,stroke:#888
  style B fill:#CFE2F3,stroke:#357
  style D fill:#C1E1C1,stroke:#484
  style F fill:#E1DFEC,stroke:#948
```

- See [date_axis.md](date_axis.md) for the full `DateAxis` description
- See [tick_unit.md](tick_unit.md) for `TickUnit` and tick source explanations
- See [number_tick_unit.md](number_tick_unit.md) for `NumberTick`

### Data Flow and Usage

```mermaid
sequenceDiagram
  participant User as Chart User/API
  participant Chart as Chart/Plot
  participant Axis as DateAxis
  participant DTMP as DateTickMarkPosition

  User->>Chart: set date tick mark position (MIDDLE)
  Chart->>Axis: configure DateAxis (interval, tick units)
  Axis->>DTMP: use DateTickMarkPosition (START|MIDDLE|END)
  Axis-->>Chart: axis with labeled ticks
  Chart-->>User: rendered chart with labeled tick marks
```

#### Process Flow

1. User or application configures the tick mark position for a date axis via the API.
2. When rendering, the `DateAxis` class queries the `DateTickMarkPosition` instance to determine the location of each tick mark within its period.
3. This logic, combined with tick units from `TickUnitSource`, results in the accurate placement of time labels on the chart.

---

## Integration in the Chart Rendering System

`DateTickMarkPosition` is a low-level utility that integrates seamlessly into the broader axis and rendering subsystems:

- Used by [DateAxis](date_axis.md) for tick calculation and rendering
- Ensures consistent axis label semantics and conforms to user requirements
- Works in concert with tick unit selection ([tick_unit.md](tick_unit.md)), tick rendering ([tick.md](tick.md)), and data-to-position mapping ([date_tick_unit.md](date_tick_unit.md))

---

## Extending and Customizing

To customize tick mark position:
- Set via the chart or axis API (commonly by calling `setTickMarkPosition()` on a `DateAxis`).
- Can be dynamically changed to alter axis semantics without modifying other rendering logic.

---

## References to Related Modules

- [Date Axis and Time Handling](date_axis.md)
- [Date Tick Units](date_tick_unit.md)
- [Numeric Tick Marks](number_tick_unit.md)
- [Generic TickUnit and Sources](tick_unit.md)
- [Axis base and rendering logic](base_axis_core.md)
- [All axis types](../axes.md)

---

## Summary

The `DateTickMarkPosition` module embodies a simple but crucial configuration: the alignment of tick marks relative to time intervals. While the implementation is lightweight, its importance is foundational—enabling clear, semantic representations of time in charts.

For more detail on the use of tick marks in date axes, see the [DateAxis documentation](date_axis.md).
