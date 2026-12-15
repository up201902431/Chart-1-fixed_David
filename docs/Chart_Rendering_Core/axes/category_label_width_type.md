# CategoryLabelWidthType and Timeline

## Introduction

The **category_label_width_type** module in the Chart Rendering Core's axes package provides key abstractions and enumerations that influence how category axis labels are sized and displayed within a chart. It defines the `CategoryLabelWidthType` class for specifying label width strategies, and the `Timeline` interface for controlling domain value mapping, mainly for time axes.

These classes are foundational for configuring how categorical and time-based axes manage space and represent their domain, thus impacting both chart readability and adaptability to various display requirements.

## Key Components

### `CategoryLabelWidthType`
A final, serializable class used to specify how the width of a category label should be measured.

- **CATEGORY**: Width is specified as a percentage of the category span itself.
- **RANGE**: Width is specified as a percentage of the entire axis (range).

It ensures only two canonical types using the singleton pattern and controlled instantiation, facilitating robust serialization.

#### Example Usage
This type is typically used in configuration of axes, particularly when using [CategoryAxis](category_axis.md), [CategoryLabelPosition](category_label_positioning.md), or [CategoryLabelPositions](category_label_positions.md).

### `Timeline` (Interface)
Defines the contract for timeline-driven axis mappings, mainly for time axes. It allows transformation between domain (date/time) values and axis timeline values, supporting features such as excluding weekends or holidays in business time charts.

- Used by [DateAxis](date_axis.md) and [SegmentedTimeline](segmented_timeline.md)
- Enables axis ranges that skip certain intervals, e.g., only plotting working days.
- Provides conversion methods for domain-to-timeline and timeline-to-domain mapping
- Checks if a value or a range is covered by the defined timeline

See the documentation for [Timeline](Timeline.java) and its more advanced implementations such as [SegmentedTimeline](segmented_timeline.md).

---

## Architecture and Component Relationships

```mermaid
flowchart TD
    A["CategoryLabelWidthType"] -- "used by config, referenced by" --> B["CategoryAxis, CategoryLabelPosition(s)"]
    A -- "affects" --> C["Category label rendering"]
    B -- "renders with" --> C
    D["Timeline (interface)"] -- "implemented by" --> E["SegmentedTimeline"]
    D -- "used in" --> F["DateAxis"]
    E -- "enables" --> G["Specialized date-based axes (non-linear time)"]
    D -- "maps domain ↔ timeline" --> F
    H["Chart rendering core"] -- "uses" --> C
```

### Component Interaction

- `CategoryAxis` references `CategoryLabelWidthType` to determine how the maximum label width is measured for each categorical tick.
- The layout behavior defined by `CategoryLabelWidthType` flows into higher-level axis rendering and label positioning logic (see [category_axis.md](category_axis.md), [category_label_positioning.md](category_label_positioning.md)).
- `Timeline` is referenced when setting or querying custom axis timelines, generally within [DateAxis](date_axis.md).

---

## Data and Process Flow

### Category Label Width Computation
```mermaid
sequenceDiagram
    participant U as User code
    participant Axis as CategoryAxis
    participant CLWT as CategoryLabelWidthType
    participant CLP as CategoryLabelPosition

    U->>Axis: setCategoryLabelWidthType(CLWT)
    Axis->>CLP: getMaxCategoryLabelWidth(CLWT)
    CLP->>Axis: width for label
    Axis->>U: render chart using computed label widths
```

### Timeline Mapping in DateAxis
```mermaid
sequenceDiagram
    participant DAxis as DateAxis
    participant Timeline as Timeline implementation
    participant Chart as Chart rendering

    Chart->>DAxis: request axis tick locations
    DAxis->>Timeline: toTimelineValue(date)
    Timeline-->>DAxis: timeline value
    DAxis->>Timeline: containsDomainValue(date)
    Timeline-->>DAxis: boolean (included/excluded)
    DAxis->>Chart: report tick positions for rendering
```

---

## Module Role in System

The **category_label_width_type** module is a small but essential part of the chart axis rendering infrastructure:
- It **decouples label sizing** logic from rendering mechanics and enables flexible axis configurations supporting various applications (bar charts, line charts, business timelines).
- It is used internally by axis-related classes but is not generally manipulated directly by application code, except for advanced customization.
- Its rules flow into rendering logic for both categorical and time axes, ensuring a common contract for axis layout.

---

## References
- [CategoryAxis](category_axis.md)
- [CategoryLabelPositioning](category_label_positioning.md)
- [CategoryLabelPositions](category_label_positions.md)
- [DateAxis](date_axis.md)
- [SegmentedTimeline](segmented_timeline.md)
- [Chart Rendering Core: Axes](../axes.md)
