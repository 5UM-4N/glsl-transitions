# glsl-transitions

> **Zero-dependency WebGL & GLSL fragment-shader transition gallery. Test live, tweak sliders, and copy-paste straight into Three.js.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-E5A93B?style=flat)](https://5um-4n.github.io/glsl-transitions/)
[![WebGL / Three.js](https://img.shields.io/badge/WebGL-Three.js%20%2B%20GLSL-38BDF8)](https://threejs.org/)
[![Build Step: None](https://img.shields.io/badge/Build%20Step-Zero%20(Single%20HTML)-10B981)](#quickstart)

**[Launch Live Gallery →](https://5um-4n.github.io/glsl-transitions/)**

An interactive collection of **8 custom GLSL fragment-shader transitions** for images, hero wipes, and WebGL page transitions—complete with live `uProgress` and `uIntensity` controls, auto-looping, and one-click **Copy GLSL**.

---

## Included Transitions

| # | Transition | Visual Effect |
| :--- | :--- | :--- |
| 1 | **Liquid Displacement** | Sine/cosine UV ripple warp across both scenes |
| 2 | **RGB Chromatic Split** | Horizontal RGB channel separation peaking mid-transition |
| 3 | **Halftone Dissolve** | Radial dot-grid reveal across cells |
| 4 | **Radial Ripple** | Concentric shockwave distortion expanding from center |
| 5 | **Swirl Vortex** | Distance-attenuated rotational twist around the center |
| 6 | **Diagonal Curtain Wipe** | Smooth angled directional wipe with adjustable edge softness |
| 7 | **Pixelate Morph** | Dynamic mosaic quantization peaking at `uProgress = 0.5` |
| 8 | **Ember Burn** | Procedural noise burn front with a glowing orange/amber edge |

---

## Shader Uniform Contract

Every snippet uses the same 4 uniforms so you can swap transitions without changing your Three.js setup:

```glsl
uniform sampler2D uTexA;      // Outgoing texture
uniform sampler2D uTexB;      // Incoming texture
uniform float uProgress;      // 0.0 -> 1.0 transition progress
uniform float uIntensity;     // 0.05 -> 1.0 distortion / edge strength
varying vec2 vUv;
```

---

## Quickstart

No `npm install` or bundler required—open `index.html` directly via any local static server:

```bash
git clone https://github.com/5UM-4N/glsl-transitions.git
cd glsl-transitions
python3 -m http.server 8080
```

Then visit `http://localhost:8080` (or use the hosted [GitHub Pages demo](https://5um-4n.github.io/glsl-transitions/)).
