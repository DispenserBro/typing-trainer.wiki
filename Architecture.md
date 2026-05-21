# Архитектура приложения

Короткая карта проекта: где что лежит и как данные проходят от Electron до React UI.

## Основные части

1. `data/` — базовые данные приложения.
2. `src/main` — Electron main process.
3. `src/main/preload.ts` — мост между main process и renderer.
4. `src/shared` — общие типы.
5. `src/core` — логика без React.
6. `src/renderer` — React UI.

## `data/`

В `data/` лежат данные, которые приложение читает при запуске:

- раскладки
- словари
- биграммы уроков
- встроенные practice content packs
- иконки
- примеры аддонов и модов

Это часть базовой конфигурации продукта, а не только картинки и файлы интерфейса.

## `src/main`

`src/main/main.ts` отвечает за:

- создание окна Electron
- чтение JSON-ресурсов
- диалоги импорта и экспорта
- сохранение `progress.json`
- сохранение пользовательских тем
- установку, удаление и переключение аддонов и модов

Здесь должна жить работа с файлами и IPC. Логику экранов лучше держать вне `main`.

## `src/main/preload.ts`

`preload.ts` публикует `window.api` через `contextBridge`.

Это основной путь общения React UI с main process. Если нужен новый доступ к файлам или системе, добавляйте его через IPC, `preload.ts` и общий тип.

## `src/shared`

`src/shared/types/*` хранит типы для:

- настроек
- практики
- прогресса
- мотивации
- игры
- IPC
- аддонов и модов

Эти типы помогают `main`, `renderer` и `core` говорить на одном языке.

## `src/core`

`src/core` хранит основную логику приложения без React-компонентов.

Главные папки:

- `core/practice`
- `core/game`
- `core/motivation`
- `core/addons`
- `core/stats`
- `core/home`
- `core/lessons`
- `core/achievements`

Такую логику проще тестировать, переиспользовать и проверять через debug-команды.

## `src/renderer`

`src/renderer` — пользовательский интерфейс на React.

Основные папки:

- `pages` — крупные экраны
- `components` — повторно используемые блоки
- `contexts` — состояние и действия для UI
- `hooks` — React-хуки
- `styles` — SCSS

## Запуск приложения

Упрощённый порядок:

1. Electron запускает `main`.
2. `main` создаёт окно и подключает `preload`.
3. React-приложение запускается в renderer.
4. `AppProvider` загружает layouts, words, progress, themes, addons, mods.
5. Аддоны добавляются к базовым каталогам.
6. Моды добавляют изменения во время работы приложения.
7. UI строится по итоговому состоянию.

> TODO image: вставить диаграмму startup flow: main -> preload -> AppProvider -> pages

## Состояние в renderer

`AppContext` хранит основные данные приложения: layouts, words, progress, game state, practice insights, achievements, active mode и действия.

`AppSettingsContext` отвечает за settings, practice settings, layout/language selection, темы, пресеты, импорт/экспорт конфигурации и mode profiles.

`AppExtensionsContext` отвечает за installed addons, installed mods и операции install/remove/toggle.

`AppUiContext` хранит быстро меняющееся UI-состояние: active char и preview-state клавиатуры. Это снижает лишние ререндеры во время печати.

## Запись `progress`

`progress` лучше обновлять через общий путь:

- `renderer/contexts/progressUpdate.ts`
- `appActionsPractice.ts`
- `appActionsStats.ts`
- `appActionsGame.ts`

Так проще держать `progressRef` синхронным, не делать лишние сохранения и централизовать вызов `window.api.saveProgress`.

## Аддоны и моды

Аддоны валидируются в main process, затем добавляются к каталогам через `addonMerger`. Они расширяют слова, уроки, темы, предметы, достижения и practice packs.

Моды читаются через main/preload, но выполняются в renderer через `modRunner`: мод вызывает методы `ModAPI`, затем приложение применяет итоговый `ModAPIState`.

## Debug

`src/debug` содержит CLI-проверки для практики, баланса игры и других внутренних сценариев. Этот слой помогает проверять логику без UI.

## Как читать код

Для изменения обычно удобнее идти по пользовательскому сценарию:

1. `page`
2. `context action / selector`
3. `core logic`
4. `shared type`
5. `main/preload`, если нужен IPC

## Что читать дальше

- Входная страница для разработчиков: [Для контрибьюторов приложения](Contributor-Guide)
- Практический порядок разработки и релизов: [Сборка, диагностика и релизный цикл](Build-Diagnostics-and-Release)
