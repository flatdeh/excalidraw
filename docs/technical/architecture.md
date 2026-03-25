# Excalidraw Architecture

This document describes the current architecture from source code only.

## High-level Architecture

The repository is a monorepo with three workspace groups at root level:
- excalidraw-app
- packages/*
- examples/*

The drawing runtime is centered in packages/excalidraw/components/App.tsx.
It creates and wires:
- Scene
- Renderer
- Store
- History
- ActionManager
- Library
- Fonts

The host application excalidraw-app mounts a React app and uses the Excalidraw component exported by @excalidraw/excalidraw.

### Mermaid Diagram

```mermaid
flowchart TD
  Root[Monorepo Root]
  Root --> App[excalidraw-app]
  Root --> PkgEx[@excalidraw/excalidraw]
  Root --> PkgEl[@excalidraw/element]
  Root --> PkgMath[@excalidraw/math]
  Root --> PkgCommon[@excalidraw/common]
  Root --> PkgUtils[@excalidraw/utils]

  App --> ExComp[Excalidraw component]
  ExComp --> AppClass[components/App.tsx class App]

  AppClass --> Scene[Scene]
  AppClass --> Renderer[scene/Renderer]
  AppClass --> ActionMgr[actions/ActionManager]
  AppClass --> Store[element/Store]
  AppClass --> History[history/History]

  ActionMgr --> Actions[actions/* perform()]
  Actions --> Sync[syncActionResult]
  Sync --> Scene
  Sync --> ReactState[React AppState]
  Sync --> Store

  Scene --> Renderer
  Renderer --> StaticCanvas[StaticCanvas]
  Renderer --> NewCanvas[NewElementCanvas]
  Renderer --> InteractiveCanvas[InteractiveCanvas]

  StaticCanvas --> StaticRender[renderer/staticScene]
  NewCanvas --> NewRender[renderer/renderNewElementScene]
  InteractiveCanvas --> UiRender[renderer/interactiveScene]

  Store --> Durable[Durable increments]
  Store --> Ephemeral[Ephemeral increments]
  Durable --> History
```

### Evidence

- Root workspaces definition: package.json
- Excalidraw app bootstrap with React root: excalidraw-app/index.tsx
- App runtime class and main objects: packages/excalidraw/components/App.tsx
- Scene class implementation: packages/element/src/Scene.ts
- Store implementation: packages/element/src/store.ts
- Renderer implementation: packages/excalidraw/scene/Renderer.ts
- Canvas layer components: packages/excalidraw/components/canvases/StaticCanvas.tsx, packages/excalidraw/components/canvases/NewElementCanvas.tsx, packages/excalidraw/components/canvases/InteractiveCanvas.tsx

## Data Flow: how data moves through the system

### 1. Inputs and command entry points

Primary entry paths in code:
- User interactions from canvas and keyboard events handled in App class methods.
- Action dispatch through ActionManager.executeAction and ActionManager.handleKeyDown.
- External API calls through ExcalidrawImperativeAPI methods from createExcalidrawAPI.
- Scene updates through updateScene and applyDeltas.

Evidence:
- packages/excalidraw/actions/manager.tsx
- packages/excalidraw/components/App.tsx

### 2. Action execution to state mutation

Action flow:
1. ActionManager resolves action and calls action.perform(elements, appState, value, app).
2. Result is passed to updater wired to App.syncActionResult.
3. App.syncActionResult schedules capture policy in Store via scheduleAction.
4. If action result includes elements, App updates Scene via scene.replaceAllElements.
5. If action result includes appState, App merges updates through React setState.
6. If action result includes files, App updates file map and image cache.

Evidence:
- packages/excalidraw/actions/manager.tsx
- packages/excalidraw/components/App.tsx

### 3. Store capture and increments

Store responsibilities:
- Receives scheduled capture actions: IMMEDIATELY, NEVER, EVENTUALLY.
- Supports macro actions and micro actions.
- On commit, processes micro actions first, then one macro action.
- Emits:
  - DurableIncrement for IMMEDIATELY.
  - EphemeralIncrement for NEVER and EVENTUALLY.
- Updates internal snapshot for IMMEDIATELY and NEVER.

Evidence:
- packages/element/src/store.ts

### 4. History integration

History is connected to Store durable increments:
- App.componentDidMount subscribes to store.onDurableIncrementEmitter.
- Each durable increment delta is recorded into History.
- Undo and redo are exposed as actions registered in ActionManager.

Evidence:
- packages/excalidraw/components/App.tsx
- packages/excalidraw/history.ts
- packages/excalidraw/actions/actionHistory.tsx

### 5. Change notification outward

After component updates:
- App.componentDidUpdate computes latest elements and elementsMap.
- App calls store.commit(elementsMap, this.state).
- If not loading, App emits:
  - props.onChange(elements, appState, files)
  - onChangeEmitter.trigger(elements, appState, files)

Evidence:
- packages/excalidraw/components/App.tsx

### 6. File and import flow

Observed file-related flow:
- addFiles and addMissingFiles merge binary files into App.files.
- loadFileToCanvas parses file payload (scene or library), then routes into syncActionResult or library update.
- For scene file load, Store micro action with NEVER may run before immediate captured replace, to keep snapshot consistency for indices.

Evidence:
- packages/excalidraw/components/App.tsx
- packages/excalidraw/data/blob
- packages/excalidraw/data/library.ts

## State Management

State is split across multiple layers with explicit boundaries.

### A. appState (React state in App)

App state shape is defined in packages/excalidraw/types.ts as AppState.
It includes:
- Tooling state (activeTool, preferredSelectionTool, penMode, binding flags)
- Selection state (selectedElementIds, selectedGroupIds, selectedLinearElement)
- Viewport state (scrollX, scrollY, zoom, width, height, offsets)
- UI state (dialogs, sidebars, popups, context menu, toasts)
- Rendering controls (frameRendering, shouldCacheIgnoreZoom)
- Collaboration state (collaborators, userToFollow, followedBy)

Default values are provided by getDefaultAppState in appState.ts.

Storage-specific filtering for appState is implemented via APP_STATE_STORAGE_CONF and clear/clean functions:
- clearAppStateForLocalStorage
- cleanAppStateForExport
- clearAppStateForDatabase

Evidence:
- packages/excalidraw/types.ts
- packages/excalidraw/appState.ts

### B. observed app state (subset for Store)

Store does not observe full AppState.
Observed subset is produced by getObservedAppState in packages/element/src/store.ts.
Included keys:
- name
- editingGroupId
- viewBackgroundColor
- selectedElementIds
- selectedGroupIds
- croppingElementId
- activeLockedId
- lockedMultiSelections
- selectedLinearElement (elementId, isEditing)

This subset is used to compute store snapshots, changes, and deltas.

Evidence:
- packages/element/src/store.ts
- packages/excalidraw/types.ts (ObservedAppState types)

### C. elements state (Scene)

Scene in packages/element/src/Scene.ts holds element collections:
- elements including deleted
- nonDeletedElements
- elementsMap including deleted
- nonDeletedElementsMap
- frame collections

Important behavior:
- replaceAllElements updates arrays/maps and triggers scene update callbacks.
- getSelectedElements supports caching keyed by selection options.
- sceneNonce is regenerated on triggerUpdate and used by renderer memoization.

Evidence:
- packages/element/src/Scene.ts
- packages/excalidraw/scene/Renderer.ts

### D. actionManager state orchestration

ActionManager keeps registry and delegates mutations:
- registerAction and registerAll maintain action dictionary.
- handleKeyDown resolves shortcut candidates and executes exactly one action.
- executeAction invokes action.perform and forwards result to updater.
- renderAction renders panel actions and wires updateData back to action.perform.

App constructs ActionManager with:
- updater: syncActionResult
- getAppState accessor
- getElementsIncludingDeleted accessor
- app reference

Evidence:
- packages/excalidraw/actions/manager.tsx
- packages/excalidraw/components/App.tsx

### E. Store and History around appState/elements/actionManager

Combined behavior around the requested three state areas:
1. ActionManager executes action and sends ActionResult.
2. App applies ActionResult to Scene and React appState.
3. Store schedules and commits captured changes.
4. Durable increments feed History undo/redo stacks.

Evidence:
- packages/excalidraw/actions/manager.tsx
- packages/excalidraw/components/App.tsx
- packages/element/src/store.ts
- packages/excalidraw/history.ts

## Rendering Pipeline: from React component to canvas

### 1. React render phase in App

During App.render:
- selected elements are computed from Scene.
- sceneNonce is read from Scene.
- Renderer.getRenderableElements derives:
  - elementsMap
  - visibleElements
- App renders layered UI and canvases.

Evidence:
- packages/excalidraw/components/App.tsx
- packages/excalidraw/scene/Renderer.ts

### 2. Layering model

Rendered visual stack in App JSX includes:
- LayerUI
- SVGLayer
- StaticCanvas
- NewElementCanvas (conditional when newElement exists)
- InteractiveCanvas
- Additional overlays (hyperlink, context menu, frame names, follow mode)

Evidence:
- packages/excalidraw/components/App.tsx

### 3. Static canvas path

StaticCanvas component:
- Synchronizes canvas pixel and CSS dimensions with appState and scale.
- Calls renderStaticScene(config, throttledFlag).

renderStaticScene:
- Optionally throttles to RAF via renderStaticSceneThrottled.
- _renderStaticScene bootstraps context, applies zoom, renders grid and visible elements.

Evidence:
- packages/excalidraw/components/canvases/StaticCanvas.tsx
- packages/excalidraw/renderer/staticScene.ts

### 4. New element preview path

NewElementCanvas:
- Hosts separate canvas for in-progress new element drawing.
- Calls renderNewElementScene with appState.newElement and scene maps.

Evidence:
- packages/excalidraw/components/canvases/NewElementCanvas.tsx
- packages/excalidraw/renderer/renderNewElementScene.ts

### 5. Interactive canvas path

InteractiveCanvas:
- Builds collaboration render config from appState.collaborators.
- Computes remote pointers and selections in viewport coordinates.
- Starts animation loop via AnimationController with INTERACTIVE_SCENE_ANIMATION_KEY.
- On each frame invokes renderInteractiveScene.

renderInteractiveScene:
- Calls internal _renderInteractiveScene.
- Calls callback with render output.
- Draws interactive UI artifacts: selection visuals, handles, bindings, scrollbars, etc.

Evidence:
- packages/excalidraw/components/canvases/InteractiveCanvas.tsx
- packages/excalidraw/renderer/interactiveScene.ts

### 6. Render feedback loop

renderInteractiveScene callback in App updates:
- current scrollbars cache
- scrolledOutside flag
- image refresh scheduling

Scene update subscriptions:
- App subscribes scene.onUpdate(this.triggerRender).
- Scene.triggerUpdate regenerates nonce and calls callbacks.

Evidence:
- packages/excalidraw/components/App.tsx
- packages/element/src/Scene.ts

## Package Dependencies

This section captures package relationships from package.json and code imports.

### A. Declared dependencies in package manifests

@excalidraw/common:
- No internal monorepo dependency on other @excalidraw/* packages.

@excalidraw/math:
- Depends on @excalidraw/common.

@excalidraw/element:
- Depends on @excalidraw/common.
- Depends on @excalidraw/math.

@excalidraw/excalidraw:
- Depends on @excalidraw/common.
- Depends on @excalidraw/element.
- Depends on @excalidraw/math.

@excalidraw/utils:
- No declared dependency on @excalidraw/common, @excalidraw/math, or @excalidraw/element in package.json.

Evidence:
- packages/common/package.json
- packages/math/package.json
- packages/element/package.json
- packages/excalidraw/package.json
- packages/utils/package.json

### B. Source-level imports between internal packages

Observed import edges in source code:
- packages/math imports from @excalidraw/common.
- packages/element imports from @excalidraw/common and @excalidraw/math.
- packages/excalidraw imports from @excalidraw/common, @excalidraw/element, and @excalidraw/math.

Evidence:
- packages/math/src/range.ts
- packages/element/src/*.ts files with @excalidraw/common and @excalidraw/math imports
- packages/excalidraw/**/*.ts* files with @excalidraw/common, @excalidraw/element, @excalidraw/math imports

### C. Host app dependency direction

excalidraw-app imports from @excalidraw/excalidraw and related exposed entrypoints.
This makes excalidraw-app the host layer above the editor package.

Evidence:
- excalidraw-app/App.tsx
- excalidraw-app/app-language/language-detector.ts
- excalidraw-app/collab/Collab.tsx

### D. Dependency graph summary

Logical internal dependency graph from manifests and imports:
- @excalidraw/common as foundation.
- @excalidraw/math built on @excalidraw/common.
- @excalidraw/element built on @excalidraw/common + @excalidraw/math.
- @excalidraw/excalidraw built on @excalidraw/common + @excalidraw/math + @excalidraw/element.
- excalidraw-app consumes @excalidraw/excalidraw.

## Notes on scope and factuality

This document intentionally avoids assumptions about runtime behavior that are not represented in source.
All statements above map to explicit class construction, function calls, imports, and package manifests present in the repository.