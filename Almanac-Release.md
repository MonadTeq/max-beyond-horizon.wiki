# Альманах: релиз

Страница описывает версионирование, релизный конвейер, сборку дистрибутивов,
лицензии и git-правила. Текущая версия — **пре-альфа `0.1.28a`**; версию не
поднимать до решения владельца («до 1.0 версию не поднимать»).

## 1. Версии

| Место | Значение | Примечание |
|---|---|---|
| `max-brh/Cargo.toml` (`[workspace.package]`) | `0.1.28-alpha` | Cargo не принимает `0.1.28a`; единый источник |
| `max_app::version::DISPLAY_VERSION` | `0.1.28a` | заголовок окна и лог запуска |
| `max-brh-installer/scripts/build-installer.ps1` | `$Version = '0.1.28a'` | версия установщика |
| `CHANGELOG.md` | секция `## [0.1.28a]` | release-notes |
| Тег | `v0.1.28a` | аннотированный, запускает `release.yml` |

Версии серверных и QA-крейтов приведены к той же пре-альфе. `Cargo.lock`
обновляется и коммитится.

## 2. Релизный конвейер

Единственный релизный конвейер — `.github/workflows/release.yml`. Событие — тег
`v*`; ручной запуск — `workflow_dispatch` с именем тега.

| Джоба | Что делает | Гейт |
|---|---|---|
| `inventory` | `asset_inventory` по объединению оракулов дважды → `data-inventory.json`; проверка тега, дерева и версии | G1 + G5.2 |
| `windows` | нативный MSVC + vcpkg SDL3 (`build-windows-ui.ps1`) → `stage.ps1` → `makensis` (`build-installer.ps1`) | G3 (`test-g3.ps1`) |
| `linux` | Docker (`linux/Dockerfile`, `build-distro.sh`) → tar.xz + AppImage | G4 (`gate-g4.sh`) |
| `publish` | единый `SHA256SUMS`, release-notes из `CHANGELOG [0.1.28a]`, GitHub Release, проверка ассетов | G5.1 |

Обязательный HD-ремастер (`target/remaster`) в git не хранится: обе
платформенные джобы собирают его энкодером `max-brh-qa-tools/remaster-encode`
(`sample` + `encode --verify`), поэтому пакеты не зависят от локального
`target/` разработчика.

### 2.1. Гейты

| Гейт | Условие |
|---|---|
| **G1** | манифест данных точный, детерминизм, оракулы не тронуты |
| **G3** | тихая установка/деинсталляция NSIS, апгрейд поверх, деинсталлятор чистит только каталог, сейвы переживают апгрейд |
| **G4** | распаковал → запустил → сейвы в каталоге игры; AppImage запускается под Xvfb |
| **G5.1** | `SHA256SUMS` по четырём дистрибутивам сходится `sha256sum -c`; все ассеты опубликованы |
| **G5.2** | тег только на чистом дереве и зелёной регрессии (`ci.yml` + `ci.sh`); версия совпадает с тегом |

Релиз помечается `prerelease` — проект в пре-альфе.

### 2.2. Артефакты

| Файл | Источник |
|---|---|
| `MAX-BRH-0.1.28a-setup.exe` | `build-installer.ps1` (NSIS 3.x, MUI2-скин) |
| `max_app-0.1.28-alpha-windows-x86_64-ui.zip` | `build-windows-ui.ps1` (имя — Cargo-semver) |
| `max-brh-0.1.28a-linux.tar.xz` | `build-distro.sh` (меньший из tar.gz/tar.xz) |
| `MAX-BRH-0.1.28a-x86_64.AppImage` | `build-distro.sh` (appimagetool 1.9.1) |
| `SHA256SUMS` | `publish` (все четыре файла) |

К релизу прикладываются свидетельства: `inventory-report.json` (G1),
`g3-result.json`, `g4-summary.json` + `g4.log`, `build-info.json`,
`linux-staging-report.json`.

## 3. Локальная сборка

### 3.1. Клиент

```powershell
# release-клиент с TLS (SDL3 из исходников + звук + HTTPS)
build\release-ui.bat
# → max-brh\target\release\max-brh.exe

# штатная игровая сборка Windows (vcpkg SDL3, звук)
powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\build-windows-ui.ps1

# консольная сборка клиента (MSVC, нативно)
powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\build-windows-console.ps1
```

`release-ui.bat` вызывает `cargo build --release -p max_app --features tls` из
корня репозитория. Фича `tls` нужна для `https://api.deepseek.com` и Horizon по
TLS; для локального HTTP-прокси она не требуется.

### 3.2. Установщик Windows

```powershell
powershell -ExecutionPolicy Bypass -File max-brh-installer\scripts\build-installer.ps1
# → max-brh-installer\dist\MAX-BRH-0.1.28a-setup.exe (+ build-info.json)

# повторно, без пересборки staging
powershell -ExecutionPolicy Bypass -File max-brh-installer\scripts\build-installer.ps1 -SkipStage
```

Требуется NSIS 3.x (`C:\Program Files (x86)\NSIS\makensis.exe`) и PowerShell
5.1+. Промежуточные артефакты — `.tmp/max-brh-installer/{stage,ui}` (вне git).

### 3.3. Linux-дистрибутивы

```powershell
powershell -ExecutionPolicy Bypass -File max-brh-installer\scripts\build-linux-distro.ps1
```

Сборка идёт в Docker (`max-brh-installer/linux/Dockerfile`: Ubuntu 22.04 + Rust
1.94.0), упаковка — `build-distro.sh`, гейт — `gate-g4.sh`, артефакты —
`max-brh-installer/dist/linux/` (вне git). Альтернатива для локального клиента:

```sh
bash release.sh    # bin/release/max_app-0.1.28-alpha-linux-x86_64.tar.gz
```

## 4. Портативная раскладка

Решение владельца 2026-11-28: установка **портативная**, один каталог, всё
берётся и сохраняется внутри него; системные каталоги (`%APPDATA%`, `$XDG`,
`Program Files`, `usr`) не используются.

```
<install-dir>/
  game.exe, SDL3.dll              (Windows; бинарь переименован из max-brh.exe)
  max-brh, lib/libSDL3.so*        (Linux)
  data/   MAX.RES, PATCHES.RES, COLOR.PAL, *.WRL, *.SPW, *.FLC, *.MSC, *.MVE,
          миссии, maxint.json
  remaster/  *.ktx2 + remaster-manifest.json   обязательная часть
  saves/  missions/  preferences.ini  settings.jsonc
  LICENSE, THIRD_PARTY_LICENSES.*, README.txt, CHANGELOG.md
  uninstall.exe (Windows)
```

Обязательный минимум данных: `MAX.RES` (1828 записей, 17 МБ; входит в
`data_hash` сети), `PATCHES.RES`, `COLOR.PAL`, карты `.WRL` (24, 28 МБ).
Условно обязательные: звуки `*.SPW`, портреты `*.FLC`, видео `*.MVE`, музыка
`*.MSC`, миссии кампании, `maxint.json`. Вшито в бинарь: шрифты, language/help/
credits/юнит-таблицы.

### 4.1. Требования к Windows-установщику (NSIS)

| # | Требование | Решение |
|---|---|---|
| 1 | Дизайн мастера | кастомный UI по графикам `max-brh-installer/resources/` |
| 2 | Компоненты | один компонент «Игра» (бинарь + data + обязательный remaster) + чекбокс «Ярлык в меню Пуск» |
| 3 | Сейвы при удалении | оставлять + чекбокс «удалить и сейвы» (по умолчанию оставить) |
| 4 | Языки мастера | RU + EN |
| 5 | Апгрейд поверх | файлы игры/данных обновляются, сейвы и настройки не трогаются |
| 6 | Дисклеймер | бесплатный некоммерческий фан-ремейк, ассеты © Interplay 1996, проект не связан с правообладателем |

Реестр ARP не используется; `uninstall.exe` лежит внутри каталога; тихий режим —
`/S /D=каталог`.

### 4.2. Linux

Переносимый tar-архив: каталог целиком (`max-brh` + `lib/libSDL3.so.0` с rpath
`$ORIGIN/lib` + `data/` (509 файлов, sha256 сверен) + обязательный `remaster/` +
пустые `saves/`/`missions/` + `settings.jsonc` + лицензии + `SHA256SUMS`).

AppImage: один файл, внутри `AppRun` + `data/` + `remaster/` + `usr/bin/max-brh`
(rpath `$ORIGIN/../lib`). Образ только для чтения, поэтому каталог игры — каталог
самого `.AppImage`: `layout::detect` учитывает переменную `APPIMAGE` и ставит
`game_root` туда, `AppRun` создаёт рядом `saves/`/`missions/`, кладёт шаблон
`settings.jsonc` и передаёт `--remaster-dir` внутрь образа.

Ремастер — обязательная часть **обоих** пакетов, не отдельный опциональный
пакет.

## 5. Лицензии

| Компонент | Лицензия | Файлы |
|---|---|---|
| Клиент BRH (корень репозитория) | **GPL-3.0-or-later** | `LICENSE` |
| Workspace `max-brh` (`[workspace.package] license`) | `GPL-3.0-or-later` | `LICENSE` |
| Сервер Horizon | **GPL-3.0-or-later** + Apache-2.0 для upstream Horizon | `max-brh-server/LICENSE`, `LICENSE-APACHE`, `THIRD_PARTY_LICENSES.txt` |
| Данные игры | © Interplay Productions, 1996; права не переданы | копирайт в `README.txt` архива |

Сервер происходит от Horizon (Far-Beyond-Dev, Apache-2.0): текст upstream-лицензии
сохранён дословно в `LICENSE-APACHE`, атрибуция — в `THIRD_PARTY_LICENSES.txt`.

Статус распространения (решения владельца 2026-11-28):

- бесплатный некоммерческий фан-ремейк, без платформ;
- риск ассетов Interplay осознан и зафиксирован;
- только прямое распространение (собственный сайт/ссылки); Steam/GOG и подобные
  площадки — нет;
- подпись релиза **не включена**: в `publish` стоит заглушка TODO (решение D4);
  целостность обеспечивает `SHA256SUMS`.

## 6. Git-правила (свод)

1. **Тег только на чистом дереве.** `git status --short` пуст; иначе G5.2
   падает до сборки.
2. **Тег аннотированный** и совпадает с `DISPLAY_VERSION`:
   `git tag -a v0.1.28a -m "M.A.X.: Beyond Rust Horizon 0.1.28a"`.
3. **Регрессия зелёная** на коммите тега: `.github/workflows/ci.yml` и
   `max-brh-cicd/ci.sh` (локально/Docker).
4. **Оракулы не тронуты:**
   `git status --short max-original max-cpp-port max-original-dasm` — пусто.
5. **Артефакты не коммитятся:** `bin/`, `target/`, `max-brh-installer/dist/`,
   локальные логи `build/` (исключение — отслеживаемый `build/release-ui.bat`).
6. **Версии синхронизированы** во всех точках из §1; `Cargo.lock` обновлён.
7. **Release-notes** берутся из `CHANGELOG [0.1.28a]`, а не пишутся заново.
8. Локальный автор коммитов в этом рабочем кабинете — `sovey`
   (`git config user.name` = `sovey`, `user.email` = `sovey@local.no`).
9. Работа с Wiki ведётся **только в сабмодуле** `max-brh-wiki`; основной
   репозиторий при этом не трогается.

## 7. Порядок выпуска

1. Обновить `CHANGELOG.md`: секция `## [0.1.28a]` с датой и составом.
2. Синхронизировать версии: `max-brh/Cargo.toml` (`0.1.28-alpha`),
   `max_app::version::DISPLAY_VERSION` (`0.1.28a`),
   `build-installer.ps1` (`0.1.28a`); обновить `Cargo.lock`.
3. Прогнать регрессию: `bash max-brh-cicd/ci.sh` и `ci.yml` на коммите.
4. Проверить оракулы и чистоту дерева.
5. Создать и запушить тег:
   ```sh
   git tag -a v0.1.28a -m "M.A.X.: Beyond Rust Horizon 0.1.28a"
   git push origin v0.1.28a
   ```
6. Дождаться джоб: `inventory` → `windows`/`linux` → `publish`.
7. Проверить релиз:
   ```sh
   gh release view v0.1.28a --json tagName,isPrerelease,assets
   ```
   `isPrerelease: true`; в ассетах — setup.exe, Windows zip, Linux tar.xz,
   AppImage, `SHA256SUMS` и отчёты гейтов.

## 8. Ограничения этапа

- Подпись и секреты не включены (D4); до решения релиз публикуется неподписанным.
- Дублирующие версии-константы (`stage.ps1` в отчёте, `test-g3.ps1` в дефолтном
  пути, тег образа в `build-linux-distro.ps1`) при будущем bump обновляются
  вручную; workflow проверяет только `DISPLAY_VERSION` и
  `build-installer.ps1`.
- Windows zip — каталог клиента без установщика; полная поставка — `setup.exe`.
- Исторические разделы `1.0.0`/`1.1.0` в `release-checklist.md` остаются как
  свидетельства прошлых срезов и для `0.1.28a` не выполняются.

## Источники

- `max-brh-docs/development/distro-installers.md` — раскладка, установщики, этапы и гейты.
- `max-brh-docs/development/release-checklist.md` — порядок выпуска, G5.1/G5.2, артефакты, ограничения.
- `max-brh-docs/PLAN.md` §1, §7 — версия и вехи.
- `CHANGELOG.md` — `[0.1.28a]` и `[Unreleased]`.
- `max-brh-installer/README.md` — сборка установщика и Linux-дистрибутивов.
- `.github/workflows/release.yml`, `.github/workflows/ci.yml` — конвейеры.
- `max-brh-cicd/ci.sh`, `max-brh-cicd/scripts/build-windows-*.ps1`, `max-brh-cicd/scripts/host-smoke.*` — сборка и гейты.
- `build/release-ui.bat` — локальная release-сборка с `tls`.
- `LICENSE`, `max-brh-server/LICENSE`, `max-brh-server/LICENSE-APACHE`, `max-brh-server/THIRD_PARTY_LICENSES.txt`.
- `max-brh/Cargo.toml` — версия и лицензия workspace.
- `max-brh-qa-tools/remaster-encode/` — обязательный ремастер в пакетах.
