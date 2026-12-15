# DateTickUnit – System Documentation

## Introduction

The `DateTickUnit` module of Chart Rendering Core provides a robust abstraction for representing "tick units" on a date axis, enabling consistent and flexible rendering of date- or time-based value labels on charts. It is a foundational piece for controlling the granularity and labelling on time series charts, which is essential for any visualization that displays dates along its axes.

This documentation covers the purpose, core functionality, architecture, component relationships, and interactions with the broader `axes` system. It provides references to related modules for further details.

---

## Overview of DateTickUnit

The main class, [`DateTickUnit`](#core-components), enables chart axes to be divided into logical date/time intervals (years, months, days, hours, etc). It builds on the general tick unit abstraction provided by [`TickUnit`](tick_unit.md) and specializes it for handling dates.

It supports different interval "types" (e.g. year, month, day), allows for multiples of these units (e.g. every 5 days), and can "roll" (cycle) by a different amount for fine-grained tick label placement when necessary. 

### Core Capabilities

- Abstracts a "unit" of date/time as a granularity for axis ticks.
- Supports standard units: YEAR, MONTH, DAY, HOUR, MINUTE, SECOND, MILLISECOND.
- Can specify a "multiple" of any given unit (e.g., every 2 months).
- Helper for adding, rolling, and formatting dates consistent with axis requirements.
- Integrates with axis rendering for tick placement, labelling, and serialization.

---

## Key Components and Their Relationships

### 1. `DateTickUnit`
- Extends [`TickUnit`](tick_unit.md), the general tick unit.
- Depends on:
  - [`DateTickUnitType`](date_tick_unit_type.md): Enum for unit types (year, month, day, etc).
  - `DateFormat`: For formatting tick labels.
  - `Calendar`, `TimeZone`: For temporal calculations.
  - [`ObjectUtilities`](../util.md): For equality and utility operations.

### 2. `DateTickUnitType`
- Enumeration class for valid unit types.
- Each value corresponds to a field in Java’s `Calendar`.
- See [`date_tick_unit_type.md`](date_tick_unit_type.md).

### 3. `TickUnit`
- The generic superclass handling simple tick values (not specific to dates).
- See [`tick_unit.md`](tick_unit.md) for shared concepts and methods.

---

### Architectural Relationship Diagram

```mermaid
flowchart TD
  TickUnit["TickUnit<br/>(Generic tick abstraction)"]
  DateTickUnitType["DateTickUnitType<br/>(Enum of date units)"]
  ObjectUtilities["ObjectUtilities"]
  DateTickUnit["DateTickUnit<br/>(This module)"]
  DateFormat["DateFormat (JDK)"]
  Calendar["Calendar / TimeZone (JDK)"]

  DateTickUnit --|extends| TickUnit
  DateTickUnit -- "uses" --> DateTickUnitType
  DateTickUnit -- "uses" --> DateFormat
  DateTickUnit -- "uses" --> Calendar
  DateTickUnit -- "uses" --> ObjectUtilities
```

> For details on these dependencies, refer to:
> - [TickUnit](tick_unit.md)
> - [DateTickUnitType](date_tick_unit_type.md)
> - [ObjectUtilities](../util.md)

---

## Data Flow and Process

### Tick Unit Construction, Usage, and Formatting

```mermaid
sequenceDiagram
  participant A as Chart/DateAxis
  participant B as DateTickUnit
  participant C as DateTickUnitType
  participant D as DateFormat
  participant E as Calendar

  A->>B: create DateTickUnit(type, multiple, formatter)
  B->>C: use DateTickUnitType (e.g., MONTH)
  B->>D: use DateFormat to format label
  B->>E: use Calendar for addToDate(), rollDate()
  B->>A: provide tick spacing, formatting, and date roll/add logic
```

### Data Flow In Practice

1. **Axis Setup:** A chart sets up an axis with a specific `DateTickUnit` (e.g., "1 month").
2. **Tick Placement:** The axis queries the tick unit for interval size, formatted label, and next tick date.
3. **Date Calculation:** The tick unit uses the type and multiple to move forward in time or format the tick label.
4. **Label Rendering:** Formatted dates are passed to rendering routines for display.

---

## Extensibility and Immutability

DateTickUnit is designed to be immutable to guarantee consistency in axis rendering and to allow for safe storage in ordered collections (e.g., for tick unit auto selection).

- Construction requires all parameters upfront (type, multiple, roll type, formatter).
- Standard units and field codes (`DateTickUnitType`, `Calendar`) allow for serialization and cross-system compatibility.

---

## Integration With Chart Rendering Core

`DateTickUnit` is typically used by the [`DateAxis`](date_axis.md) component for marking and labelling positions along the chart’s X or Y axes (typically time series). It is part of the axis labelling sub-system and interacts closely with tick rendering, date formatting, and zoom or pan operations.

See also:
- [`DateAxis`](date_axis.md): How date axes use tick units
- [`TickUnit`](tick_unit.md): Base class, for number and date tick units
- [`DateTickMarkPosition`](date_tick_mark_position.md): For further customizing date ticks

---

## Example Usage/Process Flow

```mermaid
flowchart LR
  Start["Chart Creation"]
  AxisSetup["Configure DateAxis"]
  SetUnit["Set DateTickUnit (e.g., MONTH, 1)"]
  Render["Render Chart"]
  LabelPlacement["Calculate/format tick labels"]
  Display["Display tick labels/ticks"]

  Start --> AxisSetup --> SetUnit --> Render --> LabelPlacement --> Display
```

---

## Core Components

### DateTickUnit

**Location:** `source/org/jfree/chart/axis/DateTickUnit.java`

#### Fields:
- `DateTickUnitType unitType`
- `int count`
- `DateTickUnitType rollUnitType`
- `int rollCount`
- `DateFormat formatter`

#### Key Methods:
- Constructors with various signatures for flexibility.
- `valueToString(double milliseconds)`/`dateToString(Date date)`: Formatting labels for axis ticks.
- `addToDate(Date base, TimeZone zone)`: Add interval to a date.
- `rollDate(Date base, TimeZone zone)`: Move date forward by roll count.
- `getCalendarField()`: Calendar field corresponding to this unit.
- Overridden `equals()` and `hashCode()`.
- toString() for debugging.

---

## References and Further Reading

- [TickUnit](tick_unit.md): Base class for tick units (number or date).
- [DateTickUnitType](date_tick_unit_type.md): Enumeration of possible date/time units.
- [DateAxis](date_axis.md): Usage context within chart axes.
- [Chart Rendering Core Axes Documentation](axes.md)
- [ObjectUtilities](../util.md): Equality and utility helpers.

---

## See Also

- For axis labelling and positioning: [DateTickMarkPosition](date_tick_mark_position.md)
- For overall chart axis management: [Base Axis Core](base_axis_core.md)
- For date formatting and parsing in the system: [`formatting_and_parsing_utilities`](../util/formatting_and_parsing_utilities.md)

---

## Summary

The `DateTickUnit` module provides the fundamental abstraction for date tick intervals on time-based chart axes within the Chart Rendering Core. It allows flexible, consistent, and locale-aware tick placement and labelling, seamlessly integrating with broader axis and chart rendering workflows.

---
