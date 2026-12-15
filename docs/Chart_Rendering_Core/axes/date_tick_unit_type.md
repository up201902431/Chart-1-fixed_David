# DateTickUnitType Module Documentation

## Introduction

The `DateTickUnitType` module in the Chart Rendering Core system defines a robust enumeration for various date-time units used in chart axis tick calculations. This abstraction allows axes to manage time-series data flexibly by representing units such as YEAR, MONTH, DAY, HOUR, MINUTE, SECOND, and MILLISECOND in a consistent and type-safe manner.

Crucial for time-based charts, `DateTickUnitType` enables the rendering system to generate ticks (gridlines and labels) corresponding to regular temporal intervals on a chart's date axis. By leveraging Java's `Calendar` fields, it ensures compatibility with standard Java date-time operations.

---

## Core Functionality

### The DateTickUnitType Class

**Key Features:**
- Enumerates supported calendar units (YEAR, MONTH, DAY, etc.) for tick intervals.
- Associates each unit type with a `Calendar` field constant.
- Implements serialization mechanisms to maintain singleton property of each type.
- Provides type-safety and easier maintainability for date axis tick generation.

**API Overview:**
- Static members: `YEAR`, `MONTH`, `DAY`, `HOUR`, `MINUTE`, `SECOND`, `MILLISECOND`
- Methods:
  - `getCalendarField()`: Returns the corresponding `Calendar` field.
  - `toString()`: Returns the unit type name.
  - `equals(Object obj)`: Type-safe equality check, supports singleton equivalence.
  - `readResolve()`: Serialization helper to guarantee correct deserialization.

**Usage Contexts:**
- Passed as parameters to `DateTickUnit` (see [date_tick_unit.md](date_tick_unit.md)) to specify the granularity of ticks on date axes.
- Utilized within the chart axis rendering logic to interpret time units and generate appropriately spaced ticks.

---

## Architecture and Component Relationships

### Architectural Role

`DateTickUnitType` is part of the axes subsystem and directly supports date/time axis rendering. Its main consumer is the `DateTickUnit` class, which manages concrete tick intervals for date axes.

#### Key relationships:

- **DateTickUnitType**
    - ↓ consumed by → **DateTickUnit**: Specifies the tick interval's temporal unit.
    - ↓ context of use → **DateAxis**: Date axes use tick units to determine tick placement and formatting.
    - Utilizes Java's [`Calendar`](https://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html) for field constants and manipulation.

#### Architecture Diagram

```mermaid
flowchart TD
    DateTickUnitType["DateTickUnitType (this module)"]
    DateTickUnit["DateTickUnit [see date_tick_unit.md]"]
    DateAxis["DateAxis [see date_axis.md]"]
    Calendar["Java Calendar"]
    
    DateTickUnitType -->|Used in ctor/fields| DateTickUnit
    DateTickUnit -->|Used in| DateAxis
    DateTickUnitType -->|Calendar mapping| Calendar
```

---

## Data Flow and Component Interactions

**Date-tick rendering process:**  
When a time-based chart requires an axis, these components interact as follows:

```mermaid
sequenceDiagram
    participant Client as Chart Renderer
    participant Axis as DateAxis
    participant TickUnit as DateTickUnit
    participant UnitType as DateTickUnitType
    participant Calendar as Calendar

    Client->>Axis: Request tick generation
    Axis->>TickUnit: Construct with UnitType (e.g., DateTickUnitType.MONTH, count)
    TickUnit->>UnitType: getCalendarField()
    TickUnit->>Calendar: Add <UnitType, count> to base date (tick calculation)
    Axis->>Axis: Place ticks at each interval, using TickUnit
```

**Key Flows:**
- Client requests chart rendering with time-based axis.
- `DateAxis` computes needed ticks by creating instances of `DateTickUnit`, specifying the unit type (from `DateTickUnitType`) and interval count.
- `DateTickUnit` uses the unit type (and underlying calendar field) to advance dates and determine tick positions via the Java Calendar API.

---

## Place in the Overall System

- **Subsystem:** Part of `axes` (`Chart_Rendering_Core/axes.md`)
- **Scope:** Used anywhere date/time axes are rendered.
- **Inter-module Links:**  
    - Consumed by [DateTickUnit](date_tick_unit.md)  
    - Used in high-level time axis [DateAxis](date_axis.md)  
    - Integrated into the overall chart rendering workflow ([Chart_Rendering_Core.md](../Chart_Rendering_Core.md))

---

## Extensibility and Maintenance

- Adding new temporal units (e.g., weeks) would require extension in both `DateTickUnitType` and supporting logic in consumers like `DateTickUnit` and axis renderers.
- Consistent use of `DateTickUnitType` prevents magic numbers and fosters type-safe, self-documenting code for time-based rendering.

---

## Related Modules and Further Reading

- [DateTickUnit](date_tick_unit.md) – Tick interval representation and arithmetic
- [DateAxis](date_axis.md) – Axis implementation for chronological data
- [TickUnit](tick_unit.md), [Tick](tick.md) – General tick infrastructure
- [Chart_Rendering_Core/axes.md](../axes.md) – Overview of axis system and types

---

## Appendix: DateTickUnitType Summary Table

| Static Field      | Calendar Field      | Used for             |
|-------------------|--------------------|----------------------|
| YEAR              | Calendar.YEAR      | Yearly intervals     |
| MONTH             | Calendar.MONTH     | Monthly intervals    |
| DAY               | Calendar.DATE      | Daily intervals      |
| HOUR              | Calendar.HOUR_OF_DAY| Hourly intervals    |
| MINUTE            | Calendar.MINUTE    | Minute intervals     |
| SECOND            | Calendar.SECOND    | Second intervals     |
| MILLISECOND       | Calendar.MILLISECOND| Millisecond intervals|

---

## Summary

The `DateTickUnitType` class is a foundational piece for time-based charting, empowering the axis system to handle temporal ticks in a structured, extensible, and interoperable manner.

---

*For more details about how ticks and axes work together in chart rendering, see the related documentation pages referenced above.*
