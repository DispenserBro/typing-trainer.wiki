# Модуль Settings

Эта страница описывает settings-domain, который сейчас уже вынесен в отдельный контекстный слой.

## Что входит в settings-domain

Основные файлы:

- `src/renderer/pages/SettingsPage.tsx`
- `src/renderer/components/settings/*`
- `src/renderer/contexts/AppContext.tsx`
- `src/shared/types/settings.ts`
- части `src/shared/types/electron.ts`

## Что важно архитектурно

Settings-domain уже выделен в отдельный `AppSettingsContext`, а не живёт целиком в широком `AppContext`.

Это значит:

- страницы и компоненты могут читать более узкий контекст
- изменения настроек меньше загрязняют основной state-layer
- write-path стал предсказуемее

## Что находится в `SettingsPage.tsx`

Страница в основном отвечает за wiring:

- берёт данные из `useAppSettings()`
- передаёт их в `SettingsGrid`
- подключает модальные окна
- выполняет reset-операции

Если вы хотите поменять конкретную группу настроек, чаще всего логичнее идти в `components/settings/*`, а не в саму страницу.

## `SettingsGrid.tsx`

Это layout-композиция секций настроек.

Она связывает карточки:

- язык
- раскладка
- speed unit
- cursor
- theme
- keyboard
- input
- text
- display
- accessibility
- presets
- mode profiles
- progress reset

## Что хранится в `UserSettings`

`UserSettings` — это базовый интерфейс пользовательских настроек. Он покрывает:

- визуальный стиль
- язык и раскладку
- экранную клавиатуру
- accessibility
- onboarding state

Изменения в этом интерфейсе обычно требуют синхронных правок:

- UI-карточек
- save/load logic
- import/export config
- возможно, mod settings overrides

## Что хранится в `PracticeSettings`

Это отдельный слой, хотя пользователь обычно воспринимает его тоже как “настройки”.

Он хранит:

- daily goals
- goal speed
- training mode
- content mode
- selected pack
- smart adaptation
- `noStepBack`

## Presets и mode profiles

Это два разных механизма:

- `customPresets` — пользовательские снимки интерфейсных настроек
- `modeProfiles` — привязка preset-like состояния к конкретным режимам

При правках легко перепутать их semantics, поэтому лучше всегда явно понимать, меняете ли вы:

- универсальный preset
- mode-bound profile

## Импорт и экспорт конфигурации

Через `ExportPayload` могут проходить:

- settings
- practice settings
- mode practice settings
- custom presets
- custom practice packs
- themes

Если добавляется новый переносимый слой данных, важно решить:

1. должен ли он экспортироваться
2. должен ли он импортироваться
3. не сломает ли это старые payload-файлы

## Типичные ошибки

### 1. Меняют defaults, но забывают normalisation

Если новое поле появляется только в type/defaults, но не учитывается при загрузке старого progress, начнутся undefined-сценарии.

### 2. Меняют settings UI, но забывают import/export

Пользователь будет думать, что настройка переносится, а по факту нет.

### 3. Мешают visual settings и runtime state

В settings-domain должны жить именно настройки, а не transient UI-флаги.

## Что проверять после правок

1. `npm run build`
2. ручной проход по `SettingsPage`
3. отдельно проверить:
   - смену языка
   - смену раскладки
   - тему
   - accessibility toggles
   - presets
   - mode profiles
   - export/import config

## Что читать дальше

- Общая архитектура: [Архитектура приложения](Architecture)
- Модуль Practice: [Модуль Practice](Contributor-Practice-Module)
