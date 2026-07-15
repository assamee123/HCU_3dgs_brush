# HCU 3DGS Brush Explorer

A lightweight 3D Gaussian Splatting fly-through viewer (brush scene, 50k-step training, SOG-compressed) built on [@manycore/aholo-viewer](https://www.npmjs.com/package/@manycore/aholo-viewer).

## Live demos

| Scene | Detail | Live link |
|-------|--------|-----------|
| Brush 50k | Full detail (uncompressed, ~67 MB) | https://assamee123.github.io/HCU_3dgs_brush_hd/ |
| Brush 50k | **Compressed (SOG, ~2 MB, faster)** | https://assamee123.github.io/HCU_3dgs_brush/ |
| Lichtfeld | Compressed (SOG, ~6 MB) | https://assamee123.github.io/HCU_3dgs_explorer/ |

## Controls

| Key | Action |
|-----|--------|
| W / A / S / D | Move forward / left / back / right |
| Q / E | Fly up / down |
| Mouse drag | Look around |
| Scroll | Zoom (third-person) |
| Double-click | Toggle fullscreen |

## Run locally

```bash
npm install
npx vite
```

Open http://localhost:5173

## Build for deployment

```bash
npx vite build
```

Output goes to `dist/` — serve it from any static host.
