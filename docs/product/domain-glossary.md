# Domain Glossary

Словник ключових доменних термінів Excalidraw на основі поточної кодової бази.

## Element

- Назва: Element
- Визначення в контексті проєкту: базова одиниця вмісту на полотні; у практиці коду це запис у масиві елементів Scene (включно з видаленими), який може брати участь у рендері, селекції, історії змін і синхронізації.
- Де використовується (ключові файли):
  - packages/element/src/Scene.ts
  - packages/excalidraw/components/App.tsx
  - packages/excalidraw/scene/Renderer.ts
- НЕ плутати з: DOM element у браузері. У Excalidraw Element це доменна графічна сутність полотна, а не HTML-вузол.

## Scene

- Назва: Scene
- Визначення в контексті проєкту: контейнер і менеджер колекції елементів (із мапами, кешем селекції, nonce для інвалідації рендера), через який App і Renderer працюють зі станом графіки.
- Де використовується (ключові файли):
  - packages/element/src/Scene.ts
  - packages/excalidraw/components/App.tsx
  - packages/excalidraw/scene/Renderer.ts
- НЕ плутати з: “scene” як просто візуальним кадром у графіці чи ігрових рушіях. Тут це конкретний stateful об’єкт моделі даних редактора.

## AppState

- Назва: AppState
- Визначення в контексті проєкту: центральний UI/runtime стан редактора (інструменти, селекція, viewport, діалоги, колаборація, снапінг, пошук тощо), який живе у React state класу App.
- Де використовується (ключові файли):
  - packages/excalidraw/types.ts
  - packages/excalidraw/components/App.tsx
  - packages/element/src/store.ts
- НЕ плутати з: повним персистентним станом документа. AppState містить і багато ефермерного UI-стану, який не є “даними сцени” як такими.

## ExcalidrawElement

- Назва: ExcalidrawElement
- Визначення в контексті проєкту: строго типізований union усіх підтримуваних графічних сутностей (rectangle, arrow, text, image, frame тощо), який має бути JSON-серіалізованим і придатним до шарингу між peer-ами.
- Де використовується (ключові файли):
  - packages/element/src/types.ts
  - packages/element/src/Scene.ts
  - packages/excalidraw/data/reconcile.ts
- НЕ плутати з: “будь-яким елементом інтерфейсу”. Це саме модель елемента полотна Excalidraw із версіонуванням та доменними полями.

## Tool

- Назва: Tool
- Визначення в контексті проєкту: активний режим взаємодії користувача з полотном (selection, rectangle, text, eraser, laser тощо), що задає поведінку подій вводу і курсора.
- Де використовується (ключові файли):
  - packages/excalidraw/types.ts
  - packages/common/src/constants.ts
  - packages/excalidraw/components/App.tsx
- НЕ плутати з: Action. Tool визначає поточний режим взаємодії, тоді як Action є дискретною командою (наприклад undo/redo, duplicate, changeColor).

## Action

- Назва: Action
- Визначення в контексті проєкту: командний об’єкт із метаданими (label, keyTest, predicate, trackEvent) і perform-функцією, що повертає ActionResult (зміни elements/appState/files + capture policy для Store/History).
- Де використовується (ключові файли):
  - packages/excalidraw/actions/types.ts
  - packages/excalidraw/actions/manager.tsx
  - packages/excalidraw/components/App.tsx
- НЕ плутати з: Tool або низькорівневим browser event. Action це доменна команда застосунку, яка оркеструє мутації стану.

## Collaboration

- Назва: Collaboration
- Визначення в контексті проєкту: режим спільної роботи в реальному часі через room/socket, де Scene і присутність користувачів (pointer, idle state, selected ids) синхронізуються між клієнтами.
- Де використовується (ключові файли):
  - excalidraw-app/collab/Collab.tsx
  - excalidraw-app/collab/Portal.tsx
  - packages/excalidraw/types.ts
- НЕ плутати з: простим одноразовим імпортом/експортом файлу. Collaboration у проєкті це live-sync протокол і presence-модель.

## Library

- Назва: Library
- Визначення в контексті проєкту: окремий шар збережених reusable-наборів елементів (library items) з логікою merge, diff, persistence adapter-ів і подій оновлення.
- Де використовується (ключові файли):
  - packages/excalidraw/data/library.ts
  - packages/excalidraw/data/restore.ts
  - packages/excalidraw/components/App.tsx
- НЕ плутати з: “кодовою бібліотекою” npm-пакетів. Тут Library це користувацький контент-шар шаблонів/компонентів рисунків.