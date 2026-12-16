---
mode: merge
---
Роль dev: каждое значимое изменение логируй строкой в `armory_spec/tasks/<id>/decisions.md` (что, зачем, чем проверено).

## after: probes
После зелёных проб отправь метрику прогона в Prometheus pushgateway: `armory_probe_pass{task="<id>"} 1`.
