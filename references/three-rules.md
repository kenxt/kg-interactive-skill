# Three.js Rules (3D artifacts)

Scope: applies ONLY when the artifact includes a true 3D scene (perspective, lighting, depth occlusion, free camera) or 3D geometry / 3D data visualization. A lightweight pseudo-3D drawn with Canvas 2D (isometric projection + painter's algorithm, no lighting) must NOT follow this section.

## Runtime (CDN, classic script only)

- The skill bundles no JS runtime. Load three.js as a CLASSIC global script from the pinned URL, at the END of `<body>`, BEFORE your own `<script>`:

```html
<script src='https://cdn.jsdelivr.net/npm/three@0.147.0/build/three.min.js'></script>
```

- That file is three.js r187 packaged as an IIFE (about 750 KB) and exposes the globals `THREE` and `THREE.OrbitControls` (`new THREE.OrbitControls(camera, domElement)`).
- NEVER use `import`, `export`, `type='module'`, an importmap, or `three.module.js`: that URL sends no CORS headers, so ES modules fail to load inside a sandboxed iframe. The widget script must be a classic script.
- Host must allow external scripts; if the runtime is blocked or fails to load, `typeof THREE === 'undefined'` and your guard (below) must show a short localized error instead of throwing.
- Fallback runtime (only if the primary URL is unreachable): replace the single script tag with these two classic scripts from jsDelivr (older r147 API, same global names `THREE` and `THREE.OrbitControls`; about 630 KB):

```html
<script src='https://cdn.jsdelivr.net/npm/three@0.147.0/build/three.min.js'></script>
<script src='https://cdn.jsdelivr.net/npm/three@0.147.0/examples/js/controls/OrbitControls.js'></script>
```

Load ONE runtime source only (primary OR fallback pair), never both.
- NEVER fetch external textures / models / HDR / fonts: the sandbox may block network access. Use `THREE.CanvasTexture`, `THREE.DataTexture`, `data:` URIs or procedural geometry only.

## Mandatory setup

- **Guard**: wrap the script in an IIFE (classic scripts do not allow top-level `return`) and check first:

```js
(function () {
  var container = document.getElementById('scene');
  if (typeof THREE === 'undefined') {
    container.textContent = '3D 渲染库加载失败 / Failed to load 3D renderer';
    return;
  }
  // ... setup
})();
```

- **Renderer**: `new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true })` — without `preserveDrawingBuffer` PNG/PDF-style capture renders blank. Wrap creation in `try/catch`; if WebGL is unavailable, show a localized error in the container.
- **Container**: outermost `<div>` with a fixed pixel height (e.g. `420px`) and `position: relative`; canvas `display: block; width: 100%; height: 100%`. NEVER use `height: 100vh`.
- **Sizing**: `renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))`; `renderer.setSize(w, h, false)`; resize inside a `ResizeObserver` on the container.
- **Camera**: `new THREE.PerspectiveCamera(45, w / h, 0.1, 1000)`, positioned so the whole object fits without clipping.
- **Lights**: `AmbientLight` + one `DirectionalLight` are required for non-line materials; scene background transparent or `#ffffff` (or read a CSS variable via `getComputedStyle(document.documentElement).getPropertyValue('--color-background-primary')`).
- **Controls**: `new THREE.OrbitControls(camera, renderer.domElement)` with `enableDamping = true` and `controls.update()` every frame — never hand-roll orbit math.
- **Animation**: exactly one `requestAnimationFrame` loop; Pause stops the loop entirely (no idle rendering); Reset restores camera and parameters. Follow the Interaction Controls contract (Start / Pause / Reset + speed slider, disabled states) for demos.
- **Budget**: <= 20k triangles, no `shadowMap`, no post-processing (`EffectComposer` is NOT bundled).
- **Theme/colors**: use palette hex values from `references/color-palette.md` (e.g. DeepBlue `#5A87B8`, MossGreen `#679F67`, BrickRed `#C46565`, Mustard `#C9A256`).

## Output

- Same single ```` ```html ```` document as all artifacts: inline CSS, container `<div>`, optional `<script src>` (three.js) then your inline `<script>` at the very end of `<body>`.
- Single quotes or double quotes are both fine in HTML attributes and JS strings.
