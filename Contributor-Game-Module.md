# Модуль Game

Эта страница описывает игровой домен `Typing Trainer` для контрибьютора.

## Что входит в game-domain

Ключевые файлы:

- `src/renderer/pages/GamePage.tsx`
- `src/renderer/components/game/*`
- `src/core/game/*`
- `src/shared/types/game.ts`
- части `src/core/motivation/*`

## Что делает `GamePage.tsx`

`GamePage` — один из самых насыщенных экранов приложения. Он связывает:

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

Это один из главных кандидатов на осторожные правки: он функционально богат и потому чувствителен к регрессиям.

## Подсистемы game-core

### `core/game/runUtils.ts`

Базовые константы и utility-функции режима:

- `TOTAL_GAME_LEVELS`
- `BOSS_LEVEL_INTERVAL`
- `NORMAL_MIN_ACCURACY`
- `BOSS_MIN_ACCURACY`
- длины уровней
- reward labels

Это отправная точка для балансовых правок верхнего уровня.

### `core/game/battleSystem.ts`

Содержит боевую механику:

- враги
- фазы боя
- расчёт раунда
- урон, криты, защита

### `core/game/gameEvents.ts`

Генерирует событийные сценарии:

- отдых
- риск
- тайник
- магазин

### `core/game/routes.ts`

Карта, узлы маршрута и выбор следующего шага игрока.

### `core/game/items/*`

Каталог предметов, иконки, util-функции, редкость и доступ к item model.

### `core/game/itemSets.ts`

Логика сетовых бонусов.

### `core/game/ghostRun.ts`

Ghost-слой игрового режима, связанный с “призрачным” сравнением забегов.

### `core/game/dailyRun.ts`

Суточный цикл:

- seed дня
- история дневных попыток
- разрешение начального daily state

## Типы, которые важно знать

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

## Данные, которые хранит game state

Игровой слой хранит:

- highest level
- inventory
- discovered items
- achievements
- equipped items
- current run
- ghost run
- daily run

Из-за этого игровой модуль тесно связан с прогрессом и должен особенно аккуратно работать с сохранением.

## Как проходит игровой цикл

Упрощённо:

1. игрок стартует забег
2. приложение генерирует уровень и текст
3. идёт печатная сессия
4. результат переводится в battle outcome
5. уровень завершается обычной наградой или босс-логикой
6. обновляется run state
7. UI переходит к карте, событию, награде или следующему бою

## Места, где легко сломать баланс

- длины уровней
- требования по точности
- бонусы предметов
- частота и сила событий
- износ durable-предметов
- регенерация HP
- boss rewards

Если меняете хотя бы одно из этих мест, полезно прогонять `npm run diagnostics:game-balance`.

## Места, где легко сломать сохранения

- `currentRun`
- перенос battle state между экранами
- normalisation game state
- reset inventory / reset progress
- daily run history
- ghost run replacement logic

## Связь с модами

Game-domain — одна из главных целей модов, потому что через:

- `api.items`
- `api.achievements`
- `api.rules`
- `api.events`

можно сильно менять игровой опыт без прямой правки кода приложения.

Это значит, что contributor должен думать не только о “базовой игре”, но и о том, как изменения скажутся на модовой расширяемости.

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
