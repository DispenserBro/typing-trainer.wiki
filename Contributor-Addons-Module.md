# Модуль Addons and Mods

Эта страница описывает extension-layer проекта с точки зрения контрибьютора приложения, а не автора конкретного аддона или мода.

## Что входит в extension-layer

Основные файлы:

- `src/main/main.ts`
- `src/main/preload.ts`
- `src/shared/types/addon.ts`
- `src/shared/types/electron.ts`
- `src/core/addons/addonLoader.ts`
- `src/core/addons/modLoader.ts`
- `src/core/addons/addonMerger.ts`
- `src/core/addons/modApi.ts`
- `src/core/addons/modRunner.ts`
- `src/renderer/pages/AddonsPage.tsx`

## Разделение ответственности

### Main process

В main process живут:

- scan/install/remove/toggle для аддонов
- scan/install/remove/toggle/readScript для модов
- файловые операции и registry persistence

### Preload

Публикует безопасный мост `window.api`, чтобы renderer не работал с файловой системой напрямую.

### Renderer

Показывает UI для:

- установки
- удаления
- включения/выключения
- отображения ресурсов, permissions и зависимостей

### Core

Содержит:

- валидацию
- merger
- runtime mod API
- исполнение модов

## `addonLoader.ts`

Ключевые обязанности:

- валидация JSON-манифеста аддона
- чтение и сохранение registry
- сканирование каталога `addons/`
- установка из JSON-строки
- toggle/remove

Важно:

- аддон хранится как единичный JSON-файл
- registry хранит минимальную информацию, а не весь manifest

## `modLoader.ts`

Ключевые обязанности:

- валидация `manifest.json`
- сканирование подкаталогов `mods/`
- установка мода из папки
- копирование `.js`-файлов entry-layer
- toggle/remove
- чтение entry script по mod id

Текущее ограничение, которое стоит помнить: loader копирует `.js`, а не TypeScript-исходники.

## `addonMerger.ts`

Это важный pure-layer, который расширяет базовые каталоги приложения.

Он умеет вливать:

- слова
- раскладки и языки
- уроки
- предметы
- достижения
- темы
- practice packs

Из-за того, что merger — чистый слой без fs, его удобно править и легче тестировать отдельно.

## `modApi.ts`

Определяет:

- permission-aware sub-APIs
- `ModAPIState`
- фабрику `createModAPI`

Это главный контракт между внутренностями приложения и внешним JS-кодом модов.

## `modRunner.ts`

Исполняет включённые моды:

- читает entry script
- создаёт API
- запускает код
- собирает ошибки
- возвращает accumulated `ModAPIState`

Если моды “вдруг перестали работать”, одна из первых точек проверки — именно runner.

## `AddonsPage.tsx`

UI-слой показывает:

- установленные аддоны и моды
- permissions
- resource tags
- missing dependencies
- toggle/remove actions

Это не просто “страница списка”, а важный trust-layer для пользователя.

## Типичные contributor-задачи в extension-layer

- добавить новый тип ресурса в аддон
- расширить `ModAPI`
- изменить validation rules
- улучшить отображение permissions
- добавить richer dependency resolution

## Что легко сломать

### 1. Совместимость манифестов

Даже маленькое изменение поля может сделать старые аддоны или моды невалидными.

### 2. Packaging

Main process импортирует `../core/addons`, поэтому packaged app должен содержать `dist/core/**`.

### 3. UI-ожидания пользователя

Если permission или dependency logic меняется, UI обязан это честно показать.

### 4. Merge semantics

Нужно понимать, ресурс:

- добавляется
- заменяется
- игнорируется при конфликте

и документировать именно эту semantics.

## Что проверять после правок

1. `npm run build`
2. ручная проверка страницы `Аддоны`
3. smoke test:
   - установка аддона
   - включение/выключение аддона
   - установка мода
   - включение/выключение мода
   - проверка зависимостей
4. packaged build, если правился main/preload/packaging

## Что читать дальше

- Для авторов расширений: [Аддоны и моды: обзор](Addons-and-Mods-Overview)
- Архитектура: [Архитектура приложения](Architecture)
