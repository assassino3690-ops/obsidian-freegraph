# FreeGraph for Obsidian (iPad & Desktop)

**FreeGraph** combines an **Apple Freeform-style infinite handwriting canvas** with a **live, interactive Graph View** driven by `##` and `#` tags inside spatial text boxes — synced cleanly with Obsidian's native Graph View.

> **Built for iPad & Apple Pencil Pro** (`"isDesktopOnly": false`) — works seamlessly with iPadOS Obsidian, desktop macOS/Windows/Linux, iCloud Drive, and Obsidian Sync.

---

## ✨ Highlights

- **Apple Freeform-Style Infinite Canvas**
  - Smooth pan & pinch-zoom, dot/grid/ruled/blank paper patterns, auto light/warm/dark themes
  - Dual-layer high-DPI renderer: fast HTML5 Canvas2D with cached `Path2D` strokes + viewport culling
- **Apple Pencil Pro Tools & Customizer**
  - **Ballpoint Pen**, **Fountain Pen** (pressure taper), **Graphite Pencil** (tilt shading!), **Chisel Highlighter** (under-ink multiply/screen blending), **Stroke & Partial Precision Eraser**, **Lasso Select**, **Shapes**, **Text Boxes**, **Sticky Notes**, and **Box Connectors**
  - **True Palm Rejection** (Apple Pencil draws, fingers pan & pinch-zoom)
  - **120Hz ProMotion Coalesced Events**, **Low-Latency Predicted Strokes**, and **Apple Pencil Hover Reticle**
  - **2-finger tap = Undo**, **3-finger tap = Redo**
  - Honest iPadOS `WKWebView` fallbacks for hardware-locked Pro gestures: **Quick Radial Tool Wheel** (Squeeze equivalent) and **Nib Angle Slider** (Barrel Roll equivalent)
- **Instant Hashtag → Graph Nodes**
  - Type `## Heading` (or `##HeadingTag`) inside any text box or sticky note → **Primary Heading Node**
  - Type `#subnode` (or `#parent/child`) → **Sub-Node** linked automatically to its parent `##` heading
  - Matching `#tags` across different text boxes connect automatically with curved dashed edges!
- **One-Tap Fly Back to Handwriting**
  - Click any node in the **FreeGraph View** (Split or Graph mode) to smoothly animate the infinite canvas straight back to the hashed text box **plus its surrounding handwritten strokes** with a glowing highlight ring.
- **Native Obsidian Graph Sync**
  - Automatically generates lightweight companion Markdown notes (`FreeGraph/Index/`) with YAML frontmatter, `[[wikilinks]]`, `#tags`, and `obsidian://freegraph?...` deep links so every canvas topic appears right inside Obsidian's built-in Graph View & Backlinks!
- **Obsidian `.canvas` Export**
  - Export any board to standard JSON Canvas (`.canvas`) with one tap.

---

## 🚀 Quick Install on iPad (No Coding Needed!)

See the full beginner guide in **[PUBLISHING_AND_IPAD_INSTALL.md](PUBLISHING_AND_IPAD_INSTALL.md)**.

**Fastest way right now:**
1. Copy the `freegraph/` folder (containing `main.js`, `manifest.json`, `styles.css`) into your iPad vault's `.obsidian/plugins/` folder using the Apple **Files** app.
2. In Obsidian on iPad: **Settings → Community Plugins → Turn off Restricted Mode → Enable FreeGraph**.
3. Tap the **pen icon** in the ribbon to create your first infinite canvas board!

---

## ⌨️ Hashtag Rules

| What you type in a text box | What FreeGraph creates |
| :--- | :--- |
| `## Neural Networks` | Primary **Heading Node** (`neural-networks`) |
| `##Optimization` | Primary **Heading Node** (`optimization`) |
| `#backprop` | **Sub-Node** connected to the enclosing `##` heading |
| `#ml/transformers` | Nested **Sub-Node** (also auto-links to `## ML` if present) |
| `` `#ignored` `` | Ignored (inside code span) |
| `https://example.com#section` | Ignored (URL fragment) |

---

## 🛠 Development

```bash
npm install
npm test         # Run unit tests for parser, edges, focusRegion & JSON Canvas export
npm run build    # Type-check & build production main.js
```

## License

MIT
