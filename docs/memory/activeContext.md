# Active Context

## 1. Поточний фокус
- Команда працює над формалізацією "оперативної пам'яті" проєкту в `docs/memory/*` (product/system/tech/project context) і синхронізацією цих артефактів з поточним станом коду.
- Головна ціль етапу: зробити швидкий handoff-контекст для розробників/AI без повторного дослідження архітектури.
- Пріоритетна задача: закріпити єдине джерело правди в `docs/memory/` і прибрати розсинхрон між дубльованими файлами в корені репозиторію та новими документами.

## 2. Поточні задачі
- [ ] Узгодити структуру knowledge-доків: залишити canonical-версії в `docs/memory/`, визначити долю root-файлів `decisionLog.md`, `projectbrief.md`, `systemPatterns.md` (зараз у непослідовному git-стані `AD`).
- [ ] Перевірити і зафіксувати оновлення lockfile (`yarn.lock`: `@excalidraw/mermaid-to-excalidraw` `2.1.0 -> 2.1.1`) разом із причиною апдейту.
- [ ] Визначити політику для великих згенерованих артефактів (`repomix-output.md`) і noise-файлів (`.cursorignore`) перед комітом.
- [x] Зібрано базовий контекст про продукт, архітектуру, техстек і патерни у `docs/memory/productContext.md`, `docs/memory/systemPatterns.md`, `docs/memory/techContext.md`, `docs/memory/projectbrief.md`.

## 3. Нещодавні зміни
- Додано новий набір memory-документації в `docs/memory/` (product/system/tech/project context).
- Додано технічні довідники в `docs/technical/architecture.md` і `docs/product/domain-glossary.md`.
- В lockfile зафіксовано апдейт `@excalidraw/mermaid-to-excalidraw` до `2.1.1`.
- Додано `.cursorignore` для зменшення індексаційного шуму в AI-інструментах.
- (Припущення) Робочий процес включає генерацію контексту через `repomix` (є `repomix-output.md`, у терміналі виконували `npx repomix --compress --style markdown`).

## 4. Поточні технічні рішення
- Архітектурна межа збережена: editor-core в `packages/excalidraw/`, app-рівневі мережеві/продуктові функції в `excalidraw-app/`.
- Для опису системи використовується модель: `AppState` + `Scene` + `Store/History` + layered rendering (`StaticCanvas`/`InteractiveCanvas`/overlays).
- Документація обрана як практичний operational context для швидкого onboarding замість "усної" передачі знань.
- Компроміс: тимчасово співіснують кілька версій схожих документів (корінь vs `docs/memory`), що прискорює збір контексту, але збільшує ризик розсинхрону.
- Критично не зламати:
  - поділ відповідальностей між package і app;
  - local-first + collab/share сценарії;
  - коректність lockfile/версій після оновлень залежностей.

## 5. Відомі проблеми
- Git-стан містить неузгоджені зміни документації (`AD` для root-файлів + `?? docs/`), ризик випадково закомітити зайве або втратити потрібне.
- `repomix-output.md` дуже великий і може засмічувати review/індексацію, якщо тримати його у version control.
- Немає явного рішення, яка гілка документів canonical (root markdown чи `docs/memory`).
- Тестовий/CI стан після змін не підтверджений у поточному кроці (потрібна валідація перед фінальним merge).

## 6. Наступні кроки
- Упорядкувати git-дерево:
  - вирішити, які документи залишаються в корені;
  - які переносяться/видаляються на користь `docs/memory/*`.
- Додати короткий decision note про оновлення залежності `@excalidraw/mermaid-to-excalidraw` і перевірити сумісність.
- Прогнати мінімальну валідацію після документаційно-залежнісних змін:
  - `yarn test:typecheck`
  - за потреби `yarn test:app`.
- Зафіксувати policy для generated-файлів (`repomix-output.md`) у `.gitignore`/процесі, якщо файл не потрібен в репозиторії постійно.

## 7. Контекст для наступного розробника / AI
- Перед початком роботи перевірити фактичний git-стан (`git status --short`) і не припускати, що docs уже консистентні.
- Критично важливі файли для розуміння поточного стану:
  - `docs/memory/productContext.md`
  - `docs/memory/systemPatterns.md`
  - `docs/memory/techContext.md`
  - `docs/memory/projectbrief.md`
  - `docs/technical/architecture.md`
  - `docs/product/domain-glossary.md`
- Для архітектурних змін у редакторі ключова точка входу: `packages/excalidraw/components/App.tsx`.
- Особлива увага:
  - не змішувати app-specific рішення в core package без явної потреби;
  - не закомітити великі/тимчасові артефакти без рішення команди;
  - при нестачі фактів явно маркувати припущення (цей документ уже містить такі позначки).
