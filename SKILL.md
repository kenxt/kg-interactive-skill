---
name: kg-interactive-skill
description: Create a self-contained interactive HTML artifact — interactive UI components and control panels (buttons, forms, sliders, toggles, dropdowns, segmented controls), UI mockups/prototypes/wireframes, interactive animation demos with Start/Pause/Reset and speed controls, parameter-driven data and math visualizations (function graphs, real-time Canvas animations, calculators), and three.js 3D scenes (3D geometry, vectors, matrices, polyhedra, 3D scatter/bar/surface plots, WebGL with orbit controls). Use when the user asks for an interactive component, animation demo, simulation, calculator, interactive chart with controls, or 3D visualization. 中文：创建交互式 HTML 组件、控件面板、交互动画演示、参数可调的可视化与数学函数图像，或用 three.js 制作三维几何与 3D 场景演示。不适用于静态流程图、静态信息图或纯静态图表。
---

# Interactive Widget

Build one self-contained interactive HTML artifact that runs as-is in a sandboxed iframe or HTML preview.

## Output contract (document requirements, MUST follow)

- Produce exactly one COMPLETE standalone HTML document: `<!DOCTYPE html>`, `<html lang='...'>` matching the user's language, `<head>` with `<meta charset='utf-8'>`, `<meta name='viewport' content='width=device-width, initial-scale=1'>`, a concise `<title>`, one inline `<style>`, `<body>`, and inline `<script>` at the END of `<body>`.
- No local file references, no external stylesheet files, no build step, no bundler, no React/Vue/Tailwind/Bootstrap CDNs. Never wrap the document in Markdown code fences inside the `.html` file.
- Keep it compact: target <= 20,000 characters; one artifact per request.
- Self-contained: everything inline except libraries loaded from pinned CDNs.
- Design for a white/light surface, responsive from 360px to 1280px, no horizontal scroll, no `position: fixed`, no `<iframe>`, no decorative emoji, no code comments.

## Delivery (inspect the host's available tools, pick the first that fits)

1. **File artifact — PREFERRED whenever file tools are available (e.g. WorkBuddy, CodeBuddy, any agent host with Write / present_files / artifact tools)**
   - Write the complete HTML document to a standalone file in the current workspace directory, using a short kebab-case topic name: `<topic>.html` (e.g. `drone-flight-demo.html`). Do not include Markdown fences in the file.
   - Present it as an artifact so the user can open and preview it: if the host provides a file-presentation tool, call it with the written file path (WorkBuddy: `present_files`; writing into the workspace is also auto-detected there). Otherwise the written `.html` file is the deliverable — state its relative filename.
   - The chat reply must be concise: one short line with the artifact summary and the file name. NEVER paste the HTML source into chat in this mode unless the user explicitly asks for the code.
2. **Chat code block — FALLBACK only when no file/artifact tool exists, or the user explicitly asks for inline code**
   - Output exactly one ```` ```html ```` fenced code block containing the complete standalone HTML document.
   - One short intro line before the block is allowed; do NOT add any explanation or text after the block.

If a host has file tools but the artifact preview shows a blank page or a script/network error, report the limitation briefly alongside the file instead of silently dumping the HTML source.

## Core rules

- **Libraries last**: vanilla ES6+ JavaScript and Canvas 2D first. Use a library only when it materially simplifies the task (Chart.js for standard charts; three.js for true 3D).
- **Script timing**: the artifact may render inside a sandboxed iframe whose host re-inserts scripts after the DOM is ready — `DOMContentLoaded` / `load` may never fire. Run initialization immediately at the end of `<body>` (DOM is already parsed) or inside `requestAnimationFrame`. Never depend on external network fetches (fonts, data, images) other than the allowed libraries.
- **Formulas**: do NOT rely on host LaTeX/KaTeX rendering. Write math with HTML (`<sub>`/`<sup>`), CSS, Unicode symbols, or Canvas text.
- **Styling**: copy the tokens and base stylesheet from `references/design-system.md` into `<style>`, then layer your own rules. Colors MUST come from `references/color-palette.md` (text on a fill uses the 800 shade of the same ramp).
- **Interactive demos MUST follow the Interaction Controls contract** in `references/ui-components.md`: semantic controls (slider shows label + live value), explicit Start / Pause / Reset text buttons, visible speed slider, real disabled states, delta-time animation driven by `requestAnimationFrame`.
- **Animation**: exactly one rAF loop, advance time from the timestamp delta (not a fixed per-frame step), clear the canvas every frame, Pause stops all rendering work.
- **3D**: follow `references/three-rules.md` — classic global script from the pinned CDN URL (global `THREE` + `THREE.OrbitControls`), no ESM imports, WebGL guard with a localized error message if the runtime fails to load.

## Workflow

1. Decide the interaction model first: what parameter(s) the user tweaks and what updates live; for animations define the state machine (playing / paused / reset).
2. Read only the references you need:
   - `references/ui-components.md` — HTML/JS rules, Canvas patterns, Interaction Controls contract, Chart.js usage, widget patterns.
   - `references/three-rules.md` — 3D runtime CDN, mandatory setup, guard, fallback.
   - `references/design-system.md` — design philosophy, tokens, base stylesheet for buttons/inputs/sliders/select/cards.
   - `references/color-palette.md` — palette table + critical contrast rules.
   - `references/examples.md` — complete minimal templates (2D slider demo + 3D skeleton).
3. Compose the single HTML document per the Output contract.
4. Deliver per the Delivery rules (file artifact when file tools exist; chat code block only as fallback).
5. Self-check against the checklist below, then deliver.

## Pre-output checklist

- [ ] Delivery mode chosen correctly: file written (+ presented if a present tool exists) when file tools are available; chat reply has no HTML dump unless the user asked for code.
- [ ] Fallback mode only: single ```` ```html ```` fence; complete document; nothing after the fence.
- [ ] Complete document (DOCTYPE, html lang, head meta, title, inline style, body, scripts at the end of `<body>`); if written as a file, no Markdown fences inside it.
- [ ] No `DOMContentLoaded`/`load` dependency; init runs immediately or in `requestAnimationFrame`.
- [ ] Process/animation/parameter-model demos follow the Interaction Controls contract (Start/Pause/Reset, speed slider, disabled styling, delta-time frames).
- [ ] Colors from the palette; text on fills uses the 800 shade of the same ramp.
- [ ] Renders cleanly at 360px width; no horizontal overflow; no console errors.
- [ ] If 3D: `typeof THREE === 'undefined'` guard shows a localized error; classic script tag only; `preserveDrawingBuffer: true` on the renderer.
- [ ] Standard charts use Chart.js from the pinned CDN with a load guard and `chart.update()` on control changes.
