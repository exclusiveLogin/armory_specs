# Трёхуровневое усыновление проекта, `Role Merge` и маркеры когеренции

> Единый протокол знакомства Armory Specs с существующим или новым проектом: от HLD и ролевой команды до Merkle-фич, `JSONL`-рёбер и SHA-256 контроля дрейфа.

![Трёхуровневое усыновление, Role Merge и маркеры когеренции](assets/three-level-adoption-role-merge.svg)

---

## 1. Зачем чёткий план знакомства (`Adoption`)

Без стандарта знакомства агент при входе в незнакомый репозиторий либо пытается прочитать всё подряд (переполняя контекст), либо начинает хаотично менять код поверх чужих ролевых правил.

Armory делит усыновление на **три строгих уровня (`L1 → L2 → L3`)**, где каждый уровень оставляет проверяемый и хешируемый артефакт внутри `armory_spec/`:

| Уровень | Что вычитывается | Во что превращается в `armory_spec/` | Команда |
|---|---|---|---|
| **L1 — Канон, HLD и роли** | `AGENTS.md`, ТЗ/HLD, правила проекта, проектные роли | `canon/rules.json` + `canon/<domain>/*.md` + директория `roles` (`Role Merge`) | `armory roles merge` / `adopt --level 1` |
| **L2 — Код, `Features + DoD` и хеши** | Исходники, тесты, спецификации фич | `features/<F-ID>.json` (Merkle) + `graph/edges.jsonl` + `graph/sources.jsonl` (SHA-256, индекс `sources.json`) | `armory feature add\|link` / `adopt --level 2 --rehash` |
| **L3 — Мета и история** | Журналы (`.factory/`), `meta.json`, чаты, доски, отчёты | `history/adopted-runs.jsonl` + рёбра `adopted_from` (с учётом изоляции) | `armory adopt --level 3` |

---

## 2. Уровень 1 (`L1`): Канон и `Role Merge` (принудительный воркфлоу)

### Проблема конкурирующих ролей

Если в проекте уже описана ролевая команда (например, `lead`, `analyst`, `developer`, `designer`, `tester` + внешние `auditor` / `judge`), есть два пути:
- ❌ **Отдать `dev` старому воркфлоу проекта:** ломается дисциплина Armory (`propose → slice brief → run/pain → two-tact diffuse → archive`), теряются гейты и `failures.json`;
- ✅ **`Role Merge` с принудительным переключателем воркфлоу (директория `roles`):** при знакомстве Armory вычитывает проектные роли, **вливает недостающие доменные ограничения внутрь собственных ролей Armory**, а внешние роли приёмки/суда оставляет нетронутыми.

### Механика переключения (принудительно через промпт/хук)

1. При `armory roles merge` формируется директория `roles` ([ADR 0001](adr/0001-ekstrakciya-v-npm-paket.md)). Родительский путь директории и имена JSON-файлов ролей ADR не задаёт. Текущий полигон пока хранит Role Merge в одном `armory_spec/roles.json`.
   - индекс `roles.json` по схеме `RoleIndex`: `schemaVersion`, `updatedAt`, `workflowOwner: "armory"`, `fallbackWorkflow: "project"`, `forcePromptSwitch`, `sourceDocs`, `externalRoles`, `hash`;
   - `sourceDocs`: пути и SHA-256 хеши проектных документов ролей (например, `doc/roles.md`, `orchestrators/rules.md`);
   - `externalRoles`: внешние независимые роли (например, `["auditor", "judge"]`), которые **не поглощаются** и сохраняют свой контур;
   - отдельный JSON на каждую внутреннюю роль Armory (`coordinator`, `explorer`, `proposer`, `dev`, `diffuser`, `architect`) по схеме `RoleEntry`: `role`, `absorbedProjectRoles`, `workflowFocus`, `injectedRules`.
2. **Пока сессия Armory активна:** хуки (`<armory kind="bootstrap|tick">`) и JIT-бриф (`<armory kind="jit">`) принудительно указывают: действует **именно воркфлоу Armory** + влитые правила для текущей роли, а проектный воркфлоу заморожен.
3. **При выходе (`armory-exit`):** тег `<armory kind="exit" active="false">` снимает переопределение и явно возвращает штатный проектный воркфлоу и исходные роли.

---

## 3. Уровень 2 (`L2`): модель размечает фичи, скрипт только записывает

Скрипт не выводит фичу из документации и ADR. Он не решает, какой файл к какой фиче относится. Это делает модель: читает доку и ADR, называет фичу, выбирает файлы и DoD, затем вызывает `feature add` / `feature link`. Скрипт записывает это решение в `features/<F-ID>.json`, пересобирает `nodes.jsonl` и `edges.jsonl` и снимает SHA-256.

L2 ведётся строго по трассе скилла `armory-init` (полный регламент — [WORKFLOW.md](WORKFLOW.md), Этап 1):

![init: каркас, ландшафт, драфты по срезам, разбор](assets/init-landscape-drafts.svg)

1. **`init` — каркас и сверка хешей.** Разошедшийся хеш не ошибка, а строка в очереди драфтов: дока → `drafts/features.jsonl`, код → `drafts/design.jsonl`. Вложенный пакет монорепозитория получает свой скоуп через `init --nested`; родительский Armory этот пакет в карту не берёт. Порядок команд и настройки скоупа — [SCOPES.md](SCOPES.md).
2. **Ландшафт глазами модели.** `query`, `discover`, README/ADR/ТЗ; массовая выборка — свой codemode/regex в `.armory/tools/`.
3. **Драфты по срезам.** Каждая находка — одна строка: `draft add --slice design|features|tasks --key <стабильный ключ> [--file ...] [--title ...]`.
4. **Разбор.** `design` → `ground` / `graph link`; `features` → `feature add|link`; `tasks` → `new --from-draft` (задача в `cold`, драфт закрывается).
5. **Хеши.** `coherence --rehash-sources` (или `adopt --level all --rehash`).

**Идемпотентность по хешам.** Повторный `init` не плодит вторые строки: закрытый драфт с тем же хешем пропускается, тот же ключ обновляется на месте; переобработать принудительно — `init --force` / `draft add --force`. Ушедшее расхождение (rehash, смена `codeRefs`, Canon или конфига) init закрывает сам (prune → `done`, строки модели не трогаются). Срез дизайна — максимум того, что можно собрать механически; фичи, задачи и якоря определяет модель.

## 4. Merkle-фичи, `JSONL`-рёбра и SHA-256 маркеры когеренции

### Почему отдельные Merkle-файлы фич + `edges.jsonl`

Хранить все фичи и все связи в одном монолитном JSON-графе неудобно: при параллельной работе разных чатов растут конфликты слияния, а при росте проекта нельзя точечно прочитать одну фичу.

1. **Фичи как Merkle-файлы (`armory_spec/features/<F-ID>.json`):**
   - каждая фича лежит в отдельном файле (имя = `ID`, например `F-AUTH-OAUTH.json`);
   - содержит `canonRefs`, `docs`, `dodIds`, `codeRefs[]` (`file`, `anchorId`, `symbol`, `fileHash`) и `dependsOn`;
   - несёт собственный канонический SHA-256-хеш `hash` (`computeFeatureHash`), который входит в `featuresHash` в `triad.json`.
2. **Связи в append-only JSONL (`armory_spec/graph/edges.jsonl`):**
   - каждая связь пишется одной строкой (`{ op: "link"|"unlink", from, to, kind, at }`);
   - поддерживаются типы: `scope`, `verifies`, `implements`, `depends_on`, `grounds`, `touches`, `adopted_from`, `belongs_to`;
   - **почему JSONL:** мгновенный поиск через `rg` / `Grep`, минимальные merge-конфликты, прозрачный аудит-трейл для мониторинга и простая склейка с `features/*.json` в проекцию `triad.json` (`edgesHash`).

### Печать путей (`sources.jsonl`) и короткий индекс (`sources.json`)

После разметки фич с привязанных файлов (исходники из `codeRefs`, документы из `features[].docs` и канона, документы ролей) снимается SHA-256. Это diff между проверками по цепочке фичи: проба, код, DoD, приёмка, задача, канон. Канон тоже фича. Новый хеш подсвечивает мутацию и не говорит, что она плохая.

- Строки текущего состояния — `armory_spec/graph/sources.jsonl`: одна строка на путь (`path`, `sha256`, `kind`, `refs`). Правка переписывает эту строку. Журнал старых хешей не ведётся.
- Короткий индекс — `armory_spec/graph/sources.json`: `sourcesRootHash`, `featuresRootHash`, `edgesHash`, `roleMergeHash`, `coherenceState`. Списка файлов в нём нет. Корень не лежит внутри jsonl.
- `coherenceState`: `clean` — живые байты совпали с печатью; `drifted` — хотя бы одно звено мутировало с прошлой проверки; `stale` — индекс ещё не синхронизирован с новыми фичами.

**Реакция контура.** `armory coherence` печатает `<armory kind="drift">` (фича, звено, путь) и при задаче ещё колонку git (от `readyAt`, до ready — от `HEAD`). Сам факт мутации код выхода не поднимает и печать не переписывает. Исчезнувший файл звена — выход 2. Тикер на следующем ходу вставляет ту же подсветку в контекст, без просьбы немедленно переснять хеши.

Печать двигает только проверка среза: `coherence --align --task <id>` переписывает пути этой задачи, чужие фичи и Baseline не трогает. `coherence --rehash-sources` переснимает весь каталог и в выводе помечен как риск: цепочка утверждений этой командой не проверялась.

---

## 5. Уровень 3 (`L3`): Усыновление меты, журналов, чатов и досок

На третьем уровне Armory собирает исторический контекст проекта (журналы задач, `meta.json`, решения из трекеров/досок) в `armory_spec/history/adopted-runs.jsonl`:
- в обычном проекте читаются `.factory/journal.jsonl`, доски и мета с привязкой к фичам через рёбра `adopted_from`;
- **соблюдение `Canon`-изоляции:** если в проекте действует правило изоляции (например, `CANON-AUDIT-ISOLATION` в бенчмарках), `L3` категорически не читает чужие прогоны и `audit/` — переносит только указанный `--run <dir>` (свой текущий прогон) либо открытый агрегат отчётов (`reports/index.json`).

---

## 6. Быстрый рецепт усыновления (CLI)

```bash
# L1: Канон + слияние проектных ролей (Role Merge)
node tools/armory.mjs roles merge --doc doc/roles.md --doc orchestrators/rules.md

# L2: Регистрация Merkle-фич и рёбер в edges.jsonl
node tools/armory.mjs feature add --id F-AUTH --title "Аутентификация" --domain auth \
  --canon CANON-AUTH --dod DOD-AUTH-1 --doc docs/AUTH.md --file src/auth/index.mjs
node tools/armory.mjs feature link --from F-AUTH --to F-BILL --kind depends_on

# L1+L2+L3: Сборка Триады, снятие SHA-256 хешей исходников и проверка когеренции
node tools/armory.mjs adopt --level all --rehash
node tools/armory.mjs discover
node tools/armory.mjs coherence

# Подсветка мутации (печать не пишется; новый хеш — не поломка):
node tools/armory.mjs coherence --task <id> --phase implement

# Срез после сверки цепочки. Весь каталог без сверки — --rehash-sources, в выводе это риск.
node tools/armory.mjs coherence --align --task <id>
```

---

## 7. Навигация, поиск по артефактам и самогенерация `RSI`-тулзов

Чтобы новая сессия или модель сразу понимала, **где что лежит и как искать без чтения всего репозитория**, работают три опоры:

1. **Единый CLI-поиск (`armory query`):**
   - по файлу кода: `node tools/armory.mjs query --file src/auth/index.mjs` (сразу возвращает владеющую Merkle-фичу, `DoD`, `Canon`, доменный шард, `fileHash` и рёбра);
   - по узлу или домену: `node tools/armory.mjs query --id F-AUTH` или `--domain auth`;
   - по типу связи или подстроке: `node tools/armory.mjs query --edge-kind depends_on --grep auth`.
2. **Быстрый текстовый поиск в `JSONL` и точечное чтение:**
   - сам `armory_spec/graph/triad.json` остаётся тонким оглавлением (без массивов `nodes[]`/`edges[]` — только хеши, `stats`, `features{}` и `domains{}`);
   - весь контент графа вынесен в плоские **`armory_spec/graph/nodes.jsonl`** и **`armory_spec/graph/edges.jsonl`**, которые ищутся напрямую через `rg "<ID|file>" armory_spec/graph/nodes.jsonl armory_spec/graph/edges.jsonl`;
   - детали одной фичи берутся только из `armory_spec/features/<F-ID>.json`, а домена — из `armory_spec/graph/domains/<domain>.json`.
3. **Схемы для генерации своих тулзов (`RSI / codemode`):**
   - все форматы описаны в папке `schema/`; публичный вход — barrel `schema/armory.mjs` (`FeatureFile`, `EdgeRecord`, `SourcesIndex`, `TriadGraph`, `RoleIndex`, `RoleEntry`, `DoDCriterion`, `HitlDecision`, `HitlAsk`, `CodeAnchorRef`, `OverrideFront`), а готовые хелперы чтения лежат в `tools/armory-core.mjs`;
   - модель может сгенерировать собственный прикладной скрипт в `.armory/rsi/<name>.mjs` (см. скилл `armory-rsi`), зарегистрировать его через `armory tool register` и при пользе перенести в `armory_spec/codemode/` (`tool promote`).
