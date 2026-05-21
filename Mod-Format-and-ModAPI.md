# Формат модов и Mod API

Мод — это расширение с JavaScript-кодом. Он может менять правила, добавлять панели, реагировать на события и регистрировать новые режимы.

Если вам нужно только добавить слова, уроки или тему, лучше сделать аддон. Мод нужен тогда, когда без кода не обойтись.

## Структура папки мода

Минимальная структура:

```text
my-mod/
├── manifest.json
└── index.js
```

Пользователь устанавливает мод, выбирая `manifest.json`.

Текущий установщик копирует `.js`-файлы из папки мода, поэтому `entry` и связанные файлы должны быть JavaScript-файлами.

## Минимальный `manifest.json`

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

## Обязательные поля

В `src/core/addons/modLoader.ts` обязательны:

- `manifestVersion`;
- `id`;
- `name`;
- `version`;
- `type`;
- `entry`;
- `permissions`.

`type` должен быть:

```json
"type": "mod"
```

## Дополнительные поля

Полезные необязательные поля:

- `description`;
- `author`;
- `minAppVersion`;
- `dependencies`.

## `permissions`

`permissions` показывают, что мод собирается менять.

Доступные значения:

- `sections`;
- `settings`;
- `items`;
- `achievements`;
- `rules`;
- `ui`;
- `events`;
- `words`;
- `lessons`;
- `i18n`;
- `modes`.

Если указать неизвестное значение, манифест считается неправильным.

## Что означает каждое разрешение

- `sections` — скрывать и возвращать разделы бокового меню;
- `settings` — временно менять настройки;
- `items` — добавлять, удалять и заменять игровые предметы;
- `achievements` — добавлять, удалять и заменять достижения;
- `rules` — менять правила приложения;
- `ui` — добавлять панели и CSS;
- `events` — подписываться на события;
- `words` — менять активный набор слов;
- `lessons` — добавлять и менять уроки;
- `i18n` — добавлять переводы интерфейса;
- `modes` — добавлять новые режимы или страницы.

## Как запускается мод

Упрощённо процесс такой:

1. Приложение берёт список установленных модов.
2. Оставляет только включённые.
3. Читает файл, указанный в `entry`.
4. Создаёт объект `api`.
5. Запускает код мода.
6. Если `module.exports` — функция, она вызывается с `api`.

Типичный `index.js`:

```js
module.exports = function (api) {
  api.log.info('My mod loaded');
  api.rules.set('game.baseLives', 1);
};
```

## События

Через `api.events` мод может реагировать на события приложения:

- `sessionStart`;
- `sessionFinish`;
- `keyPress`;
- `modeSwitch`;
- `settingChange`;
- `lessonComplete`;
- `gameStateChange`.

Подписываться можно только на известные события.

## `ModAPI`

Ниже перечислены основные методы, доступные моду. Чтобы использовать группу методов, добавьте соответствующее значение в `permissions`.

Для авторов публичных модов доступен `@typing-trainer/sdk`: он экспортирует полный TypeScript-контракт `ModAPI`, manifest builders и validators. Runtime-файл мода не должен импортировать SDK; SDK используется на этапе сборки пакета.

### `api.sections`

- `disable(sectionId)`;
- `enable(sectionId)`;
- `getDisabled()`.

### `api.settings`

- `override(key, value)`;
- `removeOverride(key)`;
- `get(key)`.

### `api.items`

- `add(item)`;
- `remove(itemId)`;
- `replace(itemId, item)`;
- `getAll()`.

### `api.achievements`

- `add(achievement)`;
- `remove(achievementId)`;
- `replace(achievementId, achievement)`;
- `getAll()`.

### `api.rules`

- `set(ruleId, value)`;
- `remove(ruleId)`;
- `get(ruleId)`.

Сейчас поддерживаются такие `ruleId`:

- `game.baseHp`;
- `game.baseLives`.

Неизвестное правило или значение неподходящего типа не применяется.

### `api.events`

- `on(event, handler)`;
- `off(event, handler)`.

`handler` должен быть функцией.

### `api.i18n` и locale-файлы

Разрешение `i18n` нужно не только для `api.i18n.registerLocale(...)`, но и для declarative locale resources в папках `locales/` или `i18n/`. Если мод кладёт туда `.json` или `.po` файлы без permission `i18n`, приложение не применит эти переводы.

### `api.words`

- `add(words)`;
- `remove(words)`;
- `getAll()`.

`add(...)` и `remove(...)` принимают массив строк. Пробелы по краям убираются, пустые строки и дубли внутри одного вызова отбрасываются.

### `api.lessons`

- `add(layoutId, lessons)`;
- `remove(layoutId, lessonIds)`;
- `replace(layoutId, lessonId, lesson)`;
- `getAll(layoutId)`.

Для урока нужны непустые `id` и `name`, а `keys` должен быть массивом строк.

### `api.ui`

- `registerPanel(panel)`;
- `removePanel(panelId)`;
- `injectCSS(css)`.

Поддерживаемые места вставки панели:

- `page-top`;
- `page-bottom`;
- `overlay`.

Панели нужны непустые `id`, `location` и строковое поле `html`.

### `api.modes`

- `register(mode)`;
- `unregister(modeId)`.

Режиму нужны непустые `id` и `label`, строковые `icon` и `html`. Поле `group` может быть только `top` или `bottom`.

### `api.log`

- `info(message)`;
- `warn(message)`;
- `error(message)`.

## Как изменения мода применяются

Мод вызывает методы `api`, а приложение собирает результат и применяет его к интерфейсу и данным.

Если несколько модов меняют одну и ту же область, итог зависит от того, какие моды включены вместе. Поэтому лучше делать моды небольшими и понятными: один мод — одна идея.

## Безопасность простыми словами

Мод запускает JavaScript. Ставьте моды из источников, которым доверяете.

`permissions` не делают мод “безопасным автоматически”, но помогают увидеть, что он собирается менять.

Если мод не указал нужное разрешение, соответствующий вызов `api` будет заблокирован.

## Примеры в проекте

Полезные файлы:

- `data/mods/hardcore-mode/manifest.json`;
- `data/mods/hardcore-mode/index.js`;
- `src/core/addons/modApi.ts`;
- `src/core/addons/modRunner.ts`.

## Плейсхолдеры под изображения

> TODO image: вставить схему жизненного цикла загрузки мода

> TODO image: вставить скриншот карточки мода с permissions в UI

## Что читать дальше

- Общее сравнение аддонов и модов: [Аддоны и моды: обзор](Addons-and-Mods-Overview)
- Контентные расширения без кода: [Формат аддонов](Addon-Format)
