# CHANGELOG v3.0 · WorbNet/prisma-plugin

Cambios de la rama `v3.0`, por fase. El servidor MCP vive en `WorbNet/supabase` (`functions/mcp`); aquí van las skills y la documentación. Detalle y validación en `App/bioing/NOTAS-v3.md` y `App/bioing/docs/v3/prs/`.

## Fase 2 · historial real y registro de decisiones, P4 (`v3.0-p4-historial`)

- `skills/prisma-projects/SKILL.md`: herramientas nuevas `get_task_history`, `list_decisions`, `log_decision` y `set_change_reason`, con argumentos, quién puede usarlas y scope. Dos reglas nuevas: después de posponer una fecha con `update_task`, Claude puede preguntar por qué (opcional) y registrarlo; y solo reporta razones y decisiones que devuelven las herramientas.
- `README.md`: tres líneas en "Qué incluye".
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 3 · estados y flujo de calidad, P3 (`v3.0-p3-estados`)

- `skills/prisma-projects/SKILL.md`: sin herramientas nuevas. Parámetros opcionales nuevos en `create_task` (`blocked_reason`, `done_when`), `update_task` (`review_state`, `blocked_reason`, `done_when`) y `create_milestone` (`kind`, `client_organization_id`), con quién puede usarlos. Sección nueva "Task codes and QA review" con los cuatro campos que ahora traen las tareas (`code`, `review_state`, `blocked_reason`, `done_when`). Dos reglas nuevas: al bloquear, Claude puede preguntar qué la bloquea (opcional); antes de aprobar una revisión, muestra los criterios sin marcar y pide confirmación.
- `README.md`: tipo y cliente del hito, criterios y razón de bloqueo, código y revisión QA en "Qué incluye".
- Sin cambio de versión del plugin: lo decide Xavier al publicar.
