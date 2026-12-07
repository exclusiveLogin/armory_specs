# Слоты пользовательских промптов (`.armory/prompts/`)

> **Статус:** заготовка-placeholder под проектные переопределения промптов.

Локальные переопределения для команд и стадий Armory хранятся в `.armory/prompts/` и версионируются вместе с репозиторием.

---

## 1. Реестр слотов

| Слот / команда | Стадия / контур | Назначение промпта *(placeholder)* | Файл |
|---|---|---|---|
| `init` | Настройка (`init`) | Инспекция репозитория, определение стека, запрос подтверждения `HITL` | `.armory/prompts/init.md` |
| `config` | Настройка (`config`) | Настройка границ модулей, режима `spec drift` и интеграции с `OpenSpec` / CI | `.armory/prompts/config.md` |
| `arm` | Настройка (`arm`) | Сборка `init baseline`, фиксация `Canon` (`scope` + docs) и архитектурных тест-обёрток | `.armory/prompts/arm.md` |
| `canon create` | Верхний уровень `Canon` | Подготовка правила `CANON-*`, привязка `scope` (модули/файлы + docs) на нисходящее утверждение архитектором | `.armory/prompts/canon-create.md` |
| `task create` | Постановка дельты | Создание дельты: BDD (`Feature`/`DoD`) + TDD (контракты модулей) + связи `ID-DoD` | `.armory/prompts/task-create.md` |
| `propose` | Фаза 1 (`propose`) | Сборка требований (`cold/warm/hot`), опциональный `read-only` импакт-анализ, проход `Coherence` | `.armory/prompts/propose.md` |
| `undocumented` | `spec drift` (`code > docs`) | Выявление недокументированного поведения (`undocumented`) и вынос вопросов в `HITL` | `.armory/prompts/undocumented.md` |
| `coherence` | Валидация (`Coherence`) | Проверка связности `Canon ↔ Приёмка ↔ DoD ↔ Probes` и обратный обход `file → Canon` | `.armory/prompts/coherence.md` |
| `diffuse` | Обязательная диффузия → `Baseline` | Обязательный прогон старых проб `Baseline` на новом коде, мягкое/жёсткое затенение, слияние в `Baseline` и перенос вытесненных в `history/` | `.armory/prompts/diffuse.md` |

---

## 2. Шаблон файла промпта

```markdown
# Промпт: <слот>

## Входной контекст
- ...

## Жёсткие ограничения
- Конфликт с `Canon` даёт немедленную отбивку; мутация `Canon` возможна только архитектором строго нисходяще (сверху вниз).
- Упавшая проверка (`FAIL`) — сигнал сбоя; при сомнении в `DoD` обязателен подъём `DoD → Feature`; файлы проверок (`assert`) закрыты на запись на фазе `implement`.
- Конфликт `DoD vs DoD` решается через жёсткое затенение (`HITL`).

## Выход (артефакт)
- ...
```
