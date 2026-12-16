# Визуализатор карты (`armory graph serve`)

> Read-only страница над производным графом: потыкать узлы, увидеть связи, артефакт-источник, драфты и следы prune. Ничего не пишет и не читает содержимое кода — только `armory_spec/`.

![Визуализатор: домен acceptance, карточка фичи F-QNC-ACCEPTANCE](assets/visualizer.png)

## Запуск

```bash
node tools/armory.mjs graph serve              # http://127.0.0.1:7420/
node tools/armory.mjs graph serve --port 7500 --open
```

Сервер слушает только `127.0.0.1` (`node:http`, без зависимостей). Страница `tools/armory-viz/index.html` грузит cytoscape и fcose с CDN (unpkg). Остановка — Ctrl-C.

## Что на экране

| Зона | Что делает |
|---|---|
| Слева | Поиск по id и заголовку, фильтры по срезу (`canon`, `features_dod`, `code_scope`, `tasks`) и домену со счётчиками, группировка по доменам, «скрыть файлы кода» |
| Центр | Граф (раскладка fcose). Формы: ромб — Canon, квадрат — фича или DoD, круг — файл. Пунктир — ручное ребро (`graph link`) |
| Справа | Карточка узла: поля, исходящие и входящие рёбра (кликабельны), драфты по ключу узла, последние записи `history/prune.jsonl`, JSON артефакта (фича, правило Canon, критерий DoD, мета задачи) |

Клик по узлу подсвечивает соседей на 1 шаг, Shift+клик — на 2. Клик по пустому месту снимает подсветку.

## API

| Маршрут | Ответ |
|---|---|
| `GET /api/graph` | `{ rootHash, coherenceState, stats, domains[], nodes[{id,slice,domain,title,status}], edges[{source,target,kind,origin}] }` |
| `GET /api/node/:id` | `{ node, outgoing[], incoming[], artifact, file, drafts[], prune[] }`; 404 — узла нет в карте |
| `GET /api/events` | SSE: `hello` при подключении, `graph` при смене `rootHash` — страница сама перечитывает граф |

Любой метод, кроме `GET`, получает 405. Граф детерминирован, поэтому `rootHash` меняется только при реальном изменении карты, и лишних перерисовок нет.

## Проверка

Selftest оверлея (секция 16) поднимает сервер на свободном порту и проверяет `/api/graph`, карточку, 404, 405, отдачу страницы и `hello` по SSE.
