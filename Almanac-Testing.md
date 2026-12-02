# Альманах: тестирование

Страница описывает, как в проекте устроено тестирование: где живут тесты разных
типов, что запускает CI, как работают QA-сценарии и golden-кадры, как оформляется
триаж эталонов и что делать с падениями.

Главный принцип: **тест должен падать при регрессе и объяснять проверяемое
свойство**. «Зелёный» сам по себе ничего не доказывает.

## 1. Пирамида тестирования

| Тип | Расположение | Что проверяет |
|---|---|---|
| unit | `#[cfg(test)] #[path = "foo_tests.rs"] mod tests;` в `src/foo.rs` | приватные функции и инварианты |
| интеграционный | `tests/*.rs` крейта | публичный API и сценарии (`GameUniverse`, сеть, save/load) |
| golden / CRC | `max-brh-qa/` (или `tests/golden/`) | визуал 1:1 и дайджесты |
| property-based | `tests/` или `#[cfg(test)]` с пометкой «свойство» | round-trip, детерминизм, эквивалентность каналов |

### 1.1. Почему тесты в двух местах

Unit-тесты компилируются **внутри** крейта и видят приватное: приватные функции,
`pub(crate)`-типы, поля. Они обязаны жить в `src/`, иначе потеряют доступ к
приватному. `#[path = "foo_tests.rs"]` даёт физическое разделение файлов, но
логически модуль остаётся внутри крейта.

Интеграционные тесты компилируются как отдельные бинарники и видят **только
публичный API** (как внешний потребитель). Они живут в `tests/`, потому что
проверяют публичный контракт целиком.

Следствие: «собрать всё в `tests/`» нельзя — приватные элементы станут
невидимы, и их пришлось бы открывать `pub`, ослабляя инкапсуляцию. Два места —
это два слоя проверки, а не дублирование.

Правило выбора: тест трогает приватное → unit, `src/foo_tests.rs`; тест идёт
только через публичный API → `tests/`; сомневаешься → интеграционный, а если не
хватает публичного API — это сигнал архитектору, а не повод открывать `pub`.

### 1.2. Инструменты

`cargo nextest` — стандарт CI (с `--retries`), `cargo test` — только для doctest.
`rstest` — для табличных случаев и фикстур. `insta` — опционально, только для
новых снапшотов без golden-инфраструктуры и с пометкой, почему не golden.
Профиль `ci` пишет JUnit XML в `target/nextest/ci/junit.xml`.

## 2. CI

### 2.1. `max-brh-cicd/ci.sh`

Локальный CI в Docker, тот же прогон, что `.github/workflows/ci.yml`:

| Стадия | Содержимое |
|---|---|
| 0/4 | замки: граница `max_net`, английские комментарии, read-only рендер |
| 1/4 | `max-brh`: `cargo check` + `nextest` (default GUI, `sound`, `--no-default-features`) + doctest |
| 2/4 | `max-brh-server`: `nextest --workspace --retries 2` + doctest |
| 3/4 | QA: 22 `.qa`-сценария + сверка golden-наборов |
| 4/4 | soak: `soak-100.qa` (100 ходов, память и профиль) + `soak_headless --turns 120` |

Дополнительные режимы: `--smoke` (2 клиента через Horizon), `--smoke3` (3
клиента), `--smoke-mixed` (2 Rust + C++ desync-оракул), `--turns N`.
`ci.sh` — единственный источник истины по тестам клиента; `release.yml` их не
дублирует, а требует зелёными перед тегом.

### 2.2. GitHub Actions

| Workflow | Роль |
|---|---|
| `.github/workflows/ci.yml` | регрессия: тесты, QA, soak; артефакты `qa-artifacts` при падении |
| `.github/workflows/release.yml` | релиз по тегу `v*`: `inventory` → `windows`/`linux` → `publish` |

## 3. QA-инфраструктура

Всё QA — в `max-brh-qa/`:

```
max-brh-qa/
  README.md        обзор
  plans/           qa-plan.md, golden-triage.md, qa-backlog.md, engine-coverage-plan.md,
                   test-quality-audit.md, defects-manual-1.2.md, manual-test-1.2-1.3.md
  suite/           205 тест-кейсов по 11 областям (TC-IDs)
  scripts/         .qa-сценарии (25 файлов)
  golden/          эталонные кадры по наборам
  drivers/         qa_run, qa_golden_check, ui-test-*.ps1
  out/             результаты прогонов (gitignored)
```

### 3.1. Слои QA

| Слой | Что проверяет | Инструмент |
|---|---|---|
| 1 | unit/интеграционные тесты | `cargo nextest` |
| 2 | полный путь игрока без SDL: меню → настройка → партия → ходы → победа | `qa_run` |
| 2.5 | запись ручной игры в `.qa` | `max-brh --record my.qa` |
| 3 | визуал 1:1 (дрейф пикселей) | `qa_golden_check` |
| 4 | живой сетевой smoke (2–3 клиента × N ходов, CRC) | `live-smoke.sh`, `live-smoke-3.sh` |
| 5 | реальный оконный прогон мышью (Windows) | `ui-test-*.ps1` |

Ключевая идея слоя 2: экраны и игровой цикл в `max_app` — чистые функции от
`InputEvent` (`ui.rs`, `setup.rs`, `panels.rs`, `local.rs` не требуют SDL),
поэтому весь путь игрока воспроизводим без окна.

### 3.2. `qa_run`

```sh
cd max-brh
cargo run -p max_app --no-default-features --example qa_run -- \
  ../max-brh-qa/scripts/sp-full.qa qa-out/sp
```

Скрипт исполняется тем же `handle_input`/`handle_session_input`, что и реальный
ввод. Команды: `click`/`rclick`/`key`/`type`/`wait`/`tick`/`shot`/`assert`,
высокоуровневые `menu`/`setup`/`players`/`mobilize`/`landing`/`select`/`move`/
`end_turn`, `save`/`load`/`exit`. Ассерт-фейл → exit 1 с указанием строки и
фактического значения.

### 3.3. Golden-кадры

```sh
cargo run -p max_app --no-default-features --example qa_golden_check -- \
  qa-out/visual ../max-brh-qa/golden

# перегенерация — только после осознанного изменения и записи в golden-triage.md
cargo run -p max_app --no-default-features --example qa_golden_check -- \
  qa-out/visual ../max-brh-qa/golden --update
```

Порог: пиксель изменён при `max|Δканал| > 30`; кадр «дрейфнул» при более **1 %**
таких пикселей. Официальный визуальный гейт — `qa-all.sh` (`visual-screens` +
`preferences`). Наборы: `visual-screens`, `production`, `upgrade`, `research`,
`cargo`, `move-input`, `research-help`, `unit-menu`, `allocate`, `preferences`,
`xfer`, `ai-turn`, `sp-tb`, `combat-tb`, `missile-line`, `build-cancel`, `panels`,
`reports`, `save-load`, `victory`, `hs-2`, `sp-full`, `edge-cases`,
`story-screens`.

### 3.4. Smoke-прогоны

| Скрипт | Что делает |
|---|---|
| `live-smoke.sh N` | Horizon + 2 клиента × N ходов, CRC сходится, 0 десинков |
| `live-smoke-3.sh` | 3 клиента |
| `live-smoke-mixed.sh` | Rust×2 + C++ desync-оракул |
| `host-smoke.sh` / `host-smoke.ps1` | нативный P2P-хост (без Horizon/Docker): host + 1–2 гостя, 10 ходов, равные digest, 0 десинков |

`host-smoke` — гейт (е) трека H5 (`PLAN-host-mode.md` §5). Он проверяет: все
клиенты прошли заданное число ходов; `desyncs=0`, `barrier_timeouts=0`; общий
`shared:` digest одинаков; нет `desync-turn*.txt` и строк аудита.

## 4. Триаж golden и падений

Правила (по `golden-triage.md` и `test-organization.md` Q5):

1. **«Устарело» — это диагноз**, а не отговорка: указывается коммит и причина
   (какое осознанное изменение сдвинуло кадр).
2. Обновление эталона — только с комментарием «какой коммит, что изменилось».
3. **Реальный дрейф не перепинивается** — сначала чинится поведение.
4. Флаки: изолированно проходит → `--retries`/`GATE_LOCK`; не проходит →
   переписать тест, а не замазывать `#[ignore]` без записи в backlog.
5. Golden/CRC-эталоны обновляет QA, а не автор изменения «под себя».

Примеры осознанных перепинов: имена экземпляров юнитов («Mk II Scout 7»),
цвет подписи checked-кнопок панели, экран Reports, диагональный шаг юнитов.
Каждый оформлен таблицей «было/стало/дельта/причина».

## 5. Известные предсуществующие расхождения

Это важно, чтобы не принять чужой долг за свою регрессию:

- `max_assets::asset_inventory::real_distribution_manifest_matches_the_stage_one_gate`
  падает на наборе `max-original/` (385 635 892 байта против 385 718 310 в
  эталоне; расхождение 82 418 байт). Дефект **предсуществующий**, не связан с
  изменениями в `max_assets`; триаж — за QA.
- Часть golden-наборов имеет предсуществующий дрейф 1,3–2,9 % из-за окружения
  съёмки (Linux-Docker CI): различия глифов текста без смещения геометрии.
  Список и разбор — `golden-triage.md`.
- Флакающие P2P-гейты (`gate_g_split_brain…`, `gate_v_killed_host…`)
  тайминг-чувствительны под полной нагрузкой suite; изолированно проходят.
  Стабилизация — отдельный пункт backlog.

На 2026-12-02 полный прогон: **3188 тестов, 3187 passed, 1 failed
(предсуществующий), 6 skipped**.

## 6. Backlog и качество тестов

| Документ | Содержимое |
|---|---|
| `plans/qa-backlog.md` | дефекты и пробелы по направлениям (экономика, бой, визуал, функциональные пробелы) |
| `plans/test-quality-audit.md` | аудит качества тестов |
| `plans/engine-coverage-plan.md` | план покрытия движка (фазы 1–5, ~460 тестов) |
| `plans/defects-manual-1.2.md`, `manual-test-1.2-1.3.md` | дефекты ручных прогонов |
| `PLAN.md` §8 | общий backlog: техдолг, флаки, остатки UI |

Отдельный долг: интеграционные тесты, исторически живущие в `src/` (кластеры
`max_core/src/universe/scenario_tests/`, `max_app/src/net.rs` и `net/{p2p,
dispatcher,audit}.rs`, `max_net/src/{host,session,wire}.rs`, UI-меню). Правило
зафиксировано; перенос выполняется «при касании модулей», пакетом не чинится.

## 7. Каталог инвариантов

`development/simulation-invariants.md` фиксирует 14 минимальных свойств
экономики и боя (E1–E7, C1–C7), каждое — с ссылкой на строку оракула и тестом.
Примеры: завод списывает `raw` только при `ORDER_BUILD` и не в состоянии
`UNIT_READY` (E1); шахта начисляет добычу только при `ORDER_POWER_ON`/
`ORDER_NEW_ALLOCATE` (E3); сумма добычи станции не больше 16 (E4); подлодка
невидима обычному скану (C3); урон никогда не ниже 1 (C6).

Правило отбора: **нет свойства — нет теста**. Каждая строка обязана быть
проверяемой и падать с понятным сообщением.

## 8. Чек-лист нового теста

1. Место соответствует типу (unit → `src`, интеграция → `tests`, golden → QA).
2. Тест проверяет свойство, а не «вызвать и не упасть».
3. При регрессе тест падает; сообщение объясняет свойство и ссылку на источник.
4. Нет `#[cfg(test)]`-веток в продакшн-путях.
5. Флак не замазан: указано «тайминг-чувствителен → retries/GATE_LOCK или
   переписать».
6. Для констант-«замков» — compile-time assert (`const { assert!(…) }`).
7. Golden/CRC не перепинен без записи в `golden-triage.md`.
8. Комментарии в тестовом коде — на английском.

## 9. Быстрые команды

```sh
# всё автоматическое
bash max-brh-cicd/ci.sh

# ядро и клиент
cd max-brh
cargo nextest run -p max_core --no-default-features
cargo nextest run -p max_app --no-default-features

# один QA-сценарий и сверка golden
cargo run -p max_app --no-default-features --example qa_run -- \
  ../max-brh-qa/scripts/allocate.qa qa-out/allocate
cargo run -p max_app --no-default-features --example qa_golden_check -- \
  qa-out/allocate ../max-brh-qa/golden/allocate

# нативный P2P-хост
powershell -ExecutionPolicy Bypass -File max-brh-cicd\scripts\host-smoke.ps1 -Clients all -Turns 10
```

## Источники

- `max-brh-docs/development/test-organization.md` — типы тестов, роли, Q/D/Ar-правила.
- `max-brh-docs/qa/README.md` — процесс QA, правило закрытия целей.
- `max-brh-qa/README.md` — структура QA, быстрый старт.
- `max-brh-qa/plans/qa-plan.md` — слои, `.qa`-язык, интеграция в CI.
- `max-brh-qa/plans/golden-triage.md` — триаж и перепин golden.
- `max-brh-qa/plans/qa-backlog.md`, `engine-coverage-plan.md`, `test-quality-audit.md`.
- `max-brh-cicd/ci.sh` — стадии и состав прогонов.
- `max-brh-cicd/scripts/host-smoke.ps1`, `host-smoke.sh` — гейт H5.
- `max-brh-docs/development/PLAN-host-mode.md` §5 — условия P2P-гейтов.
- `max-brh-docs/development/simulation-invariants.md` — каталог E/C-инвариантов.
- `max-brh-docs/architecture/ai-plugin-design.md` §7.1/§7.2/§7.3 — числа прогонов и предсуществующее падение.
- `AGENTS.md` п.7 — размещение тестов.
