# Модуль Practice

Эта страница описывает practice-domain с точки зрения контрибьютора: какие файлы в нём ключевые, где находится product logic, как меняется поведение режимов и куда лучше вносить правки.

## Что входит в practice-domain

Практический слой в проекте — это не одна страница, а несколько уровней:

- `src/renderer/pages/PracticePage.tsx`
- `src/renderer/pages/TestPage.tsx`
- `src/renderer/pages/ChallengeModePage.tsx`
- `src/renderer/components/practice/*`
- `src/renderer/hooks/useTypingSession.ts`
- `src/core/practice/*`
- `src/shared/types/practice.ts`
- `src/shared/types/settings.ts`

## Какие режимы входят в practice-family

Сейчас на одном общем pipeline завязаны:

- `practice-normal`
- `practice-rhythm`
- `sprint`
- `survival`
- `flawless`

Это важно помнить: визуально страницы разные, но data/content-поток у них частично общий.

## Главные файлы домена

### `PracticePage.tsx`

Основной экран обычной практики. Здесь связываются:

- настройки практики
- прогресс раскладки
- custom packs
- preflight summary
- result feedback
- achievement toasts
- сравнение результатов
- обновление мотивации

Это хороший файл для понимания “полного цикла” практической сессии.

### `TestPage.tsx`

Несмотря на историческое имя файла, это экран режима `Спринт`.

Он показывает, как общий practice pipeline может быть обёрнут в таймерный сценарий с собственным UX.

### `ChallengeModePage.tsx`

Общий контейнер для:

- `survival`
- `flawless`

Это важная точка, если нужно менять общие challenge-механики без дублирования.

### `useTypingSession.ts`

Низкоуровневый hook, который управляет печатной сессией:

- позиция в тексте
- ошибки
- char stats
- таймер
- finish logic

Если ломается ощущение базового ввода, часто проблема именно здесь или рядом.

## Core-подсистема practice

### `core/practice/contentPipeline.ts`

Один из главных файлов домена.

Отвечает за:

- сценарии контента
- target word counts
- sentence ranges
- preflight summaries
- quality summaries для packs
- рекомендацию подходящего режима
- генерацию текста по content mode

Если нужно менять:

- как отличается `sprint` от `survival`
- когда pack считается коротким
- какие быстрые действия предлагаются пользователю

то почти наверняка правки нужны именно здесь.

### `core/practice/content.ts`

Ниже уровнем занимается самими генераторами:

- pseudo-words
- syllables
- sentences
- content pack text

### `core/practice/engine.ts`

Здесь живёт генерация и адаптация базовой практики на символах, слабых местах и словарях.

### `core/practice/feedback.ts`

Отвечает за послесессионную обратную связь:

- weakest chars
- unlock progress
- feedback summary

### `core/practice/insights/*`

Отвечает за:

- символьные агрегаты
- биграммы
- rhythm insights
- merge/delta helpers

## Типы, которые важно знать

В `shared/types/practice.ts` особенно важны:

- `PracticeContentScenarioId`
- `PracticeContentPack`
- `PracticeContentPackQualitySummary`
- `PracticeContentPackPreflightSummary`
- `HistoryEntry`
- `PracticeRhythmSessionEntry`
- `LayoutPracticeInsights`

В `shared/types/settings.ts` важны:

- `PracticeSettings`
- `ModePracticeSettings`
- `PracticeContentMode`
- `PracticeTrainingMode`

## Как проходит одна практика-сессия

Упрощённый поток:

1. страница выбирает content mode и scenario
2. pipeline строит текст
3. `useTypingSession` запускает ввод
4. после завершения считается результат
5. сохраняются history и char stats
6. обновляются insights и rhythm history
7. обновляется motivation layer
8. UI показывает feedback, comparison и mastery summary

> TODO image: вставить sequence diagram практической сессии

## Где чаще всего ошибаются при правках

### 1. Меняют только UI, забывая про shared types

Если добавлен новый content mode или новое поле сценария, но типы не обновлены, регрессия потом вылезает в другом месте.

### 2. Правят одну страницу, забывая про другие режимы

Поскольку `Practice`, `Sprint`, `Survival`, `Flawless` используют общий pipeline, изменение в генерации или preflight нужно сверять на всех сценариях.

### 3. Слишком много логики держат в JSX

Если правка превращает страницу в длинный набор `useMemo/filter/reduce`, почти всегда лучше вынести её в selector или helper.

### 4. Ломают сохранение progress через прямые записи

Для истории, stats и rhythm-слоя лучше идти через существующие action-слои и commit-path.

## Что проверять после изменений

Минимально:

1. `npm run build`
2. `npm run diagnostics:practice`
3. ручной smoke-проход по:
   - обычной практике
   - ритм-практике
   - спринту
   - survival
   - flawless

## С чем связан этот модуль

Практика тесно связана с:

- `Stats`
- `Motivation`
- `Settings`
- `Addons` и `practice packs`

Если меняется content-pipeline, очень часто нужно проверить и result comparison, и статистику, и импортируемые packs.

## Что читать дальше

- Общая архитектура: [Архитектура приложения](Architecture)
- Слой статистики: [Модуль Stats](Contributor-Stats-Module)
- Слой настроек: [Модуль Settings](Contributor-Settings-Module)
