# Скоупы и настройки Armory

Как завести скоуп, увидеть его границы и поменять настройки. Та же инструкция в стенде QNC лежит в `doc/armory-scopes.md` на ветке `canon/armory-overlay`.

Два разных слова `scope`:

- **`armory scope`** — корень проекта: папка, в которой лежит свой `armory_spec/` или `.armory/`.
- **`scope` задачи, DoD или Canon** — список файлов и глобов, которые эта сущность покрывает. Это не корень проекта.

## 1. Что считается скоупом

Каждая папка со своим `armory_spec/` или `.armory/` — отдельный скоуп, как ближайший `package.json` или `tsconfig.json`. Скоуп владеет только своим поддеревом. Родитель дочерний скоуп в свою карту не берёт.

## 2. Как узнать текущий скоуп

```bash
armory scope
armory scope --dir packages/hello
```

Команда печатает `root`, `parentScope`, `childScopes`, `gitPrefix` и `activeSession`.

Корень ищется в таком порядке:

1. явный `--dir`;
2. переменная `ARMORY_SCOPE`;
3. переменная `ARMORY_ROOT`;
4. обход вверх от текущего каталога или от целевого файла.

Хук правки берёт скоуп от `file_path`. Хук без файла остаётся на корне текущего каталога.

## 3. Как завести скоуп

Корневой каркас:

```bash
armory init
```

Вложенный скоуп в подпапке, без подъёма к родителю:

```bash
armory init --nested --dir packages/hello
```

Или из самой подпапки:

```bash
cd packages/hello
armory init --nested
```

После этого `armory scope --dir packages/hello` и `armory discover --dir packages/hello` должны видеть только файлы этого пакета. `discover` родителя файлы дочернего скоупа не показывает.

## 4. Что родитель не видит

Пока путь не вернули через `include` в `traversal.md`, родитель исключает дочерний скоуп из оптики, графа документов, грязного дерева, git-дельты и `cleanCheck`. Явный `include` сильнее автоматического исключения.

Git-команды скоупа идут относительно его корня: `--show-prefix`, `--relative`, `-- .`. Снимок защиты ищет `.git` вверх по дереву и читает пути с префиксом скоупа.

## 5. Настройки скоупа

У каждого скоупа свой `armory_spec/config.json`:

```bash
armory config show
armory config set --profile strict --override true
```

`config set` можно до старта сессии. Из активной сессии при `override: false` — только роль `architect`. При `override: true` конфиг из сессии не меняется.

| Ключ | Что задаёт |
|---|---|
| `defaultProfile` | Профиль старта: `strict` или `normal` (`balanced` и `relaxed` читаются как `normal`) |
| `defaultGates` | Набор гейтов; `null` — гейты профиля |
| `override` | `true` запирает профиль и гейты: чат и `session profile` их не перебивают |
| `requireDevPlan` | Когда `ready` требует план слайса: `strict`, `always` или `off` |
| `slamDefault` | Что делать с неразмеченным участком: обычно `ask` |
| `cleanCheck.ignore` | Глобы законных грязных файлов, которые не мешают `ready` |
| `docs.include` / `docs.exclude` | Какие markdown-файлы становятся узлами `DOC:` |

Пока `docs.include` не задан, в граф документов попадают только `doc/**/*.md`. Файл вроде `canon.md` в корне скоупа сам узлом не станет. Подробнее — [DOSSIER.md](DOSSIER.md), раздел 5.1. Приоритет профиля и флаг `override` — [WORKFLOW.md](WORKFLOW.md), раздел «Проектный конфиг».

Профиль из чата при `override: false` перебивает конфиг:

```bash
armory session profile --to strict
```

## 6. Оптика

Карта строится только по файлам, прошедшим оптику. Правила команды лежат в `armory_spec/overrides/traversal.md`: `exclude` прячет путь, `include` возвращает путь и сильнее остального. Порядок: `include` → дочерний скоуп → `exclude` → скрытые сегменты → мусор сборки → сам движок Armory. Разбор — [OVERRIDES.md](OVERRIDES.md), раздел 6.

## 7. Доска, чат и гейты внутри скоупа

Доска — проекция активных задач этого скоупа, отдельного `board.md` нет: `armory board`.

Чат — шина `.armory/bus/`, отдельного `chat.md` нет:

```bash
armory msg --to dev --text "задача на прогреве" --task T-LIVE
armory inbox --role dev
```

Гейты, которые останавливают ход:

- `ready` не пускает задачу в `hot`, пока дерево грязное;
- открытый вопрос `investigate` не пускает в `hot`, пока нет ответа;
- правка `armory_spec/canon/**` разрешена только роли `architect`;
- без активной сессии воркфлоу Armory выключен: `armory status`.

## 8. Сессии

Сессия — это клиент Armory в одном скоупе: файл `.armory/sessions/<id>.json` с ролью, задачей, профилем и статусом. Харнесс (IDE, CLI-агент, терминал) только приносит id. Воркфлоу действует, пока файл сессии есть.

**Откуда берётся id.** Хук берёт id из payload события (`session_id`, затем `conversation_id`). CLI и хук без payload идут по цепочке: `--session <id>` → `ARMORY_SESSION_ID` → id терминала оркестратора → id чата харнесса → `default`. Если харнесс отдаёт один и тот же id и в payload хука, и в env терминала, CLI видит сессию хука без `--session`. Субагент со своим id ведёт свою сессию. Клиент без id попадает в общую `default`.

**Жизненный цикл:**

```bash
armory session start --role coordinator --profile strict   # или триггер в чате
armory session role --to dev --task T1                       # смена роли
armory session stop                                          # stopped: гейты те же, что у busy
armory session resume                                        # снова busy
armory session end                                           # файл сессии удалён, Armory выключен
```

- `busy` — идёт работа; `stopped` — штатная остановка, права не шире, чем у `busy`.
- `blocked` — стоп-кран сверху: `msg --block`, `session block --target <id>`, вход в `architect` с `--lock-sessions`. Заблокированная сессия не снимает блок сама: `unblock`, `block` и `resume --force` ей отвечают отказом. Снимает другая сессия или человек: `session unblock --target <id>` или `--all`.
- Выход ничего не пишет в скоуп: `session end` не ставит каркас `armory_spec/`.

**Несколько сессий в одном скоупе:**

- `architect` и правка Canon ждут, пока чужие `busy`-сессии не остановятся или не будут заблокированы.
- `msg --target <id>` видит только адресат; `msg --to <роль>` — все сессии этой роли.
- `archive` и `drop` снимают задачу со всех сессий, которые на ней стоят. Чужая сессия получает сообщение с причиной и становится `coordinator`.
- Сессия живёт в своём скоупе: сессия родителя не действует в дочернем, у дочернего свои сессии и свой `config.json`. Так задумано: вложенный скоуп независим. Strict родителя дочерний скоуп не защищает — для защиты заведи в дочернем свою сессию или `defaultProfile: strict` с `override: true`.
