# System Patterns

## High-Level Architecture

- The repository separates reusable editor runtime from app-specific product logic.
- `packages/excalidraw/` owns the editor engine, rendering, tools, scene logic, and exported React API.
- `excalidraw-app/` composes the editor package with persistence, collaboration, sharing, onboarding, and product UI.

## Package Boundaries

- `@excalidraw/excalidraw`: editor package consumed by the app and external integrators.
- `@excalidraw/common`: shared constants, utilities, events, and environment helpers.
- `@excalidraw/element`: element models, element operations, binding, text/image/frame helpers.
- `@excalidraw/math`: geometry and point/vector math utilities.
- `@excalidraw/utils`: additional shared utilities.

## Core Runtime Pattern

- The main editor runtime is centralized in `packages/excalidraw/components/App.tsx`.
- That class-based runtime constructs and owns the main editor subsystems:
  - `Library`
  - `Scene`
  - `Store`
  - `History`
  - `Fonts`
- This indicates a composition-root pattern where one runtime object coordinates editor state, rendering, and services.

## State Pattern

- Scene state is separated from UI/app state.
- Repository memory and source usage indicate this split:
  - `Scene` manages element-level document state.
  - React app state manages editor/runtime UI state.
  - Jotai is used in `excalidraw-app/` for app-local atoms such as collaboration and share dialog state.
- In `excalidraw-app/App.tsx`, scene initialization restores `elements` and `appState` independently.

## Rendering Pattern

- Rendering is layered rather than handled by a single canvas.
- `packages/excalidraw/components/App.tsx` imports and renders these layers/components:
  - `LayerUI`
  - `SVGLayer`
  - `StaticCanvas`
  - `NewElementCanvas`
  - `InteractiveCanvas`
- This suggests a split between static scene rendering, in-progress drawing, pointer interaction, and DOM/SVG overlays.

## Data Flow Pattern

- App initialization prefers local-first restore, then conditionally overrides from external sources.
- `excalidraw-app/App.tsx`:
  - loads local scene data with `importFromLocalStorage()`
  - normalizes it through `restoreElements()` and `restoreAppState()`
  - imports remote scenes through `importFromBackend()` when URL state points to external content
  - loads binary files via Firebase helpers when needed
- Persistence is handled through `LocalData.save()` and file storage helpers instead of pushing this concern into the core package.

## Collaboration Pattern

- Collaboration is app-owned, not editor-core-owned.
- `excalidraw-app/App.tsx` wires `Collab`, share dialogs, backend export/import helpers, and collaboration atoms around the editor package.
- This keeps the package embeddable while the hosted app adds networked behavior.

## Development Pattern

- Internal package imports are aliased directly to source in both Vitest and Vite configs.
- This enables app development and tests against live package source without publishing intermediate builds.
- Examples provide consumer integration paths separate from the main app.

## Architectural Summary

- Monorepo with strong separation between platform app and reusable editor engine.
- Composition-root editor runtime in a central App component.
- Clear layering of state, render surfaces, and product features.
- Local-first document handling with optional remote/collab augmentation.