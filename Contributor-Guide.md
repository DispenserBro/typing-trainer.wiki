# Для контрибьюторов приложения

Эта часть вики предназначена для тех, кто меняет исходный код `Typing Trainer`, а не только пользуется приложением или пишет расширения.

## Текущая структура каталогов

Сейчас проект физически разделён на два репозитория:

- `TypingTrainer/typing-trainer` — исходный код приложения
- `TypingTrainer/wiki` — GitHub Wiki

Это важно для contributor workflow:

- код, сборка, CI, типы, стили и данные меняются в `typing-trainer`
- пользовательская и техническая документация для GitHub Wiki живёт в `wiki`

## С чего начать локальную разработку

Базовый маршрут:

```bash
cd typing-trainer
npm install
npm run build
npm start
```

Полезные команды из `package.json`:

- `npm run build`
- `npm run rebuild`
- `npm run diagnostics:practice`
- `npm run diagnostics:game-balance`
- `npm run build:win`
- `npm run build:linux`

## Куда смотреть в исходниках

Главные папки:

- `src/main` — Electron main process и IPC
- `src/renderer` — React UI
- `src/core` — доменная логика без React
- `src/shared` — общие типы
- `src/debug` — CLI-диагностика и технические проверки
- `data` — статические данные приложения

Если нужен быстрый маршрут по задаче:

- проблемы окна, файлов, импортов, диалогов и хранения данных — `src/main`
- экраны, компоненты, контексты и пользовательский поток — `src/renderer`
- правила генерации текста, уроки, игра, мотивация, аддоны и моды — `src/core`
- модели данных и типы обмена — `src/shared/types`

## Основные технические идеи проекта

### 1. Общая доменная логика вынесена из React

Ключевые системы не живут только внутри компонентов. Большая часть расчётов вынесена в:

- `core/practice`
- `core/game`
- `core/motivation`
- `core/addons`
- `core/stats`
- `core/home`
- `core/lessons`
- `core/achievements`

### 2. Контексты уже разделяются по доменам

В текущем состоянии проекта:

- `AppContext` держит широкий application/domain state
- `AppSettingsContext` отвечает за настройки, пресеты, темы и mode profiles
- `AppExtensionsContext` отвечает за аддоны и моды
- `AppUiContext` держит hot runtime UI-state

### 3. Запись progress должна идти через общий commit-path

В `renderer/contexts/progressUpdate.ts` уже есть общий helper для обновлений `progress`. Новые write-path лучше строить через него, а не размножать свои `setProgress + saveProgress`.

## Где удобнее менять разные части приложения

### Практика и режимы печати

Смотрите:

- `src/renderer/pages/PracticePage.tsx`
- `src/renderer/pages/TestPage.tsx`
- `src/renderer/pages/ChallengeModePage.tsx`
- `src/core/practice/*`
- `src/shared/types/practice.ts`

### Игра

Смотрите:

- `src/renderer/pages/GamePage.tsx`
- `src/renderer/components/game/*`
- `src/core/game/*`
- `src/shared/types/game.ts`

### Статистика и аналитика

Смотрите:

- `src/renderer/pages/StatsPage.tsx`
- `src/renderer/components/stats/*`
- `src/core/stats/utils.ts`
- `src/core/motivation/records.ts`

### Настройки, темы, пресеты

Смотрите:

- `src/renderer/pages/SettingsPage.tsx`
- `src/renderer/components/settings/*`
- `src/renderer/contexts/AppContext.tsx`
- `src/shared/types/settings.ts`

### Аддоны и моды

Смотрите:

- `src/core/addons/*`
- `src/shared/types/addon.ts`
- `src/renderer/pages/AddonsPage.tsx`
- `src/main/main.ts`
- `src/main/preload.ts`

## Что стоит читать после этой страницы

- Детальная раскладка архитектуры: [Архитектура приложения](Architecture)
- Подробно про state, preload, IPC и сохранение данных: [State, IPC и сохранение данных](Contributor-State-and-IPC)
- Подробно про страницы, компоненты и визуальный слой: [UI-структура, страницы и визуальный слой](Contributor-UI-Structure)
- Сборка, CI, debug tools и release flow: [Сборка, диагностика и релизный цикл](Build-Diagnostics-and-Release)
- Практический домен: [Модуль Practice](Contributor-Practice-Module)
- Игровой домен: [Модуль Game](Contributor-Game-Module)
- Статистика и аналитика: [Модуль Stats](Contributor-Stats-Module)
- Настройки и пресеты: [Модуль Settings](Contributor-Settings-Module)
- Система расширений: [Модуль Addons and Mods](Contributor-Addons-Module)

## Плейсхолдеры под будущие схемы

> TODO image: вставить карту каталогов проекта и основных доменов

> TODO image: вставить схему разделения контекстов и потоков данных
