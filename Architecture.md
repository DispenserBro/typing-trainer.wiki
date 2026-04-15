# Архитектура приложения

Эта страница описывает, как проект устроен по слоям и как данные проходят через приложение.

## Архитектурная карта верхнего уровня

Проект можно читать как шесть основных слоёв:

1. `data` — статические ресурсы
2. `src/main` — Electron main process
3. `src/main/preload.ts` — безопасный мост между renderer и main
4. `src/shared` — общие типы
5. `src/core` — чистая доменная логика
6. `src/renderer` — React UI

## 1. data

В `data/` лежат ресурсы, которые приложение читает как исходные каталоги:

- раскладки
- словари
- биграммы уроков
- встроенные practice content packs
- иконки
- примеры аддонов и модов

Это не просто “assets” в визуальном смысле, а большая часть базовой конфигурации продукта.

## 2. main process

`src/main/main.ts` отвечает за:

- создание окна Electron
- чтение JSON-ресурсов
- диалоги импорта и экспорта
- сохранение `progress.json`
- сохранение пользовательских тем
- установку, удаление и переключение аддонов и модов

Main process — это файловый и IPC-слой, а не место для продуктовой UI-логики.

## 3. preload

`src/main/preload.ts` публикует `window.api` через `contextBridge`.

Это единственная официальная точка общения React-части с Electron main process. Любой новый файловый или системный capability лучше добавлять именно сюда, а не пытаться обойти preload.

## 4. shared types

`src/shared/types/*` — фундамент всей модели данных.

Здесь живут типы для:

- настроек
- практики
- прогресса
- мотивации
- игры
- IPC-контрактов
- аддонов и модов

## 5. core

`src/core` — доменная логика приложения. Это один из самых важных слоёв проекта.

Крупные подсистемы:

- `core/practice`
- `core/game`
- `core/motivation`
- `core/addons`
- `core/stats`
- `core/home`
- `core/lessons`
- `core/achievements`

Когда логика находится в `core`, а не в компоненте:

- её проще переиспользовать
- легче тестировать
- проще запускать в debug/diagnostics
- меньше шанс, что JSX превратится в “мини-движок”

## 6. renderer

`src/renderer` — это пользовательский интерфейс на React.

Основные подслои:

- `pages` — крупные экранные контейнеры
- `components` — повторно используемые визуальные блоки
- `contexts` — состояние приложения и доменные API для UI
- `hooks` — локальные реактовые механизмы
- `styles` — SCSS-слой интерфейса

## Поток запуска приложения

В упрощённом виде startup выглядит так:

1. Electron стартует `main`
2. `main` создаёт окно и подключает `preload`
3. React-приложение монтируется в renderer
4. `AppProvider` загружает layouts, words, progress, themes, addons, mods
5. аддоны вливаются в базовые каталоги
6. моды исполняются и дают runtime overrides
7. UI строится уже поверх объединённого состояния

> TODO image: вставить диаграмму startup flow: main -> preload -> AppProvider -> pages

## Как устроен state layer

### AppContext

Широкий доменный контекст, который держит:

- layouts
- words/ngram model
- progress
- game state
- practice insights
- achievement catalog
- active mode
- доменные action-функции

### AppSettingsContext

Узкий контекст для:

- settings
- practice settings
- layout/language selection
- тем
- пресетов
- импорта/экспорта конфигурации
- mode profiles

### AppExtensionsContext

Изолирует:

- installed addons
- installed mods
- install/remove/toggle операции

### AppUiContext

Содержит hot runtime UI-state:

- active char
- preview-state клавиатуры

Это сделано специально, чтобы быстрые обновления во время печати не тянули за собой лишние ререндеры тяжёлых экранов.

## Progress и write-path

Один из важных архитектурных принципов текущего проекта: `progress` нельзя обновлять хаотично из десятка мест.

Поэтому используется общий commit-path через:

- `renderer/contexts/progressUpdate.ts`
- `appActionsPractice.ts`
- `appActionsStats.ts`
- `appActionsGame.ts`

Это помогает:

- делать no-op guard
- синхронизировать `progressRef`
- централизовать persist-path в `window.api.saveProgress`

## Как работают аддоны и моды в архитектуре

### Аддоны

Аддоны валидируются в main process и затем в рантайме вливаются в каталоги через `addonMerger`.

Они расширяют:

- слова
- уроки
- темы
- предметы
- достижения
- practice packs

### Моды

Моды также читаются через main/preload, но исполняются в renderer через `modRunner`.

Их работа двухфазная:

1. мод вызывает методы `ModAPI`
2. приложение собирает итоговый `ModAPIState` и применяет accumulated effects

## Debug-слой

`src/debug` — отдельное пространство для CLI-диагностики.

Сейчас там есть инструменты для:

- практики
- игровых балансных сценариев
- дополнительных внутренних проверок

Этот слой полезен тем, что позволяет проверять доменную логику без UI.

## Почему проект лучше читать по вертикальным срезам

Если вы вносите изменение, почти всегда удобнее идти не “по папкам сверху вниз”, а по пользовательскому потоку:

- `page`
- `context action / selector`
- `core logic`
- `shared type`
- `main/preload`, если нужен IPC

## Что читать дальше

- Входная страница для разработчиков: [Для контрибьюторов приложения](Contributor-Guide)
- Практический workflow разработки и релизов: [Сборка, диагностика и релизный цикл](Build-Diagnostics-and-Release)
