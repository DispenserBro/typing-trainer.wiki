# Модуль Settings

Эта страница помогает контрибьютору понять, где живут настройки пользователя и что нужно проверять при их изменении.

## Основные файлы

- `src/renderer/pages/SettingsPage.tsx`
- `src/renderer/components/settings/*`
- `src/renderer/contexts/AppContext.tsx`
- `src/shared/types/settings.ts`
- части `src/shared/types/electron.ts`

## Общая идея

Настройки вынесены в `AppSettingsContext`. Поэтому страницы и компоненты могут читать более узкий контекст, а запись настроек идёт более предсказуемым путём.

## `SettingsPage.tsx`

Страница в основном связывает данные и UI:

- берёт данные из `useAppSettings()`
- передаёт их в `SettingsGrid`
- подключает модальные окна
- выполняет reset-операции

Если нужно поменять конкретную группу настроек, чаще всего лучше идти в `components/settings/*`, а не в саму страницу.

## `SettingsGrid.tsx`

Собирает секции настроек:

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

## `UserSettings`

Базовые пользовательские настройки:

- визуальный стиль
- язык и раскладка
- экранная клавиатура
- accessibility
- onboarding state

Изменения в `UserSettings` обычно требуют правок в UI-карточках, save/load logic, import/export config и, возможно, mod settings overrides.

## `PracticeSettings`

Настройки практики:

- daily goals
- goal speed
- training mode
- content mode
- selected pack
- smart adaptation
- `noStepBack`

## Presets и mode profiles

Это разные механизмы:

- `customPresets` — пользовательские снимки интерфейсных настроек
- `modeProfiles` — preset-like состояние для конкретных режимов

При правках важно не смешать универсальный preset и mode-bound profile.

## Import/export config

Через `ExportPayload` могут проходить:

- settings
- practice settings
- mode practice settings
- custom presets
- custom practice packs
- themes

Если добавляется новый переносимый слой данных, решите, должен ли он импортироваться и экспортироваться, и не сломает ли это старые payload-файлы.

## Частые ошибки

- изменить defaults, но забыть normalisation для старого progress
- добавить настройку в UI, но забыть import/export
- хранить transient UI-флаги в settings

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
