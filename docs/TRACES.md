# Трассы Armory: устройство от начала до конца

Как Armory работает изнутри: кто вызывает хуки, какие команды обязательно дёргает каждая трасса, где стоят гейты и что лежит на полке. Регламент шагов дан по встроенным трассам скиллов; эталонная реализация — стенд QNC, ветка `canon/armory-overlay` (`tools/armory*.mjs`, `.cursor/skills/armory-*`).

Связанные документы: цикл производства и FSM — [WORKFLOW.md](WORKFLOW.md); скиллы и JIT-сетка — [SKILLS.md](SKILLS.md); правила команды и `locked` — [OVERRIDES.md](OVERRIDES.md); сессии и скоупы — [SCOPES.md](SCOPES.md).

## Содержание

1. [Анатомия: три слоя](#1-анатомия-три-слоя)
2. [Хуки за один ход](#2-хуки-за-один-ход)
3. [Кто какую трассу зовёт](#3-кто-какую-трассу-зовёт)
4. [Как читать трассу](#4-как-читать-трассу)
5. [Карта: init, discover, ground, coherence](#5-карта-init-discover-ground-coherence)
6. [Canon и правила: architect, canon-create](#6-canon-и-правила-architect-canon-create)
7. [Задача: task-create](#7-задача-task-create)
8. [Прогрев: task-warm и reopen](#8-прогрев-task-warm-и-reopen)
9. [Гейт ready](#9-гейт-ready)
10. [Реализация: dev и pain](#10-реализация-dev-и-pain)
11. [Приёмка: diffuse](#11-приёмка-diffuse)
12. [Archive изнутри](#12-archive-изнутри)
13. [Сессия: tick, exit и гейты сессий](#13-сессия-tick-exit-и-гейты-сессий)
14. [Канал решения человека (HITL)](#14-канал-решения-человека-hitl)
15. [Полка: codemode, ADAS и ручные рычаги](#15-полка-codemode-adas-и-ручные-рычаги)
16. [Что изменилось в этой итерации](#16-что-изменилось-в-этой-итерации)

---

## 1. Анатомия: три слоя

![Анатомия Armory: хуки, CLI, данные](assets/armory-anatomy.svg)

| Слой | Кто вызывает | Что делает | Что не делает |
|---|---|---|---|
| **Хуки** (`armory-hook.mjs`) | харнесс, на каждое событие | сторожит правки и shell, ведёт тик сессии, ловит решение оператора | не пересчитывает карту и пробы, не пишет в контекст на штатном ходе |
| **CLI** (`armory.mjs` + модули) | модель, по шагам трассы | пишет артефакты, хеши, журнал; FSM пускает или отказывает | не решает смысл: что фича, какие DoD, принять ли дельту |
| **Данные** | — | `armory_spec/` (коммит, общий слой), `.armory/` (локально), `.factory/journal.jsonl` | — |

Главное разделение: **модель решает смысл, CLI пишет артефакты, FSM пускает переходы, хук сторожит**. Модель не правит JSON руками — только командами CLI. Хук не вызывает модель и не спрашивает её.

---

## 2. Хуки за один ход

![Хуки за один ход](assets/hooks-turn.svg)

| Хук | Событие харнесса | Решение |
|---|---|---|
| `prompt-submit` | сообщение человека | триггер → сессия `coordinator`; выход → `session end`; тик (роль, фаза, дрейф, шина, Canon); строка оператора → решение HITL ([§14](#14-канал-решения-человека-hitl)) |
| `before-edit` | Write, StrReplace, правка через MCP | fast-путь без сессии; иначе матрица роль × профиль × scope задачи; Canon только у `architect`; `.armory/sessions/` — deny |
| `before-shell` | Shell, Bash | цели записи (`>`, `tee`, `sed -i`, `rm`, обёртки `bash -c`, `eval`) — как правка; `blocked` — только чтение статуса; `git push` — по решению оператора |
| `after-edit` | после правки | код → пробы `stale`; Canon → `rootHash`; защищённые наборы не из `architect` → цель `tamper` |
| `pre-compact` | перед сжатием контекста | якорь `recovery`, `seq = 0` |
| `stop` | конец хода | хвосты (правки без `run`, незакрытые слайсы); чисто → `stopped`, замок `architect` свободен |

**Контракт отказа.** Каждый `deny` и `warn` состоит из пяти частей: что остановлено, почему (факты), зачем правило, инструкция, как продолжить. Плюс тег `<armory kind="…" look="…">`. Модель пересказывает отказ человеку; молча обходить нельзя.

**Fail-closed в shell.** Текст в обратных кавычках и `$(…)` считается отдельной командой. Ложный отказ (например, `|` внутри кавычек в `rg`) дешевле пропуска записи: для поиска есть инструменты чтения.

**Откуда id сессии:** `payload.session_id` → `conversation_id` → `ARMORY_SESSION_ID` → id терминала оркестратора → id чата → `default`. Событие без id при живых сессиях скоупа считается по строжайшей политике (`strict coordinator`, в памяти, файл не создаётся) — [§13](#13-сессия-tick-exit-и-гейты-сессий).

---

## 3. Кто какую трассу зовёт

![Маршрутизатор: состояние → трасса](assets/trace-router.svg)

`armory-coordinator` смотрит `board` и строку `next:` и выбирает трассу по состоянию:

| Состояние | Трасса | Первая команда |
|---|---|---|
| скоуп не размечен, нет `armory_spec/` | `armory-init` | `init` |
| долги карты, сироты | `armory-discover` → `armory-ground` | `discover` |
| правка Canon или правил команды | `armory-architect` / `armory-canon-create` | `session role --to architect` |
| нужна задача | `armory-task-create` | `new <id>` / `new --from-draft` |
| задача `cold`, на паузе или после `reopen` | `armory-task-warm` | `warm <id>` |
| задача `hot` | `armory-dev` | `status` |
| красные пробы | `armory-pain` | `pain --task <id>` |
| слайсы в `review` | `armory-diffuse` | `session role --to diffuser` |
| тик, сжатие, входящие | `armory-tick` | `status` / `inbox` |
| выход | `armory-exit` | `session end` |

Пунктиром на рисунке — **полка**: трассы, которые основной путь сам не зовёт ([§15](#15-полка-codemode-adas-и-ручные-рычаги)).

---

## 4. Как читать трассу

Трасса — регламент скилла: шаги с маркерами `<!-- step: <id> [locked] -->` в `SKILL.md`. Оверрайды команды (`armory_spec/overrides/traces/<skill>.md`) мерджатся по `id` шага; шаг `locked` нельзя заменить или убрать ([OVERRIDES.md](OVERRIDES.md)).

- **Шаг 0 любой трассы** — `trace show <skill> [--task <id>]`: итоговая трасса (встроенная + правила команды). Брифы `warm`, `dev`, `diffuse` подмешивают оверрайды под роль сами.
- **Общий шаг** — пересказать блокировку пятью частями ([WORKFLOW.md](WORKFLOW.md), «Общий шаг каждой трассы»).
- На рисунках: `locked` — рамка-метка в углу карточки; оранжевые карточки — смысловая работа модели; пунктир — опциональный путь.

Шаги всех 16 встроенных трасс:

| Скилл | Шаги (`locked` выделены) |
|---|---|
| `armory-coordinator` | **overrides**, **session**, map, warm, handoff-dev, accept, reopen |
| `armory-init` | **overrides**, **session**, **init**, map-state, landscape, drafts, triage, **rehash**, handoff |
| `armory-discover` | **overrides**, **discover**, categories, route |
| `armory-ground` | **overrides**, retell, **investigate**, task, baseline, anchor, **rebuild** |
| `armory-coherence` | **overrides**, **check**, heal, tools, rebuild, drift |
| `armory-explorer` | **overrides**, role, adopt, discover, export, ground, handoff |
| `armory-architect` | **overrides**, **sessions**, role, canon-list, canon-edit, **verify**, return |
| `armory-canon-create` | **overrides**, **role**, scope, add, **verify** |
| `armory-task-create` | **overrides**, from-draft, from-human |
| `armory-task-warm` | **overrides**, **warm**, drift, investigate, **propose**, **impact**, slice, plan, probes, **ready**, **reopen**, reopen-iteration, reopen-goal |
| `armory-dev` | **overrides**, **status**, drift, brief, **implement**, slice-doing, **probes**, pain, **review** |
| `armory-pain` | **overrides**, **pain**, rerun, cascade, signal |
| `armory-diffuse` | **overrides**, retell, **role**, drift, **tact**, **verdict**, shadow, **archive**, reopen |
| `armory-tick` | **overrides**, pulse, status, recovery |
| `armory-exit` | **overrides**, status, pause, end, stop, orphan |
| `armory-rsi` | **overrides**, contracts, register, promote, check |

`trace check` проверяет, что оверрайды не трогают `locked`-шаги и ссылаются на существующие `id`.

---

## 5. Карта: init, discover, ground, coherence

### 5.1. `armory-init`

![Трасса armory-init](assets/trace-init.svg)

| Шаг | Команды | Кто решает | Выход |
|---|---|---|---|
| 0 overrides 🔒 | `trace show armory-init`; `traversal.md` (оптика) | — | итоговая трасса |
| 1 session 🔒 | `status`; нет сессии → `session start --role explorer` | — | сессия explorer |
| 2 init 🔒 | `init [--nested] [--force]` | скрипт | каркас, сверка SHA-256, `drafts/*.jsonl` |
| 3 map-state | `coherence`, `discover` | скрипт | сироты и долги проб |
| 4 landscape | `query --grep|--domain`, README, `doc/`, ADR, codemode | модель (чтение) | понимание кода |
| 5 drafts | `draft add --slice design|features|tasks` | модель | `drafts/<срез>.jsonl` |
| 6 triage | design → `ground`; features → `feature add`; tasks → `new --from-draft`; лишние ссылки → `feature unref` / `feature remove` | модель | `features/`, `tasks/` |
| 7 rehash 🔒 | `coherence --rehash-sources` (или `adopt --rehash`), повтор `discover` | скрипт | `sources.jsonl` |
| 8 handoff | `msg --to coordinator`, `session role --to coordinator` | — | `board` с `next:` |

`init` идемпотентен: закрытая строка драфта с тем же хешем пропускается, расхождение уходит в очередь. Скрипт не классифицирует: что фича, что задача, где сирота — решает модель. Без драфта нет фичи.

### 5.2. `armory-discover` → `armory-ground`

![Трассы discover и ground](assets/trace-discover-ground.svg)

`discover` раскладывает долги по четырём категориям: `voids_orphan_files` (код без владельца и `@scope`), `debt_canon_without_probe`, `debt_baseline_dod_without_probe`, `debt_tasks`. Сироты считаются только среди файлов оптики (`traversal.md`). Маршрут: крупное — в `armory-task-create`, сирота — в `armory-ground`.

`armory-ground` приземляет сироту одним из путей:

| Путь | Команда | Результат |
|---|---|---|
| в задачу | `ground --task <id> --file <path>` | файл входит в scope задачи |
| в Baseline, по намерению | `ground --dod --feature <F> --investigate` | `origin: investigated`, ссылка на источник |
| в Baseline, «дико» | `ground … --wild` | `origin: wild`; рядом с Canon или `@extern` в `strict` — только с `--hitl-approve --reason` |

Затем якоря в коде (`// @scope`, `// @feature`, `// @dod` — только на проверках) и `graph init` 🔒 (шарды доменов, prune в конце). Подробный регламент усыновления — [WORKFLOW.md](WORKFLOW.md), «Усыновление сироты».

### 5.3. `armory-coherence`

| Шаг | Команды |
|---|---|
| overrides 🔒, check 🔒 | `coherence [--task <id>] [--phase warm|implement|diffuse]` |
| heal | `coherence --align --task <id>` после проверки среза; сверка фичи вне задачи — `coherence --align --feature <F-ID>`: без решения задаёт вопрос оператору, после «да» выравнивает ([§14](#14-канал-решения-человека-hitl)); `canon rehash` |
| tools | `tool check` (codemode) |
| rebuild | `graph init` |
| drift | пересказать мутации цепочки фичи: дрейф — сигнал, не приговор |

---

## 6. Canon и правила: architect, canon-create

![Трассы architect и canon-create](assets/trace-canon-architect.svg)

| Шаг | Команды | Гейт |
|---|---|---|
| 1 sessions 🔒 | `session list` | чужие `busy` держат замок; молчащие дольше 30 минут — нет |
| 2 role | `session role --to architect [--lock-sessions]` | `--lock-sessions` ставит чужие сессии в `blocked` |
| 3 canon-list | `canon list` | — |
| 4 canon-edit | `canon add --id --scope --doc [--domain] [--shard]` | правка `canon/` пересчитывает `rootHash` |
| 5 verify 🔒 | `graph init`, `coherence` | карта сошлась |
| 6 return | `session role --to coordinator --unlock-sessions` | чужие снова `busy` |

**Защищённые наборы** (движок, скиллы, хуки, конфиг, overrides): правка не из `architect` создаёт цель `tamper` в `armory_spec/process/`. Пока цель открыта, `ready` и `archive` стоят. Закрывает `process done <uuid> --resolution accepted|reverted|rejected`. Подробно — [ARCHITECTURE.md](ARCHITECTURE.md), раздел 9.

`armory-canon-create` — короткий путь того же: role 🔒 → scope → add → verify 🔒.

---

## 7. Задача: task-create

![Трасса armory-task-create](assets/trace-task-create.svg)

Два входа: `new --from-draft T-ID` (драфт закрывается, `sourceDraft` в мете) и `new <id> --title … --scope …` из описания человека. Задача рождается в `propose / cold` — это бэклог. Взять в работу — отдельная трасса `armory-task-warm`.

Пакетный путь сразу в `hot` — `new <id> … --dod … --slice … --impact --ready [--go]` — проходит **те же ворота** `ready` ([§9](#9-гейт-ready)). Подходит только для ясной задачи: открытые вопросы ведут через `cold → warm`.

Оверлей задачи `armory_spec/tasks/<id>/` (полный разбор — [WORKFLOW.md](WORKFLOW.md), «Оверлей задачи»):

| Файл | Что | Пишет |
|---|---|---|
| `meta.json` | фаза, readiness, scope, слайсы, `hitlDecisions`, `acceptCursor` | CLI |
| `dod.json` | критерии DoD и `verified` | `propose`, `run`, `diffuse` |
| `probes/*.mjs` | пробы задачи | coordinator, proposer |
| `slices/<S>.md` | бриф слайса для dev | `slice plan`, `slice brief` |
| `decisions.md` | живые договорённости | любая роль |
| `handoffs.jsonl` | эстафета ролей | `handoff`, `reject` |
| `.armory/state/<id>/failures.json` | боль проб (локально) | `run`, `diffuse`, `reject` |

---

## 8. Прогрев: task-warm и reopen

![Трасса armory-task-warm](assets/trace-warm.svg)

| Шаг | Команды | Что даёт |
|---|---|---|
| 1 warm 🔒 | `warm <id>` | чистое дерево, FSM, снятие паузы, бриф `<armory kind="warm">` |
| 2 drift | `coherence --task <id> --phase warm` | мутации цепочки фичи; прогрев не роняет |
| 2.1 investigate | `investigate <id> --source … --finding … --question "Q1|…"`; ответ — `--answer "Q1|…"` | `decisions.md`, `openQuestions`, `hitlDecisions` |
| 3 propose 🔒 | `propose <id> --scope <glob> --dod "ID|F|…|probe"` | DoD + scope → `warm` |
| 4 impact 🔒 | `impact <id>` | Canon, Baseline, чужие задачи; чужая фича → HITL; `blastRadius` |
| 5 slice | `slice <id> "S1|…|scope|DOD|parallel|seq"` | слайсы с `dependsOn` |
| 6 plan | `slice plan --task <id> --slice S1 --goal … --anchor … --contract … --step "f|что|проверка"` | `slices/<S>.md` |
| 7 probes | `tasks/<id>/probes/*.mjs` | `exit 0` = PASS |
| 8 ready 🔒 | `ready <id>` | `hot`, `readyAt = HEAD` ([§9](#9-гейт-ready)) |

**Бриф прогрева** собирается одним блоком: phase, readiness, scope, фичи, parent; хвост `decisions.md`; последние 3 handoff; боль (failed / stale); слайсы с планом или `NO_PLAN`; открытые вопросы; фичи Триады и дрейф их хешей; импакт (Canon и DoD Baseline); строка `next:`.

**Reopen** — доработка архивной задачи:

| Шаг | Команды | Что даёт |
|---|---|---|
| reopen 🔒 | `reopen <id> --reason "…" [--scope a,b]` | новая итерация `<id>.rN` в `cold`; `--scope` заменяет scope родителя, без флага наследуется |
| reopen-iteration | — | `parentTask`, фичи родителя; принятые DoD → `blastRadius`; архив родителя не тронут |
| reopen-goal | прочитать `goals/<id>.md` | итог родителя → шаг 3 прогрева; старые DoD baseline затеняются `diffuse --shadow` |

FSM запрещает `warm` архивной задачи и `reopen` активной. Пауза снимается только `warm` (или пакетным `propose --ready`).

---

## 9. Гейт ready

![Гейт ready](assets/gate-ready.svg)

Проверки идут по порядку; первая сработавшая отказывает с контрактом из пяти частей:

1. **tamper** — открытая цель `tamper` без `sourceTask`.
2. **FSM** — фаза `propose`, задача не на паузе и не в архиве.
3. **Чистое дерево** — `git status --porcelain` минус `.armory/` и `cleanCheck.ignore`. Грязно — файлы названы, `readyAt` не пишется, предложен коммит.
4. **Честность проб** — `probeTouchesScope`; в `strict` dev не правит пробы.
5. **Готовность** (`assertReadyGate`) — DoD > 0, файлы проб на диске, `openQuestions = 0`, план слайсов (в `strict` или при `requireDevPlan`).

Прошло: `readiness = hot`, `readyAt = HEAD` (точка отсчёта дельты), `probeEvidence` (хеш и код выхода проб на входе), `seq++` сессии, событие `armory.phase` в журнале. Те же ворота стоят в `new … --ready`, `propose --ready [--go]` и макро `armory task`. Профиль меняет жёсткость матрицы ролей, но не эти ворота.

---

## 10. Реализация: dev и pain

![Трассы dev и pain](assets/trace-dev-pain.svg)

| Шаг | Команды | Правило |
|---|---|---|
| 1 status 🔒 | `status`, `board` | задача `hot` и не на паузе; пауза → `warm` |
| 1.1 drift | `coherence --phase implement` | ожидается код в scope |
| 2 brief | `slices/<S>.md`, `slice brief --task <id> --slice <S> --for-subagent` | план пуст → не начинать |
| 3 implement 🔒 | правка кода | только scope; вне scope → `propose` / `ground` |
| 4 slice-doing | `slice status --task <id> --slice <S> --status doing` | субагенту — только при «ДА» и плане `READY` |
| 5 probes 🔒 | `run --task <id>` | `after-edit` уже пометил пробы `stale` |
| 6 pain | `pain --task <id>` | только сбои → назад к коду |
| 7 review 🔒 | `slice status --slice all --status review`, `handoff --to diffuser`, `session role --to diffuser` | `done` ставит вычитка, не dev |

`armory-pain` разбирает сигнал: `probe_fail` (код или проба неверны), `probe_error` (проба сломана, exit не 0 и не 1), `conflict` (дельта спорит с Baseline → `armory-diffuse`, затенение). Шаги: pain 🔒 → rerun (`run`) → cascade (провалы из каскада приёмки проекта, если он есть; в стенде QNC — `tools/verify.mjs <runDir> --failures --task <id>`) → signal.

Границы dev: в `strict` правка вне scope, до `ready` и правка `probes/` или `tests/` — `deny`; в `normal` смежные файлы — `warn` один раз.

---

## 11. Приёмка: diffuse

![Трасса armory-diffuse](assets/trace-diffuse.svg)

| Шаг | Команды | Что происходит |
|---|---|---|
| 1 role 🔒 | `session role --to diffuser` | — |
| 1.1 drift | `coherence --phase diffuse`; после сверки `--align` | дрейф сверяется с пробой |
| 2 tact 🔒 | `diffuse --task <id>` | **такт 1**: пробы задачи и `baseline/`, кеш по хешу (`cached="F-…"`), полное покрытие + PASS → `verified (probe)`, красное → `pain`; **такт 2**: вычитка всех DoD `partial`/`manual`, Canon global и touched, `reviewScope` |
| 3 verdict 🔒 | `diffuse --task <id> --confirm-review` или `reject --task <id> --dod <D> --reason "…"` | сошлось → слайсы `done`; расхождение → слайс `review → doing`, боль в `failures.json`, задача к dev |
| 4 shadow | `diffuse --shadow BASE:NEW --reason "…"`; разные фичи → `--hitl-approve` | старая проба baseline уходит в `history/`; решение — в `hitlDecisions` |
| 5 archive 🔒 | `archive --task <id>` | [§12](#12-archive-изнутри) |
| 6 reopen | `reopen <id>` | новая итерация ([§8](#8-прогрев-task-warm-и-reopen)) |

Приёмщик не чинит: расхождение — `reject`, а не правка из роли diffuser.

---

## 12. Archive изнутри

![Archive изнутри](assets/archive-internals.svg)

**Гейты:** нет открытой цели `tamper`; фаза `diffuse`, не на паузе; `failed = 0` и отчёт не `stale`; слайсов больше нуля и все `done`; все DoD `verified`.

**Четыре шага:**

1. Затенённые пробы (`shadowedReport`) → `history/`.
2. DoD и пробы задачи → `baseline/`.
3. Итог задачи → `goals/<id>.md`.
4. Папка `tasks/<id>/` → `tasks/archive/<id>/`.

**После:** дельта индекса от `indexedAt` и печать только файлов задачи; к фиче — дельта задачи, а не весь scope; `rebuildGraph` + prune (след в `history/prune.jsonl`); все сессии на задаче → `coordinator` с адресным сообщением на шине; журнал `armory.phase`, сигналы и исходы для ADAS (сама калибровка не запускается).

**Макро `armory accept`** — пробы с baseline → проверка, что вычитка сделана (DoD `verified`, слайсы `done`) → `archive`. Подтверждение вычитки `accept` не ставит. `acceptCursor` хранит отпечаток проб и шаг: повторный вызов на том же отпечатке не повторяет пройденное.

После архива задача закрыта: `warm` её не поднимет, доработка — только `reopen`. `drop` отправляет задачу в архив со статусом `dropped` и так же отпускает сессии.

---

## 13. Сессия: tick, exit и гейты сессий

![Сессия: состояния и гейты](assets/session-gates.svg)

| Состояние | Как войти | Права |
|---|---|---|
| `busy` | триггер, `session start`, `resume` | гейты профиля; держит замок `architect` |
| `stopped` | хук `stop` на чистом ходе, `session stop` | гейты те же; замок не держит |
| `blocked` | `msg --block`, `session block --target <id>`, `--lock-sessions`, `tamper` в `strict` | только чтение: одна команда `status`, `session status`, `inbox` или `board` без цепочек и записи |
| нет файла | `session end`, триггер выхода | Armory выключен, fast-хук отвечает `allow` |

- Блок снимает другая сессия или человек: `session unblock --target <id>` или `--all`.
- Замок `architect`: чужие `busy` его держат, кроме молчащих дольше 30 минут (последний тик или `mtime` файла сессии). Под `--lock-sessions` молчащие тоже блокируются.
- Событие без id при живых сессиях скоупа — строжайшая политика (`strict coordinator`) в памяти, без файла.
- Файл сессии пишут только хуки и CLI; агент `.armory/sessions/` не правит ни инструментом, ни shell.
- Файл удалён руками — `coherence_warn` в тике, воркфлоу не ведётся.

`armory-tick`: pulse (тег тика) → status → recovery (после сжатия: якорь, задача, роль). `armory-exit`: status → pause задачи (по желанию) → `session end` → stop → orphan (сирота-сессия). Подробно о скоупах — [SCOPES.md](SCOPES.md), раздел 8.

---

## 14. Канал решения человека (HITL)

![Канал решения человека](assets/hitl-channel.svg)

**Канал** — путь, по которому решение человека доходит до гейта так, что агент не может его подделать. Хук `prompt-submit` читает текст сообщения оператора; агент этот текст не пишет. Флаги CLI пишет агент. Поэтому у решения есть источник:

| `source` | Как записано | Что даёт |
|---|---|---|
| `operator` | ответ на вопрос Армори: `1` / `2` / `3`, блиц `1 1`, «да» / «да N» / «нет»; или строка с начала строки (`армори`, `allow`, `accept seal` тоже): `armory: разрешаю push <ветка>[, <ветка>…]`, `armory: принимаю сверку <F-ID>[, <F-ID>…]` | разрешение для гейта |
| `agent` | `investigate --answer`, `diffuse --shadow --hitl-approve`, `ground --wild --hitl-approve` | след решения |

Каждое решение `{ at, kind, decision, target, note, source, evidence? }` пишется в три места: сессию (`hitlDecisions`, живёт до `session end`), мету задачи (`meta.hitlDecisions`, если задача есть) и журнал (`.factory`, событие `armory.hitl`). Виды: `gate_implement`, `dod_conflict`, `shadow_approve`, `canon_escalation`, `question_answer`, `slam_wild`, `push`, `seal_accept`.

**Вопрос Армори — человек отвечает «да».** Команд человек не набирает. Где нужно его решение, движок сам заводит вопрос в сессии (`hitlAsks`, номер `#N`): факты и риски считает CLI, а не агент. Агент показывает вопрос дословно и заканчивает ход.

- Ответ — **обычным сообщением в чат**, цифрой: `1` — да, `2` — нет, `3` — подробности (дифф или коммиты; вопрос остаётся открытым). На несколько вопросов — блиц по порядку номеров: `1 1`, `3 1`. Работают и `да`, `нет`, `да 2`. Кнопка формы харнесса проходит мимо `prompt-submit` (проверено в облачном агенте Cursor: клик не даёт тика), такое решение не отличить от слов агента.
- Вопрос живёт одно сообщение. Любой другой текст, в том числе «да, но…», его снимает. Неразобранный ответ («да» или одна цифра при нескольких вопросах) ничего не решает и вопросы не снимает.
- «Да» принимает ровно то, что посчитал движок: агент не может расширить цель. «Нет» пишется как `decision = decline`.

**Сверка фичи вне задачи.** У каждой фичи есть печать — sha256 её файлов на момент последней сверки. Новый хеш — подсветка мутации, а не поломка. Отметить файлы сверенными — утверждение «фича всё ещё про то же требование». Это решает человек:

1. Агент выполняет `coherence --align --feature <F-ID>`. Решения нет — команда заводит вопрос «файлы фичи изменились с последней сверки — отметить как сверенные?»: пути, `+N/−M` от коммита прошлой сверки, задетый Canon, пробы фичи (или «проб нет — изменения не проверены»).
2. Оператор отвечает `1` (да). Хук пишет `seal_accept` с уликой `evidence` — sha256 путей из вопроса.
3. Агент повторяет команду. Выравниваются ровно хеши из улики. Путь, изменённый после ответа, отбивает команду целиком — будет новый вопрос.
4. Пропавшее звено (файл удалён) сверкой не лечится: `feature unref` или `feature remove`.

Глобальный `coherence --rehash-sources` остаётся ручным рычагом с риском: он переснимает всё без сверки цепочки.

**Гейт `git push`** (любой профиль сессии): ветки названы явно, и каждая есть среди разрешений `source = operator` этой сессии. Иначе `deny`, и хук сам заводит вопрос «разрешить push этих веток до конца сессии?»: сколько коммитов уходит, нет ли на origin коммитов, которых нет локально. Не покрываются и вопроса не открывают: голый `git push`, `--all`, `--mirror`, `--tags`, удаление (`--delete`, `:ветка`), `--force`, `-f`, `+refspec`, подстановка `$(…)`.

**Граница канала.** Промпт субагента тоже проходит `prompt-submit`, поэтому агент-родитель может выдать разрешение сессии субагента; «да» субагента попадает в его собственную сессию, где вопросов родителя нет. След остаётся в журнале с id сессии; закрыть это может только харнесс, который отличает промпт человека от промпта агента.

---

## 15. Полка: codemode, ADAS и ручные рычаги

![Полка: что трасса сама не дёргает](assets/shelf-codemode-adas.svg)

| Что | Команды | Где живёт |
|---|---|---|
| **RSI / codemode** — свой тулинг | `tool register` → `.armory/rsi/`; `tool promote` → `armory_spec/codemode/registry.json`; `tool check`; `tool list` | трасса `armory-rsi` ([SKILLS.md](SKILLS.md), раздел 5) |
| **ADAS / evolve** — самокалибровка | `evolve` (веса `signals.json` после `minOutcomes`), `fix <sha>` (кандидат на промах) | `armory-evolve.mjs`; ядро его не импортирует; PASS/FAIL не трогает ([ADAS.md](ADAS.md)) |
| **Карта глазами** | `graph serve --open`, `graph export --mermaid|--obsidian`, `query --grep|--file` | [VISUALIZER.md](VISUALIZER.md) |
| **Досье и уровень** | `dossier --task|--files`, `level --signals a,b` | [DOSSIER.md](DOSSIER.md) |
| **Усыновление** | `adopt --level 1|2|3`, `adopt decline --file --reason` → `armory_spec/adoption/declined.jsonl` | [ADOPTION.md](ADOPTION.md) |

**Полуавтомат** — срабатывает внутри других команд: prune в конце пересборок (ручной — `prune --dry-run`); дрейф в тике и `warm`; оверрайды в брифе под роль и скилл (тик сообщает `overrides_updated`); оптика `traversal.md` фильтрует карту и `discover`; локальный индекс `.armory/cache/index` даёт дельту для `archive`.

**Макрокоманды** ([SKILLS.md](SKILLS.md), раздел 3.3): `armory task "<описание>"` — `new` + каркас `propose` + `warm`; `armory check` — пробы задачи, при падении — досье; `armory accept` — [§12](#12-archive-изнутри).

**Ручные рычаги с риском:** `coherence --rehash-sources` — пересъёмка печати всех фич без сверки цепочки; `coherence --align --task` — выравнивание после проверки среза.

---

## 16. Что изменилось в этой итерации

Исправления по тест-треку стенда QNC (`doc/armory-test-track.md`, решения D9–D39):

| Решение | Было | Стало |
|---|---|---|
| Событие без id сессии | клиент попадал в общую `default` | при живых сессиях скоупа — строжайшая политика (`strict coordinator`) в памяти |
| D9 замок `architect` | любая чужая `busy` держала замок | молчащие дольше 30 минут не держат; `--lock-sessions` блокирует и их |
| D27 `blocked` | любая команда — `deny` | одна команда чтения: `status`, `session status`, `inbox`, `board` |
| D30 `reopen` | scope только наследовался | `reopen <id> --scope a,b` заменяет scope родителя |
| D23 лишние ссылки фичи | только `feature remove` целиком | `feature unref --id <F> --file <path>`: снимает codeRef, DoD остаются, след `coderef_removed` в prune-log; последний файл — через `feature remove` |
| D36 профили | `ARMORY.md` описывал `relaxed` отдельно | профилей два: `strict` и `normal`; `relaxed` и `balanced` — алиасы `normal` |
| `process take` | значился в roadmap, в CLI не было | убран из roadmap: цели закрывает `architect` через `process done` |
| D38 вложенный скоуп | — | сессия родителя в дочернем не действует (изоляция, [SCOPES.md](SCOPES.md), раздел 8) |
| D39 `git push` | гейт зависел от профиля; решение человека некуда записать | канал оператора ([§14](#14-канал-решения-человека-hitl)), гейт в любом профиле, решения в `hitlDecisions` сессии и задачи и в журнале |
| Подделка решения | файл сессии можно было править | `.armory/sessions/` — `deny` для правки и shell |
| HITL-след | ответы и одобрения не попадали в мету | `question_answer`, `shadow_approve`, `slam_wild` пишутся в `meta.hitlDecisions` и журнал |
| Сверка фичи вне задачи | выровнять можно было только глобальным `--rehash-sources` по просьбе человека; строка дрейфа висела в каждом тике | `coherence --align --feature <F-ID>` сам спрашивает «отметить как сверенные?», человек отвечает «да»; выравниваются только хеши из вопроса ([§14](#14-канал-решения-человека-hitl)) |
| Вопрос Армори | решение человека — строка-команда `armory: …` | движок заводит вопрос с фактами и рисками (сверка, push), человек отвечает цифрой в чат: `1` да, `2` нет, `3` подробности; блиц `1 1` на несколько вопросов |

Проверки: `node tools/armory-selftest.mjs` (28 шагов), `node tools/armory-hello-trials.mjs` (14 испытаний) на стенде QNC.
