# CHANGELOG v3.0 · WorbNet/prisma-plugin

Cambios de la rama `v3.0`, por fase. El servidor MCP vive en `WorbNet/supabase` (`functions/mcp`); aquí van las skills y la documentación. Detalle y validación en `App/bioing/NOTAS-v3.md` y `App/bioing/docs/v3/prs/`.

## Icono

- El icono del plugin es el valknut de WORB (`icon.png`), en las manifests de Claude, Cursor y Antigravity.

## Fase 2 · historial real y registro de decisiones, P4 (`v3.0-p4-historial`)

- `skills/prisma-projects/SKILL.md`: herramientas nuevas `get_task_history`, `list_decisions`, `log_decision` y `set_change_reason`, con argumentos, quién puede usarlas y scope. Dos reglas nuevas: después de posponer una fecha con `update_task`, Claude puede preguntar por qué (opcional) y registrarlo; y solo reporta razones y decisiones que devuelven las herramientas.
- `README.md`: tres líneas en "Qué incluye".
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 3 · estados y flujo de calidad, P3 (`v3.0-p3-estados`)

- `skills/prisma-projects/SKILL.md`: sin herramientas nuevas. Parámetros opcionales nuevos en `create_task` (`blocked_reason`, `done_when`), `update_task` (`review_state`, `blocked_reason`, `done_when`) y `create_milestone` (`kind`, `client_organization_id`), con quién puede usarlos. Sección nueva "Task codes and QA review" con los cuatro campos que ahora traen las tareas (`code`, `review_state`, `blocked_reason`, `done_when`). Dos reglas nuevas: al bloquear, Claude puede preguntar qué la bloquea (opcional); antes de aprobar una revisión, muestra los criterios sin marcar y pide confirmación.
- `README.md`: tipo y cliente del hito, criterios y razón de bloqueo, código y revisión QA en "Qué incluye".
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 4 · propagación y "depende de", P2 (`v3.0-p2-propagacion`)

- `skills/prisma-projects/SKILL.md`: herramienta nueva `propagate_task`, con argumentos, quién puede usarla y scope. Parámetro opcional `depends_on` en `create_task` y `update_task`. Sección nueva "Links: depends on and propagation" con el campo `links` que ahora traen las tareas. Dos reglas nuevas: antes de propagar, Claude confirma proyectos y versiones; y avisa cuando una tarea está en riesgo por una dependencia.
- `README.md`: propagación, dependencias y riesgo en "Qué incluye".
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 5 · tamaño de tarea, P6 (`v3.0-p6-tamano`)

- `skills/prisma-projects/SKILL.md`: parámetro opcional `size` (`small`, `medium`, `large`) en `create_task` y `update_task`. Las tareas traen `size` y `actual_days`. Sección nueva "Task size: estimate against actual", con los rangos y cómo comparar lo estimado con lo real. Regla nueva: Claude manda `size` solo si el usuario da una estimación, y reporta los días reales tal como vienen.
- `README.md`: tamaño y estimado contra real en "Qué incluye".
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 6 · modo reunión, P1 (`v3.0-p1-reunion`)

- `skills/prisma-projects/SKILL.md`: herramienta nueva `open_meeting_mode` (tarjeta por proyecto e hito, con las bloqueadas primero, la carga por persona y las tareas abiertas), con argumentos, quién puede usarla, scopes y qué hacer cuando el usuario dicta durante la reunión ("agrega una tarea para Diego"). `get_meeting_cards` es interna. Regla nueva: para una reunión, Claude abre `open_meeting_mode` y reporta la carga y las razones tal como vienen.
- `README.md`: modo reunión en "Qué incluye".
- Corrección de la validación (NOTAS S20): quién registra decisiones. El texto del modo reunión y el de `log_decision` decían que los members y viewers no pueden. La regla real es "quien gobierna el proyecto", y eso incluye a un member o viewer que es admin de la organización o de una empresa socia. Además, cuando la tarjeta dice que un member solo se asigna a sí mismo, Claude no asigna a otra persona.
- Sin Granola. Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 7 · fecha heredada del hito (A) y archivar (B) (`v3.0-a-fecha-hito`, `v3.0-b-archivar`)

- A · `skills/prisma-projects/SKILL.md`: sin herramientas nuevas. `create_task`, `update_task` y `list_project_tasks` traen `due_date_inherited`. Sección nueva "Due dates inherited from the milestone": cuándo hereda una tarea, que la fecha sigue al hito mientras es heredada y que una fecha puesta a mano la reemplaza. Regla nueva: Claude dice que la fecha es del hito y no copia la fecha del hito a mano.
- A · `README.md`: una línea en "Qué incluye".
- B · `skills/prisma-projects/SKILL.md`: herramientas nuevas `archive_task`, `unarchive_task` y `list_archived_tasks`, con argumentos, quién puede usarlas y scope. `delete_task` dice que borrar no se deshace y que se ofrezca archivar. Regla nueva: para quitar una tarea del medio sin perderla, archivarla; borrar solo si el usuario lo pide.
- B · `README.md`: una línea en "Qué incluye" y las tres herramientas en la lista.
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

- Revisión de la Fase 7 · `SKILL.md`: una tarea archivada tampoco hereda; al reabrirla o recuperarla toma la fecha de hoy del hito; `due_date_inherited: true` con `due_date: null` quiere decir que sigue a un hito sin fecha.

## Fase 8 · finanzas (C) y factura a gasto (D) (`v3.0-c-finanzas`, `v3.0-d-factura`)

- C: sin cambios en el plugin. El módulo "Ingresos y ganancia" es de la app web.
- D · `skills/prisma-invoices/SKILL.md` (skill nueva): de una factura (PDF, foto o texto) a un gasto del proyecto. Claude lee proveedor, número, fecha, total, moneda y si está pagada, sin adivinar lo que no se lee; propone proyecto e hito; muestra una tabla con lo que va a registrar y solo llama `create_expense` (con `from_invoice: true`) cuando la persona confirma. Adjunta el archivo solo si tiene sus bytes exactos; si no, indica "Adjuntar factura" en Finanzas. Una factura repetida se registra solo si la persona confirma que es otro pago. Incluye pagos de clientes (`create_income`) y cómo reportar dinero (cada moneda aparte, lo pendiente fuera de la ganancia).
- D · `skills/prisma-projects/SKILL.md`: herramientas nuevas `get_project_financials`, `create_income` y `create_expense`, con argumentos, quién puede usarlas (registran el owner y los admins del proyecto; ven también el owner y los admins de su organización, pregunta 22) y scope. Dos reglas nuevas: confirmar antes de registrar dinero y reportar cada moneda aparte.
- D · `README.md`: la skill nueva, dos líneas en "Qué incluye" y las tres herramientas en "Operaciones". `.cursor-plugin/marketplace.json` lista la skill nueva.
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 9 · reportes y responsable de hito (P7) (`v3.0-p7-reportes`)

- `skills/prisma-projects/SKILL.md`: herramientas nuevas `get_weekly_report` y `set_milestone_owner`, con argumentos, qué devuelve, quién puede usarlas y scope. `list_my_milestones` trae `owner_user_id` y `owner_name` (con "(fuera del proyecto)" si la persona ya no es miembro). Reglas nuevas: el reporte se escribe solo con lo que devuelve la herramienta, y antes de `set_milestone_owner` se llama `list_project_members`.
- `README.md`: las dos herramientas en "Operaciones" y el responsable en `list_my_milestones`.
- La skill dice que `list_my_milestones` filtra por empresa y sin archivados, y el servidor no lo hace (NOTAS, ampliación de S13). No se cambia el texto: queda para la Fase 13.
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 10 · informe ejecutivo (`v3.0-p10-informe`)

- `skills/prisma-projects/SKILL.md`: herramienta nueva `get_executive_report` (solo lectura), con argumentos, qué devuelve, quién la recibe y scope. Regla nueva: el informe se escribe solo con lo que devuelve la herramienta, el dinero va en USD y nunca se suman otras monedas.
- `README.md`: la herramienta en "Operaciones".
- Ajustes del PMBOK (2026-12-24): `version` (`full` o `team`, sin dinero, para members), `closings` (hitos cerrados con lista de cierre y lecciones) y el dinero separado en presupuesto contra gasto real (línea base, cambios con su motivo, gasto real y variación) y ganancia. La regla de la skill pide no poner el presupuesto junto a la ganancia y ofrecer la versión del equipo a un member.
- Ronda 2 (2026-12-24, respuestas de Xavier): la versión `team` es también para los viewers; el periodo es de hasta 366 días contando los dos extremos. La skill ofrece la versión del equipo a un member o a un viewer.
- Sin cambio de versión del plugin: lo decide Xavier al publicar.

## Fase 13 · seguridad (`v3.0-p13-seguridad`, en curso)

- `skills/prisma-projects/SKILL.md`: manda el rol en el proyecto (preguntas 41 y 43). Registrar decisiones, aprobar, propagar, ver el dinero y recibir el informe completo son del owner y los admins del proyecto; ser admin de la organización o de una empresa socia no cuenta. Un member archiva solo las tareas en las que está.
- `skills/prisma-projects/SKILL.md`: `log_decision` guarda cifrado también el nombre de quién decidió (pregunta 4).
- `skills/prisma-projects/SKILL.md`: no se aprueba ni se propaga con criterios sin marcar, y Claude nunca marca uno solo para aprobar (pregunta 6). `propagate_task` copia los responsables y devuelve `warnings`, que hay que decirle a la persona (pregunta 10). `ready_to_close` (pregunta 9) e `initial_size` (pregunta 12).
- `skills/prisma-projects/SKILL.md`: el informe semanal y el ejecutivo incluyen los proyectos reservados, porque son internos; Claude los deja fuera de lo que escriba para gente de fuera (pregunta 31).
- Sin cambio de versión del plugin: lo decide Xavier al publicar.
