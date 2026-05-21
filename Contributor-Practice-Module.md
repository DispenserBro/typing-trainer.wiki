# Модуль Practice

Эта страница помогает контрибьютору понять практические режимы: где строится текст, где идёт ввод и что проверять после изменений.

## Основные файлы

- `src/renderer/pages/PracticePage.tsx`
- `src/renderer/pages/TestPage.tsx`
- `src/renderer/pages/ChallengeModePage.tsx`
- `src/renderer/components/practice/*`
- `src/renderer/hooks/useTypingSession.ts`
- `src/core/practice/*`
- `src/shared/types/practice.ts`
- `src/shared/types/settings.ts`

## Режимы

На общем потоке построены:

- `practice-normal`
- `practice-rhythm`
- `sprint`
- `survival`
- `flawless`

Страницы выглядят по-разному, но генерация контента и часть результатов у них общие.

## Главные файлы

### `PracticePage.tsx`

Основной экран обычной практики. Здесь связаны:

- настройки практики
- прогресс раскладки
- custom packs
- preflight summary
- result feedback
- achievement toasts
- сравнение результатов
- обновление мотивации

Этот файл удобен, чтобы понять полный цикл практической сессии.

### `TestPage.tsx`

Историческое имя файла для режима `Спринт`. Показывает таймерный сценарий поверх общего practice-потока.

### `ChallengeModePage.tsx`

Общий контейнер для `survival` и `flawless`. Сюда стоит смотреть при изменении общих challenge-механик.

### `useTypingSession.ts`

Hook печатной сессии:

- позиция в тексте
- ошибки
- char stats
- таймер
- finish logic

Если ломается базовый ввод, часто причина здесь или рядом.

## Core-файлы

### `core/practice/contentPipeline.ts`

Главное место для логики контента:

- сценарии контента
- target word counts
- sentence ranges
- preflight summaries
- quality summaries для packs
- рекомендация подходящего режима
- генерация текста по content mode

Сюда обычно идут правки про различия `sprint` и `survival`, короткие packs и быстрые действия для пользователя.

### `core/practice/content.ts`

Генераторы pseudo-words, syllables, sentences и content pack text.

### `core/practice/engine.ts`

Генерация и адаптация базовой практики по символам, слабым местам и словарям.

### `core/practice/feedback.ts`

Послесессионная обратная связь: weakest chars, unlock progress и feedback summary.

### `core/practice/insights/*`

Аналитика практики: символьные агрегаты, биграммы, rhythm insights, merge/delta helpers.

## Важные типы

В `shared/types/practice.ts`:

- `PracticeContentScenarioId`
- `PracticeContentPack`
- `PracticeContentPackQualitySummary`
- `PracticeContentPackPreflightSummary`
- `HistoryEntry`
- `PracticeRhythmSessionEntry`
- `LayoutPracticeInsights`

В `shared/types/settings.ts`:

- `PracticeSettings`
- `ModePracticeSettings`
- `PracticeContentMode`
- `PracticeTrainingMode`

## Поток практической сессии

1. страница выбирает тип материала и сценарий
2. код подготовки собирает текст
3. `useTypingSession` запускает ввод
4. после завершения считается результат
5. сохраняются history и char stats
6. обновляются insights и rhythm history
7. обновляется мотивационный блок
8. экран показывает результат, сравнение и прогресс

> TODO image: вставить sequence diagram практической сессии

## Частые ошибки

- изменить UI, но забыть обновить shared types
- поправить один режим и не проверить остальные
- держать слишком много вычислений прямо в JSX
- писать progress напрямую вместо готовых действий

## Что проверять после изменений

1. `npm run build`
2. `npm run diagnostics:practice`
3. быстрый ручной проход по:
   - обычной практике
   - ритм-практике
   - спринту
   - survival
   - flawless

## С чем связан модуль

- `Stats`
- `Motivation`
- `Settings`
- `Addons` и `practice packs`

Если меняется подготовка текста, обычно стоит проверить сравнение результатов, статистику и импортируемые наборы.

## Что читать дальше

- Общая архитектура: [Архитектура приложения](Architecture)
- Слой статистики: [Модуль Stats](Contributor-Stats-Module)
- Слой настроек: [Модуль Settings](Contributor-Settings-Module)
