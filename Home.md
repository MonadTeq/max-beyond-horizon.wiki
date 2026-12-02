# M.A.X. : Beyond Rust Horizon — Wiki

Документация проекта **M.A.X. : Beyond Rust Horizon** (BRH): ремейк M.A.X.
(Interplay, 1996) на Rust с детерминированной симуляцией 1:1, выделенным сервером
Horizon и HD-ремастером как слоем презентации.

Текущее состояние — **глубокая пре-альфа `0.1.28a`**. Каноничные источники —
репозиторий `max-brh-docs/`, `AGENTS.md`, `CHANGELOG.md`; Wiki их излагает и
связывает, но не заменяет.

## Альманах разработчика

Связный справочник для входа в проект: архитектура, детерминизм, тесты,
ремастер, ИИ и релиз.

* [[Альманах разработчика|Developer-Almanac]] — главная страница: оглавление и
  «вход в проект за 30 минут» (структура репозиториев, сборка и запуск,
  правила-минимум, где что лежит).
* [[Архитектура|Almanac-Architecture]] — слои `max_core`/`max_app`/`max_net`/
  `max_render`/`max_assets`/`max_drivers`/`max_ai_llm`, сервер и инструменты;
  `GameUniverse`, приказы, сеть; презентация против симуляции.
* [[Детерминизм|Almanac-Determinism]] — снапшот/CRC/replay, правила перепина,
  что нельзя менять без перепина, оракулы и приоритет Interplay → Klei.
* [[Тестирование|Almanac-Testing]] — unit/интеграция/golden, `ci.sh`, `qa_run`,
  `host-smoke`, golden-triage, backlog.
* [[Ремастер и арт|Almanac-ArtRemaster]] — фазы R0–R7, арт-банк
  (extract/quantize/check/seams/stability/freeze/encode), HD-банк, гибридный UI,
  правило «презентация only».
* [[ИИ и LLM|Almanac-AI]] — `SlotDriver`/`PlayerDriver`/`PlayerView` (FoW),
  `AiVisibleEvent`, `max_drivers`/`max_ai_llm`, LLM-игрок DeepSeek Flash,
  подключение своей модели, фолбэк-лестница.
* [[Релиз|Almanac-Release]] — версии (`0.1.28a`), сборка (`release-ui.bat`),
  NSIS/Linux/AppImage, GPL-3.0 и Apache-2.0, git-правила.

## Справочные страницы

* [[Горячие клавиши|Hotkeys]] — полный список клавиатурных команд оригинала и
  статус их восстановления в порте.
