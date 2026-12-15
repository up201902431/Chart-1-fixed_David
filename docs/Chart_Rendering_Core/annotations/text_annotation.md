# Text Annotation Module

This page documents the **Text Annotation** infrastructure, specifically the abstract `TextAnnotation` class, part of the chart annotation framework in JFreeChart. Text annotations allow developers to add styled, positioned, and optionally rotated text labels to charts, serving as a foundational element for more specialized text-based annotations.

---

## Introduction

Text annotations are essential for adding descriptive or explanatory textual information directly onto charts, such as labels, markers, comments, or custom details. The `TextAnnotation` class provides a standardized way to specify the textual content, font styling, color, anchoring (alignment), and rotation for text drawn as an annotation.

This documentation covers the `TextAnnotation` class, its properties, how it fits into the broader annotation and rendering system, and its relationship with related components.

---

## Core Functionality and Purpose

`TextAnnotation` is an **abstract base class** designed to encapsulate the configurable aspects of textual chart annotations:

- **Text Content** – The string to be displayed.
- **Font** – The font type, style, and size used for rendering the text.
- **Paint** – The color or paint to use when drawing the text.
- **Anchoring** – How the text aligns to a position or anchor point in the chart (using [TextAnchor](../text.md)).
- **Rotation** – Optional rotation, with both anchor and angle parameters.

While `TextAnnotation` does **not** define the actual rendered position on the chart (this is specified by subclasses, such as XY or category-based text annotations), it unifies all the configuration needed for text rendering. It also provides change notification when visual properties are updated (see `fireAnnotationChanged()` via the parent class).

---

## Architectural Role and Relationships

`TextAnnotation` sits within the annotations framework, providing abstract text styling and rendering options for more concrete annotations.

- **Superclass:**  
  - [`AbstractAnnotation`](abstract_annotations.md) (for event handling and base annotation contract)
- **Subclasses:**  
  - Examples include:
    - `CategoryTextAnnotation` ([see category_text_annotation.md](category_text_annotation.md))
    - `XYTextAnnotation` ([see xytext_annotation.md](xytext_annotation.md))
    - Others in the [annotations package](../annotations.md) may extend this class or its descendants.
- **Uses:**  
  - [TextAnchor](../text.md): For text and rotation anchoring.
  - Java `Font`, `Paint`, and standard AWT classes for styling.
  - Utilities: `ObjectUtilities`, `PaintUtilities`, `HashUtilities`, `SerialUtilities` for equality, serialization, and hashing.
- **Observers:**  
  - Fires `AnnotationChangeEvent` (see [events module](../events.md)) when properties change.

All text annotations in rendered charts will ultimately rely on this class for text styling and anchor behaviors.

---

### Class Diagram

```mermaid
classDiagram
    AbstractAnnotation <|-- TextAnnotation
    TextAnnotation <|-- CategoryTextAnnotation
    TextAnnotation <|-- XYTextAnnotation
    TextAnnotation o-- TextAnchor : uses
    TextAnnotation o-- Font
    TextAnnotation o-- Paint
    TextAnnotation ..> AnnotationChangeEvent : "fires event"
```

---

## Component and Data Flow

### Properties

| Property        | Type        | Purpose                                               |
|-----------------|-------------|------------------------------------------------------|
| `text`          | String      | The core text content for the annotation             |
| `font`          | Font        | Font used to render the text                         |
| `paint`         | Paint       | Color/paint used for drawing the text                |
| `textAnchor`    | TextAnchor  | Alignment point for the text                         |
| `rotationAnchor`| TextAnchor  | The point about which rotation occurs                |
| `rotationAngle` | double      | Angle in radians for text rotation                   |

### Lifecycle (Process Flow)

```mermaid
sequenceDiagram
    participant Client
    participant TextAnnotation

    Client->>TextAnnotation: Instantiate with text (constructor)
    Client->>TextAnnotation: setFont(Font) / setPaint(Paint) / setTextAnchor()/setRotationAnchor()/setRotationAngle()
    TextAnnotation->>TextAnnotation: Property changes
    TextAnnotation->>TextAnnotation: fireAnnotationChanged() (notifies listeners, e.g. chart renderer)
    Client->>TextAnnotation: getText(), getFont(), getPaint()... (for rendering)
```

---

## Serialization & Equality

- Implements `Serializable`—supports Java object serialization with special handling for `Paint` (which is often not serializable directly).
- Implements custom `equals()` and `hashCode()` for reliable property-based identity comparison.


---

## Integration with Chart Rendering

The `TextAnnotation` does not handle its own display coordinates. Instead:

- Its subclasses (e.g., `CategoryTextAnnotation`, `XYTextAnnotation`) add coordinate logic for specific chart types.
- Renderers or plot classes fetch visual properties (text, style, anchor, etc.) to draw text at the designated location with optional rotation.

**Interaction Diagram (with subclass):**

```mermaid
flowchart TD
    A["Chart Rendering Flow"]
    B["Annotation Layer"]
    C["TextAnnotation"]
    D["Subclasses<br/> (e.g., XYTextAnnotation)"]
    E["Painter/Text Rendering Utility"]
    F["Chart"]

    A --> B
    B --> D
    D --> C
    D --> E
    E -- "draws text using<br/>style/anchor/rotation" --> F
```

---

## Module Relationships

- For detailed information on annotation lifecycles and change notifications, refer to the [events documentation](../events.md).
- For concrete annotation types and their location logic, see:
  - [CategoryTextAnnotation](category_text_annotation.md)
  - [XYTextAnnotation](xytext_annotation.md)
- For the underlying anchoring system, see [TextAnchor and related classes](../text.md).

---

## Summary

The **text annotation module** provides a robust, extensible base for all styled textual annotations within JFreeChart. Its flexible configuration and event-driven update model make it a key integration point between annotation logic and renderer subsystems.

---

For other annotation types and advanced annotation features, see the [annotations module index](../annotations.md).
