# Picture Minecrafting

Turn any photo into Minecraft-style blocky pixel art — right in the browser, offline, with no upload and no dependencies.

This is a small personal project I built while learning JavaScript and the Canvas API. Open it, drop in a picture, and watch it get re-tiled into coloured blocks.

- **Live demo:** https://qazwsx-kk-sudo.github.io/picture-minecrafting/
- **Portfolio:** https://qazwsx-kk-sudo.github.io/

## The problem

Pixelation tools online usually mean uploading a private photo to someone else's server, waiting, and downloading the result. I wanted something that (1) never leaves my machine, (2) lets me feel the block size change while I drag a slider, and (3) actually looks hand-made out of blocks rather than just blurred.

## What it does

- **Load an image** by clicking, dragging and dropping, or pasting with `Ctrl`/`Cmd` + `V`.
- **Block size** from 2 px to 256 px, adjustable with a slider or a number box; the preview updates live.
- **Two colour-picking modes:** average colour per block (smooth, photo-like) or the top-left pixel of each block (hard-edged, closer to nearest-neighbour pixel art).
- **Live stats:** original size, logical resolution (`ceil(w/block) × ceil(h/block)`) and total block count.
- **Download** the result as PNG.
- **Responsive and keyboard reachable**; the whole UI is bilingual (Chinese / English).

Everything is client-side. The image never leaves the browser tab.

## Run it locally

There is no build step and no dependency.

```bash
git clone https://github.com/qazwsx-kk-sudo/picture-minecrafting.git
cd picture-minecrafting
```

Option A — just open the file: double-click `index.html` (works because the page is a single self-contained file, no ES modules, no `fetch`).

Option B — serve it, if you prefer a real origin:

```bash
python -m http.server 8000
# then open http://127.0.0.1:8000/
```

Or with Node: `npx serve .`

## How it works

The core is one function, `pixelateImageData(imageData, width, height, block, mode)`:

1. Walk the image in `block × block` tiles (`y += block`, `x += block`).
2. For each tile, either average its RGBA values or take the top-left pixel — that becomes the tile's single colour.
3. Write that colour back into every pixel of the tile, in place.

The UI keeps one untouched copy of the decoded image (`state.original`). Every parameter change re-renders from that copy instead of from the previous result, so dragging the slider back and forth never accumulates distortion.

Two practical touches: images with a side longer than 2400 px are scaled down once on load (pixelation of a 4000 px photo is slow and pointless), and slider input is coalesced with `requestAnimationFrame` so dragging stays smooth.

```
picture-minecrafting/
└── index.html   # markup, styles and the whole algorithm — deliberately one file
```

## Limits and what I would improve next

- No palette reduction yet. A real Minecraft look would quantise each tile to a small block palette (e.g. 16 or 32 colours) instead of an arbitrary average.
- No crop / rotate / before-after comparison slider.
- Very large images are silently downscaled rather than processed at full resolution; I would move the loop into a Web Worker to keep that possible without freezing the tab.
- Exported PNG keeps the original resolution; a "export at logical resolution" option would give cleaner pixel art for sharing.

## Credits and permissions

- Built with plain HTML, CSS and JavaScript and the built-in **Canvas 2D API**. No frameworks, no third-party libraries, no web fonts, no external images — nothing is loaded from a CDN.
- The starter version of this tool and the assignment context came from my own coursework and AI-assisted pair programming; the polished version here was rewritten and reviewed by me.
- No credentials, API keys or private data are included in this repository. Images are never uploaded anywhere.

## Licence

MIT — do what you like with it. If you use it in something public, a link back is appreciated.
