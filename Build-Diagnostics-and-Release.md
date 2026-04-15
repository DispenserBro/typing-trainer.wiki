# Сборка, диагностика и релизный цикл

Эта страница описывает рабочий цикл сборки `Typing Trainer`, доступные debug-инструменты и текущую release-механику.

## Основные npm-команды

По текущему `package.json` доступны:

### Сборка

```bash
npm run build
```

Делает:

- `build:main`
- `build:renderer`

### Полная пересборка

```bash
npm run rebuild
```

### Локальный запуск

```bash
npm start
```

или

```bash
npm run dev
```

## Как устроена сборка

### main build

```bash
npm run build:main
```

Собирает:

- `src/main`
- `src/shared`

через `tsconfig.json`.

### renderer build

```bash
npm run build:renderer
```

Собирает React UI через `webpack.config.js`.

## Debug-инструменты

Проект уже содержит отдельный debug-модуль в `src/debug`.

### Практическая диагностика

```bash
npm run diagnostics:practice
```

### Диагностика баланса игры

```bash
npm run diagnostics:game-balance
```

Обе команды используют `tsconfig.debug.json` и запускают CLI entrypoints из `dist-debug`.

## Папки артефактов

Текущие рабочие папки проекта:

- `dist/` — обычная сборка приложения
- `dist-debug/` — debug CLI tooling
- `dist-build/` — упаковочные артефакты electron-builder

## Пакетирование

Для упаковки сейчас используются:

```bash
npm run build:win
```

```bash
npm run build:linux
```

По `package.json` настроены цели:

- Windows: `nsis`
- Linux: `AppImage`, `deb`, `rpm`

## CI и релизы

Workflow находится в:

- `.github/workflows/build.yml`

Что делает workflow:

- запускается на теги `v*`
- также может запускаться вручную
- собирает Windows и Linux артефакты
- загружает артефакты в GitHub Actions
- при запуске по тегу публикует GitHub Release

## Практический релизный цикл

Текущий репозиторий уже использует релизные и пре-релизные заметки в папке `pre-releases/`.

Для contributor workflow это означает:

- до тега полезно собирать заметки по изменениям
- после проверки артефактов выпускать тег `vX.Y.Z`
- CI подхватывает тег и публикует релизные бинарники

## Что проверять перед упаковкой

Минимальный чек-лист:

1. `npm run build`
2. `npm run diagnostics:practice`
3. при изменениях игры — `npm run diagnostics:game-balance`
4. быстрый ручной smoke-проход по основным режимам
5. проверка страницы `Аддоны`, если менялся `main/preload` или `core/addons`

## Важная особенность packaging

У проекта есть зависимость main process от модулей в `dist/core`, потому что `src/main/main.ts` импортирует `../core/addons`.

Поэтому при изменениях packaging-конфига нужно следить, чтобы в packaged app попадали:

- `dist/main/**`
- `dist/renderer/**`
- `dist/shared/**`
- `dist/core/**`
- `data/**`

Если `dist/core/**` выпадет из упаковки, собранный `.exe` может запуститься с ошибкой вида “Cannot find module '../core/addons'”.

## Документация и релизные заметки

Если change затрагивает пользовательский сценарий, систему расширений, сборку или contributor workflow, полезно одновременно обновлять и документацию:

- `README.md`
- Wiki-страницы
- `ROADMAP.md`, если change влияет на план работ
- release notes и pre-release notes, если change входит в релизный пакет

## Плейсхолдеры под будущие изображения

> TODO image: вставить схему build pipeline: TypeScript + Webpack + Electron Builder

> TODO image: вставить схему CI workflow по тегу

## Что читать дальше

- Общая архитектура: [Архитектура приложения](Architecture)
- Общий вход для разработчиков: [Для контрибьюторов приложения](Contributor-Guide)
