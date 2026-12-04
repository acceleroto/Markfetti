# Markfetti — kitchen sink

<img src="images/markfetti-icon.png" alt="Markfetti icon" width="96" align="right">

Every GitHub Markdown feature in one file. Edit and save this file while it's open to see live reload.

Use **View ▸ Show Outline** to see a list of headings.

## Text

*Italic*, **bold**, ***both***, ~~strikethrough~~, `inline code`, <kbd>⌘</kbd>+<kbd>C</kbd>, H<sub>2</sub>O, x<sup>2</sup>, and <ins>underlined</ins>.
Autolinks: https://github.com and www.example.com. Emoji: :tada: :rocket: :+1: 🙂

A line ending in two spaces  
breaks, and a backslash\
does too.

> A plain blockquote.
>> Nested.

## Alerts

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

## Lists

1. First
2. Second
   - Nested bullet
     1. Deeper
3. Third

- [x] Finished task
- [ ] Open task
  - [ ] Nested task

## Tables

| Left | Center | Right |
|:-----|:------:|------:|
| `a`  | **b**  | 1.00  |
| long cell with a [link](other.md) | :smile: | 22.50 |

## Code

```swift
struct Greeter {
    let name: String
    func greet() -> String { "Hello, \(name)!" }
}
```

```python
def fib(n: int) -> int:
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```

```diff
- old line
+ new line
```

```console
$ echo "not math"
not math
```

## Math

Inline math: $e^{i\pi} + 1 = 0$, and the backtick form $`\sqrt{x^2+y^2}`$. Money stays money: it costs $5 and $10, or \$20.

Display math:

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

$$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$

```math
\begin{bmatrix} a & b \\ c & d \end{bmatrix}
\begin{bmatrix} x \\ y \end{bmatrix}
=
\begin{bmatrix} ax + by \\ cx + dy \end{bmatrix}
```

Underscores inside math don't turn into italics: $a_1 + b_2 = c_{12}$.

## Mermaid

```mermaid
flowchart LR
    A[Markdown file] --> B{markdown-it}
    B --> C[DOMPurify]
    C --> D[KaTeX / Mermaid / Maps / STL]
    D --> E((Window))
```

```mermaid
sequenceDiagram
    Finder->>App: open kitchen-sink.md
    App->>WebView: render(markdown)
    WebView-->>App: ready
```

## GeoJSON

```geojson
{
  "type": "FeatureCollection",
  "features": [
    { "type": "Feature", "properties": { "name": "Golden Gate Park" },
      "geometry": { "type": "Polygon", "coordinates": [[[-122.511,37.771],[-122.454,37.773],[-122.453,37.766],[-122.510,37.764],[-122.511,37.771]]] } },
    { "type": "Feature", "properties": { "name": "Ferry Building" },
      "geometry": { "type": "Point", "coordinates": [-122.3937, 37.7955] } }
  ]
}
```

## TopoJSON

```topojson
{
  "type": "Topology",
  "objects": { "example": { "type": "GeometryCollection", "geometries": [
    { "type": "Point", "properties": { "prop0": "value0" }, "coordinates": [102, 0.5] },
    { "type": "LineString", "properties": { "prop0": "value0" }, "arcs": [0] },
    { "type": "Polygon", "properties": { "prop0": "value0" }, "arcs": [[-2]] }
  ] } },
  "arcs": [
    [[102, 0], [103, 1], [104, 0], [105, 1]],
    [[100, 0], [101, 0], [101, 1], [100, 1], [100, 0]]
  ]
}
```

## STL

A brilliant-cut gem from an ASCII STL block. Drag to rotate it and scroll to zoom.

```stl
solid brilliant_gem
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex 11 0 12.4
      vertex 7.78 7.78 12.4
    endloop
  endfacet
  facet normal 0.52 0.22 0.82
    outer loop
      vertex 11 0 12.4
      vertex 14.78 6.12 8.4
      vertex 7.78 7.78 12.4
    endloop
  endfacet
  facet normal 0.78 -0.07 0.62
    outer loop
      vertex 11 0 12.4
      vertex 20 0 1.2
      vertex 14.78 6.12 8.4
    endloop
  endfacet
  facet normal 0.86 0.17 0.48
    outer loop
      vertex 14.78 6.12 8.4
      vertex 20 0 1.2
      vertex 18.48 7.65 1.2
    endloop
  endfacet
  facet normal 0.73 0.49 0.48
    outer loop
      vertex 14.78 6.12 8.4
      vertex 18.48 7.65 1.2
      vertex 14.14 14.14 1.2
    endloop
  endfacet
  facet normal 0.5 0.6 0.62
    outer loop
      vertex 14.78 6.12 8.4
      vertex 14.14 14.14 1.2
      vertex 7.78 7.78 12.4
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex 7.78 7.78 12.4
      vertex 0 11 12.4
    endloop
  endfacet
  facet normal 0.22 0.52 0.82
    outer loop
      vertex 7.78 7.78 12.4
      vertex 6.12 14.78 8.4
      vertex 0 11 12.4
    endloop
  endfacet
  facet normal 0.6 0.5 0.62
    outer loop
      vertex 7.78 7.78 12.4
      vertex 14.14 14.14 1.2
      vertex 6.12 14.78 8.4
    endloop
  endfacet
  facet normal 0.49 0.73 0.48
    outer loop
      vertex 6.12 14.78 8.4
      vertex 14.14 14.14 1.2
      vertex 7.65 18.48 1.2
    endloop
  endfacet
  facet normal 0.17 0.86 0.48
    outer loop
      vertex 6.12 14.78 8.4
      vertex 7.65 18.48 1.2
      vertex 0 20 1.2
    endloop
  endfacet
  facet normal -0.07 0.78 0.62
    outer loop
      vertex 6.12 14.78 8.4
      vertex 0 20 1.2
      vertex 0 11 12.4
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex 0 11 12.4
      vertex -7.78 7.78 12.4
    endloop
  endfacet
  facet normal -0.22 0.52 0.82
    outer loop
      vertex 0 11 12.4
      vertex -6.12 14.78 8.4
      vertex -7.78 7.78 12.4
    endloop
  endfacet
  facet normal 0.07 0.78 0.62
    outer loop
      vertex 0 11 12.4
      vertex 0 20 1.2
      vertex -6.12 14.78 8.4
    endloop
  endfacet
  facet normal -0.17 0.86 0.48
    outer loop
      vertex -6.12 14.78 8.4
      vertex 0 20 1.2
      vertex -7.65 18.48 1.2
    endloop
  endfacet
  facet normal -0.49 0.73 0.48
    outer loop
      vertex -6.12 14.78 8.4
      vertex -7.65 18.48 1.2
      vertex -14.14 14.14 1.2
    endloop
  endfacet
  facet normal -0.6 0.5 0.62
    outer loop
      vertex -6.12 14.78 8.4
      vertex -14.14 14.14 1.2
      vertex -7.78 7.78 12.4
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex -7.78 7.78 12.4
      vertex -11 0 12.4
    endloop
  endfacet
  facet normal -0.52 0.22 0.82
    outer loop
      vertex -7.78 7.78 12.4
      vertex -14.78 6.12 8.4
      vertex -11 0 12.4
    endloop
  endfacet
  facet normal -0.5 0.6 0.62
    outer loop
      vertex -7.78 7.78 12.4
      vertex -14.14 14.14 1.2
      vertex -14.78 6.12 8.4
    endloop
  endfacet
  facet normal -0.73 0.49 0.48
    outer loop
      vertex -14.78 6.12 8.4
      vertex -14.14 14.14 1.2
      vertex -18.48 7.65 1.2
    endloop
  endfacet
  facet normal -0.86 0.17 0.48
    outer loop
      vertex -14.78 6.12 8.4
      vertex -18.48 7.65 1.2
      vertex -20 0 1.2
    endloop
  endfacet
  facet normal -0.78 -0.07 0.62
    outer loop
      vertex -14.78 6.12 8.4
      vertex -20 0 1.2
      vertex -11 0 12.4
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex -11 0 12.4
      vertex -7.78 -7.78 12.4
    endloop
  endfacet
  facet normal -0.52 -0.22 0.82
    outer loop
      vertex -11 0 12.4
      vertex -14.78 -6.12 8.4
      vertex -7.78 -7.78 12.4
    endloop
  endfacet
  facet normal -0.78 0.07 0.62
    outer loop
      vertex -11 0 12.4
      vertex -20 0 1.2
      vertex -14.78 -6.12 8.4
    endloop
  endfacet
  facet normal -0.86 -0.17 0.48
    outer loop
      vertex -14.78 -6.12 8.4
      vertex -20 0 1.2
      vertex -18.48 -7.65 1.2
    endloop
  endfacet
  facet normal -0.73 -0.49 0.48
    outer loop
      vertex -14.78 -6.12 8.4
      vertex -18.48 -7.65 1.2
      vertex -14.14 -14.14 1.2
    endloop
  endfacet
  facet normal -0.5 -0.6 0.62
    outer loop
      vertex -14.78 -6.12 8.4
      vertex -14.14 -14.14 1.2
      vertex -7.78 -7.78 12.4
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex -7.78 -7.78 12.4
      vertex 0 -11 12.4
    endloop
  endfacet
  facet normal -0.22 -0.52 0.82
    outer loop
      vertex -7.78 -7.78 12.4
      vertex -6.12 -14.78 8.4
      vertex 0 -11 12.4
    endloop
  endfacet
  facet normal -0.6 -0.5 0.62
    outer loop
      vertex -7.78 -7.78 12.4
      vertex -14.14 -14.14 1.2
      vertex -6.12 -14.78 8.4
    endloop
  endfacet
  facet normal -0.49 -0.73 0.48
    outer loop
      vertex -6.12 -14.78 8.4
      vertex -14.14 -14.14 1.2
      vertex -7.65 -18.48 1.2
    endloop
  endfacet
  facet normal -0.17 -0.86 0.48
    outer loop
      vertex -6.12 -14.78 8.4
      vertex -7.65 -18.48 1.2
      vertex 0 -20 1.2
    endloop
  endfacet
  facet normal 0.07 -0.78 0.62
    outer loop
      vertex -6.12 -14.78 8.4
      vertex 0 -20 1.2
      vertex 0 -11 12.4
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex 0 -11 12.4
      vertex 7.78 -7.78 12.4
    endloop
  endfacet
  facet normal 0.22 -0.52 0.82
    outer loop
      vertex 0 -11 12.4
      vertex 6.12 -14.78 8.4
      vertex 7.78 -7.78 12.4
    endloop
  endfacet
  facet normal -0.07 -0.78 0.62
    outer loop
      vertex 0 -11 12.4
      vertex 0 -20 1.2
      vertex 6.12 -14.78 8.4
    endloop
  endfacet
  facet normal 0.17 -0.86 0.48
    outer loop
      vertex 6.12 -14.78 8.4
      vertex 0 -20 1.2
      vertex 7.65 -18.48 1.2
    endloop
  endfacet
  facet normal 0.49 -0.73 0.48
    outer loop
      vertex 6.12 -14.78 8.4
      vertex 7.65 -18.48 1.2
      vertex 14.14 -14.14 1.2
    endloop
  endfacet
  facet normal 0.6 -0.5 0.62
    outer loop
      vertex 6.12 -14.78 8.4
      vertex 14.14 -14.14 1.2
      vertex 7.78 -7.78 12.4
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0 0 12.4
      vertex 7.78 -7.78 12.4
      vertex 11 0 12.4
    endloop
  endfacet
  facet normal 0.52 -0.22 0.82
    outer loop
      vertex 7.78 -7.78 12.4
      vertex 14.78 -6.12 8.4
      vertex 11 0 12.4
    endloop
  endfacet
  facet normal 0.5 -0.6 0.62
    outer loop
      vertex 7.78 -7.78 12.4
      vertex 14.14 -14.14 1.2
      vertex 14.78 -6.12 8.4
    endloop
  endfacet
  facet normal 0.73 -0.49 0.48
    outer loop
      vertex 14.78 -6.12 8.4
      vertex 14.14 -14.14 1.2
      vertex 18.48 -7.65 1.2
    endloop
  endfacet
  facet normal 0.86 -0.17 0.48
    outer loop
      vertex 14.78 -6.12 8.4
      vertex 18.48 -7.65 1.2
      vertex 20 0 1.2
    endloop
  endfacet
  facet normal 0.78 0.07 0.62
    outer loop
      vertex 14.78 -6.12 8.4
      vertex 20 0 1.2
      vertex 11 0 12.4
    endloop
  endfacet
  facet normal 0.98 0.2 0
    outer loop
      vertex 20 0 -1.2
      vertex 18.48 7.65 -1.2
      vertex 18.48 7.65 1.2
    endloop
  endfacet
  facet normal 0.98 0.2 0
    outer loop
      vertex 20 0 -1.2
      vertex 18.48 7.65 1.2
      vertex 20 0 1.2
    endloop
  endfacet
  facet normal 0.83 0.56 0
    outer loop
      vertex 18.48 7.65 -1.2
      vertex 14.14 14.14 -1.2
      vertex 14.14 14.14 1.2
    endloop
  endfacet
  facet normal 0.83 0.56 0
    outer loop
      vertex 18.48 7.65 -1.2
      vertex 14.14 14.14 1.2
      vertex 18.48 7.65 1.2
    endloop
  endfacet
  facet normal 0.56 0.83 0
    outer loop
      vertex 14.14 14.14 -1.2
      vertex 7.65 18.48 -1.2
      vertex 7.65 18.48 1.2
    endloop
  endfacet
  facet normal 0.56 0.83 0
    outer loop
      vertex 14.14 14.14 -1.2
      vertex 7.65 18.48 1.2
      vertex 14.14 14.14 1.2
    endloop
  endfacet
  facet normal 0.2 0.98 0
    outer loop
      vertex 7.65 18.48 -1.2
      vertex 0 20 -1.2
      vertex 0 20 1.2
    endloop
  endfacet
  facet normal 0.2 0.98 0
    outer loop
      vertex 7.65 18.48 -1.2
      vertex 0 20 1.2
      vertex 7.65 18.48 1.2
    endloop
  endfacet
  facet normal -0.2 0.98 0
    outer loop
      vertex 0 20 -1.2
      vertex -7.65 18.48 -1.2
      vertex -7.65 18.48 1.2
    endloop
  endfacet
  facet normal -0.2 0.98 0
    outer loop
      vertex 0 20 -1.2
      vertex -7.65 18.48 1.2
      vertex 0 20 1.2
    endloop
  endfacet
  facet normal -0.56 0.83 0
    outer loop
      vertex -7.65 18.48 -1.2
      vertex -14.14 14.14 -1.2
      vertex -14.14 14.14 1.2
    endloop
  endfacet
  facet normal -0.56 0.83 0
    outer loop
      vertex -7.65 18.48 -1.2
      vertex -14.14 14.14 1.2
      vertex -7.65 18.48 1.2
    endloop
  endfacet
  facet normal -0.83 0.56 0
    outer loop
      vertex -14.14 14.14 -1.2
      vertex -18.48 7.65 -1.2
      vertex -18.48 7.65 1.2
    endloop
  endfacet
  facet normal -0.83 0.56 0
    outer loop
      vertex -14.14 14.14 -1.2
      vertex -18.48 7.65 1.2
      vertex -14.14 14.14 1.2
    endloop
  endfacet
  facet normal -0.98 0.2 0
    outer loop
      vertex -18.48 7.65 -1.2
      vertex -20 0 -1.2
      vertex -20 0 1.2
    endloop
  endfacet
  facet normal -0.98 0.2 0
    outer loop
      vertex -18.48 7.65 -1.2
      vertex -20 0 1.2
      vertex -18.48 7.65 1.2
    endloop
  endfacet
  facet normal -0.98 -0.2 0
    outer loop
      vertex -20 0 -1.2
      vertex -18.48 -7.65 -1.2
      vertex -18.48 -7.65 1.2
    endloop
  endfacet
  facet normal -0.98 -0.2 0
    outer loop
      vertex -20 0 -1.2
      vertex -18.48 -7.65 1.2
      vertex -20 0 1.2
    endloop
  endfacet
  facet normal -0.83 -0.56 0
    outer loop
      vertex -18.48 -7.65 -1.2
      vertex -14.14 -14.14 -1.2
      vertex -14.14 -14.14 1.2
    endloop
  endfacet
  facet normal -0.83 -0.56 0
    outer loop
      vertex -18.48 -7.65 -1.2
      vertex -14.14 -14.14 1.2
      vertex -18.48 -7.65 1.2
    endloop
  endfacet
  facet normal -0.56 -0.83 0
    outer loop
      vertex -14.14 -14.14 -1.2
      vertex -7.65 -18.48 -1.2
      vertex -7.65 -18.48 1.2
    endloop
  endfacet
  facet normal -0.56 -0.83 0
    outer loop
      vertex -14.14 -14.14 -1.2
      vertex -7.65 -18.48 1.2
      vertex -14.14 -14.14 1.2
    endloop
  endfacet
  facet normal -0.2 -0.98 0
    outer loop
      vertex -7.65 -18.48 -1.2
      vertex 0 -20 -1.2
      vertex 0 -20 1.2
    endloop
  endfacet
  facet normal -0.2 -0.98 0
    outer loop
      vertex -7.65 -18.48 -1.2
      vertex 0 -20 1.2
      vertex -7.65 -18.48 1.2
    endloop
  endfacet
  facet normal 0.2 -0.98 0
    outer loop
      vertex 0 -20 -1.2
      vertex 7.65 -18.48 -1.2
      vertex 7.65 -18.48 1.2
    endloop
  endfacet
  facet normal 0.2 -0.98 0
    outer loop
      vertex 0 -20 -1.2
      vertex 7.65 -18.48 1.2
      vertex 0 -20 1.2
    endloop
  endfacet
  facet normal 0.56 -0.83 0
    outer loop
      vertex 7.65 -18.48 -1.2
      vertex 14.14 -14.14 -1.2
      vertex 14.14 -14.14 1.2
    endloop
  endfacet
  facet normal 0.56 -0.83 0
    outer loop
      vertex 7.65 -18.48 -1.2
      vertex 14.14 -14.14 1.2
      vertex 7.65 -18.48 1.2
    endloop
  endfacet
  facet normal 0.83 -0.56 0
    outer loop
      vertex 14.14 -14.14 -1.2
      vertex 18.48 -7.65 -1.2
      vertex 18.48 -7.65 1.2
    endloop
  endfacet
  facet normal 0.83 -0.56 0
    outer loop
      vertex 14.14 -14.14 -1.2
      vertex 18.48 -7.65 1.2
      vertex 14.14 -14.14 1.2
    endloop
  endfacet
  facet normal 0.98 -0.2 0
    outer loop
      vertex 18.48 -7.65 -1.2
      vertex 20 0 -1.2
      vertex 20 0 1.2
    endloop
  endfacet
  facet normal 0.98 -0.2 0
    outer loop
      vertex 18.48 -7.65 -1.2
      vertex 20 0 1.2
      vertex 18.48 -7.65 1.2
    endloop
  endfacet
  facet normal 0.66 0.13 -0.74
    outer loop
      vertex 20 0 -1.2
      vertex 9 0 -11
      vertex 18.48 7.65 -1.2
    endloop
  endfacet
  facet normal 0.59 0.25 -0.77
    outer loop
      vertex 18.48 7.65 -1.2
      vertex 9 0 -11
      vertex 6.36 6.36 -11
    endloop
  endfacet
  facet normal 0.56 0.37 -0.74
    outer loop
      vertex 18.48 7.65 -1.2
      vertex 6.36 6.36 -11
      vertex 14.14 14.14 -1.2
    endloop
  endfacet
  facet normal 0.64 0.27 -0.72
    outer loop
      vertex 9 0 -11
      vertex 0 0 -19
      vertex 6.36 6.36 -11
    endloop
  endfacet
  facet normal 0.37 0.56 -0.74
    outer loop
      vertex 14.14 14.14 -1.2
      vertex 6.36 6.36 -11
      vertex 7.65 18.48 -1.2
    endloop
  endfacet
  facet normal 0.25 0.59 -0.77
    outer loop
      vertex 7.65 18.48 -1.2
      vertex 6.36 6.36 -11
      vertex 0 9 -11
    endloop
  endfacet
  facet normal 0.13 0.66 -0.74
    outer loop
      vertex 7.65 18.48 -1.2
      vertex 0 9 -11
      vertex 0 20 -1.2
    endloop
  endfacet
  facet normal 0.27 0.64 -0.72
    outer loop
      vertex 6.36 6.36 -11
      vertex 0 0 -19
      vertex 0 9 -11
    endloop
  endfacet
  facet normal -0.13 0.66 -0.74
    outer loop
      vertex 0 20 -1.2
      vertex 0 9 -11
      vertex -7.65 18.48 -1.2
    endloop
  endfacet
  facet normal -0.25 0.59 -0.77
    outer loop
      vertex -7.65 18.48 -1.2
      vertex 0 9 -11
      vertex -6.36 6.36 -11
    endloop
  endfacet
  facet normal -0.37 0.56 -0.74
    outer loop
      vertex -7.65 18.48 -1.2
      vertex -6.36 6.36 -11
      vertex -14.14 14.14 -1.2
    endloop
  endfacet
  facet normal -0.27 0.64 -0.72
    outer loop
      vertex 0 9 -11
      vertex 0 0 -19
      vertex -6.36 6.36 -11
    endloop
  endfacet
  facet normal -0.56 0.37 -0.74
    outer loop
      vertex -14.14 14.14 -1.2
      vertex -6.36 6.36 -11
      vertex -18.48 7.65 -1.2
    endloop
  endfacet
  facet normal -0.59 0.25 -0.77
    outer loop
      vertex -18.48 7.65 -1.2
      vertex -6.36 6.36 -11
      vertex -9 0 -11
    endloop
  endfacet
  facet normal -0.66 0.13 -0.74
    outer loop
      vertex -18.48 7.65 -1.2
      vertex -9 0 -11
      vertex -20 0 -1.2
    endloop
  endfacet
  facet normal -0.64 0.27 -0.72
    outer loop
      vertex -6.36 6.36 -11
      vertex 0 0 -19
      vertex -9 0 -11
    endloop
  endfacet
  facet normal -0.66 -0.13 -0.74
    outer loop
      vertex -20 0 -1.2
      vertex -9 0 -11
      vertex -18.48 -7.65 -1.2
    endloop
  endfacet
  facet normal -0.59 -0.25 -0.77
    outer loop
      vertex -18.48 -7.65 -1.2
      vertex -9 0 -11
      vertex -6.36 -6.36 -11
    endloop
  endfacet
  facet normal -0.56 -0.37 -0.74
    outer loop
      vertex -18.48 -7.65 -1.2
      vertex -6.36 -6.36 -11
      vertex -14.14 -14.14 -1.2
    endloop
  endfacet
  facet normal -0.64 -0.27 -0.72
    outer loop
      vertex -9 0 -11
      vertex 0 0 -19
      vertex -6.36 -6.36 -11
    endloop
  endfacet
  facet normal -0.37 -0.56 -0.74
    outer loop
      vertex -14.14 -14.14 -1.2
      vertex -6.36 -6.36 -11
      vertex -7.65 -18.48 -1.2
    endloop
  endfacet
  facet normal -0.25 -0.59 -0.77
    outer loop
      vertex -7.65 -18.48 -1.2
      vertex -6.36 -6.36 -11
      vertex 0 -9 -11
    endloop
  endfacet
  facet normal -0.13 -0.66 -0.74
    outer loop
      vertex -7.65 -18.48 -1.2
      vertex 0 -9 -11
      vertex 0 -20 -1.2
    endloop
  endfacet
  facet normal -0.27 -0.64 -0.72
    outer loop
      vertex -6.36 -6.36 -11
      vertex 0 0 -19
      vertex 0 -9 -11
    endloop
  endfacet
  facet normal 0.13 -0.66 -0.74
    outer loop
      vertex 0 -20 -1.2
      vertex 0 -9 -11
      vertex 7.65 -18.48 -1.2
    endloop
  endfacet
  facet normal 0.25 -0.59 -0.77
    outer loop
      vertex 7.65 -18.48 -1.2
      vertex 0 -9 -11
      vertex 6.36 -6.36 -11
    endloop
  endfacet
  facet normal 0.37 -0.56 -0.74
    outer loop
      vertex 7.65 -18.48 -1.2
      vertex 6.36 -6.36 -11
      vertex 14.14 -14.14 -1.2
    endloop
  endfacet
  facet normal 0.27 -0.64 -0.72
    outer loop
      vertex 0 -9 -11
      vertex 0 0 -19
      vertex 6.36 -6.36 -11
    endloop
  endfacet
  facet normal 0.56 -0.37 -0.74
    outer loop
      vertex 14.14 -14.14 -1.2
      vertex 6.36 -6.36 -11
      vertex 18.48 -7.65 -1.2
    endloop
  endfacet
  facet normal 0.59 -0.25 -0.77
    outer loop
      vertex 18.48 -7.65 -1.2
      vertex 6.36 -6.36 -11
      vertex 9 0 -11
    endloop
  endfacet
  facet normal 0.66 -0.13 -0.74
    outer loop
      vertex 18.48 -7.65 -1.2
      vertex 9 0 -11
      vertex 20 0 -1.2
    endloop
  endfacet
  facet normal 0.64 -0.27 -0.72
    outer loop
      vertex 6.36 -6.36 -11
      vertex 0 0 -19
      vertex 9 0 -11
    endloop
  endfacet
endsolid brilliant_gem
```

## HTML

<details>
<summary>Click to expand</summary>

Hidden content with **Markdown** inside.

</details>

<p align="center">Centered with <code>align="center"</code></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/theme-dark-blue">
  <img alt="theme badge" src="https://img.shields.io/badge/theme-light-lightgrey">
</picture>

<script>alert('scripts are stripped, like on GitHub')</script>

## Footnotes

Here's a sentence with a footnote.[^1] And another.[^note]

[^1]: The first footnote.
[^note]: A named footnote, with `code`.

---

Links: [jump to Tables](#tables) · [another file](other.md) · [a section in it](other.md#a-section)
