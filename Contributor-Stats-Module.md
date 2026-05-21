# Модуль Stats

Эта страница помогает контрибьютору понять статистику приложения: откуда берутся данные, где они собираются и что проверять после правок.

## Основные файлы

- `src/renderer/pages/StatsPage.tsx`
- `src/renderer/components/stats/*`
- `src/core/stats/utils.ts`
- части `core/practice/insights/*`
- части `core/motivation/records.ts`

## Задача модуля

Stats связывает:

- историю сессий
- статистику по символам
- rhythm history
- агрегаты по раскладке
- фильтры по режимам
- records и comparison layer

## `StatsPage.tsx`

Страница собирает данные для экрана:

- все history entries по layouts
- отфильтрованные history entries
- агрегированные char stats
- связанный rhythm layer
- chart data
- trend summaries
- worst keys
- selected session drilldown

Если правка добавляет много вычислений прямо в страницу, лучше вынести их в helper или selector.

## `core/stats/utils.ts`

Центральный util-модуль статистики. Он отвечает за:

- labels и options
- форматирование timestamp
- scenario labels
- trend summary
- агрегацию char stats
- поиск matching rhythm session
- выбор worst keys

Если меняется логика отображения статистики, часто начинать нужно здесь.

## Источники данных

- `progress.history`
- `progress.keyStats`
- `progress.practiceInsights`
- `progress.practiceRhythmHistory`

Баг в Stats может быть ошибкой агрегации, ошибкой сохранения или следствием того, что другой модуль сохранил данные в неожиданном виде.

## Основные блоки аналитики

- Session history: список попыток с фильтрами
- Charts: скорость, точность и прогресс по времени
- Keys section: проблемные клавиши по char stats
- Insights section: данные из `practiceInsights` и связанных агрегатов
- Mode focus / records: связь с `core/motivation/records.ts`

## Частые ошибки

- повторять в компоненте reduce, который уже есть в util-функции
- сломать фильтр режимов, особенно связь `test` и `sprint`
- неправильно сопоставить rhythm session по времени и контексту

## Когда менять utils, а когда страницу

Меняйте `core/stats/utils.ts`, если меняется агрегация, labels или нужна новая reusable helper-функция.

Меняйте страницу, если это только layout/UI: порядок блоков, раскрытие секций или расположение элементов.

## Что проверять после правок

1. `npm run build`
2. ручной проход по `StatsPage`
3. проверить:
   - смену периода
   - фильтр по режиму
   - переключение current/all layouts
   - session detail
   - chart rendering

## Что читать дальше

- Модуль Practice: [Модуль Practice](Contributor-Practice-Module)
- Модуль Settings: [Модуль Settings](Contributor-Settings-Module)
