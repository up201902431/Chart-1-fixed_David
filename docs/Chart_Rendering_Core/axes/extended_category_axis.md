# ExtendedCategoryAxis

## Introduction

The `ExtendedCategoryAxis` is a specialized axis type in the JFreeChart charting library, designed as an enhancement of the core [`CategoryAxis`](category_axis.md). It provides the ability to display not only primary category labels, but also "sublabels" beneath or beside those main labels on charts with categorical domains. This capability is valuable for applications that require additional context, hierarchy, or explanation for each category in a chart, without sacrificing legibility or design.

---

## Core Functionality

### Purpose

`ExtendedCategoryAxis` augments the default category axis by supporting sublabels—secondary pieces of text associated with each category key (Comparable). These sublabels can be used for groupings, explanations, or additional notations per-category.

### Main Features

- Store and associate sublabels per category.
- Customize font and paint (color/brush) for sublabels.
- Render sublabels either as a new text line (top/bottom axes) or as a fragment adjacent to the main label (left/right axes).
- Add, retrieve, or modify sublabels via API.
- Notify listeners on sublabel appearance changes (font/paint changes).
- Fully cloneable and supports serialization, including its sublabel paint/color.

---

## Component Overview & Class Relationships

```mermaid
classDiagram
    CategoryAxis <|-- ExtendedCategoryAxis

    class CategoryAxis {
        margins
        label positions
        main label rendering
        ...
    }
    class ExtendedCategoryAxis {
        - Map sublabels
        - Font sublabelFont
        - Paint sublabelPaint
        + get/setSubLabelFont()
        + get/setSubLabelPaint()
        + addSubLabel(category, label)
        + createLabel()
    }
```

- **Inheritance**: `ExtendedCategoryAxis` extends [`CategoryAxis`](category_axis.md), inheriting all categorical axis functionality.
- **Sublabel Management**: It keeps a map from category key to sublabel text.
- **Custom Style**: It stores dedicated style properties (font/paint) for sublabels.
- **Rendering**: It overrides the label creation logic to append/display sublabels as appropriate for the axis location (see process flow).

**For a broader view of axes infrastructure, see** [Chart_Rendering_Core/axes.md](../axes.md).

---

## Internal Data Model

- `sublabels: Map<Comparable, String>`: Associates each category with a sublabel string.
- `sublabelFont: Font`: Font used for drawing sublabels.
- `sublabelPaint: Paint`: Paint (typically color) used for sublabel text.

---

## Data Flow & Label Rendering

```mermaid
flowchart LR
  Start["Axis draw()"]
  GetCats["Get categories from plot"]
  ForEachCat{"for each category"}
  CreateLabel["createLabel(category,...)"]
  MainLabel["Call super.createLabel(...) for main label"]
  GetSubLabel{"Has sublabel?"}
  AddSubLabel["Add sublabel (new line OR appended)"]
  EndLabel["Return TextBlock"]
  End["Rendering continues..."]

  Start --> GetCats --> ForEachCat
  ForEachCat --> CreateLabel
  CreateLabel --> MainLabel
  MainLabel --> GetSubLabel
  GetSubLabel -- Yes --> AddSubLabel --> EndLabel
  GetSubLabel -- No --> EndLabel
  EndLabel --> End
```

### Rendering Path

- When drawing axis labels, the overridden `createLabel` method:
  1. Calls the superclass' label creation logic for the primary label.
  2. Checks for a sublabel for the current category.
     - If found, then:
       - For TOP/BOTTOM edges: Adds sublabel as an extra line.
       - For LEFT/RIGHT edges: Appends sublabel as a text fragment to the last line of the label.
  3. Returns a composite `TextBlock` for rendering.

---

## Key Methods & Usage

| Method Signature                                 | Purpose                                              |
|--------------------------------------------------|------------------------------------------------------|
| `addSubLabel(Comparable category, String label)`  | Associate a sublabel string to a category key        |
| `getSubLabelFont(), setSubLabelFont(Font)`        | Get/set sublabel font; notifies listeners            |
| `getSubLabelPaint(), setSubLabelPaint(Paint)`     | Get/set sublabel paint (color); notifies listeners   |
| `protected TextBlock createLabel(...)`            | Creates the complete label (main + sublabel, if any) |

- **Font and Paint Customization**: Changes to `sublabelFont` or `sublabelPaint` will send an `AxisChangeEvent`, allowing dynamic chart updates.
- **Sublabel Rendering**: True sublabel support for any axis orientation (top, bottom, left, right).

---

## Architecture & Integration

```mermaid
flowchart TD
    Plot["CategoryPlot"]
    Axis["CategoryAxis / ExtendedCategoryAxis"]
    Dataset["CategoryDataset"]
    Renderer["CategoryItemRenderer"]
    Chart["JFreeChart"]

    Chart --> Plot
    Plot --> Axis
    Plot --> Dataset
    Plot --> Renderer
    Axis -->|draws labels| Renderer
  
    subgraph Category Axis Extension
      CategoryAxis --> ExtendedCategoryAxis
    end

    ExtendedCategoryAxis -->|provides sublabels to| Renderer
    Renderer -->|renders data using| Dataset
```

- `ExtendedCategoryAxis` fits into the classic CategoryPlot rendering pipeline: it is referenced by plots to draw axis, ticks, and labels.
- It simply replaces a regular `CategoryAxis` wherever more detailed per-category annotation is needed.

---

## Related Modules and References

- [CategoryAxis](category_axis.md): See for all standard categorical axis mechanisms.
- [base_axis_core.md](base_axis_core.md): For deeper architectural background on the generic Axis class hierarchy.
- [CategoryLabelPositions](category_label_positions.md) & [CategoryLabelPositioning](category_label_positioning.md): For controlling label placement and orientation.
- [Chart_Rendering_Core/axes.md](../axes.md): Overview and context of axes within the charting system.

---

## Summary

The `ExtendedCategoryAxis` is a drop-in enhancement of the base categorical axis for charts that require extra layer(s) of annotation per category. It is backward compatible, easy to integrate, and gives more expressive power to the developer or designer when using the JFreeChart charting platform.

---
