# Сборка, диагностика и релизный цикл

Эта страница коротко описывает сборку, debug-команды и релизный путь `Typing Trainer`.

## Основные команды

```bash
npm run build
```

Собирает `build:main` и `build:renderer`.

```bash
npm run rebuild
```

Делает полную пересборку.

```bash
npm start
```

Запускает приложение локально.

```bash
npm run dev
```

Альтернативный локальный запуск.

## Как собирается проект

```bash
npm run build:main
```

Собирает `src/main` и `src/shared` через `tsconfig.json`.

```bash
npm run build:renderer
```

Собирает React UI через `webpack.config.js`.

## Debug-команды

Проект хранит CLI-диагностику в `src/debug`.

```bash
npm run diagnostics:practice
```

Проверяет сценарии практики.

```bash
npm run diagnostics:game-balance
```

Проверяет баланс игры.

```bash
npm run diagnostics:perf-budget
```

Проверяет измеримые performance budgets для горячих history/result-сценариев. Gate падает, если `statsHistoryScope`, `recordsComparison` или `resultHistoryEmpty` выходят за зафиксированные лимиты времени.

```bash
npm run diagnostics:release-hardening
```

Запускает полный локальный релизный gate: production build, debug diagnostics, content-pipeline, game-balance, history, i18n, extensions, perf-budget, Electron platform smoke, release-coverage, packaging dry-run и gate отдельного SDK (`npm ci`, `npm run smoke`, `npm pack --dry-run`).

Эти команды используют `tsconfig.debug.json` и запускают entrypoints из `dist-debug`, если им нужен debug build.

## Артефакты

- `dist/` — обычная сборка приложения
- `dist-debug/` — debug CLI tooling
- `dist-build/` — артефакты electron-builder

## Пакетирование

```bash
npm run build:win
```

```bash
npm run build:linux
```

Цели из `package.json`:

- Windows: `nsis`
- Linux: `AppImage`, `deb`, `rpm`
- macOS: `dmg`, `zip` только как unsigned smoke-only contract до signing/notarization

## CI и релизы

Сценарий CI лежит в `.github/workflows/build.yml`.

Он:

- запускается на теги `v*`
- может запускаться вручную
- выполняет platform-smoke на Windows, Linux и macOS без физических устройств
- проверяет writable data path запуском Electron через `diagnostics:platform-smoke`
- запускает `diagnostics:release-hardening` и SDK gate через checkout отдельного SDK-репозитория
- собирает Windows и Linux артефакты
- требует Windows signing secrets `WINDOWS_CSC_LINK` и `WINDOWS_CSC_KEY_PASSWORD` на tag-release
- проверяет Authenticode-подпись Windows `.exe`
- загружает артефакты в GitHub Actions
- при запуске по тегу публикует GitHub Release
- падает, если отсутствует любой обязательный release asset

Для SDK gate в настройках репозитория нужна variable `SDK_REPOSITORY`, указывающая на публичный SDK-репозиторий. macOS артефакты сейчас явно исключены из публичного tag-release до готовности signing/notarization/hardened runtime.

## Релизный цикл

Релизные и пре-релизные заметки хранятся в `pre-releases/`.

Обычный порядок:

1. Собрать заметки по изменениям.
2. Проверить локально `npm run diagnostics:release-hardening`.
3. Убедиться, что в GitHub настроены `SDK_REPOSITORY`, `WINDOWS_CSC_LINK` и `WINDOWS_CSC_KEY_PASSWORD`.
4. Выпустить тег `vX.Y.Z`.
5. Дождаться CI, platform-smoke, подписанных Windows-артефактов и публикации релизных бинарников.

## Что проверить перед упаковкой

1. `npm run build`
2. `npm run diagnostics:practice`
3. `npm run diagnostics:content-pipeline`, если менялась генерация текста
4. `npm run diagnostics:perf-budget`, если менялись history/result hotpaths
5. `npm run diagnostics:game-balance`, если менялась игра
6. `npm run diagnostics:release-hardening` перед релизным тегом
7. быстрый ручной проход по основным режимам
8. страницу `Аддоны`, если менялись `main/preload` или `core/addons`

## Важная деталь packaging

`src/main/main.ts` импортирует `../core/addons`, поэтому packaged app должен включать:

- `dist/main/**`
- `dist/renderer/**`
- `dist/shared/**`
- `dist/core/**`
- `data/**`

Если `dist/core/**` не попадёт в упаковку, собранный `.exe` может упасть с ошибкой `Cannot find module '../core/addons'`.

## Документация и заметки

Если изменение влияет на пользовательский сценарий, расширения, сборку или работу контрибьюторов, проверьте, нужно ли обновить:

- `README.md`
- Wiki-страницы
- `ROADMAP.md`
- release notes или pre-release notes

## Плейсхолдеры под будущие изображения

> TODO image: вставить схему сборки: TypeScript + Webpack + Electron Builder

> TODO image: вставить схему CI по тегу

## Что читать дальше

- Общая архитектура: [Архитектура приложения](Architecture)
- Общий вход для разработчиков: [Для контрибьюторов приложения](Contributor-Guide)
