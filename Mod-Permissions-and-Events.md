# Разрешения и события модов

Эта страница подробно разбирает permission-модель модов и объясняет, как она соотносится с `ModAPI`.

## Зачем у модов есть permissions

Permission-модель нужна по двум причинам:

1. пользователю проще понять зону влияния мода до включения
2. рантайм может блокировать вызовы, если мод пытается использовать недоступный поддомен API

Это не полный security sandbox, но это важный слой прозрачности и контроля.

## Permission-by-permission reference

### `sections`

Открывает доступ к:

- `api.sections.disable(sectionId)`
- `api.sections.enable(sectionId)`
- `api.sections.getDisabled()`

Подходит для:

- скрытия стандартных разделов
- включения/отключения навигационных элементов

### `settings`

Открывает доступ к:

- `api.settings.override(...)`
- `api.settings.removeOverride(...)`
- `api.settings.get(...)`

Подходит для:

- временного runtime-переопределения пользовательских настроек
- модов “жёсткого режима”
- accessibility/visual overrides

### `items`

Открывает доступ к:

- `api.items.add(...)`
- `api.items.remove(...)`
- `api.items.replace(...)`
- `api.items.getAll()`

Подходит для:

- новых предметов
- ребаланса существующих
- специальных reward pools

### `achievements`

Открывает доступ к:

- `api.achievements.add(...)`
- `api.achievements.remove(...)`
- `api.achievements.replace(...)`
- `api.achievements.getAll()`

### `rules`

Открывает доступ к:

- `api.rules.set(...)`
- `api.rules.remove(...)`
- `api.rules.get(...)`

Это один из самых мощных permissions, потому что через rule overrides можно менять поведение систем, не переписывая UI напрямую.

### `ui`

Открывает доступ к:

- `api.ui.registerPanel(...)`
- `api.ui.removePanel(...)`
- `api.ui.injectCSS(...)`

Используйте его осторожно. Даже если технически можно внедрять HTML и CSS, UI-мод быстрее всего начинает конфликтовать с будущими версиями приложения.

### `events`

Открывает доступ к:

- `api.events.on(...)`
- `api.events.off(...)`

Полезен для:

- логирования
- реакции на завершение сессии
- построения модовой мета-логики

### `words`

Открывает доступ к:

- `api.words.add(...)`
- `api.words.remove(...)`
- `api.words.getAll()`

### `lessons`

Открывает доступ к:

- `api.lessons.add(...)`
- `api.lessons.remove(...)`
- `api.lessons.replace(...)`
- `api.lessons.getAll(...)`

### `modes`

Открывает доступ к:

- `api.modes.register(...)`
- `api.modes.unregister(...)`

Это permission для действительно “широких” модов, которые хотят добавить отдельную страницу или новый раздел в сайдбар.

## События модов

Текущие типы событий:

- `sessionStart`
- `sessionFinish`
- `keyPress`
- `modeSwitch`
- `settingChange`
- `lessonComplete`
- `gameStateChange`

## Как проект обращается с событиями

В `ModAPIState` события накапливаются как набор обработчиков:

- ключ — имя события
- значение — `Set` обработчиков

Это означает, что несколько модов могут подписываться на одни и те же события, а приложение затем исполняет их как совокупный набор.

## Пример мода с несколькими permissions

```json
{
  "manifestVersion": 1,
  "id": "hardcore-mode",
  "name": "Hardcore Mode",
  "version": "1.0.0",
  "type": "mod",
  "entry": "index.js",
  "permissions": ["items", "achievements", "rules", "events"]
}
```

Что это означает practically:

- мод может менять предметы
- может добавлять достижения
- может менять правила
- может реагировать на события
- но не может, например, скрывать разделы или регистрировать новые режимы без дополнительных permissions

## Как выбирать permissions разумно

Хорошая практика:

- брать минимально необходимый набор
- не запрашивать `ui` или `modes`, если мод можно реализовать через `rules` и `events`
- не просить `settings`, если нужно только изменить один rule override

## Когда лучше сделать аддон, а не мод

Если вам не нужны:

- события
- runtime-логика
- HTML/CSS injection
- новые режимы

то почти всегда лучше делать аддон. Это проще для пользователя и стабильнее в будущем.

## Потенциально рискованные permissions

Наиболее чувствительные:

- `ui`
- `settings`
- `rules`
- `modes`

Не потому что они “запрещены”, а потому что они сильнее всего меняют поведение приложения и чаще ломаются после внутренних рефакторингов.

## Плейсхолдеры под изображения

> TODO image: вставить таблицу permissions -> методы API

> TODO image: вставить схему event flow для модов

## Что читать дальше

- Базовый модовый справочник: [Формат модов и Mod API](Mod-Format-and-ModAPI)
- Контентные расширения: [Формат аддонов](Addon-Format)
