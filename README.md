# 3D Map Concepts — Interactive Tutorial

Interactive 3D tutorial illustrating the difference between texture maps, bump maps, normal maps, and displacement maps.

## Demo

Open `index.html` in any modern browser. No build step, no dependencies to install — everything loads from CDN.

## What it covers

| Map Type | What it does | Modifies geometry? |
|---|---|---|
| **Texture (Diffuse)** | Applies surface color via UV coordinates | No |
| **Bump** | Perturbs normals using a grayscale heightfield to fake depth | No |
| **Normal** | Replaces interpolated normals with per-texel RGB direction vectors | No |
| **Displacement** | Moves vertices along their normals based on a heightfield | **Yes** |

## Controls

- **Click buttons** or press **1–4** to switch map types
- **Drag** to orbit, **scroll** to zoom

## Tech

- [Three.js](https://threejs.org/) v0.171 (`MeshStandardMaterial`)
- All textures generated procedurally on a canvas — no external assets
- Single self-contained HTML file
