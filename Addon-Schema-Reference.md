# Справочник по schema аддонов

Эта страница предназначена для тех, кто хочет не просто посмотреть пример аддона, а понимать его поля почти как reference-документацию.

## Полный верхнеуровневый шаблон

```json
{
  "manifestVersion": 1,
  "id": "my-addon",
  "name": "My Addon",
  "version": "1.0.0",
  "description": "Описание",
  "author": "Author",
  "minAppVersion": "2.3.0",
  "type": "content",
  "dependencies": ["some-mod-id"],
  "resources": {
    "words": [],
    "lessons": [],
    "layouts": [],
    "languages": [],
    "items": { "items": [] },
    "achievements": { "achievements": [] },
    "themes": { "themes": {} },
    "practicePacks": { "packs": [] }
  }
}
```

## Manifest-level поля

### `manifestVersion`

Тип: `number`

Назначение:

- версия схемы манифеста
- нужна для обратной и прямой совместимости

Практика:

- в текущем проекте используйте `1`
- не повышайте её самостоятельно “на будущее”

### `id`

Тип: `string`

Назначение:

- постоянный идентификатор аддона
- имя файла при установке
- ключ для зависимостей и обновлений

Требования:

- kebab-case
- лучше не менять после публикации

### `name`

Тип: `string`

Назначение:

- пользовательское имя в UI

### `version`

Тип: `string`

Назначение:

- версия аддона

Практика:

- используйте semver-подобный формат: `1.0.0`, `1.1.0`

### `description`

Тип: `string`, optional

Назначение:

- краткое описание в UI и документации

### `author`

Тип: `string`, optional

### `minAppVersion`

Тип: `string`, optional

Назначение:

- позволяет явно обозначить минимальную версию приложения, на которой аддон ожидается рабочим

### `type`

Тип: literal `"content"`

### `dependencies`

Тип: `string[]`, optional

Назначение:

- перечисляет ID модов, от которых зависит аддон

Важно:

- в текущем UI зависимость считается удовлетворённой, если нужный мод установлен и включён

## `resources.words`

Форма:

```json
{
  "words": [
    {
      "lang": "en",
      "words": ["function", "variable"]
    }
  ]
}
```

Поля:

- `lang`: ID языка
- `words`: массив слов

Рекомендации:

- избегайте дублей
- следите, чтобы словарь действительно соответствовал языку и целевой раскладке

## `resources.lessons`

Форма:

```json
{
  "lessons": [
    {
      "layoutId": "qwerty",
      "lessons": [
        {
          "id": "lesson-id",
          "name": "Lesson title",
          "keys": ["a", "s"],
          "section": "Section",
          "description": "Description",
          "type": "keys"
        }
      ]
    }
  ]
}
```

Поля блока:

- `layoutId`
- `lessons`

Практика:

- `id` урока должен быть стабильным и уникальным
- если уроки идут в существующую раскладку, проект добавит их в конец `lessonOrder`
- в merger section уроков дополнительно помечается через имя аддона

## `resources.layouts`

Позволяет добавить новую раскладку:

```json
{
  "layouts": [
    {
      "id": "my-layout",
      "layout": {}
    }
  ]
}
```

Это одна из самых сильных категорий расширения, потому что новая раскладка влияет почти на все режимы.

## `resources.languages`

Форма:

```json
{
  "languages": [
    {
      "language": {
        "id": "de",
        "label": "Deutsch"
      },
      "words": ["hallo", "welt"]
    }
  ]
}
```

Используйте, если хотите добавить новый язык, а не только расширить существующий словарь.

## `resources.items`

Форма:

```json
{
  "items": {
    "items": [
      {
        "id": "my-item",
        "name": "My item",
        "shortName": "Item",
        "description": "Description",
        "rarity": 1,
        "slotType": "trinket",
        "icon": "eye",
        "rewardKind": "simple",
        "effects": []
      }
    ]
  }
}
```

Обратите внимание:

- `rarity` сейчас ограничен значениями `1 | 2 | 3`
- `slotType` в текущей модели — `trinket`
- `rewardKind` — `simple` или `durable`

## `resources.achievements`

Форма:

```json
{
  "achievements": {
    "achievements": [
      {
        "id": "my-achievement",
        "name": "Achievement",
        "description": "Description",
        "category": "practice",
        "conditions": [
          { "type": "practice.sessionCompleted" }
        ]
      }
    ]
  }
}
```

Важно:

- если `category` не задан, загрузчик нормализует её в `game`
- `conditions` сериализованы и должны быть совместимы с achievement engine

## `resources.themes`

Форма:

```json
{
  "themes": {
    "themes": {
      "theme-id": {
        "bg": "#000000",
        "surface": "#111111",
        "surface2": "#222222",
        "text": "#ffffff",
        "subtext": "#aaaaaa",
        "accent": "#ff9900",
        "green": "#00cc66",
        "red": "#ff5555",
        "yellow": "#ffcc00"
      }
    }
  }
}
```

Поддерживаются и дополнительные optional поля темы:

- `fontSans`
- `fontMono`
- `radius`
- `radiusSm`
- `transitionSpeed`

## `resources.practicePacks`

Форма:

```json
{
  "practicePacks": {
    "packs": [
      {
        "id": "pack-id",
        "name": "Pack name",
        "description": "Pack description",
        "language": "en",
        "kind": "mixed",
        "items": ["one", "two", "three"]
      }
    ]
  }
}
```

Поля:

- `id`
- `name`
- `description`
- `language`
- `kind`
- `items`

`kind`:

- `words`
- `sentences`
- `mixed`

## Совместимость и практические ограничения

### Маленькие packs

Если `practicePack` короткий, приложение не сломается, но:

- вырастут повторы
- preflight будет чаще выдавать предупреждения
- длинные сценарии будут хуже подходить

### Конфликтующие ID

Merger старается не дублировать данные по `id`, поэтому конфликтующие идентификаторы могут привести к тому, что часть вашего контента просто не будет добавлена ожидаемым способом.

### Слишком большой scope аддона

Если аддон одновременно:

- добавляет новый язык
- новую раскладку
- темы
- предметы
- уроки

лучше особенно тщательно документировать его, потому что пользователь будет воспринимать его уже не как “маленький пак”, а как почти мини-DLC.

## Что хорошо приложить к опубликованному аддону

- короткое описание
- список ресурсов, которые он добавляет
- минимальную версию приложения
- 1-2 скриншота
- пример идеального режима использования

## Плейсхолдеры под изображения

> TODO image: вставить таблицу или схему всех ресурсов аддона

> TODO image: вставить annotated example JSON с подписями полей

## Что читать дальше

- Более практичный обзор: [Формат аддонов](Addon-Format)
- Скриптовые расширения: [Формат модов и Mod API](Mod-Format-and-ModAPI)
