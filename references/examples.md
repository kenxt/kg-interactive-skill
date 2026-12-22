# Examples

Two complete, compliant artifacts. Use them as structural templates — copy the document skeleton, the script-timing pattern, and the control/state wiring, then adapt content. In file-artifact mode (e.g. WorkBuddy), write the HTML into the `.html` file without the surrounding Markdown fence; in chat code-block fallback mode, wrap it in a single ```` ```html ```` fence.

## Example 1 — Parameter-driven animation with Interaction Controls (2D Canvas)

```html
<!DOCTYPE html>
<html lang='zh-CN'>
<head>
<meta charset='utf-8'>
<meta name='viewport' content='width=device-width, initial-scale=1'>
<title>抛体运动演示</title>
<style>
:root {
  --color-background-primary: #ffffff;
  --color-background-secondary: #f6f6f6;
  --color-text-primary: #171717;
  --color-text-secondary: #6b6b6b;
  --color-border-tertiary: #e5e5e5;
  --color-border-secondary: #d9d9d9;
  --border-radius-md: 8px;
  --border-radius-lg: 12px;
  --font-sans: system-ui, -apple-system, 'Segoe UI', 'Microsoft YaHei', sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body { background: var(--color-background-primary); color: var(--color-text-primary); font-family: var(--font-sans); font-size: 14px; line-height: 1.5; padding: 20px; }
.widget { max-width: 960px; margin: 0 auto; }
h1 { margin: 0 0 12px; font-size: 22px; font-weight: 700; }
.card { border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg); padding: 16px; }
.controls { display: grid; gap: 12px; margin-bottom: 12px; }
.row { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
.row label { min-width: 88px; font-size: 13px; color: var(--color-text-secondary); }
.row input[type='range'] { flex: 1; min-width: 140px; accent-color: #5A87B8; }
.value { font-family: var(--font-mono); font-weight: 600; min-width: 60px; text-align: right; }
button { font: inherit; font-weight: 600; padding: 8px 16px; border-radius: var(--border-radius-md); border: 0.5px solid var(--color-border-secondary); background: var(--color-background-primary); color: var(--color-text-primary); cursor: pointer; }
button.primary { background: #335E8C; border-color: #335E8C; color: #ffffff; }
button:disabled { opacity: .5; cursor: not-allowed; }
.stage { position: relative; height: 300px; }
canvas { display: block; width: 100%; height: 100%; }
.stats { display: flex; gap: 16px; flex-wrap: wrap; margin-top: 12px; font-size: 13px; color: var(--color-text-secondary); }
.stats b { font-family: var(--font-mono); color: var(--color-text-primary); }
</style>
</head>
<body>
<main class='widget'>
  <h1>抛体运动演示</h1>
  <div class='card'>
    <div class='controls'>
      <div class='row'><label for='angle'>发射角</label><input id='angle' type='range' min='10' max='80' step='1' value='45'><span class='value' id='angleVal'>45°</span></div>
      <div class='row'><label for='speed'>初速度</label><input id='speed' type='range' min='5' max='30' step='1' value='20'><span class='value' id='speedVal'>20 m/s</span></div>
      <div class='row'><label>播放速度</label><input id='rate' type='range' min='0.25' max='4' step='0.25' value='1'><span class='value' id='rateVal'>1.00×</span></div>
      <div class='row'>
        <button id='start' class='primary'>开始</button>
        <button id='pause'>暂停</button>
        <button id='reset'>重置</button>
      </div>
    </div>
    <div class='stage'><canvas id='cv'></canvas></div>
    <div class='stats'>
      <span>时间 <b id='tOut'>0.00 s</b></span>
      <span>水平位移 <b id='xOut'>0.0 m</b></span>
      <span>高度 <b id='yOut'>0.0 m</b></span>
      <span>最大高度 <b id='hOut'>0.0 m</b></span>
    </div>
  </div>
</main>
<script>
(function () {
  var g = 9.8;
  var angleEl = document.getElementById('angle');
  var speedEl = document.getElementById('speed');
  var rateEl = document.getElementById('rate');
  var angleVal = document.getElementById('angleVal');
  var speedVal = document.getElementById('speedVal');
  var rateVal = document.getElementById('rateVal');
  var startBtn = document.getElementById('start');
  var pauseBtn = document.getElementById('pause');
  var resetBtn = document.getElementById('reset');
  var tOut = document.getElementById('tOut');
  var xOut = document.getElementById('xOut');
  var yOut = document.getElementById('yOut');
  var hOut = document.getElementById('hOut');
  var canvas = document.getElementById('cv');
  var ctx = canvas.getContext('2d');
  var state = { t: 0, playing: false, rate: 1, last: 0, raf: 0 };
  var view = { w: 600, h: 300 };

  function params() {
    var rad = Number(angleEl.value) * Math.PI / 180;
    var v = Number(speedEl.value);
    return { rad: rad, v: v, vx: v * Math.cos(rad), vy: v * Math.sin(rad) };
  }
  function flightTime() {
    var p = params();
    return 2 * p.vy / g;
  }
  function sizeCanvas() {
    var dpr = Math.min(window.devicePixelRatio || 1, 2);
    view.w = canvas.clientWidth || 600;
    view.h = canvas.clientHeight || 300;
    canvas.width = Math.round(view.w * dpr);
    canvas.height = Math.round(view.h * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  function worldToPx(p, x, y, maxX, maxY) {
    var padL = 44, padR = 16, padT = 16, padB = 32;
    var sx = (view.w - padL - padR) / maxX;
    var sy = (view.h - padT - padB) / maxY;
    return { x: padL + x * sx, y: view.h - padB - y * sy };
  }
  function maxYOf(p) {
    return p.vy * p.vy / (2 * g) * 1.15 + 1;
  }
  function maxXOf(p) {
    return p.vx * flightTime() * 1.08 + 1;
  }
  function draw() {
    var p = params();
    var t = state.t;
    var maxX = maxXOf(p), maxY = maxYOf(p);
    var x = p.vx * t;
    var y = Math.max(0, p.vy * t - 0.5 * g * t * t);
    ctx.clearRect(0, 0, view.w, view.h);
    ctx.strokeStyle = '#D9D9D9';
    ctx.lineWidth = 1;
    var o = worldToPx(p, 0, 0, maxX, maxY);
    var xr = worldToPx(p, maxX, 0, maxX, maxY);
    var yt = worldToPx(p, 0, maxY, maxX, maxY);
    ctx.beginPath();
    ctx.moveTo(o.x, o.y);
    ctx.lineTo(xr.x, o.y);
    ctx.moveTo(o.x, o.y);
    ctx.lineTo(o.x, yt.y);
    ctx.stroke();
    ctx.fillStyle = '#6B6B6B';
    ctx.font = '12px system-ui, sans-serif';
    ctx.fillText('x (m)', xr.x - 36, o.y + 20);
    ctx.fillText('y (m)', o.x - 38, yt.y + 12);
    ctx.strokeStyle = '#5A87B8';
    ctx.lineWidth = 2;
    ctx.beginPath();
    var steps = 60;
    for (var i = 0; i <= steps; i++) {
      var tt = i / steps * t;
      var px = worldToPx(p, p.vx * tt, Math.max(0, p.vy * tt - 0.5 * g * tt * tt), maxX, maxY);
      if (i === 0) ctx.moveTo(px.x, px.y); else ctx.lineTo(px.x, px.y);
    }
    ctx.stroke();
    var bp = worldToPx(p, x, y, maxX, maxY);
    ctx.fillStyle = '#C46565';
    ctx.beginPath();
    ctx.arc(bp.x, bp.y, 5, 0, Math.PI * 2);
    ctx.fill();
    tOut.textContent = t.toFixed(2) + ' s';
    xOut.textContent = x.toFixed(1) + ' m';
    yOut.textContent = y.toFixed(1) + ' m';
    hOut.textContent = (p.vy * p.vy / (2 * g)).toFixed(1) + ' m';
  }
  function syncButtons() {
    startBtn.disabled = state.playing;
    pauseBtn.disabled = !state.playing;
  }
  function endLoop() {
    if (state.raf) { cancelAnimationFrame(state.raf); state.raf = 0; }
  }
  function frame(now) {
    if (!state.playing) return;
    if (!state.last) state.last = now;
    var dt = Math.min((now - state.last) / 1000, 0.05) * state.rate;
    state.last = now;
    state.t += dt;
    var total = flightTime();
    if (state.t >= total) {
      state.t = total > 0 ? total : 0;
      state.playing = false;
      state.last = 0;
      state.raf = 0;
      syncButtons();
      draw();
      return;
    }
    draw();
    state.raf = requestAnimationFrame(frame);
  }
  function start() {
    if (state.playing) return;
    if (state.t >= flightTime()) state.t = 0;
    state.playing = true;
    state.last = 0;
    syncButtons();
    state.raf = requestAnimationFrame(frame);
  }
  function pause() {
    if (!state.playing) return;
    state.playing = false;
    state.last = 0;
    endLoop();
    syncButtons();
    draw();
  }
  function reset() {
    state.playing = false;
    state.t = 0;
    state.last = 0;
    endLoop();
    syncButtons();
    draw();
  }
  function onParams() {
    angleVal.textContent = angleEl.value + '°';
    speedVal.textContent = speedEl.value + ' m/s';
    rateVal.textContent = Number(rateEl.value).toFixed(2) + '×';
    state.rate = Number(rateEl.value);
    var total = flightTime();
    if (state.t > total) state.t = total;
    draw();
  }
  startBtn.addEventListener('click', start);
  pauseBtn.addEventListener('click', pause);
  resetBtn.addEventListener('click', reset);
  angleEl.addEventListener('input', onParams);
  speedEl.addEventListener('input', onParams);
  rateEl.addEventListener('input', onParams);
  if (typeof ResizeObserver !== 'undefined') {
    new ResizeObserver(function () { sizeCanvas(); draw(); }).observe(canvas);
  } else {
    window.addEventListener('resize', function () { sizeCanvas(); draw(); });
  }
  sizeCanvas();
  onParams();
  syncButtons();
})();
</script>
</body>
</html>
```

## Example 2 — Three.js 3D scene skeleton (classic CDN script + guard)

```html
<!DOCTYPE html>
<html lang='zh-CN'>
<head>
<meta charset='utf-8'>
<meta name='viewport' content='width=device-width, initial-scale=1'>
<title>三维立方体参数演示</title>
<style>
:root { --color-background-primary: #ffffff; --color-text-primary: #171717; --color-text-secondary: #6b6b6b; --color-border-tertiary: #e5e5e5; --color-border-secondary: #d9d9d9; --border-radius-md: 8px; --border-radius-lg: 12px; --font-sans: system-ui, -apple-system, 'Segoe UI', 'Microsoft YaHei', sans-serif; --font-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body { background: var(--color-background-primary); color: var(--color-text-primary); font-family: var(--font-sans); font-size: 14px; line-height: 1.5; padding: 20px; }
.widget { max-width: 960px; margin: 0 auto; }
h1 { margin: 0 0 12px; font-size: 22px; font-weight: 700; }
.card { border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg); padding: 16px; }
.row { display: flex; align-items: center; gap: 12px; margin-bottom: 12px; }
.row label { min-width: 88px; font-size: 13px; color: var(--color-text-secondary); }
.row input[type='range'] { flex: 1; accent-color: #5A87B8; }
.value { font-family: var(--font-mono); font-weight: 600; min-width: 72px; text-align: right; }
#scene { position: relative; height: 380px; }
#scene canvas { display: block; width: 100%; height: 100%; }
</style>
</head>
<body>
<main class='widget'>
  <h1>三维立方体参数演示</h1>
  <div class='card'>
    <div class='row'><label for='edge'>棱长 a</label><input id='edge' type='range' min='1' max='5' step='0.1' value='2'><span class='value' id='edgeVal'>2.0</span></div>
    <div class='row'><span style='font-size:13px;color:var(--color-text-secondary)'>体积 <b class='value' id='volOut'>8.0</b></span><span style='font-size:13px;color:var(--color-text-secondary)'>表面积 <b class='value' id='areaOut'>24.0</b></span></div>
    <div id='scene'></div>
  </div>
</main>
<script src='https://cdn.jsdelivr.net/npm/three@0.147.0/build/three.min.js'></script>
<script>
(function () {
  var container = document.getElementById('scene');
  var edgeEl = document.getElementById('edge');
  var edgeVal = document.getElementById('edgeVal');
  var volOut = document.getElementById('volOut');
  var areaOut = document.getElementById('areaOut');
  if (typeof THREE === 'undefined') {
    container.textContent = '3D 渲染库加载失败 / Failed to load 3D renderer';
    return;
  }
  var renderer;
  try {
    renderer = new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true });
  } catch (err) {
    container.textContent = '当前环境不支持 WebGL / WebGL is not available';
    return;
  }
  var scene = new THREE.Scene();
  var camera = new THREE.PerspectiveCamera(45, 1, 0.1, 1000);
  camera.position.set(5, 4, 7);
  var controls = new THREE.OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;
  scene.add(new THREE.AmbientLight(0xffffff, 0.65));
  var dir = new THREE.DirectionalLight(0xffffff, 1.1);
  dir.position.set(6, 10, 8);
  scene.add(dir);
  var mat = new THREE.MeshStandardMaterial({ color: 0x5A87B8, roughness: 0.45, metalness: 0.1 });
  var cube = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), mat);
  var edges = new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.BoxGeometry(1, 1, 1)), new THREE.LineBasicMaterial({ color: 0x203F63 }));
  cube.add(edges);
  scene.add(cube);
  function resize() {
    var w = container.clientWidth, h = container.clientHeight;
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    renderer.setSize(w, h, false);
    camera.aspect = w / h;
    camera.updateProjectionMatrix();
  }
  function applyEdge(a) {
    cube.scale.set(a, a, a);
    edgeVal.textContent = a.toFixed(1);
    volOut.textContent = (a * a * a).toFixed(1);
    areaOut.textContent = (6 * a * a).toFixed(1);
  }
  renderer.domElement.style.display = 'block';
  renderer.domElement.style.width = '100%';
  renderer.domElement.style.height = '100%';
  container.appendChild(renderer.domElement);
  edgeEl.addEventListener('input', function () { applyEdge(Number(edgeEl.value)); });
  if (typeof ResizeObserver !== 'undefined') new ResizeObserver(resize).observe(container);
  else window.addEventListener('resize', resize);
  resize();
  applyEdge(Number(edgeEl.value));
  (function loop() {
    controls.update();
    renderer.render(scene, camera);
    requestAnimationFrame(loop);
  })();
})();
</script>
</body>
</html>
```
