# Worb Plugin

Usa tu cuenta de Worb desde Cursor, Claude Code, Claude Desktop o Google Antigravity. Las skills del agente se llaman Prisma y hablan con el servidor MCP de Worb.

Cada persona entra con su propia cuenta. El plugin no guarda la contraseña.

## Qué incluye

- Conectarte con tu propia cuenta de Worb.
- Iniciar sesión con OAuth.
- Skills: `prisma-profile`, `prisma-projects` y `prisma-invoices`.
- Servidor MCP `worb` en `https://app.worb.net/mcp`.
- Leer tu perfil.
- Actualizar los campos de perfil permitidos.
- Ver los proyectos que creaste o a los que perteneces.
- Ver los hitos de esos proyectos.
- Ver las tareas que tienes asignadas.
- Ver tus tareas en una tarjeta interactiva dentro de Claude: vencidas, hoy, esta semana y sin fecha, con el detalle de cada tarea, la línea de tiempo del hito y alta por voz.
- Ver la cola de tareas abiertas de cada proyecto.
- Llevar una reunión del equipo con una tarjeta por proyecto e hito: primero lo bloqueado y por qué, la carga de cada persona y las tareas abiertas; desde la tarjeta se cambian estados, se agregan tareas, se anotan decisiones y se pasa a la siguiente.
- Leer tus entradas de standup de ayer y de hoy.
- Ver el historial completo de una tarea: quién cambió qué y a qué hora, desde cuándo está en curso, cuántas veces se pospuso y por qué.
- Estimar el tamaño de una tarea (pequeña, mediana o grande) y comparar lo estimado con los días reales que tomó.
- Al asignar una tarea sin fecha, toma la fecha de su hito y la sigue mientras nadie le ponga otra.
- Ver y registrar decisiones (qué se decidió, quién, cuándo y qué proyectos o hitos mueve), si eres owner o admin del proyecto.
- Anotar por qué se movió una fecha o un estado: una razón, una nota, la tarea que se adelantó o la decisión que lo causó.
- Ver los eventos de calendario de tus tareas.
- Crear hitos en los proyectos que administras, con tipo de trabajo (desarrollo, operación, administrativo) y cliente.
- Crear tareas y subtareas, con fecha, prioridad, etiquetas y responsables, y con criterios de "hecho cuando" o la razón de un bloqueo.
- Ver el código de cada tarea nueva (por ejemplo AM-021) y su revisión QA; aprobarla si eres owner o admin del proyecto.
- Marcar de qué tareas depende una tarea, también de otros proyectos, y ver cuáles quedan en riesgo porque algo de lo que dependen está bloqueado, vencido o vence después.
- Propagar un cambio aprobado a otros proyectos de la organización, cada uno a su versión, y ver cuántas propagaciones faltan por cerrar.
- Actualizar tareas, responsables y etiquetas de los proyectos a los que perteneces, o quitarles la fecha.
- Archivar una tarea que no se va a hacer, con sus subtareas, sin borrarla; verla en las archivadas del proyecto y recuperarla. Pueden owner, admin y member del proyecto.
- Borrar tareas si eres owner o admin del proyecto.
- Ver ingresos, gastos y ganancia de tus proyectos, por moneda, cliente y mes, con lo que falta cobrar y pagar, si eres owner o admin del proyecto.
- Registrar el pago de un cliente o un gasto del proyecto. Pásale a Claude una factura (PDF o foto): la lee, te muestra lo que va a registrar y lo guarda solo cuando confirmas, con el archivo adjunto si lo tiene completo.
- Agendar un evento de Google Calendar en una tarea, con invitados del proyecto.
- Cambiar la fecha, el horario, el lugar, la videollamada o los invitados de un evento ya agendado.
- Quitar el evento de Google Calendar de una tarea, sin borrar la tarea.
- Ver los miembros de un proyecto y las tareas de ese proyecto.

## Antigravity

No está en el Marketplace. Se instala desde GitHub. Cierra Antigravity por completo antes de instalar.

`agy` no viene con la app. Instálalo una vez.

Mac:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

Si dice `agy: command not found`, abre una terminal nueva.

```bash
agy plugin install https://github.com/WorbNet/prisma-plugin
```

Abre Antigravity.

1. **Customizations → Installed → Worb**.
2. Pestaña **Accounts**. Inicia sesión.
3. En el navegador, confirma que la aplicación es `antigravity-worb` y pulsa **Autorizar**.
4. Pega el código en **Paste code** y pulsa **Submit**.

La cuenta queda en **CONNECTED**. En el primer chat, permite `worb_prisma/list_my_projects`.

Para desinstalar:

```bash
agy plugin uninstall worb
```

## Cursor

1. Abre **Customize**.
2. Pulsa **+ Add** y elige **From GitHub Repository**.
3. Pega `https://github.com/WorbNet/prisma-plugin`.
4. Abre **Worb** y pulsa **Sign In**.
5. En el navegador pulsa **Autorizar**.

El servidor `worb` queda con las herramientas MCP. Ya puedes usarlo en el chat.

Para quitarlo: **Customize → Browse**, busca el marketplace de este repositorio, pulsa **…** y elige **Remove**.

Desde la terminal, el nombre exacto sale de la lista:

```bash
agent plugin marketplace list
agent plugin marketplace remove <nombre>
```

## Claude Code

El plugin se llama `prisma` y el servidor MCP se llama `worb`. Las herramientas aparecen como `plugin:prisma:worb`, por ejemplo `plugin:prisma:worb - list_my_projects`.

```bash
claude plugin marketplace add WorbNet/prisma-plugin
claude plugin install prisma@prisma-skills
```

Dentro de una sesión ya abierta:

```text
/plugin marketplace add WorbNet/prisma-plugin
/plugin install prisma@prisma-skills
/reload-plugins
```

Instalar no inicia sesión. En `/mcp`, elige el servidor `worb` y pulsa **Authenticate**. En el navegador la aplicación es `claude-code-worb`. Confirma `http://localhost:8080/callback` y pulsa **Autorizar**. Desde la terminal: `claude mcp login worb`.

La primera vez que una herramienta corre, Claude Code pregunta si puede continuar. **Yes** la permite una vez. **Yes, and don't ask again** la permite en este proyecto sin volver a preguntar.

Para desinstalar:

```bash
claude plugin uninstall prisma@prisma-skills
claude plugin marketplace remove prisma-skills
```

Si `claude plugin list` lo muestra en otro alcance, añade `--scope project` o `--scope local` al comando `uninstall`.

## Claude Desktop

Claude Desktop no instala este repositorio. El conector se crea en la cuenta.

1. **Configuración → Conectores → Agregar conector personalizado**.
2. Nombre: **Prisma**.
3. URL: `https://app.worb.net/mcp`.
4. Autenticación: **Iniciar sesión ahora**.
5. Cliente OAuth: **Usar tu propio cliente OAuth**.
6. Identificador: `claude-desktop-worb`. Secreto vacío. Sin encabezados.
7. **Agregar**, luego **Conectar**, y en Worb pulsa **Autorizar**.

Queda en la cuenta de Claude. En Team o Enterprise, un propietario puede agregarlo para la organización. Cada miembro entra con su cuenta de Worb.

Para quitarlo: **Configuración → Conectores**, elige **Prisma** y desconéctalo o elimínalo.

## Tarjeta de tareas

En Claude web, Desktop y móvil, pide “Muéstrame mis tareas”. Claude abre una tarjeta con tus tareas de los próximos 7 días, agrupadas como en Standup: vencidas, hoy, esta semana y sin fecha, más las hechas hoy.

- Marca una tarea como hecha con su casilla. Como en Standup, queda anotada en el standup de hoy.
- Cambia la fecha, la prioridad o los responsables desde la misma fila. **Quitar fecha** deja la tarea sin fecha.
- Abre una tarea para ver su descripción y la línea de tiempo de su hito.
- Elige un proyecto en el menú de arriba.
- Pulsa el micrófono y dicta una tarea. Revisa el borrador y pulsa **Crear tarea**. Si el micrófono no está disponible, Claude te pide la tarea en el chat y la crea cuando la confirmes.
- Si Claude cambia una tarea mientras la tarjeta está abierta, la tarjeta se actualiza sola en unos segundos. Con una tarea abierta puedes decir “marca esta como hecha”, también en modo voz.

Los owner y admin pueden asignar a cualquier miembro; un member solo a sí mismo. Sin el alcance `tasks:write` la tarjeta es de solo lectura. En los clientes que no muestran tarjetas llega la misma lista como texto.

## Skills

| Skill | Carpeta | Uso |
| --- | --- | --- |
| `prisma-profile` | `skills/prisma-profile` | Leer y actualizar el perfil autenticado. |
| `prisma-projects` | `skills/prisma-projects` | Tarjeta de tareas, proyectos, hitos, tareas, miembros, cola, standup, y escrituras. |
| `prisma-invoices` | `skills/prisma-invoices` | De factura a gasto del proyecto, pagos de clientes e ingresos, gastos y ganancia. |

## Herramientas

En Antigravity las herramientas aparecen como `worb_prisma/list_my_projects`. En Claude Code aparecen como `plugin:prisma:worb - list_my_projects`. En Cursor y en `/mcp` de Claude Code el servidor se llama `worb`. Puedes probar con “Muéstrame mis tareas abiertas de Worb”.

## Operaciones

- `get_my_profile`: lee el perfil de la persona autenticada.
- `update_my_profile`: actualiza los campos permitidos de ese perfil.
- `list_my_projects`: lista los proyectos que creó o a los que pertenece. Filtro opcional `status`: `active`, `paused`, `completed` o `cancelled`.
- `list_my_milestones`: lista los hitos de esos proyectos. Filtros opcionales `project_id` y `status` (`planned`, `in_progress`, `done`, `blocked`, `archived`). Si no se envía `status`, los hitos archivados no salen. Cada hito trae su responsable (`owner_user_id` y `owner_name`), o null si no tiene.
- `list_my_tasks`: lista las tareas asignadas a esa persona. Filtros opcionales `project_id` y `status` (`pending`, `in_progress`, `done`, `blocked`). Las tareas con `archived_at` no salen.
- `open_task_board`: muestra la tarjeta de tareas (ver [Tarjeta de tareas](#tarjeta-de-tareas)). Tareas asignadas vencidas, de hoy, de los próximos 7 días y sin fecha, más las fijadas en el standup de hoy y las hechas hoy (`America/Bogota`). No incluye tareas de hitos que tu empresa no ve. Opcional `project_id` para abrirla en un proyecto. Sin soporte de tarjetas devuelve la lista como texto. Alcance `projects:read`; las ediciones desde la tarjeta usan `update_task` y `create_task` y requieren `tasks:write`. La tarjeta usa además `get_board_snapshot` y `get_milestone_timeline`, que son internas y el agente no las llama.
- `list_my_work_board`: datos de la cola de Standup (para verla como tarjeta, `open_task_board`). Tareas asignadas en el horizonte de 1 o 2 semanas (lunes), pines de `standup_entries` del día, y hechas ese día en `America/Bogota`. Opcionales `for_date` (`YYYY-MM-DD`), `horizon_weeks` (`1` por defecto o `2`) y `mode` (`board` o `picker`). `create_task` y `update_task` siguen escribiendo. Alcance `projects:read`.
- `get_task_queue`: cola de tareas abiertas, agrupada por proyecto. Incluye las tareas cuyo estado no es `done` y que no tienen `archived_at`. Filtro opcional `project_id`.
- `get_standup`: entradas de standup de ayer y de hoy (`America/Bogota`) en `standup_entries`.
- `create_milestone`: crea un hito en un proyecto que la persona puede administrar. Requiere `project_id` y `title`. Opcionales `due_date` (`YYYY-MM-DD`), `status` (`planned` por defecto, o `in_progress`, `done`, `blocked`, `archived`) y `organization_ids`. Si la persona pertenece a una sola empresa del proyecto, esa empresa queda guardada. Si pertenece a dos o más y no envía `organization_ids`, el hito queda visible para todas las empresas del proyecto. Requiere el alcance `projects:write`.
- `create_task`: crea una tarea. Requiere `title` y `description`. `project_id` y `milestone_id` son obligatorios, salvo que haya `parent_task_id`: en ese caso se copian de la tarea padre. Una llamada por subtarea. Opcionales `status` (`pending`), `priority` (`medium`), `due_date` (`YYYY-MM-DD`) y `assignee_user_ids`. El agente elige `tag_names` según el título y la descripción, sin preguntar. Reutiliza etiquetas que ya usa el proyecto o las de defecto: `bug`, `mejora`, `urgente`, `documentación`. Owner y admin pueden asignar a cualquier miembro; un member solo a sí mismo. Si omites responsables, queda asignada a quien la crea. Requiere el alcance `tasks:write`.
- `update_task`: actualiza una tarea. Requiere `task_id` y al menos un cambio. Opcionales `title`, `status`, `description`, `milestone_id`, `due_date`, `priority`, `tag_names`, `assignee_user_ids` y `remove_assignee_user_ids`. `due_date: null` quita la fecha. Devuelve la tarea con `completed_at`. No envíes `tag_names` salvo que pidan cambiar etiquetas; entonces el agente elige el conjunto. `tag_names` reemplaza las etiquetas y un arreglo vacío las borra. Añadir responsables no quita a los que ya están. La misma persona en ambas listas queda eliminada. Owner y admin gestionan a cualquier miembro; un member solo a sí mismo. Requiere el alcance `tasks:write`.
- `delete_task`: borra una tarea. Requiere `task_id`. Solo owner o admin. Borrar una tarea padre también borra sus subtareas. No se puede deshacer: para ocultar una tarea sin perderla está `archive_task`. Requiere el alcance `tasks:write`.
- `archive_task`: archiva una tarea y sus subtareas. Salen de listas, tableros, standup y recordatorios, sin borrarse. Requiere `task_id`. Owner, admin y member; viewer no. Requiere el alcance `tasks:write`.
- `unarchive_task`: recupera una tarea archivada, con las subtareas que se archivaron con ella. Si su hito está archivado, se recupera el hito. Requiere `task_id` y el alcance `tasks:write`.
- `list_archived_tasks`: tareas archivadas de un proyecto, la más reciente primero, con quién y cuándo. Requiere `project_id`. Opcionales `include_milestone_archives` (las archivadas con su hito) y `limit` (hasta 500). Owner y admin ven todas; member y viewer, las suyas. Alcance `projects:read`.
- `get_project_financials`: ingresos, gastos y ganancia de un proyecto (o de todos los que puedes ver, sin `project_id`), por moneda, cliente y mes, con lo pendiente por cobrar y pagar. Las monedas nunca se suman. Opcionales `project_id`, `client_organization_id`, `from` y `to` (`YYYY-MM-DD`). Con `project_id` lista también los clientes del proyecto. Lo ven el owner y los admins del proyecto, y el owner y los admins de su organización (solo leen). Alcance `projects:read`.
- `create_income`: registra un pago de un cliente al proyecto. Requiere `project_id`, `client_organization_id` y `amount`. Opcionales `currency` (`USD`), `date` (hoy en Bogotá), `status` (`collected` o `pending`), `milestone_id`, `invoice_number`, `description` y `allow_duplicate`. Solo owner y admin del proyecto. Alcance `projects:write`.
- `create_expense`: registra un gasto del proyecto. Requiere `project_id`, `vendor_name` y `amount`. Opcionales `currency`, `date`, `status` (`paid` o `pending`), `category`, `milestone_id`, `client_organization_id` (por defecto el cliente del hito), `invoice_number`, `description`, `from_invoice` (sale como "Factura · Claude" en Prisma), `attachment` (PDF o imagen hasta 3 MB en base64) y `allow_duplicate`. El mismo número de factura del mismo proveedor se rechaza salvo que confirmes que es otro pago. Solo owner y admin del proyecto. Alcance `projects:write`.
- `get_weekly_report`: reporte semanal de tus proyectos activos o en pausa, o de uno (`project_id`). Opcionales `from` y `to` (`YYYY-MM-DD`; por defecto los últimos 7 días hasta hoy en Bogotá, máximo 62). Por proyecto: hito actual con su responsable, lo hecho en el periodo con su día, hitos cerrados, en curso, pendiente y bloqueado (con responsable y fecha, o marcado si faltan), fechas movidas con su razón, la razón y el siguiente paso si no hubo avance, y la próxima semana, que nunca queda vacía. Los proyectos reservados quedan fuera. Scope `projects:read`.
- `set_milestone_owner`: elige la persona que responde por un hito, o lo deja sin responsable (`owner_user_id: null`). Requiere `milestone_id` y `owner_user_id` (de `list_project_members`). Tiene que ser owner, admin o member del proyecto que ve el hito; no un viewer. Solo owner o admin del proyecto. Scope `projects:write`.
- `get_executive_report`: informe ejecutivo de los proyectos que gestionas (owner o admin del proyecto, de una empresa socia o de su organización), de uno (`project_id`) o de una organización (`organization_id`). Opcionales `from` y `to` (`YYYY-MM-DD`; por defecto del 1 de enero a hoy en Bogotá, máximo 366 días). Avance, tareas cerradas por semana, cada proyecto con sus hitos (cerrado, listo para cerrar, vencido, vacío o abierto), riesgos, próximas fechas hasta fin del mes siguiente, propuestas, hitos cerrados con su lista de cierre y lecciones, y dinero en USD solo donde ves el dinero: por hito, presupuesto contra gasto real (línea base, actual, cada cambio con su motivo y la variación), y la ganancia aparte. `version: "team"` da el mismo informe sin ningún monto, para todo el equipo del proyecto: members y viewers también. Solo lectura. Scope `projects:read`.
- `create_event`: agenda un evento de Google Calendar en una tarea. Requiere `task_id` y `date` (`YYYY-MM-DD`). `start_time` y `end_time` (`HH:MM`) son obligatorios, salvo `all_day: true`. `location` y `meet_url` son opcionales. `guest_names` busca cada nombre entre los miembros del proyecto e invita el correo de su perfil. La cuenta tiene que tener Google Calendar conectado. Requiere el alcance `tasks:write`.
- `update_event`: actualiza el evento ya agendado en una tarea. Requiere `task_id` y al menos un cambio. Los campos que se omiten se conservan. `guest_names` reemplaza a los invitados; un arreglo vacío los quita. Una cadena vacía en `location` o `meet_url` borra ese dato. Requiere el alcance `tasks:write`.
- `delete_event`: quita el evento de Google Calendar de una tarea y limpia `google_event_id`, horarios, lugar y videollamada. La tarea se conserva. Requiere `task_id` y el alcance `tasks:write`.
- `list_project_members`: miembros de un proyecto. Requiere `project_id`. Owner y admin ven a todos; member y viewer solo se ven a sí mismos. Alcance `projects:read`.
- `list_project_tasks`: tareas de un proyecto. Requiere `project_id`. Owner y admin pueden listar todas o filtrar con `assignee_user_ids`. Member y viewer solo ven las suyas. Opcional `status`. Las tareas con `archived_at` no salen. Alcance `projects:read`.

Las operaciones disponibles dependen de las herramientas que exponga el servidor MCP de Worb.

## Seguridad

- No compartas tu contraseña de Worb ni tus tokens de acceso.
- Cada persona entra a su propia cuenta con OAuth.
- Los permisos los aplica el servidor de Worb.
- No guardes credenciales privadas en este repositorio.

## Privacidad

El plugin no guarda tu contraseña. Después de autorizar, el servidor MCP en `https://app.worb.net/mcp` envía al cliente de IA (Claude, Cursor o Antigravity) el perfil y los datos de proyecto, tarea, standup, miembros y calendario cubiertos por los alcances OAuth. Las herramientas de calendario envían el evento a Google cuando esa cuenta está conectada. En un proyecto reservado, Worb descifra el título y la descripción de las tareas antes de devolverlos al cliente.

- Política de privacidad: https://www.worb.net/privacy-policy
- Términos de servicio: https://www.worb.net/termsofservice

## Soporte

Sitio: https://app.worb.net

## Para desarrolladores

Para probar esta copia local antes de publicarla, desde la raíz del plugin:

```bash
claude plugin marketplace add ./
claude plugin install prisma@prisma-skills
```
