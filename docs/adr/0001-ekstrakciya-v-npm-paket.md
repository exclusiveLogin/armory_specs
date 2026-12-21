# 0001. Экстракция Armory в npm-пакет

Дата: 2026-12-21.
Статус: принято как целевая структура поставки. Код пакета ещё не собран.

## Контекст

Ядро Armory сейчас vendored внутри полигона Quantum Neural Core:

- CLI и модули: `tools/armory.mjs` и `tools/armory-*.mjs`;
- схема: один файл `schema/armory.mjs` (522 строки, Zod);
- роутер `ARMORY.md`, 16 скиллов в `.cursor/skills/armory-*` и `.agents/skills/armory-*`;
- хуки `.cursor/hooks.json`, `.claude/settings.json`, плагин `sandboxes/opencode/armory-plugin.mjs`;
- карта стенда `armory_spec/`, включая канон QNC.

Репозиторий `armory_specs` пока содержит документацию и четыре markdown-шаблона оверрайдов. Рантайма в нём нет. README уже говорит, что после экстракции шаги станут `npx armory …`.

Чужой команде нужно поставить Armory в свой проект и получить то же поведение, что на полигоне: гейты, трассы, карту `armory_spec/`. Копировать файлы стенда руками для этого недостаточно: хуки и скиллы зовут `node tools/armory.mjs`, а канон QNC чужому продукту не принадлежит.

Стенд остаётся полигоном. Решение стенда зафиксировано отдельно в `quantum_ai_benchmark`, ADR `0011`: архитектура живёт с инструментом.

## Решение

### 1. Гибридная поставка

Armory отдаётся **npm-пакетом с CLI** и **проектными шаблонами**, которые раскладывает `init`.

- Один npm без скиллов и хуков не включает воркфлоу агента.
- Одни скиллы без движка не держат гейты.
- Гибрид повторяет сегодняшнее устройство QNC: движок версионируется пакетом, карта и регламенты живут в репозитории команды.

Имя пакета на момент решения: `armory-specs`. Бинарь: `armory`. Точные имена публикации можно уточнить при сборке, контракт команд — нет.

### 2. Что кладёт `npm install` до `init`

`npm install` пишет пакет в `node_modules/`. Дерево чужого репозитория до `npx armory init` не меняется.

Слои пакета до инициализации:

1. **Инструкции, markdown.** Шаблоны `ARMORY.md`, трассы `SKILL.md`, шаблоны оверрайдов `templates/overrides/*.md`. Документация `docs/` может ехать справкой, это не рабочие трассы. Сейчас в полигоне 16 трасс Armory; к ним добавляется отдельный скилл создания оверрайдов, запускаемый только ролью `architect`. Имя этого скилла в решении ещё не задано.
2. **Движок, `.mjs`.** CLI, ядро, хуки, policy, protect, selftest, визуализатор. Это детерминированные валидаторы и гейты. Слово **codemode** сюда не относится: прикладные скрипты проекта появляются уже после `init`.
3. **Схемы.** Целевая раскладка — папка `schema/`, не один файл на 522 строки. См. раздел 5.
4. **Адаптеры харнессов.** Шаблоны хуков Cursor и Claude, плагин OpenCode.
5. **Пустой каркас `armory_spec/`.** Шаблоны формы: `config.json`, пустой `canon/rules.json`, пустой `baseline/index.json`, пустой `codemode/registry.json`.

До `init` в пакет **не** входят:

- канон, фичи, baseline и `overrides/traversal.md` стенда QNC;
- живая карта чужого проекта;
- `.armory/` сессии;
- RSI/codemode-скрипты, которые модель напишет потом;
- `tools/factory-log.mjs` и мост `.factory/` — адаптер стенда, он срабатывает только если журнал есть;
- стендовые испытания `armory-hello-trials.mjs`, `armory-init-bench.mjs`, `fixtures/armory-hello/`;
- скиллы `bench-dev`, `bench-auditor`, `bench-judge`.

Канон QNC в пакет не копируется. У принимающей команды появляется свой пустой Canon.

### 3. Поток `init`

Команда ставит пакет так:

```bash
npm install -D armory-specs
npx armory init
```

`npx armory init` создаёт `armory_spec/` и локальный `.armory/`, кладёт `ARMORY.md`, скиллы и хуки под найденный харнесс, дописывает `.gitignore` для `.armory/`, не трогает `src/` и тесты, не подставляет канон QNC.

Оверрайды трасс `init` не создаёт. Это не артефакт установки.

Дальше команда коммитит `armory_spec/`, скиллы и хуки. Работа агента включается фразой «используй армори» / `armory` или командой `npx armory session start --role coordinator --profile normal`. Выключение — «выключи армори» или `npx armory session end`.

Разметку фич, DoD и Canon своей системы делает уже проект, не установщик. Обновление движка — `npm update armory-specs`. Карта остаётся в git команды.

Перед публикацией из хуков, скиллов и текстов отказов убираются жёсткие пути `node tools/armory.mjs`. Команды шаблонов зовут `npx armory` или локальный bin пакета. Политика больше не считает `tools/` и `schema/armory.mjs` путями стенда: защищается пакет и проектные хуки.

### 4. Рантайм после `init`

После инициализации в проекте работает триада внимания:

- **Canon** — верхние правила команды в `armory_spec/canon/rules.json`;
- **codemode** — прикладные скрипты проекта в `.armory/rsi/` и, после promote, в `armory_spec/codemode/`;
- **ADAS / RSI** — опциональная эволюция проверок (`armory-evolve.mjs`, команда `armory evolve`) и самоуправляемый тулинг. Ядро без ADAS работает.

Это рантайм проекта, не содержимое pre-init пакета. Пакет везёт только команды движка, которые этими слоями управляют.

Оверрайды трасс — контракт рантайма ядра, не конфиг и не шаг `init`. Ядро опрашивает markdown-файлы в `armory_spec/overrides/` и `armory_spec/tasks/<id>/overrides/` и подмешивает их к трассам. Создание файлов остаётся ручным, как сейчас: команда пишет markdown по контракту `docs/OVERRIDES.md`. Отдельный скилл создания оверрайдов запускается только от `architect`. Шаблоны `templates/overrides/` остаются образцом формы, не автогенерацией `init`.

`roles` — директория. Прежние решения «файл роли той же структуры, что `roles.json`» и «файл роли перекрывает `sourceDocs` и `externalRoles`» текущим кодом не подтверждаются и ниже не действуют.

Индексный файл — `roles.json` в директории `roles`. Схема индекса — `RoleIndex` (бывший `RoleMergeFile`). По текущему коду и схеме все поля индекса глобальные, одно значение на весь `roles.json`: `schemaVersion`, `updatedAt`, `workflowOwner`, `fallbackWorkflow`, `forcePromptSwitch`, `sourceDocs`, `externalRoles`, `hash`. `workflowOwner` всегда `armory`. `fallbackWorkflow` всегда `project`. Поле `mergedRoles` удалено.

Каждая роль — отдельный JSON-файл в той же директории `roles`, рядом с индексом. Схема файла роли — `RoleEntry` (бывший `RoleMergeEntry`): `role`, `absorbedProjectRoles`, `workflowFocus`, `injectedRules`. По текущему коду файл роли не перекрывает поля индекса: хук, CLI и `coherence` читают `sourceDocs`, `externalRoles`, `fallbackWorkflow` и `hash` только с общего `roles.json`.

Формула `RoleIndex = RoleEntry` плюс только глобальные поля текущим кодом не подтверждается: индекс не содержит полей `RoleEntry`, а поля индекса не лежат внутри записи роли. Схемы `RoleEntry` и `RoleIndex` хранятся в пакете `schema` и реэкспортируются barrel. Родительский путь директории и имена JSON-файлов ролей этим решением не заданы. Текущий полигон пока хранит Role Merge в одном `armory_spec/roles.json`.

Текущая Zod-схема лежит в QNC как `schema/armory.mjs`, не в `tools/`. Она проверяет Canon, фичи, граф, задачи, сессии, конфиг, критерии DoD, отчёт боли и реестр RSI через `checkArmory`. Конфиг хуков Zod не валидирует. Отдельных экспортов `CanonIndex` и `BaselineIndex` сейчас нет.

### 5. Разрез схемы

При экстракции `schema/armory.mjs` не остаётся одним файлом. Целевая раскладка:

```text
schema/
├── armory.mjs           # barrel: реэкспорт всех схем + checkArmory
├── shared.mjs           # общие enums и HITL-типы
├── canon.mjs
├── features.mjs
├── baseline.mjs         # DoDCriterion; позже — схема baseline/index.json
├── graph.mjs            # включая CodeAnchorRef
├── tasks.mjs
├── sessions.mjs
├── config.mjs           # ArmoryConfig, включая булев флаг config.override
├── override.mjs         # OverrideFront
├── pain-report.mjs
└── rsi-registry.mjs
```

`OverrideFront` живёт в отдельном файле схемы `override` пакета: `schema/override.mjs`. Это схема ручного markdown-контракта рантайма, не конфиг.

Закрытые решения по экспортам и ролям:

1. `RoleIndex` — только глобальные поля файла: `schemaVersion`, `updatedAt`, `workflowOwner`, `fallbackWorkflow`, `forcePromptSwitch`, `sourceDocs`, `externalRoles`, `hash`. `RoleEntry` — четыре ролевых поля: `role`, `absorbedProjectRoles`, `workflowFocus`, `injectedRules`. Имя `mergedRoles` уходит.
2. `DoDCriterion` — `baseline.mjs`, не `canon.mjs`.
3. `HitlDecision` и `HitlAsk` — `shared.mjs`, не отдельная папка.
4. `CodeAnchorRef` — `graph.mjs`, не `canon.mjs`.
5. Схема файла роли: `roles` — директория, каждая роль отдельным JSON-файлом рядом с индексным `roles.json`.
6. `OverrideFront` уже вынесен в отдельный файл схемы пакета: `schema/override.mjs`. Подтверждено.

Схемы ролей хранятся в пакете `schema` и реэкспортируются barrel. Имя файла схемы ещё не зафиксировано. `RoleIndex` проверяет индексный `roles.json` без `mergedRoles`. `RoleEntry` проверяет файл роли. По текущему коду `RoleEntry` не содержит `sourceDocs` и `externalRoles`. В `shared.mjs` контракты не кладутся: там только enums, HITL и `ARMORY_SCHEMA_VERSION`.

Карта экспортов `schema/armory.mjs`:

| Экспорт | Файл |
|---|---|
| `ARMORY_SCHEMA_VERSION`, `ArmoryRole`, `ArmoryHarness`, `ArmoryProfile`, `SessionStatus`, `TaskPhase`, `TaskReadiness`, `GateMode`, `CoverageKind`, `HitlDecision`, `HitlAsk` | `shared.mjs` |
| `CanonRule`, `CanonShardRef`, `CanonFile` | `canon.mjs` |
| `FeatureCodeRef`, `FeatureFile` | `features.mjs` |
| `DoDCriterion` | `baseline.mjs` |
| `CodeAnchorRef`, `TriadNode`, `TriadEdge`, `EdgeRecord`, `SourceHashEntry`, `SourcesIndex`, `TriadDomainRef`, `TriadDomainShard`, `TriadStats`, `TriadGraph` | `graph.mjs` |
| `SliceStep`, `TaskSlice`, `ShadowReportEntry`, `OpenQuestion`, `TaskMeta` | `tasks.mjs` |
| `ArmorySession` | `sessions.mjs` |
| `ArmoryConfig` | `config.mjs` |
| `OverrideFront` | `override.mjs` |
| `RoleEntry`, `RoleIndex` | контекст директории `roles` |
| `FailureItem`, `FailuresReport` | `pain-report.mjs` |
| `ToolRegistryEntry` | `rsi-registry.mjs` |
| `checkArmory` | barrel `armory.mjs` |

`schema/armory.mjs` остаётся единственным публичным входом. Движок, хуки, защита ядра и скилл `armory-rsi` импортируют только его. `checkArmory` остаётся единственной точкой проверки.

В `schema/shared.mjs` живут типы, на которые ссылаются несколько контрактов:

- enums: `ArmoryRole`, `ArmoryHarness`, `ArmoryProfile`, `SessionStatus`, `TaskPhase`, `TaskReadiness`, `GateMode`, `CoverageKind`;
- HITL: `HitlDecision`, `HitlAsk`;
- `ARMORY_SCHEMA_VERSION`.

Контрактные файлы импортируют `shared.mjs`. `shared.mjs` контракты не импортирует. Так нет циклов: сессия зависит от фазы задачи и HITL, слайс и реестр RSI — от роли, конфиг — от профиля и режима гейтов, `EdgeRecord` берёт `kind` у ребра графа и остаётся в `graph.mjs`.

Порядок разреза:

1. `shared.mjs` — enums и HITL;
2. `canon.mjs`;
3. `features.mjs`;
4. `graph.mjs`;
5. `tasks.mjs`;
6. `sessions.mjs`;
7. `config.mjs`;
8. `override.mjs`;
9. схемы директории `roles`;
10. `pain-report.mjs`;
11. `rsi-registry.mjs`;
12. `baseline.mjs` можно вести вместе с features/DoD, но файл контракта отдельный;
13. последним собирается barrel `armory.mjs`.

После разреза в защищённый набор `engine` входит вся папка `schema/`, не один файл.

Сам разрез в этом решении не выполняется: это целевая структура пакета.

## Почему так, а не иначе

- **Только npm-пакет — отвергнуто.** Без скиллов и хуков агент не получает трассы и гейты, как на полигоне.
- **Только скиллы — отвергнуто.** Инструкции не останавливают правку Canon, выход из scope и обход проб.
- **Копия канона QNC — отвергнуто.** `CANON-AUDIT-ISOLATION`, `CANON-DOORS` и соседние правила принадлежат стенду.
- **Оставить один `schema/armory.mjs` — отвергнуто для пакета.** Файл ещё читается, но контракты уже разные, а пакет будет жить дольше полигона. Разрез по файлам внутри `schema/` сохраняет один публичный вход.
- **Папка на каждый контракт — отвергнуто.** Для текущего объёма это лишние `index.mjs` без выигрыша.
- **Назвать слой движка codemode — отвергнуто.** В документации Armory codemode/RSI — прикладной тулинг проекта после `init`.

## Следствия

- Сборка пакета начинается с выноса движка из QNC и снятия путей `node tools/armory.mjs`.
- QNC после экстракции ставит тот же пакет и оставляет у себя адаптер `.factory/`, канон стенда и испытания полигона.
- Пока пакет не собран, быстрый старт README остаётся копированием файлов стенда.
- Разрез схемы и крупных модулей движка делается уже в пакете, не точечной правкой стенда «на всякий случай».
- Неудобство: шаблоны скиллов придётся держать в двух деревьях харнессов (`.cursor/skills` и `.agents/skills`) либо генерировать оба из одного шаблона при `init`.
