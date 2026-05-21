# Для контрибьюторов приложения

Эта страница для тех, кто меняет код `Typing Trainer`.

## Структура проекта

Чаще всего нужны:

- `src/` — приложение и логика
- `data/` — базовые данные и встроенные ресурсы
- `.github/workflows/` — CI и сценарии релиза
- `docs/`, `README.md`, `ROADMAP.md` и Wiki — документация

## Локальный запуск

```bash
npm install
npm run build
npm start
```

Полезные команды:

- `npm run build`
- `npm run rebuild`
- `npm run diagnostics:practice`
- `npm run diagnostics:game-balance`
- `npm run build:win`
- `npm run build:linux`

## Куда смотреть в коде

- `src/main` — Electron main process и IPC
- `src/renderer` — React UI
- `src/core` — логика без React
- `src/shared` — общие типы
- `src/debug` — CLI-диагностика
- `data` — статические данные приложения

Быстрый маршрут по задачам:

- окно, файлы, импорт, диалоги, хранение данных — `src/main`
- экраны, компоненты, контексты, пользовательский поток — `src/renderer`
- генерация текста, уроки, игра, мотивация, аддоны и моды — `src/core`
- модели данных и типы обмена — `src/shared/types`

## Главные идеи проекта

### Логика вынесена из React

Основные расчёты живут в:

- `core/practice`
- `core/game`
- `core/motivation`
- `core/addons`
- `core/stats`
- `core/home`
- `core/lessons`
- `core/achievements`

Компоненты должны в первую очередь показывать UI и вызывать готовые действия.

### Состояние разделено

- `AppContext` хранит основные данные приложения.
- `AppSettingsContext` отвечает за настройки, пресеты, темы и mode profiles.
- `AppExtensionsContext` отвечает за аддоны и моды.
- `AppUiContext` хранит быстро меняющееся UI-состояние.

### `progress` пишется через общий путь

Для обновления `progress` используйте `renderer/contexts/progressUpdate.ts` и существующие action-файлы. Не размножайте ручную связку `setProgress + saveProgress`.

## Частые точки входа

### Практика и режимы печати

- `src/renderer/pages/PracticePage.tsx`
- `src/renderer/pages/TestPage.tsx`
- `src/renderer/pages/ChallengeModePage.tsx`
- `src/core/practice/*`
- `src/shared/types/practice.ts`

### Игра

- `src/renderer/pages/GamePage.tsx`
- `src/renderer/components/game/*`
- `src/core/game/*`
- `src/shared/types/game.ts`

### Статистика и аналитика

- `src/renderer/pages/StatsPage.tsx`
- `src/renderer/components/stats/*`
- `src/core/stats/utils.ts`
- `src/core/motivation/records.ts`

### Настройки, темы, пресеты

- `src/renderer/pages/SettingsPage.tsx`
- `src/renderer/components/settings/*`
- `src/renderer/contexts/AppContext.tsx`
- `src/shared/types/settings.ts`

### Аддоны и моды

- `src/core/addons/*`
- `src/shared/types/addon.ts`
- `src/renderer/pages/AddonsPage.tsx`
- `src/main/main.ts`
- `src/main/preload.ts`

## Что читать дальше

- Детальная раскладка архитектуры: [Архитектура приложения](Architecture)
- State, preload, IPC и сохранение данных: [State, IPC и сохранение данных](Contributor-State-and-IPC)
- Страницы, компоненты и визуальный слой: [UI-структура, страницы и визуальный слой](Contributor-UI-Structure)
- Сборка, CI, debug tools и release flow: [Сборка, диагностика и релизный цикл](Build-Diagnostics-and-Release)
- Практический домен: [Модуль Practice](Contributor-Practice-Module)
- Игровой домен: [Модуль Game](Contributor-Game-Module)
- Статистика и аналитика: [Модуль Stats](Contributor-Stats-Module)
- Настройки и пресеты: [Модуль Settings](Contributor-Settings-Module)
- Система расширений: [Модуль Addons and Mods](Contributor-Addons-Module)

## Плейсхолдеры под будущие схемы

> TODO image: вставить карту каталогов проекта и основных доменов

> TODO image: вставить схему разделения контекстов и потоков данных
