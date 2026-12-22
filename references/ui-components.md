# UI Components (interactive HTML artifacts)

## HTML structure

- Complete document: `<!DOCTYPE html>` -> `<html lang='...'>` -> `<head>` (charset, viewport, title, inline `<style>`) -> `<body>` -> inline `<script>` at the END of `<body>`.
- All CSS lives in the single `<style>` in `<head>`; scripts go only at the end of `<body>`.
- Outer wrapper: `<main class='widget'>` (or a `<div>`) with `min-height`; never rely on `height: 100vh` for the root unless it is a full-page scene.
- Full-viewport scenes (canvas / WebGL): a fixed pixel height container (e.g. `height: 420px; position: relative`) with `canvas { display: block; width: 100%; height: 100% }`, resized through a `ResizeObserver` on the container.
- Use the tokens + base stylesheet from `references/design-system.md`; form controls are pre-styled by it, so bare `<button>`, `<input>`, `<select>`, `<label>` tags are enough.
- Standard HTML quoting is fine (single or double quotes). Escape/author user-facing text with `textContent`, not string-built HTML.

## JavaScript rules

- **Vanilla ES6+ first**: implement with native DOM/Canvas wherever practical. External libraries only when native is impractical:
  - Chart.js (standard data charts): `<script src='https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js'></script>` (Chart.js v4.5.1 UMD; classic script only, place it at the end of `<body>` BEFORE your own `<script>`; never use `import` or `type='module'`) then `new Chart(canvas.getContext('2d'), config)`; guard with `if (typeof Chart === 'undefined')` and show a localized error. 
  - three.js (true 3D): see `references/three-rules.md`.
  - Never use p5.js, Babylon.js, gl-matrix, D3 for trivial shapes, or hand-written WebGL shaders.
- **CRITICAL - script timing**: the artifact may be rendered inside a sandboxed iframe where the host re-inserts scripts after the DOM is ready; `DOMContentLoaded` and `load` events may NEVER fire. Execute initialization immediately at the end of `<body>` (the DOM is already parsed) or defer with `requestAnimationFrame`. Never wait on `DOMContentLoaded`.
- **Canvas animations**: use ONE `requestAnimationFrame` loop; advance time from the rAF timestamp delta (not a fixed per-frame increment); call `ctx.clearRect(...)` every frame; Pause must stop the loop (no idle rendering).
- **Events**: buttons `addEventListener('click', ...)`; sliders/inputs `'input'`; selects `'change'`. Keep handlers idempotent so repeated clicks or drags can never break state.
- **Non-animation timers**: `setInterval` / `clearInterval` (always clear on reset). Animated demos must use the rAF loop + Interaction Controls contract below.
- **DOM**: `document.getElementById` / `querySelector`; build elements with `createElement` and assign `textContent` for user-visible text.
- **No formulas in LaTeX syntax**: write math with HTML `<sub>`/`<sup>`, CSS, Unicode symbols, or Canvas `fillText`. Do not rely on KaTeX/MathJax rendering.

## Interaction Controls (interactive demos)

Scope: artifacts whose purpose is to demonstrate a process, animation, or parameter-driven model (math / physics / algorithm / data demos). Static dashboards and purely informational components are exempt.

- **Controls follow semantics, not a fixed shape**: continuous parameters with a wide range use an `<input type='range'>` slider showing the label plus its current value (formatted to the slider's step precision); narrow ranges or precise values may combine a slider with a number input; 2-3 discrete choices use segmented buttons or a `<select>`.
- **Playback (continuous animation only)**: provide explicit Start / Pause / Reset buttons with text labels, in that order. Extra controls (step, speed) are allowed, but icon-only buttons or a single button that cycles through hidden states must NEVER replace the three named actions. Step-through demos (algorithm traces, pipelines) may use Prev / Next / Reset instead.
- **Speed (continuous animation only)**: expose speed as a visible range slider (suggest 0.25x-4x, default 1x, multiplier shown) or explicit 0.5x / 1x / 2x segments — never as a single button that cycles through hidden values.
- **State**: Start resumes from the current time; Pause freezes the current frame. Reset returns time to the start and leaves the demo paused; restoring parameters to their defaults is a separate action (Reset defaults) — do not silently discard parameter values the user tuned.
- **Disabled states**: Start unavailable while playing, Pause unavailable while paused, Reset always available. Express "unavailable" with the `disabled` attribute AND a visible style — include `button:disabled { opacity: .5; cursor: not-allowed; }` in the widget's CSS (the attribute alone is not enough, and a fixed grey background is not a disabled style). Keep handlers idempotent so a click can never break the state.
- **Frame update**: advance time from the rAF timestamp delta (not a fixed per-frame increment), clear the canvas every frame (`ctx.clearRect`).

## Canvas animation & visualization patterns

1. **Interactive animation** — Canvas driven by the Interaction Controls contract above (playback, speed, state rules).
2. **Real-time visualization** — dynamic charts with parameter controls. Use Canvas for custom graphics, or Chart.js for standard chart types; controls MUST update the chart via `chart.update()`.
3. **Mathematical visualization** — function graphs, trigonometric curves, complex plane, coordinate geometry: draw axes with ticks and labels, scale so the interesting region is visible, show live computed values near the controls, handle singularities / out-of-range inputs gracefully.
4. **3D visualization** — TRUE 3D (perspective, lighting, depth occlusion, free camera) MUST use three.js per `references/three-rules.md`: geometry demos (vectors, matrices, polyhedra, coordinate transforms), 3D data plots (scatter / bar / surface), physics or process animations.
   - Lightweight pseudo-3D may use Canvas 2D ONLY when all of these hold: a single object, no lighting, no depth occlusion, camera fixed or whole-object rotation only. Implementation: Euler-angle rotation + orthographic projection + painter's algorithm (sort faces by depth before drawing); pointer drag -> yaw/pitch, wheel -> zoom 0.5x-2x.
   - If perspective, lighting, occlusion, or a free camera is needed, you MUST use three.js. Never use p5.js, Babylon.js, gl-matrix, or hand-written WebGL shaders.
   - Math must be plain vanilla JS (determinant, norm, dot/cross product); no math library.

## Widget patterns (pick the best fit)

1. **Chart + controls** — sliders/buttons above or beside a Chart.js canvas; controls update the chart via `chart.update()`.
2. **Metric dashboard** — grid of stat cards above a chart; show units and rounded values.
3. **Calculator / simulator** — range sliders + number inputs with live result display and reset-to-defaults.
4. **Bar comparison** — horizontal bars with labels and percentages.
5. **Toggle / select view** — buttons or a `<select>` to switch between data views or modes.
6. **Interactive animation** — Canvas animation following the Interaction Controls contract.
7. **Real-time data display** — live-updating values with input controls.
8. **UI mockup / prototype** — clickable wireframe or mini-app mockup (tabs, forms, toggles) that actually responds to interaction; annotate hot areas rather than faking a screenshot.
9. **3D scene** — three.js scene with orbit controls, parameter sliders and live computed metrics (determinant, volume, orthogonality, etc.); see `references/three-rules.md`.

## Quality checks before output

- Controls have real effect; changing any input visibly updates the output.
- No console errors; guard external libraries before use.
- Live readouts use the right units and precision.
- Initial state is meaningful (e.g. animation starts paused unless the request says auto-play; a slider starts at the middle of its range).
