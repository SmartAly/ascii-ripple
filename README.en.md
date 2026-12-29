> 🌐 **Language / 语言：** [🇺🇸 English](./README.en.md) · [🇨🇳 中文](./README.md)

<div align="center">

# 🌊 ASCII Ripple

### Interactive ASCII water surface · Canvas 2D

*Wave-equation simulation · character shading · mouse ripples · 26 live controls*

<br>

[![License MIT](https://img.shields.io/badge/License-MIT-blue)](./LICENSE)
[![Canvas 2D](https://img.shields.io/badge/Render-Canvas%202D-orange)](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D)
[![Live Demo](https://img.shields.io/badge/Demo-Online-brightgreen?logo=githubpages)](https://smartaly.github.io/ascii-ripple/)

**👉 [Live Demo](https://smartaly.github.io/ascii-ripple/)** — move your mouse across the water.

<br>

<img src="./docs/preview.svg" width="760" alt="ASCII Ripple preview: a rippling surface made of characters"/>

</div>

---

An interactive water surface rendered in ASCII characters. A classic wave-equation
height field drives the simulation; each cell's height and slope map to character
density and color. Mouse movement, clicks and drags stir ripples, with optional
rain drops, character scramble, dither and edge absorption.
**Single file** (`index.html`) with a 26-control tuning panel and copy-ready React
component code.

> Independent reimplementation inspired by the ASCII Ripple effect from
> React Bits Pro; not affiliated with React Bits. Original code.

## Quick start

Open `index.html` in a browser (the demo shell loads Tailwind / Google Fonts from
CDN; the simulation core is plain Canvas 2D).

## How it works

1. **Wave-equation height field**: double-buffered grid,
   `next = (left+right+up+down)/2 - prev`, with damping.
2. **Character mapping**: height + slope gradient pick the glyph and brightness;
   crest/trough colors interpolate, vignette darkens the edges.
3. **Interaction**: pointer injects disturbance by radius/strength; rain is
   random single-point injection.
4. **Edge absorption**: extra boundary damping for soft edges (toggleable).

## More from the author

- [Starry](https://app.starry.design/) — the AI design tool that turns one sentence into editable UI

## License

[MIT](./LICENSE)
