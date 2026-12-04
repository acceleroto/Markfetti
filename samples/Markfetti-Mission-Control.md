---
title: "MARKFETTI // Mission Control"
author: "Deep Sky Systems"
version: 1.0
tags: [markdown, demo, regression, astronomy]
---

# 🚀 MARKFETTI // Mission Control

**MISSION 042 · THE CONFETTI NEBULA**  
*Flight readiness report — classified as ridiculously readable.*

![Mission badge](https://img.shields.io/badge/MISSION-042-7c3aed?style=for-the-badge) ![Status](https://img.shields.io/badge/STATUS-GO-10b981?style=for-the-badge) ![Markdown](https://img.shields.io/badge/FORMAT-Markdown-222222?style=for-the-badge)

> [!NOTE]
> This document is both a fictional spacecraft operations manual and a Markdown renderer test suite. Some sections deliberately contain unsupported extensions or malformed input. A graceful fallback is a successful result.

**Navigation:** [Typography](#01--typography) · [Flight plan](#02--flight-plan) · [Code](#05--code-laboratory) · [Math](#06--orbital-mechanics) · [Diagrams](#07--mission-diagrams) · [Maps](#08--ground-track) · [3D](#09--hardware-bay) · [QA](#12--acceptance-checklist)

---

## 01 — Typography

The *first* rule of interstellar travel is **never panic**. The ***second rule*** is to bring a backup. ~~The third rule is to ignore the first two.~~

_Italic with underscores_, __bold with underscores__, ___both___, **bold with *nested italics***, *italic with **nested bold***, ~~deleted with **bold** inside~~. A variable named `snake_case` and an ordinary snake_case identifier should remain intact.

### Heading level three
#### Heading level four
##### Heading level five
###### Heading level six

Setext level one
================

Setext level two
----------------

### Repeated heading

First anchor target.

### Repeated heading

Second anchor target. Try [first](#repeated-heading) and [second](#repeated-heading-1).

### Café, Δv & 日本語 🚀

Smart punctuation: “Hello,” ‘pilot’ — en dash – ellipsis … straight quotes "hello" and apostrophe 'test'.

Unicode: α β γ Δ Ω ∞ ≈ ≠ ≤ ≥ → ↔ √ ∑ ∫ · 𝛑 𝄞 𐐷. Emoji: 🚀 🌌 🛰️ 🧑‍🚀 👩🏽‍💻 🇺🇸 👨‍👩‍👧‍👦. Shortcodes: :rocket: :sparkles: :warning: :white_check_mark: :tada: :octocat: :not_a_real_emoji:.

Combining vs composed: café / café; Å / Å. CJK: 日本語の文章です。 中文测试。 한국어 테스트. RTL: العربية جميلة. שלום עולם. Mixed direction: Flight 42 — مرحبًا — 123.

This line ends with two spaces.  
This is a hard break using a backslash.\
This line continues normally
across a soft break in source.

Escapes: \*not italic\* \_not italic\_ \# not a heading \[not a link\] \`literal backticks\` \~\~not deleted\~\~ \| pipe \\ backslash.

Entities: &amp; &lt; &gt; &quot; &copy; &nbsp; &#169; &#x1F680; &unknownentity;.

Horizontal rules (three syntaxes):

***

___

- - -

## 02 — Flight plan

### Nested lists

- Launch vehicle
  - Stage 1
    - Engine A
    - Engine B
  - Stage 2
- Payload
  - Telescope
  - Spectrometer

* Asterisk marker
* Second item

+ Plus marker
+ Second item

3. Begin at three.
4. Continue at four.
   1. Nested ordered list.
   2. Another step.
      - Mixed marker.
5. Final step.

1) Parenthesis numbering
2) Another item

- A loose list item with multiple paragraphs.

  This paragraph belongs to the same item.

  > A quotation inside a list item.

  ```text
  A fenced block inside a list.
  ```

- Last loose item.

### Flight readiness

- [x] Navigation aligned
- [x] Coffee loaded
- [ ] Acquire the Confetti Nebula
  - [x] Slew to target
  - [ ] Capture 120 light frames
  - [ ] Calibrate and stack
- [X] Uppercase checkbox marker
- [ ] **Bold task** with [reference][commonmark]

### Flight director's log

> The universe is under no obligation to make sense to you.
>
> — Flight director's fictional log
>
>> Nested transmission: signal acquired.
>>
>>> Third-level relay: **GO**.
>
> - Oxygen: nominal
> - Power: nominal
>
> `STATUS=GREEN`

## 03 — Alerts and telemetry

> [!NOTE]
> The telescope is operating at nominal temperature.

> [!TIP]
> Press <kbd>⌘</kbd> + <kbd>F</kbd> to find **CONFETTI-042**.

> [!IMPORTANT]
> Confirm the target before enabling autonomous tracking.
>
> Multiple paragraphs and a [link](#12--acceptance-checklist) inside an alert.

> [!WARNING]
> Solar pointing is prohibited without a suitable solar filter.

> [!CAUTION]
> This spacecraft runs on imaginary hardware.

> [!UNKNOWN]
> Unknown alert type: should degrade to a readable blockquote.

### Telemetry table

| Subsystem | State | Temperature | Power |
| :--- | :---: | ---: | ---: |
| **Primary optics** | 🟢 GO | −10.5 °C | 24 W |
| Flight computer | 🟢 GO | 42 °C | 18 W |
| Reaction wheels | 🟡 STANDBY | 31 °C | 12 W |
| Coffee reactor | 🔴 ~~OFF~~ | 99 °C | 1,200 W |
| Bus `A\|B` | :rocket: | — | 0 W |
| [Navigation](#06--orbital-mechanics) | *Ready* | 20 °C | **5 W** |

| Left | Center | Right |
|:-----|:------:|------:|
| A | B | 1 |
| escaped \| pipe | `inline code` | 123456789 |
| empty next | | |
| short row |
| extra | cell | here | ignored? |

Compact table without outer pipes:

Name | Value
--- | ---
Mass | 42 kg
Velocity | 7.8 km/s

Wide table (horizontal overflow test):

| ID | Target | RA | Dec | Filter | Exposure | Gain | Offset | Sensor | Temperature | Seeing | Guiding RMS | Notes |
|---|---|---|---|---|---:|---:|---:|---|---:|---:|---:|---|
| 042 | Confetti Nebula | 05h35m | −05°23′ | Hα/OIII | 300 s | 100 | 50 | IMX571 | −10 °C | 2.1″ | 0.62″ | Extremely long telemetry description for testing responsive table layout |

## 04 — Links, imagery and HTML

Inline [Markfetti on the Mac App Store](https://apps.apple.com/us/app/markfetti/id6834076636?mt=12 "Open the App Store") · [reference-style link][commonmark] · [CommonMark][] · [CommonMark] · <https://commonmark.org> · https://commonmark.org · www.example.com · <pilot@example.com> · pilot@example.com.

Relative file tests (intentionally absent): [Sibling Markdown](./companion.md), [file with spaces](./a%20file.md), [same document](./Markfetti-Mission-Control.md), [back to top](#markfetti--mission-control).

[commonmark]: https://commonmark.org/ "CommonMark specification"

### Remote images

![Earth photographed during Apollo 17](https://upload.wikimedia.org/wikipedia/commons/9/97/The_Earth_seen_from_Apollo_17.jpg "The Blue Marble")

[![Clickable mission badge](https://img.shields.io/badge/CLICK-ME-6366f1)](https://commonmark.org/)

![Intentional missing local image](./missing-image.png "Fallback test")

### HTML and appearance

<details>
<summary>🛸 Open classified payload manifest</summary>

**Payload:** one telescope, three batteries, and an unreasonable quantity of glitter.

- Nested Markdown inside HTML
- `payload.mass = 42`

| Item | Count |
|---|---:|
| Stars | 1000 |
| Snacks | 12 |

<details>
<summary>Nested disclosure</summary>

CONFETTI-042: secret search target.

</details>
</details>

<details open>
<summary>Initially open disclosure</summary>
<p>This content should start visible.</p>
</details>

Keyboard: <kbd>⌘</kbd> + <kbd>⇧</kbd> + <kbd>P</kbd>. HTML: <mark>highlighted</mark>, <u>underlined</u>, H<sub>2</sub>O, E=mc<sup>2</sup>, <abbr title="Periodic Error">PE</abbr>, <del>old</del>, <ins>new</ins>, <small>small print</small>, <samp>READY</samp>.

<p align="center"><strong>★ CENTERED TRANSMISSION ★</strong></p>

<progress value="72" max="100">72%</progress> <meter min="0" max="100" value="88">88%</meter>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/DARK-MODE-111827?style=for-the-badge">
  <img alt="Appearance-sensitive badge" src="https://img.shields.io/badge/LIGHT-MODE-e5e7eb?style=for-the-badge">
</picture>

![Light theme image](https://img.shields.io/badge/LIGHT-ONLY-e5e7eb#gh-light-mode-only)
![Dark theme image](https://img.shields.io/badge/DARK-ONLY-111827#gh-dark-mode-only)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 100" width="320" height="100" role="img" aria-label="Orbital illustration"><rect width="320" height="100" rx="12" fill="#151b35"/><ellipse cx="160" cy="50" rx="110" ry="25" transform="rotate(-12 160 50)" fill="none" stroke="#50e3c2" stroke-width="2"/><circle cx="160" cy="50" r="25" fill="#8b5cf6"/><circle cx="257" cy="20" r="7" fill="#fbbf24"/><text x="15" y="85" fill="white" font-size="12">ORBITAL VECTOR 042</text></svg>

<!-- This comment should not be visible in rendered output. -->

## 05 — Code laboratory

Inline code: `let x = 42`, `` a `backtick` inside ``, `**not bold**`, `<tag>`, `a < b && b > c`.

```swift
import SwiftUI

struct MissionStatus: View {
    let target = "Confetti Nebula"
    @State private var ready = true
    var body: some View {
        Label(target, systemImage: ready ? "checkmark.circle.fill" : "hourglass")
            .foregroundStyle(ready ? .green : .orange)
    }
}
```

```python
from dataclasses import dataclass
import math

@dataclass
class Orbit:
    radius: float
    mu: float = 3.986004418e14

    def period(self) -> float:
        return 2 * math.pi * math.sqrt(self.radius**3 / self.mu)

print(f"Period: {Orbit(6.771e6).period():.2f} s")
```

```javascript
const stars = Array.from({ length: 42 }, (_, i) => ({ id: i, flux: i ** 2 }));
const bright = stars.filter(({ flux }) => flux > 100);
console.log(`Detected ${bright.length} stars`);
```

```typescript
interface Telemetry { readonly id: number; state: 'GO' | 'HOLD' }
const packet: Telemetry = { id: 42, state: 'GO' };
```

```rust
fn main() {
    let stars: Vec<u32> = (1..=10).map(|x| x * x).collect();
    println!("{:?}", stars);
}
```

```cpp
#include <iostream>
constexpr double pi = 3.141592653589793;
int main() { std::cout << pi << '\n'; }
```

```c
#include <stdint.h>
uint32_t checksum(uint32_t a, uint32_t b) { return a ^ b; }
```

```csharp
public record Star(string Name, double Flux);
var star = new Star("Polaris", 42.0);
Console.WriteLine(star);
```

```go
package main
import "fmt"
func main() { fmt.Println("GO for launch") }
```

```kotlin
val stars = listOf("Vega", "Sirius", "Polaris")
fun main() = println(stars.joinToString())
```

```ruby
puts (1..5).map { |n| n ** 2 }.join(', ')
```

```bash
#!/usr/bin/env bash
set -euo pipefail
printf 'Mission %s: %s\n' "042" "GO"
```

```json
{"mission": 42, "ready": true, "target": "Confetti", "channels": ["Ha", "OIII"], "error": null}
```

```yaml
mission: 42
ready: true
channels:
  - Ha
  - OIII
```

```toml
[mission]
id = 42
ready = true
```

```sql
SELECT target, AVG(flux) AS mean_flux
FROM observations WHERE quality >= 0.95
GROUP BY target ORDER BY mean_flux DESC;
```

```html
<section class="mission"><h1>GO &amp; fly</h1></section>
```

```css
.mission { color: #50e3c2; display: grid; gap: 1rem; }
@media (prefers-color-scheme: dark) { body { background: #101425; } }
```

```xml
<mission id="42"><status>GO</status></mission>
```

```diff
- status = "HOLD"
+ status = "GO"
  mission = 42
```

```ini
[tracking]
rate=1.0
pec=true
```

```dockerfile
FROM alpine:3.20
RUN echo 'Mission ready'
CMD ["sh"]
```

```makefile
.PHONY: test
test:
	@echo "GO"
```

```text
Plain text, no highlighting: **not bold**, $not_math$, <not-html>.
```

```
Unlabeled fence.
```

~~~python
# Tilde fence
print("hello")
~~~

````markdown
# Literal Markdown
```swift
let status = "GO"
```
> [!TIP]
> This must remain source code.
````

    Indented code block
    * not a list
    <not-html>

```unknown-language-042
Graceful fallback for unknown language.
```

```swift title="Mission.swift" linenums
// Optional fence metadata
let mission = 42
```

## 06 — Orbital mechanics

Inline math: $E=mc^2$, $\Delta v=\sqrt{\mu/r}$, $\alpha+\beta=\gamma$, and $\frac{1}{2}mv^2$.

Alternate delimiters (implementation-dependent): \(a^2+b^2=c^2\).

$$
T=2\pi\sqrt{\frac{a^3}{\mu}}
$$

$$
\begin{aligned}
v &= \sqrt{\frac{\mu}{r}}\\
\epsilon &= \frac{v^2}{2}-\frac{\mu}{r}\\
F &= G\frac{m_1m_2}{r^2}
\end{aligned}
$$

$$
\mathbf R_z(\theta)=\begin{bmatrix}
\cos\theta & -\sin\theta & 0\\
\sin\theta & \cos\theta & 0\\
0 & 0 & 1
\end{bmatrix}
$$

$$
\int_{-\infty}^{\infty}e^{-x^2}\,dx=\sqrt{\pi},\qquad
\sum_{n=1}^{\infty}\frac{1}{n^2}=\frac{\pi^2}{6}
$$

$$
f(x)=\begin{cases}x^2 & x\geq 0\\-x & x<0\end{cases}
$$

$$
\underbrace{\color{#8b5cf6}{\nabla\cdot\mathbf E}}_{\text{electric flux}}=\frac{\rho}{\varepsilon_0}
$$

\[
\boxed{\text{Alternate display delimiter}}
\]

| Parameter | Formula |
|---|---|
| Photon energy | $E=h\nu$ |
| Diffraction | $\theta=1.22\lambda/D$ |

Currency is not math: $5.00 and $12.99; escaped dollar: \$42. Code: `$x^2$`.

## 07 — Mission diagrams

Each block below is independent; availability depends on the bundled Mermaid version.

### Flight decision tree

```mermaid
flowchart TD
    A([Mission start]) --> B{Sky clear?}
    B -->|Yes| C[Cool camera]
    B -->|No| D[Wait for weather]
    D --> B
    C --> E[Plate solve]
    E --> F{Target locked?}
    F -->|No| E
    F -->|Yes| G[Capture photons]
    G --> H([Celebrate])
    classDef go fill:#087f5b,color:#fff,stroke:#50e3c2
    class G,H go
```

### Communications sequence

```mermaid
sequenceDiagram
    autonumber
    participant P as Pilot
    participant C as Flight Computer
    participant M as Mount
    participant S as Sensor
    P->>C: Acquire target
    C->>M: Slew
    M-->>C: Position locked
    loop Every exposure
        C->>S: Capture
        S-->>C: Frame ready
    end
    alt All frames valid
        C-->>P: Mission complete
    else Error
        C-->>P: Retry required
    end
```

### System architecture

```mermaid
classDiagram
    class Spacecraft {
        +String name
        +launch()
    }
    class Telescope {
        +float aperture
        +focus()
    }
    class Camera {
        +float temperature
        +capture()
    }
    Spacecraft *-- Telescope
    Telescope o-- Camera
```

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Slewing: target selected
    Slewing --> Tracking: locked
    Tracking --> Imaging: expose
    Imaging --> Tracking: frame done
    Tracking --> Idle: park
    Idle --> [*]
```

```mermaid
erDiagram
    MISSION ||--o{ EXPOSURE : contains
    CAMERA ||--o{ EXPOSURE : captures
    MISSION {
        int id PK
        string target
    }
    EXPOSURE {
        int id PK
        float duration
    }
    CAMERA {
        string serial PK
    }
```

### Mission timeline

```mermaid
gantt
    title Confetti Nebula imaging campaign
    dateFormat YYYY-MM-DD
    section Preparation
    Hardware checkout :done, a, 2026-12-01, 2d
    Calibration :active, b, after a, 2d
    section Observation
    Capture light frames :c, after b, 4d
    Stack and process :d, after c, 2d
    Publish :milestone, after d, 0d
```

```mermaid
pie showData
    title Spacecraft power budget (W)
    "Optics" : 24
    "Computer" : 18
    "Mount" : 12
    "Other" : 6
```

```mermaid
gitGraph
    commit id: "Launch"
    branch experiment
    checkout experiment
    commit id: "New optics"
    checkout main
    commit id: "Telemetry"
    merge experiment
    commit id: "Mission ready" tag: "v1.0"
```

```mermaid
journey
    title A night under the stars
    section Setup
      Polar align: 3: Pilot
      Focus: 4: Pilot
    section Imaging
      Capture: 5: Computer
      Sleep: 5: Pilot
```

```mermaid
mindmap
  root((Confetti))
    Science
      Photons
      Spectra
    Hardware
      Telescope
      Camera
    Software
      Markdown
      Telemetry
```

```mermaid
timeline
    title Mission history
    2024 : Concept
    2025 : Prototype : Testing
    2026 : Launch
```

```mermaid
xychart-beta
    title "Guiding RMS (arcseconds)"
    x-axis [1, 2, 3, 4, 5, 6]
    y-axis "RMS" 0 --> 1.5
    bar [1.2, 0.9, 0.7, 0.8, 0.6, 0.5]
    line [1.2, 0.9, 0.7, 0.8, 0.6, 0.5]
```

```mermaid
quadrantChart
    title Mission priorities
    x-axis Low effort --> High effort
    y-axis Low impact --> High impact
    quadrant-1 Plan
    quadrant-2 Do now
    quadrant-3 Optional
    quadrant-4 Reconsider
    Focus: [0.2, 0.9]
    New mount: [0.8, 0.9]
    Stickers: [0.2, 0.2]
```

```mermaid
sankey-beta
Photons,Optics,100
Optics,Sensor,80
Optics,Loss,20
Sensor,Signal,60
Sensor,Noise,20
```

## 08 — Ground track

### GeoJSON: observatories of the American Southwest

Coordinates are longitude, latitude. Includes points, a line, and a polygon. Map tiles may require connectivity.

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {"type":"Feature","properties":{"name":"Kitt Peak","marker-color":"#8b5cf6"},"geometry":{"type":"Point","coordinates":[-111.5967,31.9583]}},
    {"type":"Feature","properties":{"name":"McDonald Observatory","marker-color":"#10b981"},"geometry":{"type":"Point","coordinates":[-104.0147,30.6717]}},
    {"type":"Feature","properties":{"name":"Very Large Array"},"geometry":{"type":"Point","coordinates":[-107.6184,34.0784]}},
    {"type":"Feature","properties":{"name":"Illustrative relay path","stroke":"#f59e0b","stroke-width":3},"geometry":{"type":"LineString","coordinates":[[-111.5967,31.9583],[-107.6184,34.0784],[-104.0147,30.6717]]}},
    {"type":"Feature","properties":{"name":"Illustrative survey region","fill":"#6366f1","fill-opacity":0.25},"geometry":{"type":"Polygon","coordinates":[[[-110,32],[-108,32],[-108,33],[-110,33],[-110,32]]]}}
  ]
}
```

### TopoJSON: shared boundaries

Two adjacent polygons share arc 1, with the second polygon traversing it in reverse.

```topojson
{
  "type":"Topology",
  "objects":{"zones":{"type":"GeometryCollection","geometries":[
    {"type":"Polygon","properties":{"name":"West zone"},"arcs":[[0,1,2]]},
    {"type":"Polygon","properties":{"name":"East zone"},"arcs":[[3,-2]]}
  ]}},
  "arcs":[
    [[-110,32],[-109,32]],
    [[-109,32],[-109,33]],
    [[-109,33],[-110,33],[-110,32]],
    [[-109,32],[-108,32],[-108,33],[-109,33]]
  ]
}
```

## 09 — Hardware bay

### Interactive ASCII STL — Confetti-class launch vehicle

Rotate and zoom the model. A 58-unit rocket: engine bell, body tube with a payload band, ogive nose cone and four swept fins, built from 912 triangles.

```stl
solid confetti_rocket
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 3.28 0.88 0
   vertex 3.4 0 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 2.94 1.7 0
   vertex 3.28 0.88 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 2.4 2.4 0
   vertex 2.94 1.7 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 1.7 2.94 0
   vertex 2.4 2.4 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 0.88 3.28 0
   vertex 1.7 2.94 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 0 3.4 0
   vertex 0.88 3.28 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -0.88 3.28 0
   vertex 0 3.4 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -1.7 2.94 0
   vertex -0.88 3.28 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -2.4 2.4 0
   vertex -1.7 2.94 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -2.94 1.7 0
   vertex -2.4 2.4 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -3.28 0.88 0
   vertex -2.94 1.7 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -3.4 0 0
   vertex -3.28 0.88 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -3.28 -0.88 0
   vertex -3.4 0 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -2.94 -1.7 0
   vertex -3.28 -0.88 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -2.4 -2.4 0
   vertex -2.94 -1.7 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -1.7 -2.94 0
   vertex -2.4 -2.4 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex -0.88 -3.28 0
   vertex -1.7 -2.94 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 0 -3.4 0
   vertex -0.88 -3.28 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 0.88 -3.28 0
   vertex 0 -3.4 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 1.7 -2.94 0
   vertex 0.88 -3.28 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 2.4 -2.4 0
   vertex 1.7 -2.94 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 2.94 -1.7 0
   vertex 2.4 -2.4 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 3.28 -0.88 0
   vertex 2.94 -1.7 0
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 0 0
   vertex 3.4 0 0
   vertex 3.28 -0.88 0
  endloop
 endfacet
 facet normal 0.95 0.13 0.29
  outer loop
   vertex 3.4 0 0
   vertex 3.28 0.88 0
   vertex 2.84 0.76 1.5
  endloop
 endfacet
 facet normal 0.95 0.13 0.29
  outer loop
   vertex 3.4 0 0
   vertex 2.84 0.76 1.5
   vertex 2.95 0 1.5
  endloop
 endfacet
 facet normal 0.88 0.37 0.29
  outer loop
   vertex 3.28 0.88 0
   vertex 2.94 1.7 0
   vertex 2.55 1.47 1.5
  endloop
 endfacet
 facet normal 0.88 0.37 0.29
  outer loop
   vertex 3.28 0.88 0
   vertex 2.55 1.47 1.5
   vertex 2.84 0.76 1.5
  endloop
 endfacet
 facet normal 0.76 0.58 0.29
  outer loop
   vertex 2.94 1.7 0
   vertex 2.4 2.4 0
   vertex 2.08 2.08 1.5
  endloop
 endfacet
 facet normal 0.76 0.58 0.29
  outer loop
   vertex 2.94 1.7 0
   vertex 2.08 2.08 1.5
   vertex 2.55 1.47 1.5
  endloop
 endfacet
 facet normal 0.58 0.76 0.29
  outer loop
   vertex 2.4 2.4 0
   vertex 1.7 2.94 0
   vertex 1.47 2.55 1.5
  endloop
 endfacet
 facet normal 0.58 0.76 0.29
  outer loop
   vertex 2.4 2.4 0
   vertex 1.47 2.55 1.5
   vertex 2.08 2.08 1.5
  endloop
 endfacet
 facet normal 0.37 0.88 0.29
  outer loop
   vertex 1.7 2.94 0
   vertex 0.88 3.28 0
   vertex 0.76 2.84 1.5
  endloop
 endfacet
 facet normal 0.37 0.88 0.29
  outer loop
   vertex 1.7 2.94 0
   vertex 0.76 2.84 1.5
   vertex 1.47 2.55 1.5
  endloop
 endfacet
 facet normal 0.13 0.95 0.29
  outer loop
   vertex 0.88 3.28 0
   vertex 0 3.4 0
   vertex 0 2.95 1.5
  endloop
 endfacet
 facet normal 0.13 0.95 0.29
  outer loop
   vertex 0.88 3.28 0
   vertex 0 2.95 1.5
   vertex 0.76 2.84 1.5
  endloop
 endfacet
 facet normal -0.13 0.95 0.29
  outer loop
   vertex 0 3.4 0
   vertex -0.88 3.28 0
   vertex -0.76 2.84 1.5
  endloop
 endfacet
 facet normal -0.13 0.95 0.29
  outer loop
   vertex 0 3.4 0
   vertex -0.76 2.84 1.5
   vertex 0 2.95 1.5
  endloop
 endfacet
 facet normal -0.37 0.88 0.29
  outer loop
   vertex -0.88 3.28 0
   vertex -1.7 2.94 0
   vertex -1.47 2.55 1.5
  endloop
 endfacet
 facet normal -0.37 0.88 0.29
  outer loop
   vertex -0.88 3.28 0
   vertex -1.47 2.55 1.5
   vertex -0.76 2.84 1.5
  endloop
 endfacet
 facet normal -0.58 0.76 0.29
  outer loop
   vertex -1.7 2.94 0
   vertex -2.4 2.4 0
   vertex -2.08 2.08 1.5
  endloop
 endfacet
 facet normal -0.58 0.76 0.29
  outer loop
   vertex -1.7 2.94 0
   vertex -2.08 2.08 1.5
   vertex -1.47 2.55 1.5
  endloop
 endfacet
 facet normal -0.76 0.58 0.29
  outer loop
   vertex -2.4 2.4 0
   vertex -2.94 1.7 0
   vertex -2.55 1.47 1.5
  endloop
 endfacet
 facet normal -0.76 0.58 0.29
  outer loop
   vertex -2.4 2.4 0
   vertex -2.55 1.47 1.5
   vertex -2.08 2.08 1.5
  endloop
 endfacet
 facet normal -0.88 0.37 0.29
  outer loop
   vertex -2.94 1.7 0
   vertex -3.28 0.88 0
   vertex -2.84 0.76 1.5
  endloop
 endfacet
 facet normal -0.88 0.37 0.29
  outer loop
   vertex -2.94 1.7 0
   vertex -2.84 0.76 1.5
   vertex -2.55 1.47 1.5
  endloop
 endfacet
 facet normal -0.95 0.13 0.29
  outer loop
   vertex -3.28 0.88 0
   vertex -3.4 0 0
   vertex -2.95 0 1.5
  endloop
 endfacet
 facet normal -0.95 0.13 0.29
  outer loop
   vertex -3.28 0.88 0
   vertex -2.95 0 1.5
   vertex -2.84 0.76 1.5
  endloop
 endfacet
 facet normal -0.95 -0.13 0.29
  outer loop
   vertex -3.4 0 0
   vertex -3.28 -0.88 0
   vertex -2.84 -0.76 1.5
  endloop
 endfacet
 facet normal -0.95 -0.13 0.29
  outer loop
   vertex -3.4 0 0
   vertex -2.84 -0.76 1.5
   vertex -2.95 0 1.5
  endloop
 endfacet
 facet normal -0.88 -0.37 0.29
  outer loop
   vertex -3.28 -0.88 0
   vertex -2.94 -1.7 0
   vertex -2.55 -1.47 1.5
  endloop
 endfacet
 facet normal -0.88 -0.37 0.29
  outer loop
   vertex -3.28 -0.88 0
   vertex -2.55 -1.47 1.5
   vertex -2.84 -0.76 1.5
  endloop
 endfacet
 facet normal -0.76 -0.58 0.29
  outer loop
   vertex -2.94 -1.7 0
   vertex -2.4 -2.4 0
   vertex -2.08 -2.08 1.5
  endloop
 endfacet
 facet normal -0.76 -0.58 0.29
  outer loop
   vertex -2.94 -1.7 0
   vertex -2.08 -2.08 1.5
   vertex -2.55 -1.47 1.5
  endloop
 endfacet
 facet normal -0.58 -0.76 0.29
  outer loop
   vertex -2.4 -2.4 0
   vertex -1.7 -2.94 0
   vertex -1.47 -2.55 1.5
  endloop
 endfacet
 facet normal -0.58 -0.76 0.29
  outer loop
   vertex -2.4 -2.4 0
   vertex -1.47 -2.55 1.5
   vertex -2.08 -2.08 1.5
  endloop
 endfacet
 facet normal -0.37 -0.88 0.29
  outer loop
   vertex -1.7 -2.94 0
   vertex -0.88 -3.28 0
   vertex -0.76 -2.84 1.5
  endloop
 endfacet
 facet normal -0.37 -0.88 0.29
  outer loop
   vertex -1.7 -2.94 0
   vertex -0.76 -2.84 1.5
   vertex -1.47 -2.55 1.5
  endloop
 endfacet
 facet normal -0.13 -0.95 0.29
  outer loop
   vertex -0.88 -3.28 0
   vertex 0 -3.4 0
   vertex 0 -2.95 1.5
  endloop
 endfacet
 facet normal -0.13 -0.95 0.29
  outer loop
   vertex -0.88 -3.28 0
   vertex 0 -2.95 1.5
   vertex -0.76 -2.84 1.5
  endloop
 endfacet
 facet normal 0.13 -0.95 0.29
  outer loop
   vertex 0 -3.4 0
   vertex 0.88 -3.28 0
   vertex 0.76 -2.84 1.5
  endloop
 endfacet
 facet normal 0.13 -0.95 0.29
  outer loop
   vertex 0 -3.4 0
   vertex 0.76 -2.84 1.5
   vertex 0 -2.95 1.5
  endloop
 endfacet
 facet normal 0.37 -0.88 0.29
  outer loop
   vertex 0.88 -3.28 0
   vertex 1.7 -2.94 0
   vertex 1.47 -2.55 1.5
  endloop
 endfacet
 facet normal 0.37 -0.88 0.29
  outer loop
   vertex 0.88 -3.28 0
   vertex 1.47 -2.55 1.5
   vertex 0.76 -2.84 1.5
  endloop
 endfacet
 facet normal 0.58 -0.76 0.29
  outer loop
   vertex 1.7 -2.94 0
   vertex 2.4 -2.4 0
   vertex 2.08 -2.08 1.5
  endloop
 endfacet
 facet normal 0.58 -0.76 0.29
  outer loop
   vertex 1.7 -2.94 0
   vertex 2.08 -2.08 1.5
   vertex 1.47 -2.55 1.5
  endloop
 endfacet
 facet normal 0.76 -0.58 0.29
  outer loop
   vertex 2.4 -2.4 0
   vertex 2.94 -1.7 0
   vertex 2.55 -1.47 1.5
  endloop
 endfacet
 facet normal 0.76 -0.58 0.29
  outer loop
   vertex 2.4 -2.4 0
   vertex 2.55 -1.47 1.5
   vertex 2.08 -2.08 1.5
  endloop
 endfacet
 facet normal 0.88 -0.37 0.29
  outer loop
   vertex 2.94 -1.7 0
   vertex 3.28 -0.88 0
   vertex 2.84 -0.76 1.5
  endloop
 endfacet
 facet normal 0.88 -0.37 0.29
  outer loop
   vertex 2.94 -1.7 0
   vertex 2.84 -0.76 1.5
   vertex 2.55 -1.47 1.5
  endloop
 endfacet
 facet normal 0.95 -0.13 0.29
  outer loop
   vertex 3.28 -0.88 0
   vertex 3.4 0 0
   vertex 2.95 0 1.5
  endloop
 endfacet
 facet normal 0.95 -0.13 0.29
  outer loop
   vertex 3.28 -0.88 0
   vertex 2.95 0 1.5
   vertex 2.84 -0.76 1.5
  endloop
 endfacet
 facet normal 0.97 0.13 0.18
  outer loop
   vertex 2.95 0 1.5
   vertex 2.84 0.76 1.5
   vertex 2.57 0.69 3
  endloop
 endfacet
 facet normal 0.97 0.13 0.18
  outer loop
   vertex 2.95 0 1.5
   vertex 2.57 0.69 3
   vertex 2.66 0 3
  endloop
 endfacet
 facet normal 0.91 0.38 0.18
  outer loop
   vertex 2.84 0.76 1.5
   vertex 2.55 1.47 1.5
   vertex 2.3 1.33 3
  endloop
 endfacet
 facet normal 0.91 0.38 0.18
  outer loop
   vertex 2.84 0.76 1.5
   vertex 2.3 1.33 3
   vertex 2.57 0.69 3
  endloop
 endfacet
 facet normal 0.78 0.6 0.18
  outer loop
   vertex 2.55 1.47 1.5
   vertex 2.08 2.08 1.5
   vertex 1.88 1.88 3
  endloop
 endfacet
 facet normal 0.78 0.6 0.18
  outer loop
   vertex 2.55 1.47 1.5
   vertex 1.88 1.88 3
   vertex 2.3 1.33 3
  endloop
 endfacet
 facet normal 0.6 0.78 0.18
  outer loop
   vertex 2.08 2.08 1.5
   vertex 1.47 2.55 1.5
   vertex 1.33 2.3 3
  endloop
 endfacet
 facet normal 0.6 0.78 0.18
  outer loop
   vertex 2.08 2.08 1.5
   vertex 1.33 2.3 3
   vertex 1.88 1.88 3
  endloop
 endfacet
 facet normal 0.38 0.91 0.18
  outer loop
   vertex 1.47 2.55 1.5
   vertex 0.76 2.84 1.5
   vertex 0.69 2.57 3
  endloop
 endfacet
 facet normal 0.38 0.91 0.18
  outer loop
   vertex 1.47 2.55 1.5
   vertex 0.69 2.57 3
   vertex 1.33 2.3 3
  endloop
 endfacet
 facet normal 0.13 0.97 0.18
  outer loop
   vertex 0.76 2.84 1.5
   vertex 0 2.95 1.5
   vertex 0 2.66 3
  endloop
 endfacet
 facet normal 0.13 0.97 0.18
  outer loop
   vertex 0.76 2.84 1.5
   vertex 0 2.66 3
   vertex 0.69 2.57 3
  endloop
 endfacet
 facet normal -0.13 0.97 0.18
  outer loop
   vertex 0 2.95 1.5
   vertex -0.76 2.84 1.5
   vertex -0.69 2.57 3
  endloop
 endfacet
 facet normal -0.13 0.97 0.18
  outer loop
   vertex 0 2.95 1.5
   vertex -0.69 2.57 3
   vertex 0 2.66 3
  endloop
 endfacet
 facet normal -0.38 0.91 0.18
  outer loop
   vertex -0.76 2.84 1.5
   vertex -1.47 2.55 1.5
   vertex -1.33 2.3 3
  endloop
 endfacet
 facet normal -0.38 0.91 0.18
  outer loop
   vertex -0.76 2.84 1.5
   vertex -1.33 2.3 3
   vertex -0.69 2.57 3
  endloop
 endfacet
 facet normal -0.6 0.78 0.18
  outer loop
   vertex -1.47 2.55 1.5
   vertex -2.08 2.08 1.5
   vertex -1.88 1.88 3
  endloop
 endfacet
 facet normal -0.6 0.78 0.18
  outer loop
   vertex -1.47 2.55 1.5
   vertex -1.88 1.88 3
   vertex -1.33 2.3 3
  endloop
 endfacet
 facet normal -0.78 0.6 0.18
  outer loop
   vertex -2.08 2.08 1.5
   vertex -2.55 1.47 1.5
   vertex -2.3 1.33 3
  endloop
 endfacet
 facet normal -0.78 0.6 0.18
  outer loop
   vertex -2.08 2.08 1.5
   vertex -2.3 1.33 3
   vertex -1.88 1.88 3
  endloop
 endfacet
 facet normal -0.91 0.38 0.18
  outer loop
   vertex -2.55 1.47 1.5
   vertex -2.84 0.76 1.5
   vertex -2.57 0.69 3
  endloop
 endfacet
 facet normal -0.91 0.38 0.18
  outer loop
   vertex -2.55 1.47 1.5
   vertex -2.57 0.69 3
   vertex -2.3 1.33 3
  endloop
 endfacet
 facet normal -0.97 0.13 0.18
  outer loop
   vertex -2.84 0.76 1.5
   vertex -2.95 0 1.5
   vertex -2.66 0 3
  endloop
 endfacet
 facet normal -0.97 0.13 0.18
  outer loop
   vertex -2.84 0.76 1.5
   vertex -2.66 0 3
   vertex -2.57 0.69 3
  endloop
 endfacet
 facet normal -0.97 -0.13 0.18
  outer loop
   vertex -2.95 0 1.5
   vertex -2.84 -0.76 1.5
   vertex -2.57 -0.69 3
  endloop
 endfacet
 facet normal -0.97 -0.13 0.18
  outer loop
   vertex -2.95 0 1.5
   vertex -2.57 -0.69 3
   vertex -2.66 0 3
  endloop
 endfacet
 facet normal -0.91 -0.38 0.18
  outer loop
   vertex -2.84 -0.76 1.5
   vertex -2.55 -1.47 1.5
   vertex -2.3 -1.33 3
  endloop
 endfacet
 facet normal -0.91 -0.38 0.18
  outer loop
   vertex -2.84 -0.76 1.5
   vertex -2.3 -1.33 3
   vertex -2.57 -0.69 3
  endloop
 endfacet
 facet normal -0.78 -0.6 0.18
  outer loop
   vertex -2.55 -1.47 1.5
   vertex -2.08 -2.08 1.5
   vertex -1.88 -1.88 3
  endloop
 endfacet
 facet normal -0.78 -0.6 0.18
  outer loop
   vertex -2.55 -1.47 1.5
   vertex -1.88 -1.88 3
   vertex -2.3 -1.33 3
  endloop
 endfacet
 facet normal -0.6 -0.78 0.18
  outer loop
   vertex -2.08 -2.08 1.5
   vertex -1.47 -2.55 1.5
   vertex -1.33 -2.3 3
  endloop
 endfacet
 facet normal -0.6 -0.78 0.18
  outer loop
   vertex -2.08 -2.08 1.5
   vertex -1.33 -2.3 3
   vertex -1.88 -1.88 3
  endloop
 endfacet
 facet normal -0.38 -0.91 0.18
  outer loop
   vertex -1.47 -2.55 1.5
   vertex -0.76 -2.84 1.5
   vertex -0.69 -2.57 3
  endloop
 endfacet
 facet normal -0.38 -0.91 0.18
  outer loop
   vertex -1.47 -2.55 1.5
   vertex -0.69 -2.57 3
   vertex -1.33 -2.3 3
  endloop
 endfacet
 facet normal -0.13 -0.97 0.18
  outer loop
   vertex -0.76 -2.84 1.5
   vertex 0 -2.95 1.5
   vertex 0 -2.66 3
  endloop
 endfacet
 facet normal -0.13 -0.97 0.18
  outer loop
   vertex -0.76 -2.84 1.5
   vertex 0 -2.66 3
   vertex -0.69 -2.57 3
  endloop
 endfacet
 facet normal 0.13 -0.97 0.18
  outer loop
   vertex 0 -2.95 1.5
   vertex 0.76 -2.84 1.5
   vertex 0.69 -2.57 3
  endloop
 endfacet
 facet normal 0.13 -0.97 0.18
  outer loop
   vertex 0 -2.95 1.5
   vertex 0.69 -2.57 3
   vertex 0 -2.66 3
  endloop
 endfacet
 facet normal 0.38 -0.91 0.18
  outer loop
   vertex 0.76 -2.84 1.5
   vertex 1.47 -2.55 1.5
   vertex 1.33 -2.3 3
  endloop
 endfacet
 facet normal 0.38 -0.91 0.18
  outer loop
   vertex 0.76 -2.84 1.5
   vertex 1.33 -2.3 3
   vertex 0.69 -2.57 3
  endloop
 endfacet
 facet normal 0.6 -0.78 0.18
  outer loop
   vertex 1.47 -2.55 1.5
   vertex 2.08 -2.08 1.5
   vertex 1.88 -1.88 3
  endloop
 endfacet
 facet normal 0.6 -0.78 0.18
  outer loop
   vertex 1.47 -2.55 1.5
   vertex 1.88 -1.88 3
   vertex 1.33 -2.3 3
  endloop
 endfacet
 facet normal 0.78 -0.6 0.18
  outer loop
   vertex 2.08 -2.08 1.5
   vertex 2.55 -1.47 1.5
   vertex 2.3 -1.33 3
  endloop
 endfacet
 facet normal 0.78 -0.6 0.18
  outer loop
   vertex 2.08 -2.08 1.5
   vertex 2.3 -1.33 3
   vertex 1.88 -1.88 3
  endloop
 endfacet
 facet normal 0.91 -0.38 0.18
  outer loop
   vertex 2.55 -1.47 1.5
   vertex 2.84 -0.76 1.5
   vertex 2.57 -0.69 3
  endloop
 endfacet
 facet normal 0.91 -0.38 0.18
  outer loop
   vertex 2.55 -1.47 1.5
   vertex 2.57 -0.69 3
   vertex 2.3 -1.33 3
  endloop
 endfacet
 facet normal 0.97 -0.13 0.18
  outer loop
   vertex 2.84 -0.76 1.5
   vertex 2.95 0 1.5
   vertex 2.66 0 3
  endloop
 endfacet
 facet normal 0.97 -0.13 0.18
  outer loop
   vertex 2.84 -0.76 1.5
   vertex 2.66 0 3
   vertex 2.57 -0.69 3
  endloop
 endfacet
 facet normal 0.98 0.13 0.16
  outer loop
   vertex 2.66 0 3
   vertex 2.57 0.69 3
   vertex 2.34 0.63 4.5
  endloop
 endfacet
 facet normal 0.98 0.13 0.16
  outer loop
   vertex 2.66 0 3
   vertex 2.34 0.63 4.5
   vertex 2.42 0 4.5
  endloop
 endfacet
 facet normal 0.91 0.38 0.16
  outer loop
   vertex 2.57 0.69 3
   vertex 2.3 1.33 3
   vertex 2.09 1.21 4.5
  endloop
 endfacet
 facet normal 0.91 0.38 0.16
  outer loop
   vertex 2.57 0.69 3
   vertex 2.09 1.21 4.5
   vertex 2.34 0.63 4.5
  endloop
 endfacet
 facet normal 0.78 0.6 0.16
  outer loop
   vertex 2.3 1.33 3
   vertex 1.88 1.88 3
   vertex 1.71 1.71 4.5
  endloop
 endfacet
 facet normal 0.78 0.6 0.16
  outer loop
   vertex 2.3 1.33 3
   vertex 1.71 1.71 4.5
   vertex 2.09 1.21 4.5
  endloop
 endfacet
 facet normal 0.6 0.78 0.16
  outer loop
   vertex 1.88 1.88 3
   vertex 1.33 2.3 3
   vertex 1.21 2.09 4.5
  endloop
 endfacet
 facet normal 0.6 0.78 0.16
  outer loop
   vertex 1.88 1.88 3
   vertex 1.21 2.09 4.5
   vertex 1.71 1.71 4.5
  endloop
 endfacet
 facet normal 0.38 0.91 0.16
  outer loop
   vertex 1.33 2.3 3
   vertex 0.69 2.57 3
   vertex 0.63 2.34 4.5
  endloop
 endfacet
 facet normal 0.38 0.91 0.16
  outer loop
   vertex 1.33 2.3 3
   vertex 0.63 2.34 4.5
   vertex 1.21 2.09 4.5
  endloop
 endfacet
 facet normal 0.13 0.98 0.16
  outer loop
   vertex 0.69 2.57 3
   vertex 0 2.66 3
   vertex 0 2.42 4.5
  endloop
 endfacet
 facet normal 0.13 0.98 0.16
  outer loop
   vertex 0.69 2.57 3
   vertex 0 2.42 4.5
   vertex 0.63 2.34 4.5
  endloop
 endfacet
 facet normal -0.13 0.98 0.16
  outer loop
   vertex 0 2.66 3
   vertex -0.69 2.57 3
   vertex -0.63 2.34 4.5
  endloop
 endfacet
 facet normal -0.13 0.98 0.16
  outer loop
   vertex 0 2.66 3
   vertex -0.63 2.34 4.5
   vertex 0 2.42 4.5
  endloop
 endfacet
 facet normal -0.38 0.91 0.16
  outer loop
   vertex -0.69 2.57 3
   vertex -1.33 2.3 3
   vertex -1.21 2.09 4.5
  endloop
 endfacet
 facet normal -0.38 0.91 0.16
  outer loop
   vertex -0.69 2.57 3
   vertex -1.21 2.09 4.5
   vertex -0.63 2.34 4.5
  endloop
 endfacet
 facet normal -0.6 0.78 0.16
  outer loop
   vertex -1.33 2.3 3
   vertex -1.88 1.88 3
   vertex -1.71 1.71 4.5
  endloop
 endfacet
 facet normal -0.6 0.78 0.16
  outer loop
   vertex -1.33 2.3 3
   vertex -1.71 1.71 4.5
   vertex -1.21 2.09 4.5
  endloop
 endfacet
 facet normal -0.78 0.6 0.16
  outer loop
   vertex -1.88 1.88 3
   vertex -2.3 1.33 3
   vertex -2.09 1.21 4.5
  endloop
 endfacet
 facet normal -0.78 0.6 0.16
  outer loop
   vertex -1.88 1.88 3
   vertex -2.09 1.21 4.5
   vertex -1.71 1.71 4.5
  endloop
 endfacet
 facet normal -0.91 0.38 0.16
  outer loop
   vertex -2.3 1.33 3
   vertex -2.57 0.69 3
   vertex -2.34 0.63 4.5
  endloop
 endfacet
 facet normal -0.91 0.38 0.16
  outer loop
   vertex -2.3 1.33 3
   vertex -2.34 0.63 4.5
   vertex -2.09 1.21 4.5
  endloop
 endfacet
 facet normal -0.98 0.13 0.16
  outer loop
   vertex -2.57 0.69 3
   vertex -2.66 0 3
   vertex -2.42 0 4.5
  endloop
 endfacet
 facet normal -0.98 0.13 0.16
  outer loop
   vertex -2.57 0.69 3
   vertex -2.42 0 4.5
   vertex -2.34 0.63 4.5
  endloop
 endfacet
 facet normal -0.98 -0.13 0.16
  outer loop
   vertex -2.66 0 3
   vertex -2.57 -0.69 3
   vertex -2.34 -0.63 4.5
  endloop
 endfacet
 facet normal -0.98 -0.13 0.16
  outer loop
   vertex -2.66 0 3
   vertex -2.34 -0.63 4.5
   vertex -2.42 0 4.5
  endloop
 endfacet
 facet normal -0.91 -0.38 0.16
  outer loop
   vertex -2.57 -0.69 3
   vertex -2.3 -1.33 3
   vertex -2.09 -1.21 4.5
  endloop
 endfacet
 facet normal -0.91 -0.38 0.16
  outer loop
   vertex -2.57 -0.69 3
   vertex -2.09 -1.21 4.5
   vertex -2.34 -0.63 4.5
  endloop
 endfacet
 facet normal -0.78 -0.6 0.16
  outer loop
   vertex -2.3 -1.33 3
   vertex -1.88 -1.88 3
   vertex -1.71 -1.71 4.5
  endloop
 endfacet
 facet normal -0.78 -0.6 0.16
  outer loop
   vertex -2.3 -1.33 3
   vertex -1.71 -1.71 4.5
   vertex -2.09 -1.21 4.5
  endloop
 endfacet
 facet normal -0.6 -0.78 0.16
  outer loop
   vertex -1.88 -1.88 3
   vertex -1.33 -2.3 3
   vertex -1.21 -2.09 4.5
  endloop
 endfacet
 facet normal -0.6 -0.78 0.16
  outer loop
   vertex -1.88 -1.88 3
   vertex -1.21 -2.09 4.5
   vertex -1.71 -1.71 4.5
  endloop
 endfacet
 facet normal -0.38 -0.91 0.16
  outer loop
   vertex -1.33 -2.3 3
   vertex -0.69 -2.57 3
   vertex -0.63 -2.34 4.5
  endloop
 endfacet
 facet normal -0.38 -0.91 0.16
  outer loop
   vertex -1.33 -2.3 3
   vertex -0.63 -2.34 4.5
   vertex -1.21 -2.09 4.5
  endloop
 endfacet
 facet normal -0.13 -0.98 0.16
  outer loop
   vertex -0.69 -2.57 3
   vertex 0 -2.66 3
   vertex 0 -2.42 4.5
  endloop
 endfacet
 facet normal -0.13 -0.98 0.16
  outer loop
   vertex -0.69 -2.57 3
   vertex 0 -2.42 4.5
   vertex -0.63 -2.34 4.5
  endloop
 endfacet
 facet normal 0.13 -0.98 0.16
  outer loop
   vertex 0 -2.66 3
   vertex 0.69 -2.57 3
   vertex 0.63 -2.34 4.5
  endloop
 endfacet
 facet normal 0.13 -0.98 0.16
  outer loop
   vertex 0 -2.66 3
   vertex 0.63 -2.34 4.5
   vertex 0 -2.42 4.5
  endloop
 endfacet
 facet normal 0.38 -0.91 0.16
  outer loop
   vertex 0.69 -2.57 3
   vertex 1.33 -2.3 3
   vertex 1.21 -2.09 4.5
  endloop
 endfacet
 facet normal 0.38 -0.91 0.16
  outer loop
   vertex 0.69 -2.57 3
   vertex 1.21 -2.09 4.5
   vertex 0.63 -2.34 4.5
  endloop
 endfacet
 facet normal 0.6 -0.78 0.16
  outer loop
   vertex 1.33 -2.3 3
   vertex 1.88 -1.88 3
   vertex 1.71 -1.71 4.5
  endloop
 endfacet
 facet normal 0.6 -0.78 0.16
  outer loop
   vertex 1.33 -2.3 3
   vertex 1.71 -1.71 4.5
   vertex 1.21 -2.09 4.5
  endloop
 endfacet
 facet normal 0.78 -0.6 0.16
  outer loop
   vertex 1.88 -1.88 3
   vertex 2.3 -1.33 3
   vertex 2.09 -1.21 4.5
  endloop
 endfacet
 facet normal 0.78 -0.6 0.16
  outer loop
   vertex 1.88 -1.88 3
   vertex 2.09 -1.21 4.5
   vertex 1.71 -1.71 4.5
  endloop
 endfacet
 facet normal 0.91 -0.38 0.16
  outer loop
   vertex 2.3 -1.33 3
   vertex 2.57 -0.69 3
   vertex 2.34 -0.63 4.5
  endloop
 endfacet
 facet normal 0.91 -0.38 0.16
  outer loop
   vertex 2.3 -1.33 3
   vertex 2.34 -0.63 4.5
   vertex 2.09 -1.21 4.5
  endloop
 endfacet
 facet normal 0.98 -0.13 0.16
  outer loop
   vertex 2.57 -0.69 3
   vertex 2.66 0 3
   vertex 2.42 0 4.5
  endloop
 endfacet
 facet normal 0.98 -0.13 0.16
  outer loop
   vertex 2.57 -0.69 3
   vertex 2.42 0 4.5
   vertex 2.34 -0.63 4.5
  endloop
 endfacet
 facet normal 0.98 0.13 0.14
  outer loop
   vertex 2.42 0 4.5
   vertex 2.34 0.63 4.5
   vertex 2.13 0.57 6
  endloop
 endfacet
 facet normal 0.98 0.13 0.14
  outer loop
   vertex 2.42 0 4.5
   vertex 2.13 0.57 6
   vertex 2.2 0 6
  endloop
 endfacet
 facet normal 0.91 0.38 0.14
  outer loop
   vertex 2.34 0.63 4.5
   vertex 2.09 1.21 4.5
   vertex 1.91 1.1 6
  endloop
 endfacet
 facet normal 0.91 0.38 0.14
  outer loop
   vertex 2.34 0.63 4.5
   vertex 1.91 1.1 6
   vertex 2.13 0.57 6
  endloop
 endfacet
 facet normal 0.79 0.6 0.14
  outer loop
   vertex 2.09 1.21 4.5
   vertex 1.71 1.71 4.5
   vertex 1.56 1.56 6
  endloop
 endfacet
 facet normal 0.79 0.6 0.14
  outer loop
   vertex 2.09 1.21 4.5
   vertex 1.56 1.56 6
   vertex 1.91 1.1 6
  endloop
 endfacet
 facet normal 0.6 0.79 0.14
  outer loop
   vertex 1.71 1.71 4.5
   vertex 1.21 2.09 4.5
   vertex 1.1 1.91 6
  endloop
 endfacet
 facet normal 0.6 0.79 0.14
  outer loop
   vertex 1.71 1.71 4.5
   vertex 1.1 1.91 6
   vertex 1.56 1.56 6
  endloop
 endfacet
 facet normal 0.38 0.91 0.14
  outer loop
   vertex 1.21 2.09 4.5
   vertex 0.63 2.34 4.5
   vertex 0.57 2.13 6
  endloop
 endfacet
 facet normal 0.38 0.91 0.14
  outer loop
   vertex 1.21 2.09 4.5
   vertex 0.57 2.13 6
   vertex 1.1 1.91 6
  endloop
 endfacet
 facet normal 0.13 0.98 0.14
  outer loop
   vertex 0.63 2.34 4.5
   vertex 0 2.42 4.5
   vertex 0 2.2 6
  endloop
 endfacet
 facet normal 0.13 0.98 0.14
  outer loop
   vertex 0.63 2.34 4.5
   vertex 0 2.2 6
   vertex 0.57 2.13 6
  endloop
 endfacet
 facet normal -0.13 0.98 0.14
  outer loop
   vertex 0 2.42 4.5
   vertex -0.63 2.34 4.5
   vertex -0.57 2.13 6
  endloop
 endfacet
 facet normal -0.13 0.98 0.14
  outer loop
   vertex 0 2.42 4.5
   vertex -0.57 2.13 6
   vertex 0 2.2 6
  endloop
 endfacet
 facet normal -0.38 0.91 0.14
  outer loop
   vertex -0.63 2.34 4.5
   vertex -1.21 2.09 4.5
   vertex -1.1 1.91 6
  endloop
 endfacet
 facet normal -0.38 0.91 0.14
  outer loop
   vertex -0.63 2.34 4.5
   vertex -1.1 1.91 6
   vertex -0.57 2.13 6
  endloop
 endfacet
 facet normal -0.6 0.79 0.14
  outer loop
   vertex -1.21 2.09 4.5
   vertex -1.71 1.71 4.5
   vertex -1.56 1.56 6
  endloop
 endfacet
 facet normal -0.6 0.79 0.14
  outer loop
   vertex -1.21 2.09 4.5
   vertex -1.56 1.56 6
   vertex -1.1 1.91 6
  endloop
 endfacet
 facet normal -0.79 0.6 0.14
  outer loop
   vertex -1.71 1.71 4.5
   vertex -2.09 1.21 4.5
   vertex -1.91 1.1 6
  endloop
 endfacet
 facet normal -0.79 0.6 0.14
  outer loop
   vertex -1.71 1.71 4.5
   vertex -1.91 1.1 6
   vertex -1.56 1.56 6
  endloop
 endfacet
 facet normal -0.91 0.38 0.14
  outer loop
   vertex -2.09 1.21 4.5
   vertex -2.34 0.63 4.5
   vertex -2.13 0.57 6
  endloop
 endfacet
 facet normal -0.91 0.38 0.14
  outer loop
   vertex -2.09 1.21 4.5
   vertex -2.13 0.57 6
   vertex -1.91 1.1 6
  endloop
 endfacet
 facet normal -0.98 0.13 0.14
  outer loop
   vertex -2.34 0.63 4.5
   vertex -2.42 0 4.5
   vertex -2.2 0 6
  endloop
 endfacet
 facet normal -0.98 0.13 0.14
  outer loop
   vertex -2.34 0.63 4.5
   vertex -2.2 0 6
   vertex -2.13 0.57 6
  endloop
 endfacet
 facet normal -0.98 -0.13 0.14
  outer loop
   vertex -2.42 0 4.5
   vertex -2.34 -0.63 4.5
   vertex -2.13 -0.57 6
  endloop
 endfacet
 facet normal -0.98 -0.13 0.14
  outer loop
   vertex -2.42 0 4.5
   vertex -2.13 -0.57 6
   vertex -2.2 0 6
  endloop
 endfacet
 facet normal -0.91 -0.38 0.14
  outer loop
   vertex -2.34 -0.63 4.5
   vertex -2.09 -1.21 4.5
   vertex -1.91 -1.1 6
  endloop
 endfacet
 facet normal -0.91 -0.38 0.14
  outer loop
   vertex -2.34 -0.63 4.5
   vertex -1.91 -1.1 6
   vertex -2.13 -0.57 6
  endloop
 endfacet
 facet normal -0.79 -0.6 0.14
  outer loop
   vertex -2.09 -1.21 4.5
   vertex -1.71 -1.71 4.5
   vertex -1.56 -1.56 6
  endloop
 endfacet
 facet normal -0.79 -0.6 0.14
  outer loop
   vertex -2.09 -1.21 4.5
   vertex -1.56 -1.56 6
   vertex -1.91 -1.1 6
  endloop
 endfacet
 facet normal -0.6 -0.79 0.14
  outer loop
   vertex -1.71 -1.71 4.5
   vertex -1.21 -2.09 4.5
   vertex -1.1 -1.91 6
  endloop
 endfacet
 facet normal -0.6 -0.79 0.14
  outer loop
   vertex -1.71 -1.71 4.5
   vertex -1.1 -1.91 6
   vertex -1.56 -1.56 6
  endloop
 endfacet
 facet normal -0.38 -0.91 0.14
  outer loop
   vertex -1.21 -2.09 4.5
   vertex -0.63 -2.34 4.5
   vertex -0.57 -2.13 6
  endloop
 endfacet
 facet normal -0.38 -0.91 0.14
  outer loop
   vertex -1.21 -2.09 4.5
   vertex -0.57 -2.13 6
   vertex -1.1 -1.91 6
  endloop
 endfacet
 facet normal -0.13 -0.98 0.14
  outer loop
   vertex -0.63 -2.34 4.5
   vertex 0 -2.42 4.5
   vertex 0 -2.2 6
  endloop
 endfacet
 facet normal -0.13 -0.98 0.14
  outer loop
   vertex -0.63 -2.34 4.5
   vertex 0 -2.2 6
   vertex -0.57 -2.13 6
  endloop
 endfacet
 facet normal 0.13 -0.98 0.14
  outer loop
   vertex 0 -2.42 4.5
   vertex 0.63 -2.34 4.5
   vertex 0.57 -2.13 6
  endloop
 endfacet
 facet normal 0.13 -0.98 0.14
  outer loop
   vertex 0 -2.42 4.5
   vertex 0.57 -2.13 6
   vertex 0 -2.2 6
  endloop
 endfacet
 facet normal 0.38 -0.91 0.14
  outer loop
   vertex 0.63 -2.34 4.5
   vertex 1.21 -2.09 4.5
   vertex 1.1 -1.91 6
  endloop
 endfacet
 facet normal 0.38 -0.91 0.14
  outer loop
   vertex 0.63 -2.34 4.5
   vertex 1.1 -1.91 6
   vertex 0.57 -2.13 6
  endloop
 endfacet
 facet normal 0.6 -0.79 0.14
  outer loop
   vertex 1.21 -2.09 4.5
   vertex 1.71 -1.71 4.5
   vertex 1.56 -1.56 6
  endloop
 endfacet
 facet normal 0.6 -0.79 0.14
  outer loop
   vertex 1.21 -2.09 4.5
   vertex 1.56 -1.56 6
   vertex 1.1 -1.91 6
  endloop
 endfacet
 facet normal 0.79 -0.6 0.14
  outer loop
   vertex 1.71 -1.71 4.5
   vertex 2.09 -1.21 4.5
   vertex 1.91 -1.1 6
  endloop
 endfacet
 facet normal 0.79 -0.6 0.14
  outer loop
   vertex 1.71 -1.71 4.5
   vertex 1.91 -1.1 6
   vertex 1.56 -1.56 6
  endloop
 endfacet
 facet normal 0.91 -0.38 0.14
  outer loop
   vertex 2.09 -1.21 4.5
   vertex 2.34 -0.63 4.5
   vertex 2.13 -0.57 6
  endloop
 endfacet
 facet normal 0.91 -0.38 0.14
  outer loop
   vertex 2.09 -1.21 4.5
   vertex 2.13 -0.57 6
   vertex 1.91 -1.1 6
  endloop
 endfacet
 facet normal 0.98 -0.13 0.14
  outer loop
   vertex 2.34 -0.63 4.5
   vertex 2.42 0 4.5
   vertex 2.2 0 6
  endloop
 endfacet
 facet normal 0.98 -0.13 0.14
  outer loop
   vertex 2.34 -0.63 4.5
   vertex 2.2 0 6
   vertex 2.13 -0.57 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 2.2 0 6
   vertex 3.86 1.04 6
   vertex 4 0 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 2.2 0 6
   vertex 2.13 0.57 6
   vertex 3.86 1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 2.13 0.57 6
   vertex 3.46 2 6
   vertex 3.86 1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 2.13 0.57 6
   vertex 1.91 1.1 6
   vertex 3.46 2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.91 1.1 6
   vertex 2.83 2.83 6
   vertex 3.46 2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.91 1.1 6
   vertex 1.56 1.56 6
   vertex 2.83 2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.56 1.56 6
   vertex 2 3.46 6
   vertex 2.83 2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.56 1.56 6
   vertex 1.1 1.91 6
   vertex 2 3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.1 1.91 6
   vertex 1.04 3.86 6
   vertex 2 3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.1 1.91 6
   vertex 0.57 2.13 6
   vertex 1.04 3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0.57 2.13 6
   vertex 0 4 6
   vertex 1.04 3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0.57 2.13 6
   vertex 0 2.2 6
   vertex 0 4 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 2.2 6
   vertex -1.04 3.86 6
   vertex 0 4 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 2.2 6
   vertex -0.57 2.13 6
   vertex -1.04 3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -0.57 2.13 6
   vertex -2 3.46 6
   vertex -1.04 3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -0.57 2.13 6
   vertex -1.1 1.91 6
   vertex -2 3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.1 1.91 6
   vertex -2.83 2.83 6
   vertex -2 3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.1 1.91 6
   vertex -1.56 1.56 6
   vertex -2.83 2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.56 1.56 6
   vertex -3.46 2 6
   vertex -2.83 2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.56 1.56 6
   vertex -1.91 1.1 6
   vertex -3.46 2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.91 1.1 6
   vertex -3.86 1.04 6
   vertex -3.46 2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.91 1.1 6
   vertex -2.13 0.57 6
   vertex -3.86 1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -2.13 0.57 6
   vertex -4 0 6
   vertex -3.86 1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -2.13 0.57 6
   vertex -2.2 0 6
   vertex -4 0 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -2.2 0 6
   vertex -3.86 -1.04 6
   vertex -4 0 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -2.2 0 6
   vertex -2.13 -0.57 6
   vertex -3.86 -1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -2.13 -0.57 6
   vertex -3.46 -2 6
   vertex -3.86 -1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -2.13 -0.57 6
   vertex -1.91 -1.1 6
   vertex -3.46 -2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.91 -1.1 6
   vertex -2.83 -2.83 6
   vertex -3.46 -2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.91 -1.1 6
   vertex -1.56 -1.56 6
   vertex -2.83 -2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.56 -1.56 6
   vertex -2 -3.46 6
   vertex -2.83 -2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.56 -1.56 6
   vertex -1.1 -1.91 6
   vertex -2 -3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.1 -1.91 6
   vertex -1.04 -3.86 6
   vertex -2 -3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -1.1 -1.91 6
   vertex -0.57 -2.13 6
   vertex -1.04 -3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -0.57 -2.13 6
   vertex 0 -4 6
   vertex -1.04 -3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex -0.57 -2.13 6
   vertex 0 -2.2 6
   vertex 0 -4 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 -2.2 6
   vertex 1.04 -3.86 6
   vertex 0 -4 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0 -2.2 6
   vertex 0.57 -2.13 6
   vertex 1.04 -3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0.57 -2.13 6
   vertex 2 -3.46 6
   vertex 1.04 -3.86 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 0.57 -2.13 6
   vertex 1.1 -1.91 6
   vertex 2 -3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.1 -1.91 6
   vertex 2.83 -2.83 6
   vertex 2 -3.46 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.1 -1.91 6
   vertex 1.56 -1.56 6
   vertex 2.83 -2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.56 -1.56 6
   vertex 3.46 -2 6
   vertex 2.83 -2.83 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.56 -1.56 6
   vertex 1.91 -1.1 6
   vertex 3.46 -2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.91 -1.1 6
   vertex 3.86 -1.04 6
   vertex 3.46 -2 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 1.91 -1.1 6
   vertex 2.13 -0.57 6
   vertex 3.86 -1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 2.13 -0.57 6
   vertex 4 0 6
   vertex 3.86 -1.04 6
  endloop
 endfacet
 facet normal 0 0 -1
  outer loop
   vertex 2.13 -0.57 6
   vertex 2.2 0 6
   vertex 4 0 6
  endloop
 endfacet
 facet normal 0.99 0.13 0
  outer loop
   vertex 4 0 6
   vertex 3.86 1.04 6
   vertex 3.86 1.04 28
  endloop
 endfacet
 facet normal 0.99 0.13 0
  outer loop
   vertex 4 0 6
   vertex 3.86 1.04 28
   vertex 4 0 28
  endloop
 endfacet
 facet normal 0.92 0.38 0
  outer loop
   vertex 3.86 1.04 6
   vertex 3.46 2 6
   vertex 3.46 2 28
  endloop
 endfacet
 facet normal 0.92 0.38 0
  outer loop
   vertex 3.86 1.04 6
   vertex 3.46 2 28
   vertex 3.86 1.04 28
  endloop
 endfacet
 facet normal 0.79 0.61 0
  outer loop
   vertex 3.46 2 6
   vertex 2.83 2.83 6
   vertex 2.83 2.83 28
  endloop
 endfacet
 facet normal 0.79 0.61 0
  outer loop
   vertex 3.46 2 6
   vertex 2.83 2.83 28
   vertex 3.46 2 28
  endloop
 endfacet
 facet normal 0.61 0.79 0
  outer loop
   vertex 2.83 2.83 6
   vertex 2 3.46 6
   vertex 2 3.46 28
  endloop
 endfacet
 facet normal 0.61 0.79 0
  outer loop
   vertex 2.83 2.83 6
   vertex 2 3.46 28
   vertex 2.83 2.83 28
  endloop
 endfacet
 facet normal 0.38 0.92 0
  outer loop
   vertex 2 3.46 6
   vertex 1.04 3.86 6
   vertex 1.04 3.86 28
  endloop
 endfacet
 facet normal 0.38 0.92 0
  outer loop
   vertex 2 3.46 6
   vertex 1.04 3.86 28
   vertex 2 3.46 28
  endloop
 endfacet
 facet normal 0.13 0.99 0
  outer loop
   vertex 1.04 3.86 6
   vertex 0 4 6
   vertex 0 4 28
  endloop
 endfacet
 facet normal 0.13 0.99 0
  outer loop
   vertex 1.04 3.86 6
   vertex 0 4 28
   vertex 1.04 3.86 28
  endloop
 endfacet
 facet normal -0.13 0.99 0
  outer loop
   vertex 0 4 6
   vertex -1.04 3.86 6
   vertex -1.04 3.86 28
  endloop
 endfacet
 facet normal -0.13 0.99 0
  outer loop
   vertex 0 4 6
   vertex -1.04 3.86 28
   vertex 0 4 28
  endloop
 endfacet
 facet normal -0.38 0.92 0
  outer loop
   vertex -1.04 3.86 6
   vertex -2 3.46 6
   vertex -2 3.46 28
  endloop
 endfacet
 facet normal -0.38 0.92 0
  outer loop
   vertex -1.04 3.86 6
   vertex -2 3.46 28
   vertex -1.04 3.86 28
  endloop
 endfacet
 facet normal -0.61 0.79 0
  outer loop
   vertex -2 3.46 6
   vertex -2.83 2.83 6
   vertex -2.83 2.83 28
  endloop
 endfacet
 facet normal -0.61 0.79 0
  outer loop
   vertex -2 3.46 6
   vertex -2.83 2.83 28
   vertex -2 3.46 28
  endloop
 endfacet
 facet normal -0.79 0.61 0
  outer loop
   vertex -2.83 2.83 6
   vertex -3.46 2 6
   vertex -3.46 2 28
  endloop
 endfacet
 facet normal -0.79 0.61 0
  outer loop
   vertex -2.83 2.83 6
   vertex -3.46 2 28
   vertex -2.83 2.83 28
  endloop
 endfacet
 facet normal -0.92 0.38 0
  outer loop
   vertex -3.46 2 6
   vertex -3.86 1.04 6
   vertex -3.86 1.04 28
  endloop
 endfacet
 facet normal -0.92 0.38 0
  outer loop
   vertex -3.46 2 6
   vertex -3.86 1.04 28
   vertex -3.46 2 28
  endloop
 endfacet
 facet normal -0.99 0.13 0
  outer loop
   vertex -3.86 1.04 6
   vertex -4 0 6
   vertex -4 0 28
  endloop
 endfacet
 facet normal -0.99 0.13 0
  outer loop
   vertex -3.86 1.04 6
   vertex -4 0 28
   vertex -3.86 1.04 28
  endloop
 endfacet
 facet normal -0.99 -0.13 0
  outer loop
   vertex -4 0 6
   vertex -3.86 -1.04 6
   vertex -3.86 -1.04 28
  endloop
 endfacet
 facet normal -0.99 -0.13 0
  outer loop
   vertex -4 0 6
   vertex -3.86 -1.04 28
   vertex -4 0 28
  endloop
 endfacet
 facet normal -0.92 -0.38 0
  outer loop
   vertex -3.86 -1.04 6
   vertex -3.46 -2 6
   vertex -3.46 -2 28
  endloop
 endfacet
 facet normal -0.92 -0.38 0
  outer loop
   vertex -3.86 -1.04 6
   vertex -3.46 -2 28
   vertex -3.86 -1.04 28
  endloop
 endfacet
 facet normal -0.79 -0.61 0
  outer loop
   vertex -3.46 -2 6
   vertex -2.83 -2.83 6
   vertex -2.83 -2.83 28
  endloop
 endfacet
 facet normal -0.79 -0.61 0
  outer loop
   vertex -3.46 -2 6
   vertex -2.83 -2.83 28
   vertex -3.46 -2 28
  endloop
 endfacet
 facet normal -0.61 -0.79 0
  outer loop
   vertex -2.83 -2.83 6
   vertex -2 -3.46 6
   vertex -2 -3.46 28
  endloop
 endfacet
 facet normal -0.61 -0.79 0
  outer loop
   vertex -2.83 -2.83 6
   vertex -2 -3.46 28
   vertex -2.83 -2.83 28
  endloop
 endfacet
 facet normal -0.38 -0.92 0
  outer loop
   vertex -2 -3.46 6
   vertex -1.04 -3.86 6
   vertex -1.04 -3.86 28
  endloop
 endfacet
 facet normal -0.38 -0.92 0
  outer loop
   vertex -2 -3.46 6
   vertex -1.04 -3.86 28
   vertex -2 -3.46 28
  endloop
 endfacet
 facet normal -0.13 -0.99 0
  outer loop
   vertex -1.04 -3.86 6
   vertex 0 -4 6
   vertex 0 -4 28
  endloop
 endfacet
 facet normal -0.13 -0.99 0
  outer loop
   vertex -1.04 -3.86 6
   vertex 0 -4 28
   vertex -1.04 -3.86 28
  endloop
 endfacet
 facet normal 0.13 -0.99 0
  outer loop
   vertex 0 -4 6
   vertex 1.04 -3.86 6
   vertex 1.04 -3.86 28
  endloop
 endfacet
 facet normal 0.13 -0.99 0
  outer loop
   vertex 0 -4 6
   vertex 1.04 -3.86 28
   vertex 0 -4 28
  endloop
 endfacet
 facet normal 0.38 -0.92 0
  outer loop
   vertex 1.04 -3.86 6
   vertex 2 -3.46 6
   vertex 2 -3.46 28
  endloop
 endfacet
 facet normal 0.38 -0.92 0
  outer loop
   vertex 1.04 -3.86 6
   vertex 2 -3.46 28
   vertex 1.04 -3.86 28
  endloop
 endfacet
 facet normal 0.61 -0.79 0
  outer loop
   vertex 2 -3.46 6
   vertex 2.83 -2.83 6
   vertex 2.83 -2.83 28
  endloop
 endfacet
 facet normal 0.61 -0.79 0
  outer loop
   vertex 2 -3.46 6
   vertex 2.83 -2.83 28
   vertex 2 -3.46 28
  endloop
 endfacet
 facet normal 0.79 -0.61 0
  outer loop
   vertex 2.83 -2.83 6
   vertex 3.46 -2 6
   vertex 3.46 -2 28
  endloop
 endfacet
 facet normal 0.79 -0.61 0
  outer loop
   vertex 2.83 -2.83 6
   vertex 3.46 -2 28
   vertex 2.83 -2.83 28
  endloop
 endfacet
 facet normal 0.92 -0.38 0
  outer loop
   vertex 3.46 -2 6
   vertex 3.86 -1.04 6
   vertex 3.86 -1.04 28
  endloop
 endfacet
 facet normal 0.92 -0.38 0
  outer loop
   vertex 3.46 -2 6
   vertex 3.86 -1.04 28
   vertex 3.46 -2 28
  endloop
 endfacet
 facet normal 0.99 -0.13 0
  outer loop
   vertex 3.86 -1.04 6
   vertex 4 0 6
   vertex 4 0 28
  endloop
 endfacet
 facet normal 0.99 -0.13 0
  outer loop
   vertex 3.86 -1.04 6
   vertex 4 0 28
   vertex 3.86 -1.04 28
  endloop
 endfacet
 facet normal 0.55 0.07 -0.83
  outer loop
   vertex 4 0 28
   vertex 3.86 1.04 28
   vertex 4.15 1.11 28.2
  endloop
 endfacet
 facet normal 0.55 0.07 -0.83
  outer loop
   vertex 4 0 28
   vertex 4.15 1.11 28.2
   vertex 4.3 0 28.2
  endloop
 endfacet
 facet normal 0.52 0.21 -0.83
  outer loop
   vertex 3.86 1.04 28
   vertex 3.46 2 28
   vertex 3.72 2.15 28.2
  endloop
 endfacet
 facet normal 0.52 0.21 -0.83
  outer loop
   vertex 3.86 1.04 28
   vertex 3.72 2.15 28.2
   vertex 4.15 1.11 28.2
  endloop
 endfacet
 facet normal 0.44 0.34 -0.83
  outer loop
   vertex 3.46 2 28
   vertex 2.83 2.83 28
   vertex 3.04 3.04 28.2
  endloop
 endfacet
 facet normal 0.44 0.34 -0.83
  outer loop
   vertex 3.46 2 28
   vertex 3.04 3.04 28.2
   vertex 3.72 2.15 28.2
  endloop
 endfacet
 facet normal 0.34 0.44 -0.83
  outer loop
   vertex 2.83 2.83 28
   vertex 2 3.46 28
   vertex 2.15 3.72 28.2
  endloop
 endfacet
 facet normal 0.34 0.44 -0.83
  outer loop
   vertex 2.83 2.83 28
   vertex 2.15 3.72 28.2
   vertex 3.04 3.04 28.2
  endloop
 endfacet
 facet normal 0.21 0.52 -0.83
  outer loop
   vertex 2 3.46 28
   vertex 1.04 3.86 28
   vertex 1.11 4.15 28.2
  endloop
 endfacet
 facet normal 0.21 0.52 -0.83
  outer loop
   vertex 2 3.46 28
   vertex 1.11 4.15 28.2
   vertex 2.15 3.72 28.2
  endloop
 endfacet
 facet normal 0.07 0.55 -0.83
  outer loop
   vertex 1.04 3.86 28
   vertex 0 4 28
   vertex 0 4.3 28.2
  endloop
 endfacet
 facet normal 0.07 0.55 -0.83
  outer loop
   vertex 1.04 3.86 28
   vertex 0 4.3 28.2
   vertex 1.11 4.15 28.2
  endloop
 endfacet
 facet normal -0.07 0.55 -0.83
  outer loop
   vertex 0 4 28
   vertex -1.04 3.86 28
   vertex -1.11 4.15 28.2
  endloop
 endfacet
 facet normal -0.07 0.55 -0.83
  outer loop
   vertex 0 4 28
   vertex -1.11 4.15 28.2
   vertex 0 4.3 28.2
  endloop
 endfacet
 facet normal -0.21 0.52 -0.83
  outer loop
   vertex -1.04 3.86 28
   vertex -2 3.46 28
   vertex -2.15 3.72 28.2
  endloop
 endfacet
 facet normal -0.21 0.52 -0.83
  outer loop
   vertex -1.04 3.86 28
   vertex -2.15 3.72 28.2
   vertex -1.11 4.15 28.2
  endloop
 endfacet
 facet normal -0.34 0.44 -0.83
  outer loop
   vertex -2 3.46 28
   vertex -2.83 2.83 28
   vertex -3.04 3.04 28.2
  endloop
 endfacet
 facet normal -0.34 0.44 -0.83
  outer loop
   vertex -2 3.46 28
   vertex -3.04 3.04 28.2
   vertex -2.15 3.72 28.2
  endloop
 endfacet
 facet normal -0.44 0.34 -0.83
  outer loop
   vertex -2.83 2.83 28
   vertex -3.46 2 28
   vertex -3.72 2.15 28.2
  endloop
 endfacet
 facet normal -0.44 0.34 -0.83
  outer loop
   vertex -2.83 2.83 28
   vertex -3.72 2.15 28.2
   vertex -3.04 3.04 28.2
  endloop
 endfacet
 facet normal -0.52 0.21 -0.83
  outer loop
   vertex -3.46 2 28
   vertex -3.86 1.04 28
   vertex -4.15 1.11 28.2
  endloop
 endfacet
 facet normal -0.52 0.21 -0.83
  outer loop
   vertex -3.46 2 28
   vertex -4.15 1.11 28.2
   vertex -3.72 2.15 28.2
  endloop
 endfacet
 facet normal -0.55 0.07 -0.83
  outer loop
   vertex -3.86 1.04 28
   vertex -4 0 28
   vertex -4.3 0 28.2
  endloop
 endfacet
 facet normal -0.55 0.07 -0.83
  outer loop
   vertex -3.86 1.04 28
   vertex -4.3 0 28.2
   vertex -4.15 1.11 28.2
  endloop
 endfacet
 facet normal -0.55 -0.07 -0.83
  outer loop
   vertex -4 0 28
   vertex -3.86 -1.04 28
   vertex -4.15 -1.11 28.2
  endloop
 endfacet
 facet normal -0.55 -0.07 -0.83
  outer loop
   vertex -4 0 28
   vertex -4.15 -1.11 28.2
   vertex -4.3 0 28.2
  endloop
 endfacet
 facet normal -0.52 -0.21 -0.83
  outer loop
   vertex -3.86 -1.04 28
   vertex -3.46 -2 28
   vertex -3.72 -2.15 28.2
  endloop
 endfacet
 facet normal -0.52 -0.21 -0.83
  outer loop
   vertex -3.86 -1.04 28
   vertex -3.72 -2.15 28.2
   vertex -4.15 -1.11 28.2
  endloop
 endfacet
 facet normal -0.44 -0.34 -0.83
  outer loop
   vertex -3.46 -2 28
   vertex -2.83 -2.83 28
   vertex -3.04 -3.04 28.2
  endloop
 endfacet
 facet normal -0.44 -0.34 -0.83
  outer loop
   vertex -3.46 -2 28
   vertex -3.04 -3.04 28.2
   vertex -3.72 -2.15 28.2
  endloop
 endfacet
 facet normal -0.34 -0.44 -0.83
  outer loop
   vertex -2.83 -2.83 28
   vertex -2 -3.46 28
   vertex -2.15 -3.72 28.2
  endloop
 endfacet
 facet normal -0.34 -0.44 -0.83
  outer loop
   vertex -2.83 -2.83 28
   vertex -2.15 -3.72 28.2
   vertex -3.04 -3.04 28.2
  endloop
 endfacet
 facet normal -0.21 -0.52 -0.83
  outer loop
   vertex -2 -3.46 28
   vertex -1.04 -3.86 28
   vertex -1.11 -4.15 28.2
  endloop
 endfacet
 facet normal -0.21 -0.52 -0.83
  outer loop
   vertex -2 -3.46 28
   vertex -1.11 -4.15 28.2
   vertex -2.15 -3.72 28.2
  endloop
 endfacet
 facet normal -0.07 -0.55 -0.83
  outer loop
   vertex -1.04 -3.86 28
   vertex 0 -4 28
   vertex 0 -4.3 28.2
  endloop
 endfacet
 facet normal -0.07 -0.55 -0.83
  outer loop
   vertex -1.04 -3.86 28
   vertex 0 -4.3 28.2
   vertex -1.11 -4.15 28.2
  endloop
 endfacet
 facet normal 0.07 -0.55 -0.83
  outer loop
   vertex 0 -4 28
   vertex 1.04 -3.86 28
   vertex 1.11 -4.15 28.2
  endloop
 endfacet
 facet normal 0.07 -0.55 -0.83
  outer loop
   vertex 0 -4 28
   vertex 1.11 -4.15 28.2
   vertex 0 -4.3 28.2
  endloop
 endfacet
 facet normal 0.21 -0.52 -0.83
  outer loop
   vertex 1.04 -3.86 28
   vertex 2 -3.46 28
   vertex 2.15 -3.72 28.2
  endloop
 endfacet
 facet normal 0.21 -0.52 -0.83
  outer loop
   vertex 1.04 -3.86 28
   vertex 2.15 -3.72 28.2
   vertex 1.11 -4.15 28.2
  endloop
 endfacet
 facet normal 0.34 -0.44 -0.83
  outer loop
   vertex 2 -3.46 28
   vertex 2.83 -2.83 28
   vertex 3.04 -3.04 28.2
  endloop
 endfacet
 facet normal 0.34 -0.44 -0.83
  outer loop
   vertex 2 -3.46 28
   vertex 3.04 -3.04 28.2
   vertex 2.15 -3.72 28.2
  endloop
 endfacet
 facet normal 0.44 -0.34 -0.83
  outer loop
   vertex 2.83 -2.83 28
   vertex 3.46 -2 28
   vertex 3.72 -2.15 28.2
  endloop
 endfacet
 facet normal 0.44 -0.34 -0.83
  outer loop
   vertex 2.83 -2.83 28
   vertex 3.72 -2.15 28.2
   vertex 3.04 -3.04 28.2
  endloop
 endfacet
 facet normal 0.52 -0.21 -0.83
  outer loop
   vertex 3.46 -2 28
   vertex 3.86 -1.04 28
   vertex 4.15 -1.11 28.2
  endloop
 endfacet
 facet normal 0.52 -0.21 -0.83
  outer loop
   vertex 3.46 -2 28
   vertex 4.15 -1.11 28.2
   vertex 3.72 -2.15 28.2
  endloop
 endfacet
 facet normal 0.55 -0.07 -0.83
  outer loop
   vertex 3.86 -1.04 28
   vertex 4 0 28
   vertex 4.3 0 28.2
  endloop
 endfacet
 facet normal 0.55 -0.07 -0.83
  outer loop
   vertex 3.86 -1.04 28
   vertex 4.3 0 28.2
   vertex 4.15 -1.11 28.2
  endloop
 endfacet
 facet normal 0.99 0.13 0
  outer loop
   vertex 4.3 0 28.2
   vertex 4.15 1.11 28.2
   vertex 4.15 1.11 29.8
  endloop
 endfacet
 facet normal 0.99 0.13 0
  outer loop
   vertex 4.3 0 28.2
   vertex 4.15 1.11 29.8
   vertex 4.3 0 29.8
  endloop
 endfacet
 facet normal 0.92 0.38 0
  outer loop
   vertex 4.15 1.11 28.2
   vertex 3.72 2.15 28.2
   vertex 3.72 2.15 29.8
  endloop
 endfacet
 facet normal 0.92 0.38 0
  outer loop
   vertex 4.15 1.11 28.2
   vertex 3.72 2.15 29.8
   vertex 4.15 1.11 29.8
  endloop
 endfacet
 facet normal 0.79 0.61 0
  outer loop
   vertex 3.72 2.15 28.2
   vertex 3.04 3.04 28.2
   vertex 3.04 3.04 29.8
  endloop
 endfacet
 facet normal 0.79 0.61 0
  outer loop
   vertex 3.72 2.15 28.2
   vertex 3.04 3.04 29.8
   vertex 3.72 2.15 29.8
  endloop
 endfacet
 facet normal 0.61 0.79 0
  outer loop
   vertex 3.04 3.04 28.2
   vertex 2.15 3.72 28.2
   vertex 2.15 3.72 29.8
  endloop
 endfacet
 facet normal 0.61 0.79 0
  outer loop
   vertex 3.04 3.04 28.2
   vertex 2.15 3.72 29.8
   vertex 3.04 3.04 29.8
  endloop
 endfacet
 facet normal 0.38 0.92 0
  outer loop
   vertex 2.15 3.72 28.2
   vertex 1.11 4.15 28.2
   vertex 1.11 4.15 29.8
  endloop
 endfacet
 facet normal 0.38 0.92 0
  outer loop
   vertex 2.15 3.72 28.2
   vertex 1.11 4.15 29.8
   vertex 2.15 3.72 29.8
  endloop
 endfacet
 facet normal 0.13 0.99 0
  outer loop
   vertex 1.11 4.15 28.2
   vertex 0 4.3 28.2
   vertex 0 4.3 29.8
  endloop
 endfacet
 facet normal 0.13 0.99 0
  outer loop
   vertex 1.11 4.15 28.2
   vertex 0 4.3 29.8
   vertex 1.11 4.15 29.8
  endloop
 endfacet
 facet normal -0.13 0.99 0
  outer loop
   vertex 0 4.3 28.2
   vertex -1.11 4.15 28.2
   vertex -1.11 4.15 29.8
  endloop
 endfacet
 facet normal -0.13 0.99 0
  outer loop
   vertex 0 4.3 28.2
   vertex -1.11 4.15 29.8
   vertex 0 4.3 29.8
  endloop
 endfacet
 facet normal -0.38 0.92 0
  outer loop
   vertex -1.11 4.15 28.2
   vertex -2.15 3.72 28.2
   vertex -2.15 3.72 29.8
  endloop
 endfacet
 facet normal -0.38 0.92 0
  outer loop
   vertex -1.11 4.15 28.2
   vertex -2.15 3.72 29.8
   vertex -1.11 4.15 29.8
  endloop
 endfacet
 facet normal -0.61 0.79 0
  outer loop
   vertex -2.15 3.72 28.2
   vertex -3.04 3.04 28.2
   vertex -3.04 3.04 29.8
  endloop
 endfacet
 facet normal -0.61 0.79 0
  outer loop
   vertex -2.15 3.72 28.2
   vertex -3.04 3.04 29.8
   vertex -2.15 3.72 29.8
  endloop
 endfacet
 facet normal -0.79 0.61 0
  outer loop
   vertex -3.04 3.04 28.2
   vertex -3.72 2.15 28.2
   vertex -3.72 2.15 29.8
  endloop
 endfacet
 facet normal -0.79 0.61 0
  outer loop
   vertex -3.04 3.04 28.2
   vertex -3.72 2.15 29.8
   vertex -3.04 3.04 29.8
  endloop
 endfacet
 facet normal -0.92 0.38 0
  outer loop
   vertex -3.72 2.15 28.2
   vertex -4.15 1.11 28.2
   vertex -4.15 1.11 29.8
  endloop
 endfacet
 facet normal -0.92 0.38 0
  outer loop
   vertex -3.72 2.15 28.2
   vertex -4.15 1.11 29.8
   vertex -3.72 2.15 29.8
  endloop
 endfacet
 facet normal -0.99 0.13 0
  outer loop
   vertex -4.15 1.11 28.2
   vertex -4.3 0 28.2
   vertex -4.3 0 29.8
  endloop
 endfacet
 facet normal -0.99 0.13 0
  outer loop
   vertex -4.15 1.11 28.2
   vertex -4.3 0 29.8
   vertex -4.15 1.11 29.8
  endloop
 endfacet
 facet normal -0.99 -0.13 0
  outer loop
   vertex -4.3 0 28.2
   vertex -4.15 -1.11 28.2
   vertex -4.15 -1.11 29.8
  endloop
 endfacet
 facet normal -0.99 -0.13 0
  outer loop
   vertex -4.3 0 28.2
   vertex -4.15 -1.11 29.8
   vertex -4.3 0 29.8
  endloop
 endfacet
 facet normal -0.92 -0.38 0
  outer loop
   vertex -4.15 -1.11 28.2
   vertex -3.72 -2.15 28.2
   vertex -3.72 -2.15 29.8
  endloop
 endfacet
 facet normal -0.92 -0.38 0
  outer loop
   vertex -4.15 -1.11 28.2
   vertex -3.72 -2.15 29.8
   vertex -4.15 -1.11 29.8
  endloop
 endfacet
 facet normal -0.79 -0.61 0
  outer loop
   vertex -3.72 -2.15 28.2
   vertex -3.04 -3.04 28.2
   vertex -3.04 -3.04 29.8
  endloop
 endfacet
 facet normal -0.79 -0.61 0
  outer loop
   vertex -3.72 -2.15 28.2
   vertex -3.04 -3.04 29.8
   vertex -3.72 -2.15 29.8
  endloop
 endfacet
 facet normal -0.61 -0.79 0
  outer loop
   vertex -3.04 -3.04 28.2
   vertex -2.15 -3.72 28.2
   vertex -2.15 -3.72 29.8
  endloop
 endfacet
 facet normal -0.61 -0.79 0
  outer loop
   vertex -3.04 -3.04 28.2
   vertex -2.15 -3.72 29.8
   vertex -3.04 -3.04 29.8
  endloop
 endfacet
 facet normal -0.38 -0.92 0
  outer loop
   vertex -2.15 -3.72 28.2
   vertex -1.11 -4.15 28.2
   vertex -1.11 -4.15 29.8
  endloop
 endfacet
 facet normal -0.38 -0.92 0
  outer loop
   vertex -2.15 -3.72 28.2
   vertex -1.11 -4.15 29.8
   vertex -2.15 -3.72 29.8
  endloop
 endfacet
 facet normal -0.13 -0.99 0
  outer loop
   vertex -1.11 -4.15 28.2
   vertex 0 -4.3 28.2
   vertex 0 -4.3 29.8
  endloop
 endfacet
 facet normal -0.13 -0.99 0
  outer loop
   vertex -1.11 -4.15 28.2
   vertex 0 -4.3 29.8
   vertex -1.11 -4.15 29.8
  endloop
 endfacet
 facet normal 0.13 -0.99 0
  outer loop
   vertex 0 -4.3 28.2
   vertex 1.11 -4.15 28.2
   vertex 1.11 -4.15 29.8
  endloop
 endfacet
 facet normal 0.13 -0.99 0
  outer loop
   vertex 0 -4.3 28.2
   vertex 1.11 -4.15 29.8
   vertex 0 -4.3 29.8
  endloop
 endfacet
 facet normal 0.38 -0.92 0
  outer loop
   vertex 1.11 -4.15 28.2
   vertex 2.15 -3.72 28.2
   vertex 2.15 -3.72 29.8
  endloop
 endfacet
 facet normal 0.38 -0.92 0
  outer loop
   vertex 1.11 -4.15 28.2
   vertex 2.15 -3.72 29.8
   vertex 1.11 -4.15 29.8
  endloop
 endfacet
 facet normal 0.61 -0.79 0
  outer loop
   vertex 2.15 -3.72 28.2
   vertex 3.04 -3.04 28.2
   vertex 3.04 -3.04 29.8
  endloop
 endfacet
 facet normal 0.61 -0.79 0
  outer loop
   vertex 2.15 -3.72 28.2
   vertex 3.04 -3.04 29.8
   vertex 2.15 -3.72 29.8
  endloop
 endfacet
 facet normal 0.79 -0.61 0
  outer loop
   vertex 3.04 -3.04 28.2
   vertex 3.72 -2.15 28.2
   vertex 3.72 -2.15 29.8
  endloop
 endfacet
 facet normal 0.79 -0.61 0
  outer loop
   vertex 3.04 -3.04 28.2
   vertex 3.72 -2.15 29.8
   vertex 3.04 -3.04 29.8
  endloop
 endfacet
 facet normal 0.92 -0.38 0
  outer loop
   vertex 3.72 -2.15 28.2
   vertex 4.15 -1.11 28.2
   vertex 4.15 -1.11 29.8
  endloop
 endfacet
 facet normal 0.92 -0.38 0
  outer loop
   vertex 3.72 -2.15 28.2
   vertex 4.15 -1.11 29.8
   vertex 3.72 -2.15 29.8
  endloop
 endfacet
 facet normal 0.99 -0.13 0
  outer loop
   vertex 4.15 -1.11 28.2
   vertex 4.3 0 28.2
   vertex 4.3 0 29.8
  endloop
 endfacet
 facet normal 0.99 -0.13 0
  outer loop
   vertex 4.15 -1.11 28.2
   vertex 4.3 0 29.8
   vertex 4.15 -1.11 29.8
  endloop
 endfacet
 facet normal 0.55 0.07 0.83
  outer loop
   vertex 4.3 0 29.8
   vertex 4.15 1.11 29.8
   vertex 3.86 1.04 30
  endloop
 endfacet
 facet normal 0.55 0.07 0.83
  outer loop
   vertex 4.3 0 29.8
   vertex 3.86 1.04 30
   vertex 4 0 30
  endloop
 endfacet
 facet normal 0.52 0.21 0.83
  outer loop
   vertex 4.15 1.11 29.8
   vertex 3.72 2.15 29.8
   vertex 3.46 2 30
  endloop
 endfacet
 facet normal 0.52 0.21 0.83
  outer loop
   vertex 4.15 1.11 29.8
   vertex 3.46 2 30
   vertex 3.86 1.04 30
  endloop
 endfacet
 facet normal 0.44 0.34 0.83
  outer loop
   vertex 3.72 2.15 29.8
   vertex 3.04 3.04 29.8
   vertex 2.83 2.83 30
  endloop
 endfacet
 facet normal 0.44 0.34 0.83
  outer loop
   vertex 3.72 2.15 29.8
   vertex 2.83 2.83 30
   vertex 3.46 2 30
  endloop
 endfacet
 facet normal 0.34 0.44 0.83
  outer loop
   vertex 3.04 3.04 29.8
   vertex 2.15 3.72 29.8
   vertex 2 3.46 30
  endloop
 endfacet
 facet normal 0.34 0.44 0.83
  outer loop
   vertex 3.04 3.04 29.8
   vertex 2 3.46 30
   vertex 2.83 2.83 30
  endloop
 endfacet
 facet normal 0.21 0.52 0.83
  outer loop
   vertex 2.15 3.72 29.8
   vertex 1.11 4.15 29.8
   vertex 1.04 3.86 30
  endloop
 endfacet
 facet normal 0.21 0.52 0.83
  outer loop
   vertex 2.15 3.72 29.8
   vertex 1.04 3.86 30
   vertex 2 3.46 30
  endloop
 endfacet
 facet normal 0.07 0.55 0.83
  outer loop
   vertex 1.11 4.15 29.8
   vertex 0 4.3 29.8
   vertex 0 4 30
  endloop
 endfacet
 facet normal 0.07 0.55 0.83
  outer loop
   vertex 1.11 4.15 29.8
   vertex 0 4 30
   vertex 1.04 3.86 30
  endloop
 endfacet
 facet normal -0.07 0.55 0.83
  outer loop
   vertex 0 4.3 29.8
   vertex -1.11 4.15 29.8
   vertex -1.04 3.86 30
  endloop
 endfacet
 facet normal -0.07 0.55 0.83
  outer loop
   vertex 0 4.3 29.8
   vertex -1.04 3.86 30
   vertex 0 4 30
  endloop
 endfacet
 facet normal -0.21 0.52 0.83
  outer loop
   vertex -1.11 4.15 29.8
   vertex -2.15 3.72 29.8
   vertex -2 3.46 30
  endloop
 endfacet
 facet normal -0.21 0.52 0.83
  outer loop
   vertex -1.11 4.15 29.8
   vertex -2 3.46 30
   vertex -1.04 3.86 30
  endloop
 endfacet
 facet normal -0.34 0.44 0.83
  outer loop
   vertex -2.15 3.72 29.8
   vertex -3.04 3.04 29.8
   vertex -2.83 2.83 30
  endloop
 endfacet
 facet normal -0.34 0.44 0.83
  outer loop
   vertex -2.15 3.72 29.8
   vertex -2.83 2.83 30
   vertex -2 3.46 30
  endloop
 endfacet
 facet normal -0.44 0.34 0.83
  outer loop
   vertex -3.04 3.04 29.8
   vertex -3.72 2.15 29.8
   vertex -3.46 2 30
  endloop
 endfacet
 facet normal -0.44 0.34 0.83
  outer loop
   vertex -3.04 3.04 29.8
   vertex -3.46 2 30
   vertex -2.83 2.83 30
  endloop
 endfacet
 facet normal -0.52 0.21 0.83
  outer loop
   vertex -3.72 2.15 29.8
   vertex -4.15 1.11 29.8
   vertex -3.86 1.04 30
  endloop
 endfacet
 facet normal -0.52 0.21 0.83
  outer loop
   vertex -3.72 2.15 29.8
   vertex -3.86 1.04 30
   vertex -3.46 2 30
  endloop
 endfacet
 facet normal -0.55 0.07 0.83
  outer loop
   vertex -4.15 1.11 29.8
   vertex -4.3 0 29.8
   vertex -4 0 30
  endloop
 endfacet
 facet normal -0.55 0.07 0.83
  outer loop
   vertex -4.15 1.11 29.8
   vertex -4 0 30
   vertex -3.86 1.04 30
  endloop
 endfacet
 facet normal -0.55 -0.07 0.83
  outer loop
   vertex -4.3 0 29.8
   vertex -4.15 -1.11 29.8
   vertex -3.86 -1.04 30
  endloop
 endfacet
 facet normal -0.55 -0.07 0.83
  outer loop
   vertex -4.3 0 29.8
   vertex -3.86 -1.04 30
   vertex -4 0 30
  endloop
 endfacet
 facet normal -0.52 -0.21 0.83
  outer loop
   vertex -4.15 -1.11 29.8
   vertex -3.72 -2.15 29.8
   vertex -3.46 -2 30
  endloop
 endfacet
 facet normal -0.52 -0.21 0.83
  outer loop
   vertex -4.15 -1.11 29.8
   vertex -3.46 -2 30
   vertex -3.86 -1.04 30
  endloop
 endfacet
 facet normal -0.44 -0.34 0.83
  outer loop
   vertex -3.72 -2.15 29.8
   vertex -3.04 -3.04 29.8
   vertex -2.83 -2.83 30
  endloop
 endfacet
 facet normal -0.44 -0.34 0.83
  outer loop
   vertex -3.72 -2.15 29.8
   vertex -2.83 -2.83 30
   vertex -3.46 -2 30
  endloop
 endfacet
 facet normal -0.34 -0.44 0.83
  outer loop
   vertex -3.04 -3.04 29.8
   vertex -2.15 -3.72 29.8
   vertex -2 -3.46 30
  endloop
 endfacet
 facet normal -0.34 -0.44 0.83
  outer loop
   vertex -3.04 -3.04 29.8
   vertex -2 -3.46 30
   vertex -2.83 -2.83 30
  endloop
 endfacet
 facet normal -0.21 -0.52 0.83
  outer loop
   vertex -2.15 -3.72 29.8
   vertex -1.11 -4.15 29.8
   vertex -1.04 -3.86 30
  endloop
 endfacet
 facet normal -0.21 -0.52 0.83
  outer loop
   vertex -2.15 -3.72 29.8
   vertex -1.04 -3.86 30
   vertex -2 -3.46 30
  endloop
 endfacet
 facet normal -0.07 -0.55 0.83
  outer loop
   vertex -1.11 -4.15 29.8
   vertex 0 -4.3 29.8
   vertex 0 -4 30
  endloop
 endfacet
 facet normal -0.07 -0.55 0.83
  outer loop
   vertex -1.11 -4.15 29.8
   vertex 0 -4 30
   vertex -1.04 -3.86 30
  endloop
 endfacet
 facet normal 0.07 -0.55 0.83
  outer loop
   vertex 0 -4.3 29.8
   vertex 1.11 -4.15 29.8
   vertex 1.04 -3.86 30
  endloop
 endfacet
 facet normal 0.07 -0.55 0.83
  outer loop
   vertex 0 -4.3 29.8
   vertex 1.04 -3.86 30
   vertex 0 -4 30
  endloop
 endfacet
 facet normal 0.21 -0.52 0.83
  outer loop
   vertex 1.11 -4.15 29.8
   vertex 2.15 -3.72 29.8
   vertex 2 -3.46 30
  endloop
 endfacet
 facet normal 0.21 -0.52 0.83
  outer loop
   vertex 1.11 -4.15 29.8
   vertex 2 -3.46 30
   vertex 1.04 -3.86 30
  endloop
 endfacet
 facet normal 0.34 -0.44 0.83
  outer loop
   vertex 2.15 -3.72 29.8
   vertex 3.04 -3.04 29.8
   vertex 2.83 -2.83 30
  endloop
 endfacet
 facet normal 0.34 -0.44 0.83
  outer loop
   vertex 2.15 -3.72 29.8
   vertex 2.83 -2.83 30
   vertex 2 -3.46 30
  endloop
 endfacet
 facet normal 0.44 -0.34 0.83
  outer loop
   vertex 3.04 -3.04 29.8
   vertex 3.72 -2.15 29.8
   vertex 3.46 -2 30
  endloop
 endfacet
 facet normal 0.44 -0.34 0.83
  outer loop
   vertex 3.04 -3.04 29.8
   vertex 3.46 -2 30
   vertex 2.83 -2.83 30
  endloop
 endfacet
 facet normal 0.52 -0.21 0.83
  outer loop
   vertex 3.72 -2.15 29.8
   vertex 4.15 -1.11 29.8
   vertex 3.86 -1.04 30
  endloop
 endfacet
 facet normal 0.52 -0.21 0.83
  outer loop
   vertex 3.72 -2.15 29.8
   vertex 3.86 -1.04 30
   vertex 3.46 -2 30
  endloop
 endfacet
 facet normal 0.55 -0.07 0.83
  outer loop
   vertex 4.15 -1.11 29.8
   vertex 4.3 0 29.8
   vertex 4 0 30
  endloop
 endfacet
 facet normal 0.55 -0.07 0.83
  outer loop
   vertex 4.15 -1.11 29.8
   vertex 4 0 30
   vertex 3.86 -1.04 30
  endloop
 endfacet
 facet normal 0.99 0.13 0
  outer loop
   vertex 4 0 30
   vertex 3.86 1.04 30
   vertex 3.86 1.04 40
  endloop
 endfacet
 facet normal 0.99 0.13 0
  outer loop
   vertex 4 0 30
   vertex 3.86 1.04 40
   vertex 4 0 40
  endloop
 endfacet
 facet normal 0.92 0.38 0
  outer loop
   vertex 3.86 1.04 30
   vertex 3.46 2 30
   vertex 3.46 2 40
  endloop
 endfacet
 facet normal 0.92 0.38 0
  outer loop
   vertex 3.86 1.04 30
   vertex 3.46 2 40
   vertex 3.86 1.04 40
  endloop
 endfacet
 facet normal 0.79 0.61 0
  outer loop
   vertex 3.46 2 30
   vertex 2.83 2.83 30
   vertex 2.83 2.83 40
  endloop
 endfacet
 facet normal 0.79 0.61 0
  outer loop
   vertex 3.46 2 30
   vertex 2.83 2.83 40
   vertex 3.46 2 40
  endloop
 endfacet
 facet normal 0.61 0.79 0
  outer loop
   vertex 2.83 2.83 30
   vertex 2 3.46 30
   vertex 2 3.46 40
  endloop
 endfacet
 facet normal 0.61 0.79 0
  outer loop
   vertex 2.83 2.83 30
   vertex 2 3.46 40
   vertex 2.83 2.83 40
  endloop
 endfacet
 facet normal 0.38 0.92 0
  outer loop
   vertex 2 3.46 30
   vertex 1.04 3.86 30
   vertex 1.04 3.86 40
  endloop
 endfacet
 facet normal 0.38 0.92 0
  outer loop
   vertex 2 3.46 30
   vertex 1.04 3.86 40
   vertex 2 3.46 40
  endloop
 endfacet
 facet normal 0.13 0.99 0
  outer loop
   vertex 1.04 3.86 30
   vertex 0 4 30
   vertex 0 4 40
  endloop
 endfacet
 facet normal 0.13 0.99 0
  outer loop
   vertex 1.04 3.86 30
   vertex 0 4 40
   vertex 1.04 3.86 40
  endloop
 endfacet
 facet normal -0.13 0.99 0
  outer loop
   vertex 0 4 30
   vertex -1.04 3.86 30
   vertex -1.04 3.86 40
  endloop
 endfacet
 facet normal -0.13 0.99 0
  outer loop
   vertex 0 4 30
   vertex -1.04 3.86 40
   vertex 0 4 40
  endloop
 endfacet
 facet normal -0.38 0.92 0
  outer loop
   vertex -1.04 3.86 30
   vertex -2 3.46 30
   vertex -2 3.46 40
  endloop
 endfacet
 facet normal -0.38 0.92 0
  outer loop
   vertex -1.04 3.86 30
   vertex -2 3.46 40
   vertex -1.04 3.86 40
  endloop
 endfacet
 facet normal -0.61 0.79 0
  outer loop
   vertex -2 3.46 30
   vertex -2.83 2.83 30
   vertex -2.83 2.83 40
  endloop
 endfacet
 facet normal -0.61 0.79 0
  outer loop
   vertex -2 3.46 30
   vertex -2.83 2.83 40
   vertex -2 3.46 40
  endloop
 endfacet
 facet normal -0.79 0.61 0
  outer loop
   vertex -2.83 2.83 30
   vertex -3.46 2 30
   vertex -3.46 2 40
  endloop
 endfacet
 facet normal -0.79 0.61 0
  outer loop
   vertex -2.83 2.83 30
   vertex -3.46 2 40
   vertex -2.83 2.83 40
  endloop
 endfacet
 facet normal -0.92 0.38 0
  outer loop
   vertex -3.46 2 30
   vertex -3.86 1.04 30
   vertex -3.86 1.04 40
  endloop
 endfacet
 facet normal -0.92 0.38 0
  outer loop
   vertex -3.46 2 30
   vertex -3.86 1.04 40
   vertex -3.46 2 40
  endloop
 endfacet
 facet normal -0.99 0.13 0
  outer loop
   vertex -3.86 1.04 30
   vertex -4 0 30
   vertex -4 0 40
  endloop
 endfacet
 facet normal -0.99 0.13 0
  outer loop
   vertex -3.86 1.04 30
   vertex -4 0 40
   vertex -3.86 1.04 40
  endloop
 endfacet
 facet normal -0.99 -0.13 0
  outer loop
   vertex -4 0 30
   vertex -3.86 -1.04 30
   vertex -3.86 -1.04 40
  endloop
 endfacet
 facet normal -0.99 -0.13 0
  outer loop
   vertex -4 0 30
   vertex -3.86 -1.04 40
   vertex -4 0 40
  endloop
 endfacet
 facet normal -0.92 -0.38 0
  outer loop
   vertex -3.86 -1.04 30
   vertex -3.46 -2 30
   vertex -3.46 -2 40
  endloop
 endfacet
 facet normal -0.92 -0.38 0
  outer loop
   vertex -3.86 -1.04 30
   vertex -3.46 -2 40
   vertex -3.86 -1.04 40
  endloop
 endfacet
 facet normal -0.79 -0.61 0
  outer loop
   vertex -3.46 -2 30
   vertex -2.83 -2.83 30
   vertex -2.83 -2.83 40
  endloop
 endfacet
 facet normal -0.79 -0.61 0
  outer loop
   vertex -3.46 -2 30
   vertex -2.83 -2.83 40
   vertex -3.46 -2 40
  endloop
 endfacet
 facet normal -0.61 -0.79 0
  outer loop
   vertex -2.83 -2.83 30
   vertex -2 -3.46 30
   vertex -2 -3.46 40
  endloop
 endfacet
 facet normal -0.61 -0.79 0
  outer loop
   vertex -2.83 -2.83 30
   vertex -2 -3.46 40
   vertex -2.83 -2.83 40
  endloop
 endfacet
 facet normal -0.38 -0.92 0
  outer loop
   vertex -2 -3.46 30
   vertex -1.04 -3.86 30
   vertex -1.04 -3.86 40
  endloop
 endfacet
 facet normal -0.38 -0.92 0
  outer loop
   vertex -2 -3.46 30
   vertex -1.04 -3.86 40
   vertex -2 -3.46 40
  endloop
 endfacet
 facet normal -0.13 -0.99 0
  outer loop
   vertex -1.04 -3.86 30
   vertex 0 -4 30
   vertex 0 -4 40
  endloop
 endfacet
 facet normal -0.13 -0.99 0
  outer loop
   vertex -1.04 -3.86 30
   vertex 0 -4 40
   vertex -1.04 -3.86 40
  endloop
 endfacet
 facet normal 0.13 -0.99 0
  outer loop
   vertex 0 -4 30
   vertex 1.04 -3.86 30
   vertex 1.04 -3.86 40
  endloop
 endfacet
 facet normal 0.13 -0.99 0
  outer loop
   vertex 0 -4 30
   vertex 1.04 -3.86 40
   vertex 0 -4 40
  endloop
 endfacet
 facet normal 0.38 -0.92 0
  outer loop
   vertex 1.04 -3.86 30
   vertex 2 -3.46 30
   vertex 2 -3.46 40
  endloop
 endfacet
 facet normal 0.38 -0.92 0
  outer loop
   vertex 1.04 -3.86 30
   vertex 2 -3.46 40
   vertex 1.04 -3.86 40
  endloop
 endfacet
 facet normal 0.61 -0.79 0
  outer loop
   vertex 2 -3.46 30
   vertex 2.83 -2.83 30
   vertex 2.83 -2.83 40
  endloop
 endfacet
 facet normal 0.61 -0.79 0
  outer loop
   vertex 2 -3.46 30
   vertex 2.83 -2.83 40
   vertex 2 -3.46 40
  endloop
 endfacet
 facet normal 0.79 -0.61 0
  outer loop
   vertex 2.83 -2.83 30
   vertex 3.46 -2 30
   vertex 3.46 -2 40
  endloop
 endfacet
 facet normal 0.79 -0.61 0
  outer loop
   vertex 2.83 -2.83 30
   vertex 3.46 -2 40
   vertex 2.83 -2.83 40
  endloop
 endfacet
 facet normal 0.92 -0.38 0
  outer loop
   vertex 3.46 -2 30
   vertex 3.86 -1.04 30
   vertex 3.86 -1.04 40
  endloop
 endfacet
 facet normal 0.92 -0.38 0
  outer loop
   vertex 3.46 -2 30
   vertex 3.86 -1.04 40
   vertex 3.46 -2 40
  endloop
 endfacet
 facet normal 0.99 -0.13 0
  outer loop
   vertex 3.86 -1.04 30
   vertex 4 0 30
   vertex 4 0 40
  endloop
 endfacet
 facet normal 0.99 -0.13 0
  outer loop
   vertex 3.86 -1.04 30
   vertex 4 0 40
   vertex 3.86 -1.04 40
  endloop
 endfacet
 facet normal 0.99 0.13 0.09
  outer loop
   vertex 4 0 40
   vertex 3.86 1.04 40
   vertex 3.66 0.98 42.25
  endloop
 endfacet
 facet normal 0.99 0.13 0.09
  outer loop
   vertex 4 0 40
   vertex 3.66 0.98 42.25
   vertex 3.79 0 42.25
  endloop
 endfacet
 facet normal 0.92 0.38 0.09
  outer loop
   vertex 3.86 1.04 40
   vertex 3.46 2 40
   vertex 3.28 1.89 42.25
  endloop
 endfacet
 facet normal 0.92 0.38 0.09
  outer loop
   vertex 3.86 1.04 40
   vertex 3.28 1.89 42.25
   vertex 3.66 0.98 42.25
  endloop
 endfacet
 facet normal 0.79 0.61 0.09
  outer loop
   vertex 3.46 2 40
   vertex 2.83 2.83 40
   vertex 2.68 2.68 42.25
  endloop
 endfacet
 facet normal 0.79 0.61 0.09
  outer loop
   vertex 3.46 2 40
   vertex 2.68 2.68 42.25
   vertex 3.28 1.89 42.25
  endloop
 endfacet
 facet normal 0.61 0.79 0.09
  outer loop
   vertex 2.83 2.83 40
   vertex 2 3.46 40
   vertex 1.89 3.28 42.25
  endloop
 endfacet
 facet normal 0.61 0.79 0.09
  outer loop
   vertex 2.83 2.83 40
   vertex 1.89 3.28 42.25
   vertex 2.68 2.68 42.25
  endloop
 endfacet
 facet normal 0.38 0.92 0.09
  outer loop
   vertex 2 3.46 40
   vertex 1.04 3.86 40
   vertex 0.98 3.66 42.25
  endloop
 endfacet
 facet normal 0.38 0.92 0.09
  outer loop
   vertex 2 3.46 40
   vertex 0.98 3.66 42.25
   vertex 1.89 3.28 42.25
  endloop
 endfacet
 facet normal 0.13 0.99 0.09
  outer loop
   vertex 1.04 3.86 40
   vertex 0 4 40
   vertex 0 3.79 42.25
  endloop
 endfacet
 facet normal 0.13 0.99 0.09
  outer loop
   vertex 1.04 3.86 40
   vertex 0 3.79 42.25
   vertex 0.98 3.66 42.25
  endloop
 endfacet
 facet normal -0.13 0.99 0.09
  outer loop
   vertex 0 4 40
   vertex -1.04 3.86 40
   vertex -0.98 3.66 42.25
  endloop
 endfacet
 facet normal -0.13 0.99 0.09
  outer loop
   vertex 0 4 40
   vertex -0.98 3.66 42.25
   vertex 0 3.79 42.25
  endloop
 endfacet
 facet normal -0.38 0.92 0.09
  outer loop
   vertex -1.04 3.86 40
   vertex -2 3.46 40
   vertex -1.89 3.28 42.25
  endloop
 endfacet
 facet normal -0.38 0.92 0.09
  outer loop
   vertex -1.04 3.86 40
   vertex -1.89 3.28 42.25
   vertex -0.98 3.66 42.25
  endloop
 endfacet
 facet normal -0.61 0.79 0.09
  outer loop
   vertex -2 3.46 40
   vertex -2.83 2.83 40
   vertex -2.68 2.68 42.25
  endloop
 endfacet
 facet normal -0.61 0.79 0.09
  outer loop
   vertex -2 3.46 40
   vertex -2.68 2.68 42.25
   vertex -1.89 3.28 42.25
  endloop
 endfacet
 facet normal -0.79 0.61 0.09
  outer loop
   vertex -2.83 2.83 40
   vertex -3.46 2 40
   vertex -3.28 1.89 42.25
  endloop
 endfacet
 facet normal -0.79 0.61 0.09
  outer loop
   vertex -2.83 2.83 40
   vertex -3.28 1.89 42.25
   vertex -2.68 2.68 42.25
  endloop
 endfacet
 facet normal -0.92 0.38 0.09
  outer loop
   vertex -3.46 2 40
   vertex -3.86 1.04 40
   vertex -3.66 0.98 42.25
  endloop
 endfacet
 facet normal -0.92 0.38 0.09
  outer loop
   vertex -3.46 2 40
   vertex -3.66 0.98 42.25
   vertex -3.28 1.89 42.25
  endloop
 endfacet
 facet normal -0.99 0.13 0.09
  outer loop
   vertex -3.86 1.04 40
   vertex -4 0 40
   vertex -3.79 0 42.25
  endloop
 endfacet
 facet normal -0.99 0.13 0.09
  outer loop
   vertex -3.86 1.04 40
   vertex -3.79 0 42.25
   vertex -3.66 0.98 42.25
  endloop
 endfacet
 facet normal -0.99 -0.13 0.09
  outer loop
   vertex -4 0 40
   vertex -3.86 -1.04 40
   vertex -3.66 -0.98 42.25
  endloop
 endfacet
 facet normal -0.99 -0.13 0.09
  outer loop
   vertex -4 0 40
   vertex -3.66 -0.98 42.25
   vertex -3.79 0 42.25
  endloop
 endfacet
 facet normal -0.92 -0.38 0.09
  outer loop
   vertex -3.86 -1.04 40
   vertex -3.46 -2 40
   vertex -3.28 -1.89 42.25
  endloop
 endfacet
 facet normal -0.92 -0.38 0.09
  outer loop
   vertex -3.86 -1.04 40
   vertex -3.28 -1.89 42.25
   vertex -3.66 -0.98 42.25
  endloop
 endfacet
 facet normal -0.79 -0.61 0.09
  outer loop
   vertex -3.46 -2 40
   vertex -2.83 -2.83 40
   vertex -2.68 -2.68 42.25
  endloop
 endfacet
 facet normal -0.79 -0.61 0.09
  outer loop
   vertex -3.46 -2 40
   vertex -2.68 -2.68 42.25
   vertex -3.28 -1.89 42.25
  endloop
 endfacet
 facet normal -0.61 -0.79 0.09
  outer loop
   vertex -2.83 -2.83 40
   vertex -2 -3.46 40
   vertex -1.89 -3.28 42.25
  endloop
 endfacet
 facet normal -0.61 -0.79 0.09
  outer loop
   vertex -2.83 -2.83 40
   vertex -1.89 -3.28 42.25
   vertex -2.68 -2.68 42.25
  endloop
 endfacet
 facet normal -0.38 -0.92 0.09
  outer loop
   vertex -2 -3.46 40
   vertex -1.04 -3.86 40
   vertex -0.98 -3.66 42.25
  endloop
 endfacet
 facet normal -0.38 -0.92 0.09
  outer loop
   vertex -2 -3.46 40
   vertex -0.98 -3.66 42.25
   vertex -1.89 -3.28 42.25
  endloop
 endfacet
 facet normal -0.13 -0.99 0.09
  outer loop
   vertex -1.04 -3.86 40
   vertex 0 -4 40
   vertex 0 -3.79 42.25
  endloop
 endfacet
 facet normal -0.13 -0.99 0.09
  outer loop
   vertex -1.04 -3.86 40
   vertex 0 -3.79 42.25
   vertex -0.98 -3.66 42.25
  endloop
 endfacet
 facet normal 0.13 -0.99 0.09
  outer loop
   vertex 0 -4 40
   vertex 1.04 -3.86 40
   vertex 0.98 -3.66 42.25
  endloop
 endfacet
 facet normal 0.13 -0.99 0.09
  outer loop
   vertex 0 -4 40
   vertex 0.98 -3.66 42.25
   vertex 0 -3.79 42.25
  endloop
 endfacet
 facet normal 0.38 -0.92 0.09
  outer loop
   vertex 1.04 -3.86 40
   vertex 2 -3.46 40
   vertex 1.89 -3.28 42.25
  endloop
 endfacet
 facet normal 0.38 -0.92 0.09
  outer loop
   vertex 1.04 -3.86 40
   vertex 1.89 -3.28 42.25
   vertex 0.98 -3.66 42.25
  endloop
 endfacet
 facet normal 0.61 -0.79 0.09
  outer loop
   vertex 2 -3.46 40
   vertex 2.83 -2.83 40
   vertex 2.68 -2.68 42.25
  endloop
 endfacet
 facet normal 0.61 -0.79 0.09
  outer loop
   vertex 2 -3.46 40
   vertex 2.68 -2.68 42.25
   vertex 1.89 -3.28 42.25
  endloop
 endfacet
 facet normal 0.79 -0.61 0.09
  outer loop
   vertex 2.83 -2.83 40
   vertex 3.46 -2 40
   vertex 3.28 -1.89 42.25
  endloop
 endfacet
 facet normal 0.79 -0.61 0.09
  outer loop
   vertex 2.83 -2.83 40
   vertex 3.28 -1.89 42.25
   vertex 2.68 -2.68 42.25
  endloop
 endfacet
 facet normal 0.92 -0.38 0.09
  outer loop
   vertex 3.46 -2 40
   vertex 3.86 -1.04 40
   vertex 3.66 -0.98 42.25
  endloop
 endfacet
 facet normal 0.92 -0.38 0.09
  outer loop
   vertex 3.46 -2 40
   vertex 3.66 -0.98 42.25
   vertex 3.28 -1.89 42.25
  endloop
 endfacet
 facet normal 0.99 -0.13 0.09
  outer loop
   vertex 3.86 -1.04 40
   vertex 4 0 40
   vertex 3.79 0 42.25
  endloop
 endfacet
 facet normal 0.99 -0.13 0.09
  outer loop
   vertex 3.86 -1.04 40
   vertex 3.79 0 42.25
   vertex 3.66 -0.98 42.25
  endloop
 endfacet
 facet normal 0.98 0.13 0.12
  outer loop
   vertex 3.79 0 42.25
   vertex 3.66 0.98 42.25
   vertex 3.38 0.91 44.5
  endloop
 endfacet
 facet normal 0.98 0.13 0.12
  outer loop
   vertex 3.79 0 42.25
   vertex 3.38 0.91 44.5
   vertex 3.5 0 44.5
  endloop
 endfacet
 facet normal 0.92 0.38 0.12
  outer loop
   vertex 3.66 0.98 42.25
   vertex 3.28 1.89 42.25
   vertex 3.03 1.75 44.5
  endloop
 endfacet
 facet normal 0.92 0.38 0.12
  outer loop
   vertex 3.66 0.98 42.25
   vertex 3.03 1.75 44.5
   vertex 3.38 0.91 44.5
  endloop
 endfacet
 facet normal 0.79 0.6 0.12
  outer loop
   vertex 3.28 1.89 42.25
   vertex 2.68 2.68 42.25
   vertex 2.48 2.48 44.5
  endloop
 endfacet
 facet normal 0.79 0.6 0.12
  outer loop
   vertex 3.28 1.89 42.25
   vertex 2.48 2.48 44.5
   vertex 3.03 1.75 44.5
  endloop
 endfacet
 facet normal 0.6 0.79 0.12
  outer loop
   vertex 2.68 2.68 42.25
   vertex 1.89 3.28 42.25
   vertex 1.75 3.03 44.5
  endloop
 endfacet
 facet normal 0.6 0.79 0.12
  outer loop
   vertex 2.68 2.68 42.25
   vertex 1.75 3.03 44.5
   vertex 2.48 2.48 44.5
  endloop
 endfacet
 facet normal 0.38 0.92 0.12
  outer loop
   vertex 1.89 3.28 42.25
   vertex 0.98 3.66 42.25
   vertex 0.91 3.38 44.5
  endloop
 endfacet
 facet normal 0.38 0.92 0.12
  outer loop
   vertex 1.89 3.28 42.25
   vertex 0.91 3.38 44.5
   vertex 1.75 3.03 44.5
  endloop
 endfacet
 facet normal 0.13 0.98 0.12
  outer loop
   vertex 0.98 3.66 42.25
   vertex 0 3.79 42.25
   vertex 0 3.5 44.5
  endloop
 endfacet
 facet normal 0.13 0.98 0.12
  outer loop
   vertex 0.98 3.66 42.25
   vertex 0 3.5 44.5
   vertex 0.91 3.38 44.5
  endloop
 endfacet
 facet normal -0.13 0.98 0.12
  outer loop
   vertex 0 3.79 42.25
   vertex -0.98 3.66 42.25
   vertex -0.91 3.38 44.5
  endloop
 endfacet
 facet normal -0.13 0.98 0.12
  outer loop
   vertex 0 3.79 42.25
   vertex -0.91 3.38 44.5
   vertex 0 3.5 44.5
  endloop
 endfacet
 facet normal -0.38 0.92 0.12
  outer loop
   vertex -0.98 3.66 42.25
   vertex -1.89 3.28 42.25
   vertex -1.75 3.03 44.5
  endloop
 endfacet
 facet normal -0.38 0.92 0.12
  outer loop
   vertex -0.98 3.66 42.25
   vertex -1.75 3.03 44.5
   vertex -0.91 3.38 44.5
  endloop
 endfacet
 facet normal -0.6 0.79 0.12
  outer loop
   vertex -1.89 3.28 42.25
   vertex -2.68 2.68 42.25
   vertex -2.48 2.48 44.5
  endloop
 endfacet
 facet normal -0.6 0.79 0.12
  outer loop
   vertex -1.89 3.28 42.25
   vertex -2.48 2.48 44.5
   vertex -1.75 3.03 44.5
  endloop
 endfacet
 facet normal -0.79 0.6 0.12
  outer loop
   vertex -2.68 2.68 42.25
   vertex -3.28 1.89 42.25
   vertex -3.03 1.75 44.5
  endloop
 endfacet
 facet normal -0.79 0.6 0.12
  outer loop
   vertex -2.68 2.68 42.25
   vertex -3.03 1.75 44.5
   vertex -2.48 2.48 44.5
  endloop
 endfacet
 facet normal -0.92 0.38 0.12
  outer loop
   vertex -3.28 1.89 42.25
   vertex -3.66 0.98 42.25
   vertex -3.38 0.91 44.5
  endloop
 endfacet
 facet normal -0.92 0.38 0.12
  outer loop
   vertex -3.28 1.89 42.25
   vertex -3.38 0.91 44.5
   vertex -3.03 1.75 44.5
  endloop
 endfacet
 facet normal -0.98 0.13 0.12
  outer loop
   vertex -3.66 0.98 42.25
   vertex -3.79 0 42.25
   vertex -3.5 0 44.5
  endloop
 endfacet
 facet normal -0.98 0.13 0.12
  outer loop
   vertex -3.66 0.98 42.25
   vertex -3.5 0 44.5
   vertex -3.38 0.91 44.5
  endloop
 endfacet
 facet normal -0.98 -0.13 0.12
  outer loop
   vertex -3.79 0 42.25
   vertex -3.66 -0.98 42.25
   vertex -3.38 -0.91 44.5
  endloop
 endfacet
 facet normal -0.98 -0.13 0.12
  outer loop
   vertex -3.79 0 42.25
   vertex -3.38 -0.91 44.5
   vertex -3.5 0 44.5
  endloop
 endfacet
 facet normal -0.92 -0.38 0.12
  outer loop
   vertex -3.66 -0.98 42.25
   vertex -3.28 -1.89 42.25
   vertex -3.03 -1.75 44.5
  endloop
 endfacet
 facet normal -0.92 -0.38 0.12
  outer loop
   vertex -3.66 -0.98 42.25
   vertex -3.03 -1.75 44.5
   vertex -3.38 -0.91 44.5
  endloop
 endfacet
 facet normal -0.79 -0.6 0.12
  outer loop
   vertex -3.28 -1.89 42.25
   vertex -2.68 -2.68 42.25
   vertex -2.48 -2.48 44.5
  endloop
 endfacet
 facet normal -0.79 -0.6 0.12
  outer loop
   vertex -3.28 -1.89 42.25
   vertex -2.48 -2.48 44.5
   vertex -3.03 -1.75 44.5
  endloop
 endfacet
 facet normal -0.6 -0.79 0.12
  outer loop
   vertex -2.68 -2.68 42.25
   vertex -1.89 -3.28 42.25
   vertex -1.75 -3.03 44.5
  endloop
 endfacet
 facet normal -0.6 -0.79 0.12
  outer loop
   vertex -2.68 -2.68 42.25
   vertex -1.75 -3.03 44.5
   vertex -2.48 -2.48 44.5
  endloop
 endfacet
 facet normal -0.38 -0.92 0.12
  outer loop
   vertex -1.89 -3.28 42.25
   vertex -0.98 -3.66 42.25
   vertex -0.91 -3.38 44.5
  endloop
 endfacet
 facet normal -0.38 -0.92 0.12
  outer loop
   vertex -1.89 -3.28 42.25
   vertex -0.91 -3.38 44.5
   vertex -1.75 -3.03 44.5
  endloop
 endfacet
 facet normal -0.13 -0.98 0.12
  outer loop
   vertex -0.98 -3.66 42.25
   vertex 0 -3.79 42.25
   vertex 0 -3.5 44.5
  endloop
 endfacet
 facet normal -0.13 -0.98 0.12
  outer loop
   vertex -0.98 -3.66 42.25
   vertex 0 -3.5 44.5
   vertex -0.91 -3.38 44.5
  endloop
 endfacet
 facet normal 0.13 -0.98 0.12
  outer loop
   vertex 0 -3.79 42.25
   vertex 0.98 -3.66 42.25
   vertex 0.91 -3.38 44.5
  endloop
 endfacet
 facet normal 0.13 -0.98 0.12
  outer loop
   vertex 0 -3.79 42.25
   vertex 0.91 -3.38 44.5
   vertex 0 -3.5 44.5
  endloop
 endfacet
 facet normal 0.38 -0.92 0.12
  outer loop
   vertex 0.98 -3.66 42.25
   vertex 1.89 -3.28 42.25
   vertex 1.75 -3.03 44.5
  endloop
 endfacet
 facet normal 0.38 -0.92 0.12
  outer loop
   vertex 0.98 -3.66 42.25
   vertex 1.75 -3.03 44.5
   vertex 0.91 -3.38 44.5
  endloop
 endfacet
 facet normal 0.6 -0.79 0.12
  outer loop
   vertex 1.89 -3.28 42.25
   vertex 2.68 -2.68 42.25
   vertex 2.48 -2.48 44.5
  endloop
 endfacet
 facet normal 0.6 -0.79 0.12
  outer loop
   vertex 1.89 -3.28 42.25
   vertex 2.48 -2.48 44.5
   vertex 1.75 -3.03 44.5
  endloop
 endfacet
 facet normal 0.79 -0.6 0.12
  outer loop
   vertex 2.68 -2.68 42.25
   vertex 3.28 -1.89 42.25
   vertex 3.03 -1.75 44.5
  endloop
 endfacet
 facet normal 0.79 -0.6 0.12
  outer loop
   vertex 2.68 -2.68 42.25
   vertex 3.03 -1.75 44.5
   vertex 2.48 -2.48 44.5
  endloop
 endfacet
 facet normal 0.92 -0.38 0.12
  outer loop
   vertex 3.28 -1.89 42.25
   vertex 3.66 -0.98 42.25
   vertex 3.38 -0.91 44.5
  endloop
 endfacet
 facet normal 0.92 -0.38 0.12
  outer loop
   vertex 3.28 -1.89 42.25
   vertex 3.38 -0.91 44.5
   vertex 3.03 -1.75 44.5
  endloop
 endfacet
 facet normal 0.98 -0.13 0.12
  outer loop
   vertex 3.66 -0.98 42.25
   vertex 3.79 0 42.25
   vertex 3.5 0 44.5
  endloop
 endfacet
 facet normal 0.98 -0.13 0.12
  outer loop
   vertex 3.66 -0.98 42.25
   vertex 3.5 0 44.5
   vertex 3.38 -0.91 44.5
  endloop
 endfacet
 facet normal 0.98 0.13 0.16
  outer loop
   vertex 3.5 0 44.5
   vertex 3.38 0.91 44.5
   vertex 3.04 0.81 46.75
  endloop
 endfacet
 facet normal 0.98 0.13 0.16
  outer loop
   vertex 3.5 0 44.5
   vertex 3.04 0.81 46.75
   vertex 3.15 0 46.75
  endloop
 endfacet
 facet normal 0.91 0.38 0.16
  outer loop
   vertex 3.38 0.91 44.5
   vertex 3.03 1.75 44.5
   vertex 2.72 1.57 46.75
  endloop
 endfacet
 facet normal 0.91 0.38 0.16
  outer loop
   vertex 3.38 0.91 44.5
   vertex 2.72 1.57 46.75
   vertex 3.04 0.81 46.75
  endloop
 endfacet
 facet normal 0.78 0.6 0.16
  outer loop
   vertex 3.03 1.75 44.5
   vertex 2.48 2.48 44.5
   vertex 2.22 2.22 46.75
  endloop
 endfacet
 facet normal 0.78 0.6 0.16
  outer loop
   vertex 3.03 1.75 44.5
   vertex 2.22 2.22 46.75
   vertex 2.72 1.57 46.75
  endloop
 endfacet
 facet normal 0.6 0.78 0.16
  outer loop
   vertex 2.48 2.48 44.5
   vertex 1.75 3.03 44.5
   vertex 1.57 2.72 46.75
  endloop
 endfacet
 facet normal 0.6 0.78 0.16
  outer loop
   vertex 2.48 2.48 44.5
   vertex 1.57 2.72 46.75
   vertex 2.22 2.22 46.75
  endloop
 endfacet
 facet normal 0.38 0.91 0.16
  outer loop
   vertex 1.75 3.03 44.5
   vertex 0.91 3.38 44.5
   vertex 0.81 3.04 46.75
  endloop
 endfacet
 facet normal 0.38 0.91 0.16
  outer loop
   vertex 1.75 3.03 44.5
   vertex 0.81 3.04 46.75
   vertex 1.57 2.72 46.75
  endloop
 endfacet
 facet normal 0.13 0.98 0.16
  outer loop
   vertex 0.91 3.38 44.5
   vertex 0 3.5 44.5
   vertex 0 3.15 46.75
  endloop
 endfacet
 facet normal 0.13 0.98 0.16
  outer loop
   vertex 0.91 3.38 44.5
   vertex 0 3.15 46.75
   vertex 0.81 3.04 46.75
  endloop
 endfacet
 facet normal -0.13 0.98 0.16
  outer loop
   vertex 0 3.5 44.5
   vertex -0.91 3.38 44.5
   vertex -0.81 3.04 46.75
  endloop
 endfacet
 facet normal -0.13 0.98 0.16
  outer loop
   vertex 0 3.5 44.5
   vertex -0.81 3.04 46.75
   vertex 0 3.15 46.75
  endloop
 endfacet
 facet normal -0.38 0.91 0.16
  outer loop
   vertex -0.91 3.38 44.5
   vertex -1.75 3.03 44.5
   vertex -1.57 2.72 46.75
  endloop
 endfacet
 facet normal -0.38 0.91 0.16
  outer loop
   vertex -0.91 3.38 44.5
   vertex -1.57 2.72 46.75
   vertex -0.81 3.04 46.75
  endloop
 endfacet
 facet normal -0.6 0.78 0.16
  outer loop
   vertex -1.75 3.03 44.5
   vertex -2.48 2.48 44.5
   vertex -2.22 2.22 46.75
  endloop
 endfacet
 facet normal -0.6 0.78 0.16
  outer loop
   vertex -1.75 3.03 44.5
   vertex -2.22 2.22 46.75
   vertex -1.57 2.72 46.75
  endloop
 endfacet
 facet normal -0.78 0.6 0.16
  outer loop
   vertex -2.48 2.48 44.5
   vertex -3.03 1.75 44.5
   vertex -2.72 1.57 46.75
  endloop
 endfacet
 facet normal -0.78 0.6 0.16
  outer loop
   vertex -2.48 2.48 44.5
   vertex -2.72 1.57 46.75
   vertex -2.22 2.22 46.75
  endloop
 endfacet
 facet normal -0.91 0.38 0.16
  outer loop
   vertex -3.03 1.75 44.5
   vertex -3.38 0.91 44.5
   vertex -3.04 0.81 46.75
  endloop
 endfacet
 facet normal -0.91 0.38 0.16
  outer loop
   vertex -3.03 1.75 44.5
   vertex -3.04 0.81 46.75
   vertex -2.72 1.57 46.75
  endloop
 endfacet
 facet normal -0.98 0.13 0.16
  outer loop
   vertex -3.38 0.91 44.5
   vertex -3.5 0 44.5
   vertex -3.15 0 46.75
  endloop
 endfacet
 facet normal -0.98 0.13 0.16
  outer loop
   vertex -3.38 0.91 44.5
   vertex -3.15 0 46.75
   vertex -3.04 0.81 46.75
  endloop
 endfacet
 facet normal -0.98 -0.13 0.16
  outer loop
   vertex -3.5 0 44.5
   vertex -3.38 -0.91 44.5
   vertex -3.04 -0.81 46.75
  endloop
 endfacet
 facet normal -0.98 -0.13 0.16
  outer loop
   vertex -3.5 0 44.5
   vertex -3.04 -0.81 46.75
   vertex -3.15 0 46.75
  endloop
 endfacet
 facet normal -0.91 -0.38 0.16
  outer loop
   vertex -3.38 -0.91 44.5
   vertex -3.03 -1.75 44.5
   vertex -2.72 -1.57 46.75
  endloop
 endfacet
 facet normal -0.91 -0.38 0.16
  outer loop
   vertex -3.38 -0.91 44.5
   vertex -2.72 -1.57 46.75
   vertex -3.04 -0.81 46.75
  endloop
 endfacet
 facet normal -0.78 -0.6 0.16
  outer loop
   vertex -3.03 -1.75 44.5
   vertex -2.48 -2.48 44.5
   vertex -2.22 -2.22 46.75
  endloop
 endfacet
 facet normal -0.78 -0.6 0.16
  outer loop
   vertex -3.03 -1.75 44.5
   vertex -2.22 -2.22 46.75
   vertex -2.72 -1.57 46.75
  endloop
 endfacet
 facet normal -0.6 -0.78 0.16
  outer loop
   vertex -2.48 -2.48 44.5
   vertex -1.75 -3.03 44.5
   vertex -1.57 -2.72 46.75
  endloop
 endfacet
 facet normal -0.6 -0.78 0.16
  outer loop
   vertex -2.48 -2.48 44.5
   vertex -1.57 -2.72 46.75
   vertex -2.22 -2.22 46.75
  endloop
 endfacet
 facet normal -0.38 -0.91 0.16
  outer loop
   vertex -1.75 -3.03 44.5
   vertex -0.91 -3.38 44.5
   vertex -0.81 -3.04 46.75
  endloop
 endfacet
 facet normal -0.38 -0.91 0.16
  outer loop
   vertex -1.75 -3.03 44.5
   vertex -0.81 -3.04 46.75
   vertex -1.57 -2.72 46.75
  endloop
 endfacet
 facet normal -0.13 -0.98 0.16
  outer loop
   vertex -0.91 -3.38 44.5
   vertex 0 -3.5 44.5
   vertex 0 -3.15 46.75
  endloop
 endfacet
 facet normal -0.13 -0.98 0.16
  outer loop
   vertex -0.91 -3.38 44.5
   vertex 0 -3.15 46.75
   vertex -0.81 -3.04 46.75
  endloop
 endfacet
 facet normal 0.13 -0.98 0.16
  outer loop
   vertex 0 -3.5 44.5
   vertex 0.91 -3.38 44.5
   vertex 0.81 -3.04 46.75
  endloop
 endfacet
 facet normal 0.13 -0.98 0.16
  outer loop
   vertex 0 -3.5 44.5
   vertex 0.81 -3.04 46.75
   vertex 0 -3.15 46.75
  endloop
 endfacet
 facet normal 0.38 -0.91 0.16
  outer loop
   vertex 0.91 -3.38 44.5
   vertex 1.75 -3.03 44.5
   vertex 1.57 -2.72 46.75
  endloop
 endfacet
 facet normal 0.38 -0.91 0.16
  outer loop
   vertex 0.91 -3.38 44.5
   vertex 1.57 -2.72 46.75
   vertex 0.81 -3.04 46.75
  endloop
 endfacet
 facet normal 0.6 -0.78 0.16
  outer loop
   vertex 1.75 -3.03 44.5
   vertex 2.48 -2.48 44.5
   vertex 2.22 -2.22 46.75
  endloop
 endfacet
 facet normal 0.6 -0.78 0.16
  outer loop
   vertex 1.75 -3.03 44.5
   vertex 2.22 -2.22 46.75
   vertex 1.57 -2.72 46.75
  endloop
 endfacet
 facet normal 0.78 -0.6 0.16
  outer loop
   vertex 2.48 -2.48 44.5
   vertex 3.03 -1.75 44.5
   vertex 2.72 -1.57 46.75
  endloop
 endfacet
 facet normal 0.78 -0.6 0.16
  outer loop
   vertex 2.48 -2.48 44.5
   vertex 2.72 -1.57 46.75
   vertex 2.22 -2.22 46.75
  endloop
 endfacet
 facet normal 0.91 -0.38 0.16
  outer loop
   vertex 3.03 -1.75 44.5
   vertex 3.38 -0.91 44.5
   vertex 3.04 -0.81 46.75
  endloop
 endfacet
 facet normal 0.91 -0.38 0.16
  outer loop
   vertex 3.03 -1.75 44.5
   vertex 3.04 -0.81 46.75
   vertex 2.72 -1.57 46.75
  endloop
 endfacet
 facet normal 0.98 -0.13 0.16
  outer loop
   vertex 3.38 -0.91 44.5
   vertex 3.5 0 44.5
   vertex 3.15 0 46.75
  endloop
 endfacet
 facet normal 0.98 -0.13 0.16
  outer loop
   vertex 3.38 -0.91 44.5
   vertex 3.15 0 46.75
   vertex 3.04 -0.81 46.75
  endloop
 endfacet
 facet normal 0.97 0.13 0.19
  outer loop
   vertex 3.15 0 46.75
   vertex 3.04 0.81 46.75
   vertex 2.63 0.7 49
  endloop
 endfacet
 facet normal 0.97 0.13 0.19
  outer loop
   vertex 3.15 0 46.75
   vertex 2.63 0.7 49
   vertex 2.72 0 49
  endloop
 endfacet
 facet normal 0.91 0.38 0.19
  outer loop
   vertex 3.04 0.81 46.75
   vertex 2.72 1.57 46.75
   vertex 2.35 1.36 49
  endloop
 endfacet
 facet normal 0.91 0.38 0.19
  outer loop
   vertex 3.04 0.81 46.75
   vertex 2.35 1.36 49
   vertex 2.63 0.7 49
  endloop
 endfacet
 facet normal 0.78 0.6 0.19
  outer loop
   vertex 2.72 1.57 46.75
   vertex 2.22 2.22 46.75
   vertex 1.92 1.92 49
  endloop
 endfacet
 facet normal 0.78 0.6 0.19
  outer loop
   vertex 2.72 1.57 46.75
   vertex 1.92 1.92 49
   vertex 2.35 1.36 49
  endloop
 endfacet
 facet normal 0.6 0.78 0.19
  outer loop
   vertex 2.22 2.22 46.75
   vertex 1.57 2.72 46.75
   vertex 1.36 2.35 49
  endloop
 endfacet
 facet normal 0.6 0.78 0.19
  outer loop
   vertex 2.22 2.22 46.75
   vertex 1.36 2.35 49
   vertex 1.92 1.92 49
  endloop
 endfacet
 facet normal 0.38 0.91 0.19
  outer loop
   vertex 1.57 2.72 46.75
   vertex 0.81 3.04 46.75
   vertex 0.7 2.63 49
  endloop
 endfacet
 facet normal 0.38 0.91 0.19
  outer loop
   vertex 1.57 2.72 46.75
   vertex 0.7 2.63 49
   vertex 1.36 2.35 49
  endloop
 endfacet
 facet normal 0.13 0.97 0.19
  outer loop
   vertex 0.81 3.04 46.75
   vertex 0 3.15 46.75
   vertex 0 2.72 49
  endloop
 endfacet
 facet normal 0.13 0.97 0.19
  outer loop
   vertex 0.81 3.04 46.75
   vertex 0 2.72 49
   vertex 0.7 2.63 49
  endloop
 endfacet
 facet normal -0.13 0.97 0.19
  outer loop
   vertex 0 3.15 46.75
   vertex -0.81 3.04 46.75
   vertex -0.7 2.63 49
  endloop
 endfacet
 facet normal -0.13 0.97 0.19
  outer loop
   vertex 0 3.15 46.75
   vertex -0.7 2.63 49
   vertex 0 2.72 49
  endloop
 endfacet
 facet normal -0.38 0.91 0.19
  outer loop
   vertex -0.81 3.04 46.75
   vertex -1.57 2.72 46.75
   vertex -1.36 2.35 49
  endloop
 endfacet
 facet normal -0.38 0.91 0.19
  outer loop
   vertex -0.81 3.04 46.75
   vertex -1.36 2.35 49
   vertex -0.7 2.63 49
  endloop
 endfacet
 facet normal -0.6 0.78 0.19
  outer loop
   vertex -1.57 2.72 46.75
   vertex -2.22 2.22 46.75
   vertex -1.92 1.92 49
  endloop
 endfacet
 facet normal -0.6 0.78 0.19
  outer loop
   vertex -1.57 2.72 46.75
   vertex -1.92 1.92 49
   vertex -1.36 2.35 49
  endloop
 endfacet
 facet normal -0.78 0.6 0.19
  outer loop
   vertex -2.22 2.22 46.75
   vertex -2.72 1.57 46.75
   vertex -2.35 1.36 49
  endloop
 endfacet
 facet normal -0.78 0.6 0.19
  outer loop
   vertex -2.22 2.22 46.75
   vertex -2.35 1.36 49
   vertex -1.92 1.92 49
  endloop
 endfacet
 facet normal -0.91 0.38 0.19
  outer loop
   vertex -2.72 1.57 46.75
   vertex -3.04 0.81 46.75
   vertex -2.63 0.7 49
  endloop
 endfacet
 facet normal -0.91 0.38 0.19
  outer loop
   vertex -2.72 1.57 46.75
   vertex -2.63 0.7 49
   vertex -2.35 1.36 49
  endloop
 endfacet
 facet normal -0.97 0.13 0.19
  outer loop
   vertex -3.04 0.81 46.75
   vertex -3.15 0 46.75
   vertex -2.72 0 49
  endloop
 endfacet
 facet normal -0.97 0.13 0.19
  outer loop
   vertex -3.04 0.81 46.75
   vertex -2.72 0 49
   vertex -2.63 0.7 49
  endloop
 endfacet
 facet normal -0.97 -0.13 0.19
  outer loop
   vertex -3.15 0 46.75
   vertex -3.04 -0.81 46.75
   vertex -2.63 -0.7 49
  endloop
 endfacet
 facet normal -0.97 -0.13 0.19
  outer loop
   vertex -3.15 0 46.75
   vertex -2.63 -0.7 49
   vertex -2.72 0 49
  endloop
 endfacet
 facet normal -0.91 -0.38 0.19
  outer loop
   vertex -3.04 -0.81 46.75
   vertex -2.72 -1.57 46.75
   vertex -2.35 -1.36 49
  endloop
 endfacet
 facet normal -0.91 -0.38 0.19
  outer loop
   vertex -3.04 -0.81 46.75
   vertex -2.35 -1.36 49
   vertex -2.63 -0.7 49
  endloop
 endfacet
 facet normal -0.78 -0.6 0.19
  outer loop
   vertex -2.72 -1.57 46.75
   vertex -2.22 -2.22 46.75
   vertex -1.92 -1.92 49
  endloop
 endfacet
 facet normal -0.78 -0.6 0.19
  outer loop
   vertex -2.72 -1.57 46.75
   vertex -1.92 -1.92 49
   vertex -2.35 -1.36 49
  endloop
 endfacet
 facet normal -0.6 -0.78 0.19
  outer loop
   vertex -2.22 -2.22 46.75
   vertex -1.57 -2.72 46.75
   vertex -1.36 -2.35 49
  endloop
 endfacet
 facet normal -0.6 -0.78 0.19
  outer loop
   vertex -2.22 -2.22 46.75
   vertex -1.36 -2.35 49
   vertex -1.92 -1.92 49
  endloop
 endfacet
 facet normal -0.38 -0.91 0.19
  outer loop
   vertex -1.57 -2.72 46.75
   vertex -0.81 -3.04 46.75
   vertex -0.7 -2.63 49
  endloop
 endfacet
 facet normal -0.38 -0.91 0.19
  outer loop
   vertex -1.57 -2.72 46.75
   vertex -0.7 -2.63 49
   vertex -1.36 -2.35 49
  endloop
 endfacet
 facet normal -0.13 -0.97 0.19
  outer loop
   vertex -0.81 -3.04 46.75
   vertex 0 -3.15 46.75
   vertex 0 -2.72 49
  endloop
 endfacet
 facet normal -0.13 -0.97 0.19
  outer loop
   vertex -0.81 -3.04 46.75
   vertex 0 -2.72 49
   vertex -0.7 -2.63 49
  endloop
 endfacet
 facet normal 0.13 -0.97 0.19
  outer loop
   vertex 0 -3.15 46.75
   vertex 0.81 -3.04 46.75
   vertex 0.7 -2.63 49
  endloop
 endfacet
 facet normal 0.13 -0.97 0.19
  outer loop
   vertex 0 -3.15 46.75
   vertex 0.7 -2.63 49
   vertex 0 -2.72 49
  endloop
 endfacet
 facet normal 0.38 -0.91 0.19
  outer loop
   vertex 0.81 -3.04 46.75
   vertex 1.57 -2.72 46.75
   vertex 1.36 -2.35 49
  endloop
 endfacet
 facet normal 0.38 -0.91 0.19
  outer loop
   vertex 0.81 -3.04 46.75
   vertex 1.36 -2.35 49
   vertex 0.7 -2.63 49
  endloop
 endfacet
 facet normal 0.6 -0.78 0.19
  outer loop
   vertex 1.57 -2.72 46.75
   vertex 2.22 -2.22 46.75
   vertex 1.92 -1.92 49
  endloop
 endfacet
 facet normal 0.6 -0.78 0.19
  outer loop
   vertex 1.57 -2.72 46.75
   vertex 1.92 -1.92 49
   vertex 1.36 -2.35 49
  endloop
 endfacet
 facet normal 0.78 -0.6 0.19
  outer loop
   vertex 2.22 -2.22 46.75
   vertex 2.72 -1.57 46.75
   vertex 2.35 -1.36 49
  endloop
 endfacet
 facet normal 0.78 -0.6 0.19
  outer loop
   vertex 2.22 -2.22 46.75
   vertex 2.35 -1.36 49
   vertex 1.92 -1.92 49
  endloop
 endfacet
 facet normal 0.91 -0.38 0.19
  outer loop
   vertex 2.72 -1.57 46.75
   vertex 3.04 -0.81 46.75
   vertex 2.63 -0.7 49
  endloop
 endfacet
 facet normal 0.91 -0.38 0.19
  outer loop
   vertex 2.72 -1.57 46.75
   vertex 2.63 -0.7 49
   vertex 2.35 -1.36 49
  endloop
 endfacet
 facet normal 0.97 -0.13 0.19
  outer loop
   vertex 3.04 -0.81 46.75
   vertex 3.15 0 46.75
   vertex 2.72 0 49
  endloop
 endfacet
 facet normal 0.97 -0.13 0.19
  outer loop
   vertex 3.04 -0.81 46.75
   vertex 2.72 0 49
   vertex 2.63 -0.7 49
  endloop
 endfacet
 facet normal 0.97 0.13 0.22
  outer loop
   vertex 2.72 0 49
   vertex 2.63 0.7 49
   vertex 2.14 0.57 51.25
  endloop
 endfacet
 facet normal 0.97 0.13 0.22
  outer loop
   vertex 2.72 0 49
   vertex 2.14 0.57 51.25
   vertex 2.22 0 51.25
  endloop
 endfacet
 facet normal 0.9 0.37 0.22
  outer loop
   vertex 2.63 0.7 49
   vertex 2.35 1.36 49
   vertex 1.92 1.11 51.25
  endloop
 endfacet
 facet normal 0.9 0.37 0.22
  outer loop
   vertex 2.63 0.7 49
   vertex 1.92 1.11 51.25
   vertex 2.14 0.57 51.25
  endloop
 endfacet
 facet normal 0.77 0.59 0.22
  outer loop
   vertex 2.35 1.36 49
   vertex 1.92 1.92 49
   vertex 1.57 1.57 51.25
  endloop
 endfacet
 facet normal 0.77 0.59 0.22
  outer loop
   vertex 2.35 1.36 49
   vertex 1.57 1.57 51.25
   vertex 1.92 1.11 51.25
  endloop
 endfacet
 facet normal 0.59 0.77 0.22
  outer loop
   vertex 1.92 1.92 49
   vertex 1.36 2.35 49
   vertex 1.11 1.92 51.25
  endloop
 endfacet
 facet normal 0.59 0.77 0.22
  outer loop
   vertex 1.92 1.92 49
   vertex 1.11 1.92 51.25
   vertex 1.57 1.57 51.25
  endloop
 endfacet
 facet normal 0.37 0.9 0.22
  outer loop
   vertex 1.36 2.35 49
   vertex 0.7 2.63 49
   vertex 0.57 2.14 51.25
  endloop
 endfacet
 facet normal 0.37 0.9 0.22
  outer loop
   vertex 1.36 2.35 49
   vertex 0.57 2.14 51.25
   vertex 1.11 1.92 51.25
  endloop
 endfacet
 facet normal 0.13 0.97 0.22
  outer loop
   vertex 0.7 2.63 49
   vertex 0 2.72 49
   vertex 0 2.22 51.25
  endloop
 endfacet
 facet normal 0.13 0.97 0.22
  outer loop
   vertex 0.7 2.63 49
   vertex 0 2.22 51.25
   vertex 0.57 2.14 51.25
  endloop
 endfacet
 facet normal -0.13 0.97 0.22
  outer loop
   vertex 0 2.72 49
   vertex -0.7 2.63 49
   vertex -0.57 2.14 51.25
  endloop
 endfacet
 facet normal -0.13 0.97 0.22
  outer loop
   vertex 0 2.72 49
   vertex -0.57 2.14 51.25
   vertex 0 2.22 51.25
  endloop
 endfacet
 facet normal -0.37 0.9 0.22
  outer loop
   vertex -0.7 2.63 49
   vertex -1.36 2.35 49
   vertex -1.11 1.92 51.25
  endloop
 endfacet
 facet normal -0.37 0.9 0.22
  outer loop
   vertex -0.7 2.63 49
   vertex -1.11 1.92 51.25
   vertex -0.57 2.14 51.25
  endloop
 endfacet
 facet normal -0.59 0.77 0.22
  outer loop
   vertex -1.36 2.35 49
   vertex -1.92 1.92 49
   vertex -1.57 1.57 51.25
  endloop
 endfacet
 facet normal -0.59 0.77 0.22
  outer loop
   vertex -1.36 2.35 49
   vertex -1.57 1.57 51.25
   vertex -1.11 1.92 51.25
  endloop
 endfacet
 facet normal -0.77 0.59 0.22
  outer loop
   vertex -1.92 1.92 49
   vertex -2.35 1.36 49
   vertex -1.92 1.11 51.25
  endloop
 endfacet
 facet normal -0.77 0.59 0.22
  outer loop
   vertex -1.92 1.92 49
   vertex -1.92 1.11 51.25
   vertex -1.57 1.57 51.25
  endloop
 endfacet
 facet normal -0.9 0.37 0.22
  outer loop
   vertex -2.35 1.36 49
   vertex -2.63 0.7 49
   vertex -2.14 0.57 51.25
  endloop
 endfacet
 facet normal -0.9 0.37 0.22
  outer loop
   vertex -2.35 1.36 49
   vertex -2.14 0.57 51.25
   vertex -1.92 1.11 51.25
  endloop
 endfacet
 facet normal -0.97 0.13 0.22
  outer loop
   vertex -2.63 0.7 49
   vertex -2.72 0 49
   vertex -2.22 0 51.25
  endloop
 endfacet
 facet normal -0.97 0.13 0.22
  outer loop
   vertex -2.63 0.7 49
   vertex -2.22 0 51.25
   vertex -2.14 0.57 51.25
  endloop
 endfacet
 facet normal -0.97 -0.13 0.22
  outer loop
   vertex -2.72 0 49
   vertex -2.63 -0.7 49
   vertex -2.14 -0.57 51.25
  endloop
 endfacet
 facet normal -0.97 -0.13 0.22
  outer loop
   vertex -2.72 0 49
   vertex -2.14 -0.57 51.25
   vertex -2.22 0 51.25
  endloop
 endfacet
 facet normal -0.9 -0.37 0.22
  outer loop
   vertex -2.63 -0.7 49
   vertex -2.35 -1.36 49
   vertex -1.92 -1.11 51.25
  endloop
 endfacet
 facet normal -0.9 -0.37 0.22
  outer loop
   vertex -2.63 -0.7 49
   vertex -1.92 -1.11 51.25
   vertex -2.14 -0.57 51.25
  endloop
 endfacet
 facet normal -0.77 -0.59 0.22
  outer loop
   vertex -2.35 -1.36 49
   vertex -1.92 -1.92 49
   vertex -1.57 -1.57 51.25
  endloop
 endfacet
 facet normal -0.77 -0.59 0.22
  outer loop
   vertex -2.35 -1.36 49
   vertex -1.57 -1.57 51.25
   vertex -1.92 -1.11 51.25
  endloop
 endfacet
 facet normal -0.59 -0.77 0.22
  outer loop
   vertex -1.92 -1.92 49
   vertex -1.36 -2.35 49
   vertex -1.11 -1.92 51.25
  endloop
 endfacet
 facet normal -0.59 -0.77 0.22
  outer loop
   vertex -1.92 -1.92 49
   vertex -1.11 -1.92 51.25
   vertex -1.57 -1.57 51.25
  endloop
 endfacet
 facet normal -0.37 -0.9 0.22
  outer loop
   vertex -1.36 -2.35 49
   vertex -0.7 -2.63 49
   vertex -0.57 -2.14 51.25
  endloop
 endfacet
 facet normal -0.37 -0.9 0.22
  outer loop
   vertex -1.36 -2.35 49
   vertex -0.57 -2.14 51.25
   vertex -1.11 -1.92 51.25
  endloop
 endfacet
 facet normal -0.13 -0.97 0.22
  outer loop
   vertex -0.7 -2.63 49
   vertex 0 -2.72 49
   vertex 0 -2.22 51.25
  endloop
 endfacet
 facet normal -0.13 -0.97 0.22
  outer loop
   vertex -0.7 -2.63 49
   vertex 0 -2.22 51.25
   vertex -0.57 -2.14 51.25
  endloop
 endfacet
 facet normal 0.13 -0.97 0.22
  outer loop
   vertex 0 -2.72 49
   vertex 0.7 -2.63 49
   vertex 0.57 -2.14 51.25
  endloop
 endfacet
 facet normal 0.13 -0.97 0.22
  outer loop
   vertex 0 -2.72 49
   vertex 0.57 -2.14 51.25
   vertex 0 -2.22 51.25
  endloop
 endfacet
 facet normal 0.37 -0.9 0.22
  outer loop
   vertex 0.7 -2.63 49
   vertex 1.36 -2.35 49
   vertex 1.11 -1.92 51.25
  endloop
 endfacet
 facet normal 0.37 -0.9 0.22
  outer loop
   vertex 0.7 -2.63 49
   vertex 1.11 -1.92 51.25
   vertex 0.57 -2.14 51.25
  endloop
 endfacet
 facet normal 0.59 -0.77 0.22
  outer loop
   vertex 1.36 -2.35 49
   vertex 1.92 -1.92 49
   vertex 1.57 -1.57 51.25
  endloop
 endfacet
 facet normal 0.59 -0.77 0.22
  outer loop
   vertex 1.36 -2.35 49
   vertex 1.57 -1.57 51.25
   vertex 1.11 -1.92 51.25
  endloop
 endfacet
 facet normal 0.77 -0.59 0.22
  outer loop
   vertex 1.92 -1.92 49
   vertex 2.35 -1.36 49
   vertex 1.92 -1.11 51.25
  endloop
 endfacet
 facet normal 0.77 -0.59 0.22
  outer loop
   vertex 1.92 -1.92 49
   vertex 1.92 -1.11 51.25
   vertex 1.57 -1.57 51.25
  endloop
 endfacet
 facet normal 0.9 -0.37 0.22
  outer loop
   vertex 2.35 -1.36 49
   vertex 2.63 -0.7 49
   vertex 2.14 -0.57 51.25
  endloop
 endfacet
 facet normal 0.9 -0.37 0.22
  outer loop
   vertex 2.35 -1.36 49
   vertex 2.14 -0.57 51.25
   vertex 1.92 -1.11 51.25
  endloop
 endfacet
 facet normal 0.97 -0.13 0.22
  outer loop
   vertex 2.63 -0.7 49
   vertex 2.72 0 49
   vertex 2.22 0 51.25
  endloop
 endfacet
 facet normal 0.97 -0.13 0.22
  outer loop
   vertex 2.63 -0.7 49
   vertex 2.22 0 51.25
   vertex 2.14 -0.57 51.25
  endloop
 endfacet
 facet normal 0.96 0.13 0.25
  outer loop
   vertex 2.22 0 51.25
   vertex 2.14 0.57 51.25
   vertex 1.57 0.42 53.5
  endloop
 endfacet
 facet normal 0.96 0.13 0.25
  outer loop
   vertex 2.22 0 51.25
   vertex 1.57 0.42 53.5
   vertex 1.63 0 53.5
  endloop
 endfacet
 facet normal 0.89 0.37 0.25
  outer loop
   vertex 2.14 0.57 51.25
   vertex 1.92 1.11 51.25
   vertex 1.41 0.81 53.5
  endloop
 endfacet
 facet normal 0.89 0.37 0.25
  outer loop
   vertex 2.14 0.57 51.25
   vertex 1.41 0.81 53.5
   vertex 1.57 0.42 53.5
  endloop
 endfacet
 facet normal 0.77 0.59 0.25
  outer loop
   vertex 1.92 1.11 51.25
   vertex 1.57 1.57 51.25
   vertex 1.15 1.15 53.5
  endloop
 endfacet
 facet normal 0.77 0.59 0.25
  outer loop
   vertex 1.92 1.11 51.25
   vertex 1.15 1.15 53.5
   vertex 1.41 0.81 53.5
  endloop
 endfacet
 facet normal 0.59 0.77 0.25
  outer loop
   vertex 1.57 1.57 51.25
   vertex 1.11 1.92 51.25
   vertex 0.81 1.41 53.5
  endloop
 endfacet
 facet normal 0.59 0.77 0.25
  outer loop
   vertex 1.57 1.57 51.25
   vertex 0.81 1.41 53.5
   vertex 1.15 1.15 53.5
  endloop
 endfacet
 facet normal 0.37 0.89 0.25
  outer loop
   vertex 1.11 1.92 51.25
   vertex 0.57 2.14 51.25
   vertex 0.42 1.57 53.5
  endloop
 endfacet
 facet normal 0.37 0.89 0.25
  outer loop
   vertex 1.11 1.92 51.25
   vertex 0.42 1.57 53.5
   vertex 0.81 1.41 53.5
  endloop
 endfacet
 facet normal 0.13 0.96 0.25
  outer loop
   vertex 0.57 2.14 51.25
   vertex 0 2.22 51.25
   vertex 0 1.63 53.5
  endloop
 endfacet
 facet normal 0.13 0.96 0.25
  outer loop
   vertex 0.57 2.14 51.25
   vertex 0 1.63 53.5
   vertex 0.42 1.57 53.5
  endloop
 endfacet
 facet normal -0.13 0.96 0.25
  outer loop
   vertex 0 2.22 51.25
   vertex -0.57 2.14 51.25
   vertex -0.42 1.57 53.5
  endloop
 endfacet
 facet normal -0.13 0.96 0.25
  outer loop
   vertex 0 2.22 51.25
   vertex -0.42 1.57 53.5
   vertex 0 1.63 53.5
  endloop
 endfacet
 facet normal -0.37 0.89 0.25
  outer loop
   vertex -0.57 2.14 51.25
   vertex -1.11 1.92 51.25
   vertex -0.81 1.41 53.5
  endloop
 endfacet
 facet normal -0.37 0.89 0.25
  outer loop
   vertex -0.57 2.14 51.25
   vertex -0.81 1.41 53.5
   vertex -0.42 1.57 53.5
  endloop
 endfacet
 facet normal -0.59 0.77 0.25
  outer loop
   vertex -1.11 1.92 51.25
   vertex -1.57 1.57 51.25
   vertex -1.15 1.15 53.5
  endloop
 endfacet
 facet normal -0.59 0.77 0.25
  outer loop
   vertex -1.11 1.92 51.25
   vertex -1.15 1.15 53.5
   vertex -0.81 1.41 53.5
  endloop
 endfacet
 facet normal -0.77 0.59 0.25
  outer loop
   vertex -1.57 1.57 51.25
   vertex -1.92 1.11 51.25
   vertex -1.41 0.81 53.5
  endloop
 endfacet
 facet normal -0.77 0.59 0.25
  outer loop
   vertex -1.57 1.57 51.25
   vertex -1.41 0.81 53.5
   vertex -1.15 1.15 53.5
  endloop
 endfacet
 facet normal -0.89 0.37 0.25
  outer loop
   vertex -1.92 1.11 51.25
   vertex -2.14 0.57 51.25
   vertex -1.57 0.42 53.5
  endloop
 endfacet
 facet normal -0.89 0.37 0.25
  outer loop
   vertex -1.92 1.11 51.25
   vertex -1.57 0.42 53.5
   vertex -1.41 0.81 53.5
  endloop
 endfacet
 facet normal -0.96 0.13 0.25
  outer loop
   vertex -2.14 0.57 51.25
   vertex -2.22 0 51.25
   vertex -1.63 0 53.5
  endloop
 endfacet
 facet normal -0.96 0.13 0.25
  outer loop
   vertex -2.14 0.57 51.25
   vertex -1.63 0 53.5
   vertex -1.57 0.42 53.5
  endloop
 endfacet
 facet normal -0.96 -0.13 0.25
  outer loop
   vertex -2.22 0 51.25
   vertex -2.14 -0.57 51.25
   vertex -1.57 -0.42 53.5
  endloop
 endfacet
 facet normal -0.96 -0.13 0.25
  outer loop
   vertex -2.22 0 51.25
   vertex -1.57 -0.42 53.5
   vertex -1.63 0 53.5
  endloop
 endfacet
 facet normal -0.89 -0.37 0.25
  outer loop
   vertex -2.14 -0.57 51.25
   vertex -1.92 -1.11 51.25
   vertex -1.41 -0.81 53.5
  endloop
 endfacet
 facet normal -0.89 -0.37 0.25
  outer loop
   vertex -2.14 -0.57 51.25
   vertex -1.41 -0.81 53.5
   vertex -1.57 -0.42 53.5
  endloop
 endfacet
 facet normal -0.77 -0.59 0.25
  outer loop
   vertex -1.92 -1.11 51.25
   vertex -1.57 -1.57 51.25
   vertex -1.15 -1.15 53.5
  endloop
 endfacet
 facet normal -0.77 -0.59 0.25
  outer loop
   vertex -1.92 -1.11 51.25
   vertex -1.15 -1.15 53.5
   vertex -1.41 -0.81 53.5
  endloop
 endfacet
 facet normal -0.59 -0.77 0.25
  outer loop
   vertex -1.57 -1.57 51.25
   vertex -1.11 -1.92 51.25
   vertex -0.81 -1.41 53.5
  endloop
 endfacet
 facet normal -0.59 -0.77 0.25
  outer loop
   vertex -1.57 -1.57 51.25
   vertex -0.81 -1.41 53.5
   vertex -1.15 -1.15 53.5
  endloop
 endfacet
 facet normal -0.37 -0.89 0.25
  outer loop
   vertex -1.11 -1.92 51.25
   vertex -0.57 -2.14 51.25
   vertex -0.42 -1.57 53.5
  endloop
 endfacet
 facet normal -0.37 -0.89 0.25
  outer loop
   vertex -1.11 -1.92 51.25
   vertex -0.42 -1.57 53.5
   vertex -0.81 -1.41 53.5
  endloop
 endfacet
 facet normal -0.13 -0.96 0.25
  outer loop
   vertex -0.57 -2.14 51.25
   vertex 0 -2.22 51.25
   vertex 0 -1.63 53.5
  endloop
 endfacet
 facet normal -0.13 -0.96 0.25
  outer loop
   vertex -0.57 -2.14 51.25
   vertex 0 -1.63 53.5
   vertex -0.42 -1.57 53.5
  endloop
 endfacet
 facet normal 0.13 -0.96 0.25
  outer loop
   vertex 0 -2.22 51.25
   vertex 0.57 -2.14 51.25
   vertex 0.42 -1.57 53.5
  endloop
 endfacet
 facet normal 0.13 -0.96 0.25
  outer loop
   vertex 0 -2.22 51.25
   vertex 0.42 -1.57 53.5
   vertex 0 -1.63 53.5
  endloop
 endfacet
 facet normal 0.37 -0.89 0.25
  outer loop
   vertex 0.57 -2.14 51.25
   vertex 1.11 -1.92 51.25
   vertex 0.81 -1.41 53.5
  endloop
 endfacet
 facet normal 0.37 -0.89 0.25
  outer loop
   vertex 0.57 -2.14 51.25
   vertex 0.81 -1.41 53.5
   vertex 0.42 -1.57 53.5
  endloop
 endfacet
 facet normal 0.59 -0.77 0.25
  outer loop
   vertex 1.11 -1.92 51.25
   vertex 1.57 -1.57 51.25
   vertex 1.15 -1.15 53.5
  endloop
 endfacet
 facet normal 0.59 -0.77 0.25
  outer loop
   vertex 1.11 -1.92 51.25
   vertex 1.15 -1.15 53.5
   vertex 0.81 -1.41 53.5
  endloop
 endfacet
 facet normal 0.77 -0.59 0.25
  outer loop
   vertex 1.57 -1.57 51.25
   vertex 1.92 -1.11 51.25
   vertex 1.41 -0.81 53.5
  endloop
 endfacet
 facet normal 0.77 -0.59 0.25
  outer loop
   vertex 1.57 -1.57 51.25
   vertex 1.41 -0.81 53.5
   vertex 1.15 -1.15 53.5
  endloop
 endfacet
 facet normal 0.89 -0.37 0.25
  outer loop
   vertex 1.92 -1.11 51.25
   vertex 2.14 -0.57 51.25
   vertex 1.57 -0.42 53.5
  endloop
 endfacet
 facet normal 0.89 -0.37 0.25
  outer loop
   vertex 1.92 -1.11 51.25
   vertex 1.57 -0.42 53.5
   vertex 1.41 -0.81 53.5
  endloop
 endfacet
 facet normal 0.96 -0.13 0.25
  outer loop
   vertex 2.14 -0.57 51.25
   vertex 2.22 0 51.25
   vertex 1.63 0 53.5
  endloop
 endfacet
 facet normal 0.96 -0.13 0.25
  outer loop
   vertex 2.14 -0.57 51.25
   vertex 1.63 0 53.5
   vertex 1.57 -0.42 53.5
  endloop
 endfacet
 facet normal 0.95 0.12 0.29
  outer loop
   vertex 1.63 0 53.5
   vertex 1.57 0.42 53.5
   vertex 0.9 0.24 55.75
  endloop
 endfacet
 facet normal 0.95 0.12 0.29
  outer loop
   vertex 1.63 0 53.5
   vertex 0.9 0.24 55.75
   vertex 0.94 0 55.75
  endloop
 endfacet
 facet normal 0.88 0.37 0.29
  outer loop
   vertex 1.57 0.42 53.5
   vertex 1.41 0.81 53.5
   vertex 0.81 0.47 55.75
  endloop
 endfacet
 facet normal 0.88 0.37 0.29
  outer loop
   vertex 1.57 0.42 53.5
   vertex 0.81 0.47 55.75
   vertex 0.9 0.24 55.75
  endloop
 endfacet
 facet normal 0.76 0.58 0.29
  outer loop
   vertex 1.41 0.81 53.5
   vertex 1.15 1.15 53.5
   vertex 0.66 0.66 55.75
  endloop
 endfacet
 facet normal 0.76 0.58 0.29
  outer loop
   vertex 1.41 0.81 53.5
   vertex 0.66 0.66 55.75
   vertex 0.81 0.47 55.75
  endloop
 endfacet
 facet normal 0.58 0.76 0.29
  outer loop
   vertex 1.15 1.15 53.5
   vertex 0.81 1.41 53.5
   vertex 0.47 0.81 55.75
  endloop
 endfacet
 facet normal 0.58 0.76 0.29
  outer loop
   vertex 1.15 1.15 53.5
   vertex 0.47 0.81 55.75
   vertex 0.66 0.66 55.75
  endloop
 endfacet
 facet normal 0.37 0.88 0.29
  outer loop
   vertex 0.81 1.41 53.5
   vertex 0.42 1.57 53.5
   vertex 0.24 0.9 55.75
  endloop
 endfacet
 facet normal 0.37 0.88 0.29
  outer loop
   vertex 0.81 1.41 53.5
   vertex 0.24 0.9 55.75
   vertex 0.47 0.81 55.75
  endloop
 endfacet
 facet normal 0.12 0.95 0.29
  outer loop
   vertex 0.42 1.57 53.5
   vertex 0 1.63 53.5
   vertex 0 0.94 55.75
  endloop
 endfacet
 facet normal 0.12 0.95 0.29
  outer loop
   vertex 0.42 1.57 53.5
   vertex 0 0.94 55.75
   vertex 0.24 0.9 55.75
  endloop
 endfacet
 facet normal -0.12 0.95 0.29
  outer loop
   vertex 0 1.63 53.5
   vertex -0.42 1.57 53.5
   vertex -0.24 0.9 55.75
  endloop
 endfacet
 facet normal -0.12 0.95 0.29
  outer loop
   vertex 0 1.63 53.5
   vertex -0.24 0.9 55.75
   vertex 0 0.94 55.75
  endloop
 endfacet
 facet normal -0.37 0.88 0.29
  outer loop
   vertex -0.42 1.57 53.5
   vertex -0.81 1.41 53.5
   vertex -0.47 0.81 55.75
  endloop
 endfacet
 facet normal -0.37 0.88 0.29
  outer loop
   vertex -0.42 1.57 53.5
   vertex -0.47 0.81 55.75
   vertex -0.24 0.9 55.75
  endloop
 endfacet
 facet normal -0.58 0.76 0.29
  outer loop
   vertex -0.81 1.41 53.5
   vertex -1.15 1.15 53.5
   vertex -0.66 0.66 55.75
  endloop
 endfacet
 facet normal -0.58 0.76 0.29
  outer loop
   vertex -0.81 1.41 53.5
   vertex -0.66 0.66 55.75
   vertex -0.47 0.81 55.75
  endloop
 endfacet
 facet normal -0.76 0.58 0.29
  outer loop
   vertex -1.15 1.15 53.5
   vertex -1.41 0.81 53.5
   vertex -0.81 0.47 55.75
  endloop
 endfacet
 facet normal -0.76 0.58 0.29
  outer loop
   vertex -1.15 1.15 53.5
   vertex -0.81 0.47 55.75
   vertex -0.66 0.66 55.75
  endloop
 endfacet
 facet normal -0.88 0.37 0.29
  outer loop
   vertex -1.41 0.81 53.5
   vertex -1.57 0.42 53.5
   vertex -0.9 0.24 55.75
  endloop
 endfacet
 facet normal -0.88 0.37 0.29
  outer loop
   vertex -1.41 0.81 53.5
   vertex -0.9 0.24 55.75
   vertex -0.81 0.47 55.75
  endloop
 endfacet
 facet normal -0.95 0.12 0.29
  outer loop
   vertex -1.57 0.42 53.5
   vertex -1.63 0 53.5
   vertex -0.94 0 55.75
  endloop
 endfacet
 facet normal -0.95 0.12 0.29
  outer loop
   vertex -1.57 0.42 53.5
   vertex -0.94 0 55.75
   vertex -0.9 0.24 55.75
  endloop
 endfacet
 facet normal -0.95 -0.12 0.29
  outer loop
   vertex -1.63 0 53.5
   vertex -1.57 -0.42 53.5
   vertex -0.9 -0.24 55.75
  endloop
 endfacet
 facet normal -0.95 -0.12 0.29
  outer loop
   vertex -1.63 0 53.5
   vertex -0.9 -0.24 55.75
   vertex -0.94 0 55.75
  endloop
 endfacet
 facet normal -0.88 -0.37 0.29
  outer loop
   vertex -1.57 -0.42 53.5
   vertex -1.41 -0.81 53.5
   vertex -0.81 -0.47 55.75
  endloop
 endfacet
 facet normal -0.88 -0.37 0.29
  outer loop
   vertex -1.57 -0.42 53.5
   vertex -0.81 -0.47 55.75
   vertex -0.9 -0.24 55.75
  endloop
 endfacet
 facet normal -0.76 -0.58 0.29
  outer loop
   vertex -1.41 -0.81 53.5
   vertex -1.15 -1.15 53.5
   vertex -0.66 -0.66 55.75
  endloop
 endfacet
 facet normal -0.76 -0.58 0.29
  outer loop
   vertex -1.41 -0.81 53.5
   vertex -0.66 -0.66 55.75
   vertex -0.81 -0.47 55.75
  endloop
 endfacet
 facet normal -0.58 -0.76 0.29
  outer loop
   vertex -1.15 -1.15 53.5
   vertex -0.81 -1.41 53.5
   vertex -0.47 -0.81 55.75
  endloop
 endfacet
 facet normal -0.58 -0.76 0.29
  outer loop
   vertex -1.15 -1.15 53.5
   vertex -0.47 -0.81 55.75
   vertex -0.66 -0.66 55.75
  endloop
 endfacet
 facet normal -0.37 -0.88 0.29
  outer loop
   vertex -0.81 -1.41 53.5
   vertex -0.42 -1.57 53.5
   vertex -0.24 -0.9 55.75
  endloop
 endfacet
 facet normal -0.37 -0.88 0.29
  outer loop
   vertex -0.81 -1.41 53.5
   vertex -0.24 -0.9 55.75
   vertex -0.47 -0.81 55.75
  endloop
 endfacet
 facet normal -0.12 -0.95 0.29
  outer loop
   vertex -0.42 -1.57 53.5
   vertex 0 -1.63 53.5
   vertex 0 -0.94 55.75
  endloop
 endfacet
 facet normal -0.12 -0.95 0.29
  outer loop
   vertex -0.42 -1.57 53.5
   vertex 0 -0.94 55.75
   vertex -0.24 -0.9 55.75
  endloop
 endfacet
 facet normal 0.12 -0.95 0.29
  outer loop
   vertex 0 -1.63 53.5
   vertex 0.42 -1.57 53.5
   vertex 0.24 -0.9 55.75
  endloop
 endfacet
 facet normal 0.12 -0.95 0.29
  outer loop
   vertex 0 -1.63 53.5
   vertex 0.24 -0.9 55.75
   vertex 0 -0.94 55.75
  endloop
 endfacet
 facet normal 0.37 -0.88 0.29
  outer loop
   vertex 0.42 -1.57 53.5
   vertex 0.81 -1.41 53.5
   vertex 0.47 -0.81 55.75
  endloop
 endfacet
 facet normal 0.37 -0.88 0.29
  outer loop
   vertex 0.42 -1.57 53.5
   vertex 0.47 -0.81 55.75
   vertex 0.24 -0.9 55.75
  endloop
 endfacet
 facet normal 0.58 -0.76 0.29
  outer loop
   vertex 0.81 -1.41 53.5
   vertex 1.15 -1.15 53.5
   vertex 0.66 -0.66 55.75
  endloop
 endfacet
 facet normal 0.58 -0.76 0.29
  outer loop
   vertex 0.81 -1.41 53.5
   vertex 0.66 -0.66 55.75
   vertex 0.47 -0.81 55.75
  endloop
 endfacet
 facet normal 0.76 -0.58 0.29
  outer loop
   vertex 1.15 -1.15 53.5
   vertex 1.41 -0.81 53.5
   vertex 0.81 -0.47 55.75
  endloop
 endfacet
 facet normal 0.76 -0.58 0.29
  outer loop
   vertex 1.15 -1.15 53.5
   vertex 0.81 -0.47 55.75
   vertex 0.66 -0.66 55.75
  endloop
 endfacet
 facet normal 0.88 -0.37 0.29
  outer loop
   vertex 1.41 -0.81 53.5
   vertex 1.57 -0.42 53.5
   vertex 0.9 -0.24 55.75
  endloop
 endfacet
 facet normal 0.88 -0.37 0.29
  outer loop
   vertex 1.41 -0.81 53.5
   vertex 0.9 -0.24 55.75
   vertex 0.81 -0.47 55.75
  endloop
 endfacet
 facet normal 0.95 -0.12 0.29
  outer loop
   vertex 1.57 -0.42 53.5
   vertex 1.63 0 53.5
   vertex 0.94 0 55.75
  endloop
 endfacet
 facet normal 0.95 -0.12 0.29
  outer loop
   vertex 1.57 -0.42 53.5
   vertex 0.94 0 55.75
   vertex 0.9 -0.24 55.75
  endloop
 endfacet
 facet normal 0.92 0.12 0.38
  outer loop
   vertex 0 0 58
   vertex 0.94 0 55.75
   vertex 0.9 0.24 55.75
  endloop
 endfacet
 facet normal 0.85 0.35 0.38
  outer loop
   vertex 0 0 58
   vertex 0.9 0.24 55.75
   vertex 0.81 0.47 55.75
  endloop
 endfacet
 facet normal 0.73 0.56 0.38
  outer loop
   vertex 0 0 58
   vertex 0.81 0.47 55.75
   vertex 0.66 0.66 55.75
  endloop
 endfacet
 facet normal 0.56 0.73 0.38
  outer loop
   vertex 0 0 58
   vertex 0.66 0.66 55.75
   vertex 0.47 0.81 55.75
  endloop
 endfacet
 facet normal 0.35 0.85 0.38
  outer loop
   vertex 0 0 58
   vertex 0.47 0.81 55.75
   vertex 0.24 0.9 55.75
  endloop
 endfacet
 facet normal 0.12 0.92 0.38
  outer loop
   vertex 0 0 58
   vertex 0.24 0.9 55.75
   vertex 0 0.94 55.75
  endloop
 endfacet
 facet normal -0.12 0.92 0.38
  outer loop
   vertex 0 0 58
   vertex 0 0.94 55.75
   vertex -0.24 0.9 55.75
  endloop
 endfacet
 facet normal -0.35 0.85 0.38
  outer loop
   vertex 0 0 58
   vertex -0.24 0.9 55.75
   vertex -0.47 0.81 55.75
  endloop
 endfacet
 facet normal -0.56 0.73 0.38
  outer loop
   vertex 0 0 58
   vertex -0.47 0.81 55.75
   vertex -0.66 0.66 55.75
  endloop
 endfacet
 facet normal -0.73 0.56 0.38
  outer loop
   vertex 0 0 58
   vertex -0.66 0.66 55.75
   vertex -0.81 0.47 55.75
  endloop
 endfacet
 facet normal -0.85 0.35 0.38
  outer loop
   vertex 0 0 58
   vertex -0.81 0.47 55.75
   vertex -0.9 0.24 55.75
  endloop
 endfacet
 facet normal -0.92 0.12 0.38
  outer loop
   vertex 0 0 58
   vertex -0.9 0.24 55.75
   vertex -0.94 0 55.75
  endloop
 endfacet
 facet normal -0.92 -0.12 0.38
  outer loop
   vertex 0 0 58
   vertex -0.94 0 55.75
   vertex -0.9 -0.24 55.75
  endloop
 endfacet
 facet normal -0.85 -0.35 0.38
  outer loop
   vertex 0 0 58
   vertex -0.9 -0.24 55.75
   vertex -0.81 -0.47 55.75
  endloop
 endfacet
 facet normal -0.73 -0.56 0.38
  outer loop
   vertex 0 0 58
   vertex -0.81 -0.47 55.75
   vertex -0.66 -0.66 55.75
  endloop
 endfacet
 facet normal -0.56 -0.73 0.38
  outer loop
   vertex 0 0 58
   vertex -0.66 -0.66 55.75
   vertex -0.47 -0.81 55.75
  endloop
 endfacet
 facet normal -0.35 -0.85 0.38
  outer loop
   vertex 0 0 58
   vertex -0.47 -0.81 55.75
   vertex -0.24 -0.9 55.75
  endloop
 endfacet
 facet normal -0.12 -0.92 0.38
  outer loop
   vertex 0 0 58
   vertex -0.24 -0.9 55.75
   vertex 0 -0.94 55.75
  endloop
 endfacet
 facet normal 0.12 -0.92 0.38
  outer loop
   vertex 0 0 58
   vertex 0 -0.94 55.75
   vertex 0.24 -0.9 55.75
  endloop
 endfacet
 facet normal 0.35 -0.85 0.38
  outer loop
   vertex 0 0 58
   vertex 0.24 -0.9 55.75
   vertex 0.47 -0.81 55.75
  endloop
 endfacet
 facet normal 0.56 -0.73 0.38
  outer loop
   vertex 0 0 58
   vertex 0.47 -0.81 55.75
   vertex 0.66 -0.66 55.75
  endloop
 endfacet
 facet normal 0.73 -0.56 0.38
  outer loop
   vertex 0 0 58
   vertex 0.66 -0.66 55.75
   vertex 0.81 -0.47 55.75
  endloop
 endfacet
 facet normal 0.85 -0.35 0.38
  outer loop
   vertex 0 0 58
   vertex 0.81 -0.47 55.75
   vertex 0.9 -0.24 55.75
  endloop
 endfacet
 facet normal 0.92 -0.12 0.38
  outer loop
   vertex 0 0 58
   vertex 0.9 -0.24 55.75
   vertex 0.94 0 55.75
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex 2.51 3.01 6
   vertex 7.53 8.03 9
   vertex 7.53 8.03 1
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex 2.51 3.01 6
   vertex 2.51 3.01 20
   vertex 7.53 8.03 9
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex 3.01 2.51 6
   vertex 8.03 7.53 1
   vertex 8.03 7.53 9
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex 3.01 2.51 6
   vertex 8.03 7.53 9
   vertex 3.01 2.51 20
  endloop
 endfacet
 facet normal -0.41 -0.41 -0.82
  outer loop
   vertex 2.51 3.01 6
   vertex 8.03 7.53 1
   vertex 3.01 2.51 6
  endloop
 endfacet
 facet normal -0.41 -0.41 -0.82
  outer loop
   vertex 2.51 3.01 6
   vertex 7.53 8.03 1
   vertex 8.03 7.53 1
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex 7.53 8.03 1
   vertex 8.03 7.53 9
   vertex 8.03 7.53 1
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex 7.53 8.03 1
   vertex 7.53 8.03 9
   vertex 8.03 7.53 9
  endloop
 endfacet
 facet normal 0.59 0.59 0.54
  outer loop
   vertex 7.53 8.03 9
   vertex 3.01 2.51 20
   vertex 8.03 7.53 9
  endloop
 endfacet
 facet normal 0.59 0.59 0.54
  outer loop
   vertex 7.53 8.03 9
   vertex 2.51 3.01 20
   vertex 3.01 2.51 20
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex 2.51 3.01 20
   vertex 3.01 2.51 6
   vertex 3.01 2.51 20
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex 2.51 3.01 20
   vertex 2.51 3.01 6
   vertex 3.01 2.51 6
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex -3.01 2.51 6
   vertex -8.03 7.53 9
   vertex -8.03 7.53 1
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex -3.01 2.51 6
   vertex -3.01 2.51 20
   vertex -8.03 7.53 9
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex -2.51 3.01 6
   vertex -7.53 8.03 1
   vertex -7.53 8.03 9
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex -2.51 3.01 6
   vertex -7.53 8.03 9
   vertex -2.51 3.01 20
  endloop
 endfacet
 facet normal 0.41 -0.41 -0.82
  outer loop
   vertex -3.01 2.51 6
   vertex -7.53 8.03 1
   vertex -2.51 3.01 6
  endloop
 endfacet
 facet normal 0.41 -0.41 -0.82
  outer loop
   vertex -3.01 2.51 6
   vertex -8.03 7.53 1
   vertex -7.53 8.03 1
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex -8.03 7.53 1
   vertex -7.53 8.03 9
   vertex -7.53 8.03 1
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex -8.03 7.53 1
   vertex -8.03 7.53 9
   vertex -7.53 8.03 9
  endloop
 endfacet
 facet normal -0.59 0.59 0.54
  outer loop
   vertex -8.03 7.53 9
   vertex -2.51 3.01 20
   vertex -7.53 8.03 9
  endloop
 endfacet
 facet normal -0.59 0.59 0.54
  outer loop
   vertex -8.03 7.53 9
   vertex -3.01 2.51 20
   vertex -2.51 3.01 20
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex -3.01 2.51 20
   vertex -2.51 3.01 6
   vertex -2.51 3.01 20
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex -3.01 2.51 20
   vertex -3.01 2.51 6
   vertex -2.51 3.01 6
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex -2.51 -3.01 6
   vertex -7.53 -8.03 9
   vertex -7.53 -8.03 1
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex -2.51 -3.01 6
   vertex -2.51 -3.01 20
   vertex -7.53 -8.03 9
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex -3.01 -2.51 6
   vertex -8.03 -7.53 1
   vertex -8.03 -7.53 9
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex -3.01 -2.51 6
   vertex -8.03 -7.53 9
   vertex -3.01 -2.51 20
  endloop
 endfacet
 facet normal 0.41 0.41 -0.82
  outer loop
   vertex -2.51 -3.01 6
   vertex -8.03 -7.53 1
   vertex -3.01 -2.51 6
  endloop
 endfacet
 facet normal 0.41 0.41 -0.82
  outer loop
   vertex -2.51 -3.01 6
   vertex -7.53 -8.03 1
   vertex -8.03 -7.53 1
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex -7.53 -8.03 1
   vertex -8.03 -7.53 9
   vertex -8.03 -7.53 1
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex -7.53 -8.03 1
   vertex -7.53 -8.03 9
   vertex -8.03 -7.53 9
  endloop
 endfacet
 facet normal -0.59 -0.59 0.54
  outer loop
   vertex -7.53 -8.03 9
   vertex -3.01 -2.51 20
   vertex -8.03 -7.53 9
  endloop
 endfacet
 facet normal -0.59 -0.59 0.54
  outer loop
   vertex -7.53 -8.03 9
   vertex -2.51 -3.01 20
   vertex -3.01 -2.51 20
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex -2.51 -3.01 20
   vertex -3.01 -2.51 6
   vertex -3.01 -2.51 20
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex -2.51 -3.01 20
   vertex -2.51 -3.01 6
   vertex -3.01 -2.51 6
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex 3.01 -2.51 6
   vertex 8.03 -7.53 9
   vertex 8.03 -7.53 1
  endloop
 endfacet
 facet normal 0.71 0.71 0
  outer loop
   vertex 3.01 -2.51 6
   vertex 3.01 -2.51 20
   vertex 8.03 -7.53 9
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex 2.51 -3.01 6
   vertex 7.53 -8.03 1
   vertex 7.53 -8.03 9
  endloop
 endfacet
 facet normal -0.71 -0.71 0
  outer loop
   vertex 2.51 -3.01 6
   vertex 7.53 -8.03 9
   vertex 2.51 -3.01 20
  endloop
 endfacet
 facet normal -0.41 0.41 -0.82
  outer loop
   vertex 3.01 -2.51 6
   vertex 7.53 -8.03 1
   vertex 2.51 -3.01 6
  endloop
 endfacet
 facet normal -0.41 0.41 -0.82
  outer loop
   vertex 3.01 -2.51 6
   vertex 8.03 -7.53 1
   vertex 7.53 -8.03 1
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex 8.03 -7.53 1
   vertex 7.53 -8.03 9
   vertex 7.53 -8.03 1
  endloop
 endfacet
 facet normal 0.71 -0.71 0
  outer loop
   vertex 8.03 -7.53 1
   vertex 8.03 -7.53 9
   vertex 7.53 -8.03 9
  endloop
 endfacet
 facet normal 0.59 -0.59 0.54
  outer loop
   vertex 8.03 -7.53 9
   vertex 2.51 -3.01 20
   vertex 7.53 -8.03 9
  endloop
 endfacet
 facet normal 0.59 -0.59 0.54
  outer loop
   vertex 8.03 -7.53 9
   vertex 3.01 -2.51 20
   vertex 2.51 -3.01 20
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex 3.01 -2.51 20
   vertex 2.51 -3.01 6
   vertex 2.51 -3.01 20
  endloop
 endfacet
 facet normal -0.71 0.71 0
  outer loop
   vertex 3.01 -2.51 20
   vertex 3.01 -2.51 6
   vertex 2.51 -3.01 6
  endloop
 endfacet
endsolid confetti_rocket
```

## 10 — Footnotes and optional extensions

The mission is entirely fictional.[^mission] The equations, however, are real.[^math] Repeated citation here.[^mission] Numeric footnote.[^1]

[^mission]: No spacecraft were harmed in the making of this document.

    A second footnote paragraph with **formatting** and a [link][commonmark].

[^math]: Classical mechanics assumes a simplified two-body system.
[^1]: A numeric identifier.

The following are **nonstandard extension probes**, not required CommonMark or GFM features:

- Highlight: ==bright star==
- Superscript: x^2^; subscript: H~2~O
- CriticMarkup: {++added++} {--removed--} {~~old~>new~~} {==highlight==} {>>comment<<}
- Wiki links: [[Mission Control]] and [[Mission Control|alias]]
- Obsidian embed: ![[missing.png]]
- Citation: [@kepler1609]
- Inline footnote: ^[An inline note.]
- Custom heading ID: see [custom anchor](#custom-anchor)

### Optional custom heading {#custom-anchor}

*[RMS]: Root mean square

RMS is a useful guiding metric.

Definition term
: A definition with **bold** text.
: Another definition.

::: tip
A Pandoc-style fenced div.
:::

!!! note "Alternative admonition"
    A Python-Markdown style admonition.

## 11 — Parser stress and graceful failure

Unmatched delimiters: *open emphasis, **open bold, [open link, `open code, $open math.

Literal URL with parentheses: [example](https://example.com/a_(b)) and punctuation after https://example.com/test.

Long unbroken word: AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA

```text
This intentionally wide code line should scroll or wrap without making the entire document wider than the viewport: 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

Malformed special blocks below should show an error or readable source without breaking later sections.

```mermaid
flowchart TD
    A --> [broken syntax
```

```geojson
{"type":"FeatureCollection","features":[}
```

```topojson
{"type":"Topology","objects":{},"arcs":"not an array"}
```

```stl
solid broken
  facet normal 0 0 1
endsolid broken
```

Invalid math: $\frac{1}{$ and $\unknowncommand{x}$.

## 12 — Acceptance checklist

- [ ] All six heading levels and outline navigation work.
- [ ] Duplicate headings, Unicode anchors, and internal links behave consistently.
- [ ] Formatting, nested lists, tables, footnotes, alerts, emoji, and HTML render.
- [ ] Code highlighting and copy controls work across languages.
- [ ] KaTeX handles inline and display math without treating prices as equations.
- [ ] Mermaid diagrams remain legible in both appearances.
- [ ] Map markers, lines, polygons, panning and zooming work.
- [ ] STL model rotates and zooms; malformed STL fails gracefully.
- [ ] Missing images and unsupported syntax do not break the rest of the document.
- [ ] Narrow windows, zoom, and wide content remain usable.
- [ ] Search for CONFETTI-042, including repeated and collapsed occurrences.
- [ ] Raw source matches the original Markdown; copy preserves Unicode.
- [ ] Edit and save this file to test live reload and scroll retention.
- [ ] Switch light/dark mode and check contrast, including code and diagrams.
- [ ] Finder Quick Look and PDF export are readable; interactive widgets degrade appropriately.
- [ ] Test offline: remote images and map tiles may fail, but local content should remain readable.

---

# 🎉 MISSION COMPLETE

**If you can read this, the renderer survived.**

:rocket: :sparkles: :tada: **CONFETTI-042** :tada: :sparkles: :rocket:

[Return to typography](#01--typography) · [Visit Markfetti](https://apps.apple.com/us/app/markfetti/id6834076636?mt=12)
