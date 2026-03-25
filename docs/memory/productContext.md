# Product Context

## 1. Огляд продукту

- Excalidraw це open-source whiteboard і diagramming editor у hand-drawn стилі.
- Продукт існує у двох формах: React package `@excalidraw/excalidraw` і hosted app у `excalidraw-app/`.
- Основна проблема: дати змогу швидко створювати схеми, нотатки, wireframes і пояснення без важкого diagramming UX.
- Додаткова проблема: забезпечити спільну роботу та вбудовування редактора в сторонні продукти.
- Цільові користувачі: інженери, архітектори, PM, дизайнери, викладачі, технічні команди, а також інтегратори npm package.
- Основна цінність: низький поріг входу, sketch-like стиль, local-first поведінка, collaboration, відкритий `.excalidraw` формат.

## 2. Цілі та задачі

- Бізнес-цілі:
  - утримувати Excalidraw як стандартний lightweight whiteboard у web
  - розвивати adoption npm package
  - використовувати hosted app як showcase і reference implementation
  - залишати простір для монетизації через Excalidraw+ без руйнування OSS core
- Цілі користувачів:
  - швидко створити діаграму без навчання складному інструменту
  - зберегти, експортувати або поділитися результатом
  - працювати локально без втрати даних
  - спільно редагувати сцену в реальному часі
  - повторно використовувати блоки через library items
- KPI:
  - time to first element
  - частка сесій з export або share
  - retention для local-first usage
  - adoption collaboration flows
  - npm downloads та інтеграції package
  - reliability: data loss, import/export failures, sync conflicts
- Явно зафіксованих KPI у репозиторії немає; це обґрунтовані припущення на базі продуктового shape.

## 3. Ключові фічі

- Infinite canvas editor:
  - опис: безмежне полотно з shapes, arrows, text, free-draw, image, frame
  - навіщо: основний сценарій створення візуального контенту
  - дії: обрати tool, створити element, редагувати, move/resize/rotate, zoom/pan
- Hand-drawn visual style:
  - опис: sketch-like rendering
  - навіщо: диференціація від формальних diagramming suites, підтримка thinking-tool позиціонування
  - дії: створювати діаграми в єдиному стилі без окремого styling flow
- Undo/redo history:
  - опис: історія змін через Store + History
  - навіщо: безпечне редагування і швидкий rollback
  - дії: undo, redo, ітеративне редагування
- Export і open file format:
  - опис: PNG, SVG, clipboard, `.excalidraw` JSON
  - навіщо: portability між продуктами й каналами комунікації
  - дії: export image, save file, import scene
- Local-first persistence:
  - опис: restore/save через browser storage
  - навіщо: робота без акаунта та захист від випадкової втрати даних
  - дії: відкрити app і продовжити попередню сцену, працювати офлайн
- Real-time collaboration:
  - опис: room/socket collaboration з presence
  - навіщо: командна робота, review, ideation, remote explanation
  - дії: створити room, поділитися посиланням, бачити інших учасників і їх зміни
- End-to-end encrypted sharing:
  - опис: share flows з акцентом на E2E encryption
  - навіщо: підвищення довіри для чутливого контенту
  - дії: створити readonly/shareable link, відкрити shared scene
- Library items:
  - опис: reusable groups/templates
  - навіщо: повторне використання типових блоків
  - дії: зберегти selection, вставити item, імпортувати library
- Embeddable editor package:
  - опис: React component для сторонніх продуктів
  - навіщо: окремий канал цінності поза hosted app
  - дії: інтегратор встановлює package і підключає власні flows

## 4. Користувацький досвід (UX)

- Основні user flows:
  - новий документ: відкрити app -> отримати пусту або відновлену сцену -> малювати
  - продовження роботи: app restore-ить scene з local storage / indexed storage
  - share: створити shareable link -> інший користувач відкриває сцену з URL
  - collaboration: створити room -> інші приєднуються -> scene і presence синхронізуються
  - import/export: імпорт scene -> редагування -> export PNG/SVG/JSON
  - reuse: зберегти library item -> вставити в іншу сцену
- Структура навігації:
  - hosted app document-centric, а не page-centric
  - головна поверхня це canvas
  - top/side controls керують tools, menu, export, collaboration, dialogs
  - URL є частиною стану: collaboration, shared scenes, external import, library tokens
- Ключові UX-рішення:
  - low-friction first use без логіну
  - local-first before backend-first
  - canvas-first замість dashboard-first
  - minimal app shell без важкої workspace-системи
  - sketch-like style є частиною product positioning

## 5. Технічний контекст

- Технології:
  - TypeScript
  - React 19, React DOM 19
  - Jotai в `excalidraw-app/` для app-local state
  - Yarn workspaces monorepo
  - Vite для app, internal build scripts для packages
  - Vitest, TypeScript, ESLint, Prettier
  - localStorage, IndexedDB через `idb-keyval`
  - `firebase`, `socket.io-client`, `@sentry/browser`, `i18next-browser-languagedetector`
- Архітектура:
  - monorepo з чітким поділом між reusable editor engine і app shell
  - hosted app це SPA reference implementation
  - `packages/excalidraw/components/App.tsx` є composition root editor runtime
  - Scene керує document elements
  - React AppState керує editor/runtime UI state
  - Jotai керує app-level product atoms
  - binary files живуть окремим шаром даних
  - rendering побудований як layered canvas pipeline
- Інтеграції:
  - Firebase для file flows
  - socket-based collaboration для live sync і presence
  - browser storage для local-first restore/save
  - Sentry для error tracking
  - URL-based surface для share, collaboration, external scene import

## 6. Обмеження та припущення

- Технічні обмеження:
  - editor оптимізований під browser canvas, а не під generic document editing
  - значна частина state живе на клієнті
  - collaboration і share належать app layer, не core package
  - великі сцени обмежені browser memory, render cost і file handling
- Бізнес-обмеження:
  - open-source core обмежує lock-in стратегії
  - hosted app є мінімалістичним showcase, а не повноцінним multi-tenant workspace product
  - межі між OSS, hosted app і Excalidraw+ не повністю описані в коді
- Відомі лімітації:
  - у repo не видно повної document-management системи з папками, ролями й audit log
  - немає явної account-centric server model у цьому monorepo
  - roadmap, KPI і комерційні пріоритети здебільшого не задокументовані

## 7. Edge cases та ризики

- Потенційні помилки:
  - конфлікт local-first state з external import/share flow
  - пошкоджений або застарілий `.excalidraw` payload
  - missing/stale binary files для images
  - collaboration room недоступний через мережу або backend
  - browser storage quota exceeded
  - відкриття share URL поверх локальної сцени, де потрібен overwrite confirm
- UX edge cases:
  - користувач очікує document dashboard, але продукт canvas-first
  - користувач покладається лише на локальне збереження і втрачає браузерний профіль
  - scene і files можуть завантажуватися неодночасно
  - iframe/self-embedding сценарії відрізняються від top-level usage
  - offline mode не означає, що share/collab теж працюють офлайн
- Ризики масштабування:
  - великі сцени підвищують render, hit-testing і history cost
  - multi-layer rendering чутливий до browser regressions
  - collaboration scale обмежується sync frequency і reconcile cost на клієнті
  - file-heavy scenes мають складніший latency profile

## 8. Майбутній розвиток

- Підтверджений напрям з README: app-level features на кшталт collaboration/share мають рухатися до reusable drop-in plugins для npm package.
- Ймовірні напрями:
  - винесення app-specific capabilities у перевикористовувані модулі
  - покращення collaboration reliability і conflict handling
  - stronger portability між standalone app і embedded use cases
  - розвиток library/reuse flows
  - кращі integration surfaces для host products
- Принцип масштабування: зберігати separation між editor core і product shell та робити networked features опційними шарами.
- Явного roadmap у repo немає; цей розділ частково базується на обґрунтованих припущеннях.

## 9. Глосарій

- Element: базова графічна сутність на полотні.
- Scene: контейнер і менеджер елементів документа.
- AppState: UI/runtime state редактора.
- Tool: активний режим взаємодії з canvas.
- Action: дискретна команда, що змінює state.
- History: механізм undo/redo.
- Library: reusable набір елементів або груп елементів.
- Collaboration: live-sync режим спільного редагування з presence.
- Shareable link: URL для shared або readonly сцени.
- Binary files: image/file assets, що живуть окремо від текстових element records.
- Hosted app: продукт у `excalidraw-app/` поверх core editor.
- Embeddable package: `@excalidraw/excalidraw` для інтеграції в сторонні React apps.