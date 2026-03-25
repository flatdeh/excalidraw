# Project Brief

## Overview

- Excalidraw is an open-source virtual whiteboard with a hand-drawn visual style.
- This repository is a monorepo that contains both the reusable editor library and the hosted web app.
- The reusable package is published as `@excalidraw/excalidraw`.
- The hosted app in `excalidraw-app/` acts as a full product and reference implementation for the library.

## Primary Goal

- Provide a canvas-based diagramming and whiteboarding experience that feels lightweight and sketch-like.
- Support both embeddable editor use cases and a standalone collaborative web application.
- Keep the core editor reusable, while app-specific capabilities such as sharing, collaboration, and storage live outside the package.

## What Lives In This Repo

- `packages/excalidraw/`: the main React editor package.
- `packages/common/`, `packages/element/`, `packages/math/`, `packages/utils/`: internal shared packages.
- `excalidraw-app/`: the production-style app using the editor package.
- `examples/`: integration examples for consumers.
- `dev-docs/`: Docusaurus-based documentation site sources.

## Core Product Capabilities

- Infinite canvas whiteboard.
- Hand-drawn style rendering.
- Shape, arrow, free-draw, text, image, and frame tooling.
- Export to image formats and `.excalidraw` JSON.
- Localization support.
- Undo and redo.
- Zoom and pan.

## App-Level Capabilities

- Real-time collaboration.
- End-to-end encrypted sharing flows.
- Local-first persistence in the browser.
- PWA and offline support.
- Firebase-backed file loading for shared assets.

## Verified Source Signals

- Root workspace declares Yarn workspaces for `excalidraw-app`, `packages/*`, and `examples/*`.
- `packages/excalidraw/package.json` describes the package as `Excalidraw as a React component`.
- `excalidraw-app/App.tsx` imports the package and layers app concerns such as collaboration, local storage, Firebase loading, sharing dialogs, and app-side UI.
- `README.md` describes the product as an open-source virtual hand-drawn whiteboard and differentiates the editor package from the hosted app.

## Details

For detailed architecture → see docs/technical/architecture.md
For domain glossary → see docs/product/domain-glossary.md