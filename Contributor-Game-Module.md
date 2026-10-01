# Модуль Game

Эта страница помогает контрибьютору понять игровой режим `Typing Trainer`: где лежит логика, что хранится в состоянии и какие проверки важны после правок.

## Приключение на Phaser

По умолчанию `GamePage` монтирует `AdventurePage`; прежняя реализация доступна как `ClassicGamePage` через кнопку переключения.

- `shared/types/adventure.ts` — внутреннее состояние версии 1, необязательное `GameState.adventure`.
- `core/game/adventure.ts` — чистые переходы состояний, seeded-карта, намерения врагов, бой, награды и нормализация.
- `AdventureCanvas.tsx` — асинхронная загрузка Phaser 3.90 в чанке `game-engine`, жизненный цикл Game.
- `AdventureScene.ts` — процедурные текстуры, карта региона, персонажи, частицы, анимации, камера и звук.
- `AdventurePage.tsx` — доступный HTML-ввод, HUD, меню и сохранение через общий контекст.
- `debug/adventureDiagnostics.ts` — 360 полных кампаний и проверки сохранения через реальные нормализаторы.

Бой пошаговый: завершение слова двигает намерения. Phaser отвечает за сцену и обратную связь; его keyboard-плагин отключён. Подробные правила и ограничения — `typing-trainer/docs/game-adventure.md`. Новый режим хранится отдельно от `currentRun`, не переносит автоматически classic-модификаторы и не имитирует обычные тренировочные сессии. Публичный Mod API SDK не изменён.

Ниже описана классическая подсистема.

## Основные файлы

- `src/renderer/pages/GamePage.tsx`
- `src/renderer/components/game/*`
- `src/core/game/*`
- `src/shared/types/game.ts`
- части `src/core/motivation/*`

## `GamePage.tsx`

`GamePage` связывает почти весь игровой поток:

- печатную сессию уровня
- карту маршрута
- события
- награды босса
- инвентарь и экипировку
- battle system
- ghost run
- daily run
- игровые достижения
- result screen

Это чувствительный экран: небольшая правка может задеть бой, награды, карту или сохранение забега.

## Core-файлы

### `core/game/runUtils.ts`

Базовые настройки режима:

- `TOTAL_GAME_LEVELS`
- `BOSS_LEVEL_INTERVAL`
- `NORMAL_MIN_ACCURACY`
- `BOSS_MIN_ACCURACY`
- длины уровней
- reward labels

Сюда чаще всего смотрят при правках баланса верхнего уровня.

### `core/game/battleSystem.ts`

Боевая механика: враги, фазы боя, расчёт раунда, урон, криты и защита.

### `core/game/expedition.ts`

Регионы, восемь вариантов встреч и награды элиты/мини-боссов. Использует существующие event/effect/reward-типы без расширения публичной схемы. Вариант и предмет определяются ID узла; готовая встреча сохраняется в забеге.

### `core/game/gameEvents.ts`

Базовые и legacy-события: отдых, риск, тайник, магазин. Новые встречи карты собирает `expedition.ts`.

### `core/game/routes.ts`

Карта, узлы маршрута и выбор следующего шага игрока. Генератор назначает уровень по глубине колонки, сохраняет достижимость узлов и единственный финал. Карточки выбора в `GameRunMap.tsx` показывают следующие типы комнат.

### `core/game/items/*`

Каталог предметов, иконки, util-функции, редкость и доступ к item model.

### `core/game/itemSets.ts`

Сетовые бонусы предметов.

### `core/game/ghostRun.ts`

Сравнение текущего забега с ghost run.

### `core/game/dailyRun.ts`

Daily run: seed дня, история дневных попыток и начальное daily state.

## Важные типы

В `shared/types/game.ts` особенно полезны:

- `GameState`
- `GameRunState`
- `GameInventoryItem`
- `GameItemDefinition`
- `GameAchievementDefinition`
- `GameRunEventState`
- `GameRunRewardChoice`
- `GameRunMapState`
- `BattleState`

## Что хранит game state

- highest level
- inventory
- discovered items
- achievements
- equipped items
- current run
- ghost run
- daily run

Игровой модуль тесно связан с прогрессом, поэтому при правках важно следить за сохранением и загрузкой старых данных.

## Игровой цикл

Упрощённо:

1. игрок стартует забег
2. приложение генерирует уровень и текст
3. идёт печатная сессия
4. результат превращается в battle outcome
5. уровень завершается наградой или босс-логикой
6. обновляется run state
7. UI переходит к карте, событию, награде или следующему бою

## Где легко сломать баланс

- длины уровней
- требования по точности
- бонусы предметов
- частота и сила событий
- износ durable-предметов
- регенерация HP
- boss rewards

Если меняете эти места, прогоняйте `npm run diagnostics:game-balance`.

Команда проверяет 4 800 воспроизводимых боёв и 200 карт: связи без циклов, последовательность уровней, единственный финал, все варианты встреч, безопасную цену и сериализацию. Legacy-симуляция событий в отдельном разделе отчёта не заменяет проверку новой карты.

Формулы, ограничения и UI-checklist описаны в `typing-trainer/docs/game-expedition.md`. Частицы реализованы в `GameCombatBurst.tsx` через CSS; соблюдать настройки уменьшенной анимации. Пауза между фазами очищается при уходе/рестарте; активный текст не должен быть закрыт подсказкой сохранения.

## Где легко сломать сохранения

- `currentRun`
- перенос battle state между экранами
- normalisation game state
- reset inventory / reset progress
- daily run history
- ghost run replacement logic

## Связь с модами

Моды могут менять игровой опыт через:

- `api.items`
- `api.achievements`
- `api.rules`
- `api.events`

Поэтому изменения в игре стоит оценивать и с точки зрения расширяемости модами.

## Что проверять после правок

1. `npm run build`
2. `npm run diagnostics:game-balance`
3. ручной проход:
   - старт нового забега
   - бой
   - босс
   - награда
   - событие
   - сохранение и продолжение run

## Что читать дальше

- Архитектура: [Архитектура приложения](Architecture)
- Практический модуль: [Модуль Practice](Contributor-Practice-Module)
- Модуль расширений: [Модуль Addons and Mods](Contributor-Addons-Module)
