# Модуль Stats

Эта страница описывает статистический и аналитический слой приложения.

## Что входит в stats-domain

Главные файлы:

- `src/renderer/pages/StatsPage.tsx`
- `src/renderer/components/stats/*`
- `src/core/stats/utils.ts`
- части `core/practice/insights/*`
- части `core/motivation/records.ts`

## Задача stats-domain

Этот модуль не просто рисует графики. Он связывает:

- сырую историю сессий
- символьные статистики
- rhythm history
- агрегации по раскладке
- режимные фильтры
- records и comparison layer

## Как устроена `StatsPage.tsx`

Страница строит несколько уровней derived data:

- все history entries по layouts
- отфильтрованные history entries
- агрегированные char stats
- связанный rhythm layer
- chart data
- trend summaries
- worst keys
- selected session drilldown

Это хороший кандидат на дальнейший selector-layer refactor, поэтому при больших изменениях лучше не наращивать ещё один слой inline-логики прямо в странице.

## `core/stats/utils.ts`

Это центральный util-модуль статистики. Он отвечает за:

- labels и options
- форматирование timestamp
- scenario labels
- trend summary
- агрегацию char stats
- поиск matching rhythm session
- выбор worst keys

Если вам нужно изменить semantics отображения статистики, часто правильная точка входа находится именно здесь.

## Какие данные использует stats-domain

Основные источники:

- `progress.history`
- `progress.keyStats`
- `progress.practiceInsights`
- `progress.practiceRhythmHistory`

Это означает, что баг в stats может быть:

- настоящим багом агрегации
- багом сохранения
- следствием того, что upstream-модуль сохранил не тот shape данных

## Слои аналитики

### Session history

Базовый уровень: список попыток с фильтрами.

### Charts

Отдельный визуальный слой для:

- скорости
- точности
- прогресса по времени

### Keys section

Работает по char stats и показывает реальные проблемные клавиши.

### Insights section

Использует `practiceInsights` и related aggregate-структуры для более “умной” аналитики.

### Mode focus / records

Связан с `core/motivation/records.ts`, где уже строятся result comparisons, personal records и mode focus snapshots.

## Типичные ошибки при правках stats

### 1. Смешение raw data и UI view-model

Если утилита уже строит агрегат, не стоит повторять тот же reduce ещё и в компоненте.

### 2. Сломанные фильтры по режимам

После появления новых scenario labels и mode variations важно проверять, что фильтр всё ещё:

- показывает правильные записи
- не путает `test` и `sprint`
- не теряет practice scenarios

### 3. Неправильное сопоставление rhythm session

Rhythm-слой ищет соответствие по времени и контексту. Если менять эту логику неаккуратно, можно “подмешать” не тот session.

## Когда менять `core/stats/utils.ts`, а когда страницу

Меняйте `core/stats/utils.ts`, если:

- меняется логика агрегации
- меняются labels
- нужна новая reusable helper-функция

Меняйте страницу, если:

- это чисто layout/UI concern
- нужно переставить секции
- меняется порядок блоков или состояние раскрытия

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
