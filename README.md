# Rule 30 WebGL Explorer

A fast, single-file browser app for exploring Stephen Wolfram-style elementary cellular automata.

## Features

- WebGL/WebGL2 renderer with GPU point sprites
- 8-bit rule selector from 0 to 255
- Clickable/flippable rule output bits
- Decimal and binary rule readouts
- Play/pause, step, single-seed, and random-seed controls
- Adjustable speed, cell size, glow, edge wrapping, and grid display
- PNG export with the active rule in the filename

## Run locally

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8000/>.

The app is self-contained in `index.html` and has no build step.
