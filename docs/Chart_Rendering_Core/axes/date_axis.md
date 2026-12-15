# Date Axis (`DateAxis`) Documentation

The `DateAxis` class provides sophisticated handling and rendering of axes for charting date and time-based data. It enables charts to display "time on axis" with correctly positioned and formatted tick marks, making it indispensable for time series plots and any chart visualizing data as a function of dates.

---

## Overview

- **Module Role**: Specialized axis for plotting and formatting dates and times.
- **Component**: [source/org/jfree/chart/axis/DateAxis.java::DateAxis](#core-components)
- **Belongs to**: [axes module](./axes.md) of the Chart Rendering Core.
- **Key Features**:
  - Treats time as a continuous value (milliseconds since epoch).
  - Automatically manages tick units and labels for clarity.
  - Supports time zones, locales, date formatting, customizable tick positioning, and advanced timeline selection (e.g., trading days).
  - Integrates tightly with the chart plotting model and adapts to underlying dataset changes.

---

## Table of Contents

- [Key Functionality](#key-functionality)
- [Core Architecture](#core-architecture)
- [Component Interactions](#component-interactions)
- [Data Flow](#data-flow)
- [How DateAxis Fits the System](#how-dateaxis-fits-the-system)
- [References](#references)

---

## Key Functionality

- **Continuous Date Mapping**  
  Internally, dates are managed as numeric values (long milliseconds since 1-Jan-1970 midnight UTC). Rendering involves converting these numbers to date labels using a `DateFormat`.

- **Auto/Manual Tick Calculation**  
  - Supports auto-tick-unit selection, adjusting to avoid label overlap based on axis size and font metrics.
  - Can be set to a specific tick unit (e.g., "one day", "two months").
  - Supports minor tick marks for fine grid rendering.

- **Date Formatting and Localization**  
  - Option to override the default date formatter.
  - Full support for arbitrary time zones and locales.

- **Timeline Support**  
  - Can use timelines that skip non-trading days or holidays (see [SegmentedTimeline](./date_tick_mark_position.md)).
  - Allows for axes that only show certain domain values.

- **Range Handling**  
  - Can set range with explicit dates or as double values (converted to Date).
  - Maintains minimum/maximum date logic and fires events on change.

- **Rendering**  
  - Converts values ↔ Java2D coordinates for plotting.
  - Calculates visible tick values and their screen positions, producing `DateTick` objects for rendering.

- **Integration**  
  - Communicates changes via `AxisChangeEvent` to listeners.
  - Cooperates with the plot and rendering infrastructure to ensure synchronization with dataset changes.

---

## Core Architecture

```mermaid
flowchart TD
    subgraph axes["Axes Module"]
      A["Axis"] 
      VA["ValueAxis"] 
      DA["DateAxis"]
      DTM["DateTickMarkPosition"]
      DTU["DateTickUnit"]
      DTT["DateTickUnitType"]
      DT["DateTick"]
      TL["Timeline"]
      STL["SegmentedTimeline"]
    end

    subgraph data["Dataset/Domain"]
      DR["DateRange"]
      DTP["RegularTimePeriod"]
      TZO["TimeZone"]
      LOC["Locale"]
    end

    A --> VA
    VA --> DA
    DA --> DTU 
    DA --> DTM
    DA --> TL
    TL -.-> STL
    DA --> DR
    DA --> DTT
    DA --> DT
    DA --> TZO
    DA --> LOC
    DA -.formats.->|date labels| DR
    DA -.formats.->|date labels| DTP
```
**Diagram Key**:  
- DA = DateAxis | VA = ValueAxis | A = Axis  
- DTM/DTU/DTT = DateTickMarkPosition/DateTickUnit/DateTickUnitType  
- DR = DateRange | DTP = RegularTimePeriod  
- TL = Timeline | STL = SegmentedTimeline  
- TZO = TimeZone | LOC = Locale

---

## Component Interactions

### Sequence: Value to Display

```mermaid
sequenceDiagram
    participant Plot
    participant DateAxis
    participant DataRange
    participant Graphics2D
    participant Timeline
    participant TickUnitSource

    Plot->>DateAxis: configure()/draw()
    DateAxis->>DataRange: getRange()
    DateAxis->>Timeline: toTimelineValue(ms)
    DateAxis->>TickUnitSource: getStandardTickUnits()
    DateAxis->>DateAxis: selectAutoTickUnit(g2,dataArea,edge)
    DateAxis->>DateAxis: refreshTicks(g2,state,dataArea,edge)
    DateAxis->>Graphics2D: drawTickMarksAndLabels()
    DateAxis->>Graphics2D: drawLabel()
```

1. **Plot** invokes `draw()` or `configure()` on the `DateAxis`.
2. `DateAxis` queries its range, tick units, and computes tick positions.
3. Timeline translations happen as needed.
4. Tick labels are formatted using the date formatter or custom override.
5. Labels and gridlines are rendered via the graphics context.

---

## Data Flow

```mermaid
flowchart LR
    UserInteraction["Chart Range/Zoom Update"] 
    DataModel["XYDataset with Date values"]
    Plot["XYPlot"]
    DateAxis
    Timeline
    TickUnitSource
    Graphics2D

    DataModel -->|getDataRange()| DateAxis
    DateAxis -->|autoAdjustRange()| DataModel
    Plot -->|draw()| DateAxis
    DateAxis -->|valueToJava2D(), java2DToValue()| Timeline
    DateAxis -->|tick units, formatting| TickUnitSource
    DateAxis -->|draw()| Graphics2D
    UserInteraction -->|setRange(), setMinimumDate()| DateAxis
```

---

## How DateAxis Fits the System

- **As a Specialized ValueAxis**: Inherits general numeric axis behavior from [`ValueAxis`](./value_axis.md), but overlays date-specific semantics and formatting.
- **With Time Series Data**: Essential for XY plots where the domain (X) axis represents dates/times (see [`XYPlot`](../plot/xy_plot.md)), and for any plots using time-based datasets (see [`TimeSeries` and time datasets](../../../Data_Model_and_Sources/time-dataset/timeseries_and_items.md)).
- **Timeline Customization**: Through the [`Timeline`](./date_tick_mark_position.md#timeline) abstraction, `DateAxis` can accommodate various business rules—from skipping weekends to focusing on market hours.
- **Interaction**: Supports interactions like zooming, range adjustments, and dynamic tick calculation to suit the current view.

---

## References

For deeper information on underlying or related components, see:
- [`Axis` and `ValueAxis` base classes](base_axis_core.md), for generic axis behaviors.
- [`DateTickUnit`](date_tick_unit.md) and [`DateTickMarkPosition`](date_tick_mark_position.md) to understand tick calculations and positioning.
- [`Timeline` and `SegmentedTimeline`](date_tick_mark_position.md#timeline) for custom domain value inclusion/exclusion.
- [`Range`/`DateRange`](../../../Data_Model_and_Sources/data-core/core_range.md) for how ranges are modeled.
- [`TickUnitSource`/`TickUnits`](tick_units.md) for tick unit management.
- [`XYPlot`](../plot/xy_plot.md), [`Plot`](../plot/plot_plot.md), and [`TimeSeries`](../../../Data_Model_and_Sources/time-dataset/timeseries_and_items.md) for context on how `DateAxis` collaborates with plots and data.

---

## Core Components

- [`DateAxis`](../../source/org/jfree/chart/axis/DateAxis.java)
- [`DateTick`](date_tick_mark_position.md#datetick)
- [`DateTickUnit`](date_tick_unit.md)
- [`DateTickUnitType`](date_tick_unit_type.md)
- [`Timeline`, `SegmentedTimeline`](date_tick_mark_position.md#timeline)

---

**See also:**  
- [axes overview](./axes.md)  
- [value_axis](value_axis.md)  
- [date_tick_mark_position](date_tick_mark_position.md)  
- [tick_unit](tick_unit.md)  
- [plot/xy_plot](../plot/xy_plot.md)  
- [TimeSeries data](../../../Data_Model_and_Sources/time-dataset/timeseries_and_items.md)  

---

*This documentation describes the design, features, and architectural fit of the `DateAxis` in the JFreeChart chart rendering core, for both users and maintainers.*
