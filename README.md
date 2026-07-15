# HCU 3DGS Brush Explorer

A lightweight 3D Gaussian Splatting fly-through viewer (brush scene, 50k-step training) built on [@manycore/aholo-viewer](https://www.npmjs.com/package/@manycore/aholo-viewer).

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
