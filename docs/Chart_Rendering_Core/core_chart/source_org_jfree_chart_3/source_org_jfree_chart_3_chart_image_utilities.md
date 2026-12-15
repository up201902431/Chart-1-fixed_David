# Chart Image Utilities (`ChartUtilities`)
*Module: `Chart_Rendering_Core/core_chart/source_org_jfree_chart_3/source_org_jfree_chart_3_chart_image_utilities.md`*

---

## Introduction

The `ChartUtilities` class provides a suite of static utility methods to convert JFreeChart objects into image files (PNG, JPEG), write chart images to output streams, and generate HTML image maps for web interactivity. Foundational in making chart visualizations distributable and interactive, these utilities bridge the gap between on-screen chart rendering and portable formats for files and web.

It acts as a gateway between JFreeChart rendering and common image formats, simplifying image encoding, file I/O, and web integration tasks for developers.

---

## Core Functionality

At the heart of the `ChartUtilities` module are several essential capabilities:

- **Chart Image Export**: Export chart objects as PNG or JPEG with fine control over encoding, compression, and alpha (transparency) support.
- **Direct Drawing**: Write chart images directly to output streams (e.g., for servlet or applet output).
- **Scalable Rendering**: Render and export charts at scaled resolutions using affine transformations.
- **Image Map Generation**: Create interactive HTML image maps that map chart regions to web links and tooltips for web-based chart interactivity.
- **Separation of Responsibilities**: Delegates image encoding to [EncoderUtil](../../../../../image_encoders.md) and image map generation to [ImageMapUtilities](../../../../../imagemap.md).


### Key Methods Overview

**Chart Export**
- `writeChartAsPNG(...)` / `saveChartAsPNG(...)`: Write to stream or file, with optional alpha and compression control, optionally gather rendering info for imagemaps.
- `writeChartAsJPEG(...)` / `saveChartAsJPEG(...)`: Same as above but for JPEG (no alpha, lower fidelity).

**Arbitrary BufferedImage Export**
- `writeBufferedImageAsPNG(...)` & `writeBufferedImageAsJPEG(...)`: Output any `BufferedImage`, not limited to JFreeChart origin.

**Programmatic Encoding**
- `encodeAsPNG(...)`: Get PNG as a byte array for embedded/special use cases.

**Image Map Creation**
- `getImageMap(...)`: Generate HTML `<map>` markup for use with `<img usemap=...>`.
- `writeImageMap(...)`: Output image map markup to a `PrintWriter`.

**Theme Application**
- `applyCurrentTheme(JFreeChart chart)`: Apply current chart theme via [ChartFactory](../source_org_jfree_chart_factory_and_color.md).

---

## Architecture and Component Relationships

### Diagram: Core Relationships

```mermaid
flowchart TD
  A["JFreeChart"] -- render to image --> B["ChartUtilities"]
  B -- encode to PNG/JPEG --> C["EncoderUtil/ImageFormat"]
  B -- render info --> D["ChartRenderingInfo"]
  D -- pass to --> E["ImageMapUtilities"]
  B -- generate image map --> E
  E -- output HTML map --> F["Web Page"]
  B -- apply theme --> G["ChartFactory"]
```

#### Explanation

- **ChartUtilities** mediates rendering JFreeChart objects to images and passing any rendering meta-info (e.g., clickable regions) to `ImageMapUtilities` for HTML map generation.
- **EncoderUtil** handles the technical image encoding for files and web.
- **ChartFactory** provides theme configuration.
- External modules such as [EncoderUtil](../../../../../image_encoders.md) and [ImageMapUtilities](../../../../../imagemap.md) are essential dependencies for output.

---

## Data Flow and Process

### Exporting a Chart to PNG and Generating an Image Map

```mermaid
sequenceDiagram
  participant User
  participant ChartUtilities
  participant JFreeChart
  participant EncoderUtil
  participant ChartRenderingInfo
  participant ImageMapUtilities
  participant PrintWriter

  User->>ChartUtilities: saveChartAsPNG(File, JFreeChart, width, height, info)
  ChartUtilities->>JFreeChart: createBufferedImage(width, height, info)
  JFreeChart-->>ChartUtilities: BufferedImage
  ChartUtilities->>EncoderUtil: writeBufferedImage(BufferedImage, ImageFormat.PNG, OutputStream)
  EncoderUtil-->>ChartUtilities: (writes PNG data)
  User->>ChartUtilities: getImageMap(name, info)
  ChartUtilities->>ImageMapUtilities: getImageMap(name, info, ...)
  ImageMapUtilities-->>ChartUtilities: HTML <map>
  ChartUtilities-->>User: HTML <map>
  User->>PrintWriter: write image map to page
```
- Output may be a file, network stream, or servlet response.

---

## How This Module Fits into the System

- **Chart rendering workflows frequently require exporting graphics for reuse, distribution, or embedding**. This module is the standard way to achieve those goals in the JFreeChart ecosystem.
- **Image maps enable interactivity on web displays**, allowing for hover-tooltips, clickable regions, and enhanced data exploration in web GUIs.
- **Interoperability and extensibility**: By delegating encoding and map creation, the system can swap codecs, formats, and HTML strategies with minimal impact on existing charting logic.

### System-Wide Placement

- Part of the [`Chart_Rendering_Core > core_chart`](../../../../core_chart.md) hierarchy, focusing specifically on chart-to-asset utilities.
- Tightly integrated with:
  - [`JFreeChart`](../source_org_jfree_chart_3_core_interfaces_and_chart.md) (chart rendering, image creation)
  - [`EncoderUtil`, `ImageFormat`](../../../../../image_encoders.md) (image encoding)
  - [`ImageMapUtilities`](../../../../../imagemap.md) (imagemap HTML logic)
  - [`ChartRenderingInfo`](../../../../source_org_jfree_chart_2.md) (meta info for image maps)
- Themes via [`ChartFactory`](../source_org_jfree_chart_factory_and_color.md)

---

## Component Interaction

### Diagram: Export and Map Generation Process

```mermaid
flowchart TD
  subgraph Chart to Output File
    A1["User Code"] --> B1["ChartUtilities.saveChartAsPNG"]
    B1 --> C1["JFreeChart.createBufferedImage"]
    C1 --> D1["BufferedImage"]
    D1 --> E1["EncoderUtil.writeBufferedImage(PNG)"]
    E1 --> F1["PNG File"]
  end

  subgraph Chart Interactivity for Web
    A2["User Code"] --> B2["ChartUtilities.writeImageMap"]
    B2 --> C2["ImageMapUtilities.writeImageMap"]
    C2 --> D2["PrintWriter/Web Output"]
  end
```

---

## Links to Related Modules

- JFreeChart chart rendering: [`JFreeChart`](../source_org_jfree_chart_3_core_interfaces_and_chart.md)
- Renderer and output format support: [`EncoderUtil`, `ImageFormat`](../../../../../image_encoders.md)
- Chart rendering info and entity collection: [`ChartRenderingInfo`](../../../../source_org_jfree_chart_2.md)
- HTML image map creation: [`ImageMapUtilities` and related generators](../../../../../imagemap.md)
- Chart theme configuration: [`ChartFactory`](../source_org_jfree_chart_factory_and_color.md)
- Legend and axis rendering: see respective modules for details if those are included in the exported image.

---

## See Also

- [JFreeChart Core Interfaces and Chart Model](../source_org_jfree_chart_3_core_interfaces_and_chart.md)
- [Image Encoding Utilities](../../../../../image_encoders.md)
- [HTML Image Map Utilities](../../../../../imagemap.md)
- [Chart Rendering Information](../../../../source_org_jfree_chart_2.md)
- [Chart Factory and Theme Handling](../source_org_jfree_chart_factory_and_color.md)

---

*This documentation is auto-generated for the `ChartUtilities` core utility module in JFreeChart's core rendering system, intended for developers looking to extend chart export or automate chart deployment/visualization tasks.*
