# 3D Director Desk

[简体中文](README.md) | [English](README.en.md)

A 3D storyboard director desk built with React, Vite, Three.js, and React Three Fiber. Designed for lightweight previsualization, shot planning, and scene blocking, it lets you arrange characters, cameras, scenes, and panoramic backgrounds in the browser and quickly record shots and screenshots.

## Features

- Switch between director and camera views
- 8 built-in characters with 20 different character poses
- Quickly add characters, extras, basic geometry, and cameras
- Import local FBX / OBJ models and customize the model library
- Create crowd arrays with as many people as needed
- Import panoramic images and adjust backgrounds
- Capture shots, record screenshots, and perform basic shot management
- Viewport aspect-ratio frame, rule-of-thirds grid, and pan / rotate / zoom controls
- Local scene state persistence

## Screenshots

![Project screenshot](./images/01.png)
![Project screenshot](./images/02.png)
![Project screenshot](./images/03.png)
![Project screenshot](./images/04.png)
![Project screenshot](./images/05.png)
![Project screenshot](./images/06.png)
![Project screenshot](./images/07.jpeg)

## Tech Stack

- React 18
- Vite 6
- TypeScript
- Three.js
- @react-three/fiber
- @react-three/drei
- Zustand
- Vitest

## Project Structure

```text
src
├─ app/layout          # Top-level shell layout organizing the canvas and sidebars
├─ editor/canvas       # Three.js / R3F viewport, framing guides, toolbar, and screenshot view
├─ editor/panels       # Left object tree and right properties panel
├─ editor/store        # Zustand state management, undo, and clipboard logic
├─ editor/io           # Screenshot export, project import/export, and host communication
├─ editor/loaders      # Local model and panoramic image imports
├─ editor/runtime      # Character rendering, skeletons, and pose application
├─ editor/schema       # Data structures and camera- and viewport-related definitions
└─ styles              # Global styles
```

## Local Development

```bash
npm install
npm run dev
```

The default development address is usually:

```text
http://127.0.0.1:5173/
```

If the local port is occupied, Vite automatically moves to the next available port.

Preview the production build:

```bash
npm run preview
```

The default preview address is usually:

```text
http://127.0.0.1:4173/
```

## Common Operations

- Use the top bar to switch between `导演视角` and `机位视角`
- Use the left panel to search, select, and group scene objects, and to control visibility / locking / deletion
- Use the central viewport to arrange the scene, switch transformation modes, add characters and cameras, import assets, and take screenshots
- The right properties panel automatically switches among the scene / character / model / camera editors according to the currently selected object

## Keyboard Shortcuts

- `Ctrl/Cmd + C`: Copy the selected object
- `Ctrl/Cmd + V`: Paste the copied object
- `Ctrl/Cmd + Z`: Undo the most recent operation
- `Delete / Backspace`: Delete the selected object

## Data and Embedding

- The current scene and local model library are stored in the browser's `localStorage`
- Projects can be exported as JSON and imported again from a file
- Supports “save recent project / restore recent project”
- The component includes a host-page communication bridge, making it suitable for embedding in a larger creative workbench

## Build and Test

Build:

```bash
npm run build
```

Test:

```bash
npm test
```

Results from the most recent verification:

- `npm run build` passes
- The build produces a few Vite warnings: some model-library thumbnail URLs remain for runtime resolution, and the main bundle exceeds the default chunk-size warning threshold
- `npm test` currently passes `304 / 312` tests; the remaining `8` failures mainly involve the model-library panel, viewport framing/axis hit areas, individual pose presets, and style assertions

## Open Source Notes

- This repository primarily serves as a source-code demonstration and can be extended into a more complete 3D directing tool.
- The current version retains its built-in character capabilities and supports importing local models and panoramic images through the interface.
- If you publish work based on this project, verify the distribution licenses of any models, textures, and scene assets you add.

## License

MIT
