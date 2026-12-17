<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Glass square</title>
<style>
  :root {
    /* ---- Glass settings (the sliders below change these live) ---- */
    --size: 260px;
    --radius: 36px;
    --tint: 255, 255, 255;   /* rgb of the whitish tint */
    --tint-alpha: 0.10;
    --blur: 2px;
    --saturate: 1.4;
    --outline-width: 1.5px;
    --outline-alpha: 0.75;
    --shadow-alpha: 0.35;
  }

  * { box-sizing: border-box; margin: 0; }

  html, body { height: 100%; }

  body {
    overflow: hidden;
    font-family: "Avenir Next", "Segoe UI", system-ui, sans-serif;
    color: #fff;
    background: #0d1b2a;
  }

  /* ---------- Busy background so the glass has something to bend ---------- */
  .scene {
    position: fixed;
    inset: 0;
    background:
      radial-gradient(40vmax 40vmax at 15% 20%, #ff5d8f 0%, transparent 60%),
      radial-gradient(45vmax 45vmax at 85% 25%, #ffb703 0%, transparent 55%),
      radial-gradient(50vmax 50vmax at 70% 90%, #00b4d8 0%, transparent 60%),
      radial-gradient(40vmax 40vmax at 10% 85%, #7b2cbf 0%, transparent 60%),
      #0d1b2a;
  }
  .scene::before {            /* fine grid: makes the bending easy to see */
    content: "";
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(255,255,255,.16) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,.16) 1px, transparent 1px);
    background-size: 40px 40px;
  }
  .scene h1 {
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    font-size: clamp(64px, 16vw, 220px);
    font-weight: 800;
    letter-spacing: -0.04em;
    white-space: nowrap;
    color: rgba(255,255,255,.9);
    user-select: none;
  }

  /* ---------- The glass square ---------- */
  .glass {
    position: fixed;
    left: 50%;
    top: 50%;
    width: var(--size);
    height: var(--size);
    transform: translate(-50%, -50%);
    border-radius: var(--radius);
    cursor: grab;
    touch-action: none;

    background: rgba(var(--tint), var(--tint-alpha));

    /* Fallback for browsers without SVG backdrop filters: plain frosted glass */
    -webkit-backdrop-filter: blur(calc(var(--blur) + 6px)) saturate(var(--saturate));
    backdrop-filter: blur(calc(var(--blur) + 6px)) saturate(var(--saturate));

    box-shadow:
      0 18px 50px rgba(0,0,0,var(--shadow-alpha)),
      inset 0 0 22px rgba(255,255,255,.12);
  }
  .glass:active { cursor: grabbing; }

  /* Chromium: bend the background at the edges with the SVG filter */
  .glass.refracts {
    -webkit-backdrop-filter: url(#refract) blur(var(--blur)) saturate(var(--saturate));
    backdrop-filter: url(#refract) blur(var(--blur)) saturate(var(--saturate));
  }

  /* Outline: a bright gradient ring, strongest on opposite corners */
  .glass::after {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: inherit;
    padding: var(--outline-width);
    pointer-events: none;
    background: linear-gradient(135deg,
      rgba(255,255,255,var(--outline-alpha)) 0%,
      rgba(255,255,255,.06) 35%,
      rgba(255,255,255,.06) 65%,
      rgba(255,255,255,var(--outline-alpha)) 100%);
    -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
    -webkit-mask-composite: xor;
    mask: linear-gradient(#000 0 0) content-box exclude, linear-gradient(#000 0 0);
  }

  /* ---------- Settings panel ---------- */
  .panel {
    position: fixed;
    right: 16px;
    bottom: 16px;
    width: min(300px, calc(100vw - 32px));
    max-height: calc(100vh - 32px);
    overflow: auto;
    padding: 16px;
    border-radius: 18px;
    background: rgba(10, 16, 28, .72);
    -webkit-backdrop-filter: blur(16px);
    backdrop-filter: blur(16px);
    border: 1px solid rgba(255,255,255,.14);
    font-size: 13px;
  }
  .panel h2 { font-size: 15px; font-weight: 700; margin-bottom: 12px; }
  .row { display: grid; grid-template-columns: 1fr auto; gap: 2px 8px; margin-bottom: 10px; }
  .row label { color: rgba(255,255,255,.85); }
  .row output { color: rgba(255,255,255,.6); font-variant-numeric: tabular-nums; }
  .row input[type=range] { grid-column: 1 / -1; width: 100%; accent-color: #fff; }
  .row input[type=color] { grid-column: 1 / -1; width: 100%; height: 28px; border: 0; background: none; padding: 0; }
  .panel button {
    width: 100%;
    margin-top: 4px;
    padding: 9px;
    border: 1px solid rgba(255,255,255,.3);
    border-radius: 10px;
    background: rgba(255,255,255,.1);
    color: #fff;
    font: inherit;
    cursor: pointer;
  }
  .panel button:hover { background: rgba(255,255,255,.2); }
  .panel button:focus-visible, input:focus-visible { outline: 2px solid #fff; outline-offset: 2px; }
</style>
</head>
<body>

<div class="scene"><h1>Glass</h1></div>

<div class="glass" id="glass" aria-label="Glass square. Drag to move."></div>

<!-- SVG filter that bends whatever is behind the glass edge -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <filter id="refract" x="0" y="0" width="100%" height="100%" color-interpolation-filters="sRGB">
    <feImage id="map" x="0" y="0" width="260" height="260" preserveAspectRatio="none" result="map"/>
    <feDisplacementMap id="disp" in="SourceGraphic" in2="map" scale="60" xChannelSelector="R" yChannelSelector="B"/>
  </filter>
</svg>

<form class="panel" id="panel" onsubmit="return false">
  <h2>Glass settings</h2>

  <div class="row"><label for="size">Size</label><output></output>
    <input type="range" id="size" min="120" max="520" step="1" value="260" data-unit="px" data-var="--size"></div>

  <div class="row"><label for="radius">Corner radius</label><output></output>
    <input type="range" id="radius" min="0" max="260" step="1" value="36" data-unit="px" data-var="--radius"></div>

  <div class="row"><label for="tintColor">Tint colour</label><output></output>
    <input type="color" id="tintColor" value="#ffffff"></div>

  <div class="row"><label for="tintAlpha">Tint opacity</label><output></output>
    <input type="range" id="tintAlpha" min="0" max="0.6" step="0.01" value="0.10" data-var="--tint-alpha"></div>

  <div class="row"><label for="blur">Blur</label><output></output>
    <input type="range" id="blur" min="0" max="20" step="0.5" value="2" data-unit="px" data-var="--blur"></div>

  <div class="row"><label for="saturate">Saturation</label><output></output>
    <input type="range" id="saturate" min="0.5" max="2.5" step="0.05" value="1.4" data-var="--saturate"></div>

  <div class="row"><label for="edge">Edge width (where the background spreads)</label><output></output>
    <input type="range" id="edge" min="10" max="120" step="1" value="50"></div>

  <div class="row"><label for="refraction">Edge distortion strength</label><output></output>
    <input type="range" id="refraction" min="0" max="160" step="1" value="60"></div>

  <div class="row"><label for="ow">Outline thickness</label><output></output>
    <input type="range" id="ow" min="0" max="6" step="0.5" value="1.5" data-unit="px" data-var="--outline-width"></div>

  <div class="row"><label for="oa">Outline brightness</label><output></output>
    <input type="range" id="oa" min="0" max="1" step="0.01" value="0.75" data-var="--outline-alpha"></div>

  <div class="row"><label for="shadow">Shadow</label><output></output>
    <input type="range" id="shadow" min="0" max="0.8" step="0.01" value="0.35" data-var="--shadow-alpha"></div>

  <button type="button" id="copy">Copy CSS</button>
</form>

<script>
  const root  = document.documentElement;
  const glass = document.getElementById('glass');
  const $ = id => document.getElementById(id);

  // The edge-spreading effect uses SVG filters inside backdrop-filter, which only Chromium
  // (Chrome, Edge, Brave, Opera) supports. Other browsers get a frosted-glass fallback.
  if (window.chrome) glass.classList.add('refracts');

  // Builds the "displacement map": neutral grey in the middle, strong shifts around the edge.
  function buildMap() {
    const s    = +$('size').value;
    const r    = Math.min(+$('radius').value, s / 2);
    const edge = Math.min(+$('edge').value, s / 2 - 1);

    const svg = `
      <svg xmlns="http://www.w3.org/2000/svg" width="${s}" height="${s}" viewBox="0 0 ${s} ${s}">
        <defs>
          <linearGradient id="x" x1="100%" y1="0%" x2="0%" y2="0%">
            <stop offset="0%" stop-color="#0000"/><stop offset="100%" stop-color="red"/>
          </linearGradient>
          <linearGradient id="y" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#0000"/><stop offset="100%" stop-color="blue"/>
          </linearGradient>
        </defs>
        <rect width="${s}" height="${s}" fill="black"/>
        <rect width="${s}" height="${s}" rx="${r}" fill="url(#x)"/>
        <rect width="${s}" height="${s}" rx="${r}" fill="url(#y)" style="mix-blend-mode:difference"/>
        <rect x="${edge}" y="${edge}" width="${s - edge * 2}" height="${s - edge * 2}"
              rx="${Math.max(r - edge, 0)}" fill="hsl(0 0% 50% / 0.93)"
              style="filter:blur(${Math.max(edge * 0.45, 1)}px)"/>
      </svg>`;

    const href = 'data:image/svg+xml,' + encodeURIComponent(svg);
    const map = $('map');
    map.setAttribute('href', href);
    map.setAttributeNS('http://www.w3.org/1999/xlink', 'href', href);
    map.setAttribute('width', s);
    map.setAttribute('height', s);
    $('disp').setAttribute('scale', $('refraction').value);
  }

  function showValue(input) {
    const out = input.parentElement.querySelector('output');
    if (!out) return;
    if (input.type === 'color') { out.textContent = input.value; return; }
    out.textContent = input.value + (input.dataset.unit || '');
  }

  function hexToRgb(hex) {
    const n = parseInt(hex.slice(1), 16);
    return `${n >> 16}, ${(n >> 8) & 255}, ${n & 255}`;
  }

  document.querySelectorAll('#panel input').forEach(input => {
    const apply = () => {
      if (input.dataset.var) root.style.setProperty(input.dataset.var, input.value + (input.dataset.unit || ''));
      if (input.id === 'tintColor') root.style.setProperty('--tint', hexToRgb(input.value));
      showValue(input);
      buildMap();
    };
    input.addEventListener('input', apply);
    apply();
  });

  // Drag the glass around to see it over different parts of the background
  let drag = null;
  glass.addEventListener('pointerdown', e => {
    const box = glass.getBoundingClientRect();
    drag = { dx: e.clientX - box.left - box.width / 2, dy: e.clientY - box.top - box.height / 2 };
    glass.setPointerCapture(e.pointerId);
  });
  glass.addEventListener('pointermove', e => {
    if (!drag) return;
    glass.style.left = (e.clientX - drag.dx) + 'px';
    glass.style.top  = (e.clientY - drag.dy) + 'px';
  });
  glass.addEventListener('pointerup', () => drag = null);

  // Copy the current look as CSS
  $('copy').addEventListener('click', async () => {
    const v = n => getComputedStyle(root).getPropertyValue(n).trim();
    const css =
`.glass {
  width: ${v('--size')};
  height: ${v('--size')};
  border-radius: ${v('--radius')};
  background: rgba(${v('--tint')}, ${v('--tint-alpha')});
  backdrop-filter: blur(${v('--blur')}) saturate(${v('--saturate')});
  box-shadow: 0 18px 50px rgba(0,0,0,${v('--shadow-alpha')}),
              inset 0 0 22px rgba(255,255,255,.12);
  border: ${v('--outline-width')} solid rgba(255,255,255,${v('--outline-alpha')});
}`;
    try {
      await navigator.clipboard.writeText(css);
      $('copy').textContent = 'Copied';
    } catch (err) {
      $('copy').textContent = 'Copy failed. Select the CSS in the file instead.';
    }
    setTimeout(() => $('copy').textContent = 'Copy CSS', 1600);
  });
</script>
</body>
</html>
