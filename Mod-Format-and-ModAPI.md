# Формат модов и Mod API

Эта страница описывает, как устроены моды в `Typing Trainer`: формат манифеста, структура папки, permissions, жизненный цикл загрузки и доступный `ModAPI`.

## Что такое мод

Мод — это расширение со скриптовой логикой. В отличие от аддона, мод может выполнять JavaScript-код и менять поведение приложения.

По текущим типам:

- манифест должен иметь `type: "mod"`
- внутри обязательно должна быть `entry`-точка
- мод работает только с теми возможностями, которые явно перечислены в `permissions`

## Структура папки мода

Минимальная структура:

```text
my-mod/
├── manifest.json
└── index.js
```

Пользователь устанавливает мод, выбирая именно `manifest.json`.

## Формат manifest.json

Минимальный пример:

```json
{
  "manifestVersion": 1,
  "id": "my-mod",
  "name": "My Mod",
  "version": "1.0.0",
  "type": "mod",
  "entry": "index.js",
  "permissions": ["rules"]
}
```

### Обязательные поля

По валидатору `src/core/addons/modLoader.ts` обязательны:

- `manifestVersion`
- `id`
- `name`
- `version`
- `type`
- `entry`
- `permissions`

### Необязательные поля

- `description`
- `author`
- `minAppVersion`
- `dependencies`

## Разрешения модов

Список permissions по текущему проекту:

- `sections`
- `settings`
- `items`
- `achievements`
- `rules`
- `ui`
- `events`
- `words`
- `lessons`
- `modes`

### Что означает каждое permission

- `sections` — скрывать и возвращать разделы сайдбара
- `settings` — временно переопределять пользовательские настройки
- `items` — добавлять, удалять и заменять игровые предметы
- `achievements` — добавлять, удалять и заменять достижения
- `rules` — менять декларативные правила приложения
- `ui` — регистрировать панели и внедрять CSS
- `events` — подписываться на события приложения
- `words` — менять активный словарный пул
- `lessons` — добавлять и менять уроки
- `modes` — регистрировать новые режимы/страницы

## Как исполняется мод

По текущему `modRunner.ts` процесс такой:

1. приложение получает список установленных модов
2. отбирает только включённые моды
3. через IPC читает entry-script
4. создаёт `ModAPI`
5. выполняет код через `new Function(...)`
6. если `module.exports` — функция, она вызывается с `api`

Типичный entry-файл:

```js
module.exports = function (api) {
  api.log.info('My mod loaded');
  api.rules.set('game.baseLives', 1);
};
```

## События

Проект объявляет следующие события для `api.events`:

- `sessionStart`
- `sessionFinish`
- `keyPress`
- `modeSwitch`
- `settingChange`
- `lessonComplete`
- `gameStateChange`

## Подробно про ModAPI

### `api.sections`

- `disable(sectionId)`
- `enable(sectionId)`
- `getDisabled()`

### `api.settings`

- `override(key, value)`
- `removeOverride(key)`
- `get(key)`

### `api.items`

- `add(item)`
- `remove(itemId)`
- `replace(itemId, item)`
- `getAll()`

### `api.achievements`

- `add(achievement)`
- `remove(achievementId)`
- `replace(achievementId, achievement)`
- `getAll()`

### `api.rules`

- `set(ruleId, value)`
- `remove(ruleId)`
- `get(ruleId)`

### `api.events`

- `on(event, handler)`
- `off(event, handler)`

### `api.words`

- `add(words)`
- `remove(words)`
- `getAll()`

### `api.lessons`

- `add(layoutId, lessons)`
- `remove(layoutId, lessonIds)`
- `replace(layoutId, lessonId, lesson)`
- `getAll(layoutId)`

### `api.ui`

- `registerPanel(panel)`
- `removePanel(panelId)`
- `injectCSS(css)`

Поддерживаемые места вставки панели по текущему проекту:

- `sidebar-top`
- `sidebar-bottom`
- `page-top`
- `page-bottom`
- `overlay`

### `api.modes`

- `register(mode)`
- `unregister(modeId)`

### `api.log`

- `info(message)`
- `warn(message)`
- `error(message)`

## Как моды влияют на приложение

`ModAPI` не меняет всё мгновенно напрямую. Вместо этого моды накапливают изменения в общем `ModAPIState`, после чего приложение применяет накопленные эффекты.

Это означает, что:

- несколько модов могут менять один и тот же домен
- итоговое состояние зависит от совокупного применения модов
- мод лучше проектировать как небольшой, предсказуемый слой поверх основной логики

## Безопасность и ограничения

- Мод — это исполняемый JavaScript.
- Пользователь должен доверять источнику мода.
- Наличие permission в манифесте не делает мод безопасным автоматически, но помогает честно показать зону влияния.
- Если permission не выдан, соответствующее действие будет заблокировано guard-логикой.

## Reference-файлы в проекте

Полезные примеры и точки входа:

- `data/mods/hardcore-mode/manifest.json`
- `data/mods/hardcore-mode/index.js`
- `src/core/addons/modApi.ts`
- `src/core/addons/modRunner.ts`

## Плейсхолдеры под изображения

> TODO image: вставить схему жизненного цикла загрузки мода

> TODO image: вставить скриншот карточки мода с permissions в UI

## Что читать дальше

- Общее сравнение аддонов и модов: [Аддоны и моды: обзор](Addons-and-Mods-Overview)
- Контентные расширения без кода: [Формат аддонов](Addon-Format)
