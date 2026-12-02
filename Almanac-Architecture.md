# Альманах: архитектура

Страница описывает устройство проекта: слои и крейты, границы симуляции и
презентации, путь приказа, сетевую модель, сервер и инструменты. Это карта, по
которой принимается решение «куда положить новый код».

## 1. Слои и крейты

Проект следует строгой слоёной структуре с зависимостями только вниз:

```
UI            max_app, max_render
                 │
Application   max_core
                 │
Infrastructure max_net, max_assets, max_types (общий нижний слой)
```

Правило 5 `rust-programming-rules.md` закрепляет: `max_app`/`max_render` зависят
от `max_core`/`max_net`/`max_assets`, но не наоборот; `max_core` никогда не
зависит от UI. Правило 4 добавляет: прикладной слой не зависит от слоя
представления ни при каких условиях.

| Крейт | Слой | Назначение | Ключевое содержимое |
|---|---|---|---|
| `max_types` | Infrastructure (нижний) | общие доменные и протокольные типы | `enums` (93 `UnitType`), `geo`, `map`, `team`, `unit`, `input` (`Command`), `events`, `universe` DTO |
| `max_core` | Application | детерминированная симуляция без I/O | `GameState`, `GameUniverse`, `events::apply_command`, `ai`, `combat`, `save`/`save_write`, `crc`, `observer`, `order_build` |
| `max_net` | Infrastructure | сетевой транспорт и протокол | gRPC (tonic/prost), вендоренный ENet 1.3.18, `wire`-кодеки, `host`, `session` |
| `max_assets` | Infrastructure | форматы ресурсов оригинала | парсеры `RES`/`WRL`/спрайтов/WAV, `remaster` (манифест и загрузчик HD) |
| `max_render` | UI (представление) | софтверный рендер + SDL3-вывод | `buffer`, `frame_scale`, `sdl_window`, `hd_*`, `gpu_aa`, `ui`, `layout` |
| `max_app` | UI | цикл игры, экраны, меню, HUD, локальная и сетевая партия | `App`, `local`, `net`, `setup`, `hud`, `panels`, `drivers`, `hd` |
| `max_drivers` | слой впрыска приказов | контракт `PlayerDriver`, хост драйверов | `driver`, `host`, `ownership`, `scripted`, `bt`, `event`, `manifest` |
| `max_ai_llm` | адаптер (вне движка) | LLM-драйвер | `prompt`, `tools`, `reply`, `client`, `config`, `hybrid`, `driver`, `replay` |

`max_types` вынесен в фазе 5.2 как общий нижний слой для «чистых» типов, чтобы
`max_assets` и `max_net` не зависели от `max_core`. Типы, читающие данные
`max_core` (`UnitValues`, таблица `UNIT_TYPE_PROPERTIES`, `TeamInfo`, `UnitInfo`),
остаются в `max_core`; `UnitType`-методы, читающие эти данные, живут в
расширяющем типаже `max_core::UnitTypeClassify`.

Направления зависимостей (стрелка — «зависит от»):

```
max_app  →  max_render
   │
   ├─→ max_drivers → max_core
   ├─→ max_ai_llm  → max_drivers
   ├─→ max_core
   ├─→ max_net     → max_types
   └─→ max_assets  → max_types
```

`max_app` — верхний слой: он собирает симуляцию, сеть, ресурсы, рендер и
драйверы. `max_render` не управляет игрой; `max_drivers` не знает UI и сеть;
`max_ai_llm` не входит в движок.

## 2. Что чем запрещено

`max_core` — чистая симуляция. В нём запрещены (`max_core/src/lib.rs`):
файловый ввод-вывод, сеть, время, потоки, `f32`/`f64` в симуляции, итерация по
`HashMap`. Крейт помечен `#![forbid(unsafe_code)]` и
`#![deny(clippy::float_arithmetic)]`.

Из этого следуют практические запреты:

- нельзя вызывать рендер, SDL или чтение файлов из `max_core`;
- нельзя вводить `std::time` и системные часы в игровую логику (таймеры —
  счётчики тиков/опросов);
- нельзя добавлять зависимости «вверх» — `max_core` не импортирует `max_app`;
- нельзя писать в `max_types` типы, читающие данные `max_core`.

Проверки границ автоматизированы: CI-замки `check_maxnet_boundary.sh`
(граница `max_net → max_core`), `check_render_readonly.py` (рендер не держит
`&mut App`/`&mut GameUniverse`) и `check_comments_language.py` (английские
комментарии).

## 3. GameUniverse — фасад ядра

`GameUniverse<D: Dispatcher>` — тонкая владеющая обёртка над `GameState`,
которая скрывает мутации за pull-интерфейсом и не знает ни рендеринга, ни сети.
Реализация — этапы A/B/C (2026-11-23/24), статус «выполнено».

Четыре столпа и транспорт:

1. `submit(cmd: Command)` — единственная точка изменений (приём и
   упорядочивание; мутация происходит в `tick`);
2. `tick()` — единственная точка продвижения времени (шаг, не цикл);
3. `snapshot() -> StateRef` + `delta_since(seq) -> Option<StateDelta>` —
   pull-выход состояния;
4. `subscribe() -> EventStream` — pull-выход событий;
5. `drain_outgoing() -> Vec<NetworkCommand>` + `submit_remote(RemoteCommand)` —
   единственный контакт с транспортом (DTO, не протокол).

Ключевые семантические решения:

- `submit` — только очередь; `RemoteCommand::StateSync` (пакет 54) применяется
  немедленно, потому что это авторитетное состояние, а не «намерение»;
- `seq` — фасадная величина: её нельзя добавлять в `snapshot_bytes()`/CRC;
- `snapshot()` — заимствование, без клона и `Arc`;
- машина хода — фасадная операция, гейтированная политикой `Dispatcher`:
  `LocalDispatcher` продвигает ход (`advances_turns() == true`),
  `NetworkDispatcher` — нет, сетевой матч продвигает барьерная FSM;
- вход в раунд: `begin_local_round()` (старт партии) и `resume_local_round()`
  (резюме после загрузки V70, без повторной экономики).

## 4. Машина хода, приказы и сеть

### 4.1. Машина хода

Машина хода перенесена в `max_core` (`TurnEvent` + `begin_round`/`next_team`/
`end_round` + барьеры). Раунд идёт по командам RED → GREEN → BLUE → GRAY;
`None`/`Eliminated` пропускаются. В начале хода команды выполняются
`manage_economy` и `progress_build_state` в объёме `max_core`.

### 4.2. Путь приказа

```
меню / драйвер / сеть
        │  max_types::input::Command (пакеты 08/38/41/50/06/…)
        ▼
GameUniverse::submit → очередь команд
        ▼
tick → events::apply_pending → apply_command (валидация: юнит, владение, фаза)
        ▼
состояние симуляции (снапшот/CRC)
```

Приказы применяются строго в порядке поступления. Некорректный юнит или
payload даёт `UnknownUnit`/`Malformed`. Сеть передаёт те же `Command` через
`max_net::wire` бит-в-байт по `protocol.md`.

### 4.3. Сеть

- **Клиент-сервер:** ENet/UDP-сессия + WS/gRPC к Horizon; барьеры lockstep
  **00/52/45/54**; ретрансмиссия и таймауты — в `NetworkDispatcher`.
- **Топология:** звезда через выделенный сервер (Horizon) + headless-арбитр
  (`max-port --server`), который релеит пакеты и сверяет CRC на каждом ходу.
- **Сеть не отличает источник приказа:** приказ человека, драйвера и LLM идёт
  одним каналом; поэтому replay и барьеры работают одинаково.
- **P2P-хост:** отдельный трек H1–H5 (`PLAN-host-mode.md`): звезда через хоста,
  миграция по `sequence number`, кворум `floor(N/2)+1`, `SessionPolicy`
  (пауза по умолчанию), split-brain не расходится по построению. UI
  `Host/Join Network Game` отложен; нативный smoke H5 — `host-smoke.sh`/`.ps1`.
  Статус в `PLAN.md` §2 расходится с `PLAN-host-mode.md` — **уточнить**.

## 5. Симуляция против презентации

Это главная граница проекта. Симуляция детерминирована и не зависит от окна;
презентация может меняться свободно, если не трогает снапшот.

| Аспект | Симуляция | Презентация |
|---|---|---|
| Крейты | `max_core` | `max_render`, `max_app`, `max_assets::remaster` |
| Время | фиксированный шаг 60 Гц (`FixedStepClock`) | частота кадров, `FramePacer`, лимит 200 fps |
| Единицы | клетки, пиксели симуляции, тики | пиксели кадра `640·S × 480·S` |
| Масштаб | не знает про `S` | `RenderScale` (`S=1/2/4`), `ScreenGeometry` |
| CRC | `snapshot_bytes`/`state_digest` | не входят |
| Сглаживание | отсутствует | `aa = Off/Fxaa/Smaa` на слое вывода |
| HD | отсутствует | `HdPresenter`, подмена ассетов, fallback |

Практические следствия:

- `App::render_frame` возвращает `RgbaBuffer` без SDL; `App::render_frame_hd`
  строит кадр `640·S × 480·S`;
- координаты UI, клики, камера и симуляция остаются в `640×480`; цепочка
  `ScreenGeometry::window_to_frame` делит на `S`;
- смена разрешения, DPI, fullscreen, `Alt+Tab`, `aa` и `S` не сбрасывают
  состояние и паузу — пересчитывается только геометрия;
- гейты `presentation_gate` доказывают, что режим презентации не меняет
  `snapshot_bytes`/`state_digest`;
- `PixelPerfect` (`S=1`) — байт-в-байт эталон; HD-слой в него не заходит.

## 6. Домен и классификатор объектов

Классификацию несёт `enum` — единственный источник истины; поведение —
поведенческие типажи, без наследования и маркерных типажей
(`rust-programming-rules.md` правило 1).

| Ось | Значения | Rust |
|---|---|---|
| Боевая роль | боевой / небоевой | `CombatRole::{Combat, NonCombat}` |
| Форма | здание / мобильный / стационарный-прочий | `Mobility::{Building, Mobile, Stationary}` |
| Футпринт | 1×1 / 2×2 | `Footprint::{Single, Quad}` |
| Среда мобильного | воздушный / амфибийный / наземный / морской | `Environment::{Air, Amphibious, Ground, Sea}` |
| Cargo | без / ресурсный / юнитный | `CargoKind::{None, Resource, Unit}` |

Битовые флаги C++ (`STATIONARY`, `BUILDING`, `MOBILE_*`, `HOVERING`) остаются
только в сериализуемом состоянии ради бит-в-бит паритета; логика пишется через
`enum`-методы, а не через проверки битов. `HOVERING` — runtime-состояние
полёта, а не класс типа. Турели семантически здания, но `Footprint::Single`;
мины — стационарные юниты, не здания.

Доменный язык (DSL) ведётся в `domain-map.md`: «домен-термин → Rust-имя →
C++-идентификатор → источник». Например, `COMMTWR` — это `GoldRefinery`
(«Очиститель золота»), `GREENHSE` — `EcoSphere`, `FASTBOAT` — `Escort`.
C++-токены (`MININGST`, `POWGEN`) — данные совместимости, а не имена типов.

## 7. Сервер и инструменты

### 7.1. Horizon

`max-brh-server` — Rust-оркестратор сессий: лобби и администрирование, gRPC/WS,
protobuf (`horizon.v1`), выдача тикетов на вход в ENet-сессию. Horizon запускает
C++-headless `max-port --server` в отдельном каталоге-сессии; тот работает
арбитром: релей пакетов, CRC-барьеры 45, десинк-аудит. Единственный аргумент
headless-арбитра — `--server`; конфигурация — `settings.json` каталога сессии.

Замечание: C++-форк пишет сейвы **V71**, Rust читает **V70** — это осознанное
расхождение, зафиксированное в `save-load.md` и `diff-testing-headless.md`.

### 7.2. Инструменты

| Инструмент | Назначение |
|---|---|
| `max-brh-qa-tools/art-bank` | арт-банк ремастера: extract/quantize/check/seams/freeze/encode |
| `max-brh-qa-tools/remaster-encode` | сборка `target/remaster` (`.ktx2` + манифест) |
| `max-brh-qa-tools/max-resources-viewer` | просмотр и экспорт ресурсов `MAX.RES` |
| `max-brh-qa-tools/max-resources-exporter` | пакетный экспорт ресурсов |
| `max-brh-qa-tools/r0-measure` | измерения R0 (VRAM, объём HD) |
| `max-brh/tools/*_vectors` | C++-векторы формул оракула для бит-в-бит тестов |
| `max-brh-cicd/scripts/*` | сборка, smoke, QA, линзы CI |

## 8. Куда положить новый код

1. **Данные/форматы ресурсов** — `max_assets`.
2. **Правило игры, состояние, приказ** — `max_core`; тип приказа — `max_types`.
3. **Провод, пакет, сессия** — `max_net`; DTO — `max_types`.
4. **Отрисовка, кадр, HD-слой** — `max_render`; экран/меню/HUD — `max_app`.
5. **Внешний ИИ** — `max_drivers` (контракт) или `max_ai_llm` (LLM-адаптер);
   движок при этом не меняется.
6. **Тест** — по типу: unit в `src/*_tests.rs`, интеграционный в `tests/`,
   golden/CRC в `max-brh-qa/`.

Если решение не укладывается в эту схему, это сигнал архитектору, а не повод
нарушить слой.

## Источники

- `max-brh-docs/architecture/README.md` — слои, схема, оракулы.
- `max-brh-docs/architecture/client/README.md`, `plan-modes.md` — режимы и статус клиента.
- `max-brh-docs/architecture/client/game-universe-facade.md` — `GameUniverse`, `Dispatcher`, `seq`.
- `max-brh-docs/architecture/client/barrier-flow.md`, `protocol.md`, `state-model.md` — сеть и состояние.
- `max-brh-docs/architecture/server/dedicated-server-plan.md`, `protocol-grpc.md`, `lobby-ui.md` — Horizon и арбитр.
- `max-brh-docs/architecture/ai-plugin-design.md` §0–§3 — слои драйверов и границы ИИ.
- `max-brh-docs/development/PLAN-host-mode.md` — P2P-хост H1–H5.
- `max-brh-docs/development/rust-programming-rules.md` — правила 1–5.
- `max-brh-docs/development/build.md` — стек и фичи.
- `max-brh-docs/object-classifier.md`, `domain-map.md` — классификация и DSL.
- `max-brh-docs/development/diff-testing-headless.md` — интерфейс C++-headless, V70/V71.
- `max-brh-docs/development/save-load.md` — формат сейвов.
- `max-brh/crates/*/src/lib.rs` — фактические границы крейтов.
