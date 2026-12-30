---
name: prisma-projects
description: Use Prisma (backed by the Worb MCP server) to show the authenticated user's tasks on an interactive task board, list their projects, milestones, tasks, events, members, open task queues, standup, task history and decision log, and create, update, or delete tasks, milestones, and calendar events, record decisions, record why a task moved, report and register a project's income and expenses, get the weekly report, and name a milestone's owner.
---

# Prisma Projects

Use the Worb MCP server when the user asks about their Prisma projects, milestones, tasks, events, members, open task queue, or standup, or when they want to create, update, or delete a milestone, task, or event. When they want to see their tasks, open the task board.

## Available tools

### list_my_projects

Lists projects the authenticated user can access:

- projects where the user is a member
- projects the user created

Optional argument:

- `status`: `active`, `paused`, `completed`, or `cancelled`. Omit it to return every status.

Each project includes its code, name, description, status, type, dates, workspace organization, the user's access level, and whether they created it.

This tool requires the `projects:read` OAuth scope. If the call fails because that scope is missing, ask the user to reconnect Worb in their AI client so the permission is granted.

### list_my_milestones

Lists milestones on projects where the authenticated user is a member. A milestone is included only when the user belongs to one of its companies.

Optional arguments:

- `project_id`: limit the list to one project the user belongs to.
- `status`: `planned`, `in_progress`, `done`, `blocked`, or `archived`. Omit it to return every status except `archived`. Pass `archived` to list hitos that were archived.

Each milestone includes its title, status, due date, completion time, sort order, the project code and name, and its owner: `owner_user_id` and `owner_name`, both null when nobody answers for the milestone. `owner_name` can also be null when the owner has no name on their profile, and it ends in "(fuera del proyecto)" when that person is no longer a member of the project.

This tool uses the same `projects:read` OAuth scope as `list_my_projects`.

### list_my_tasks

Lists tasks assigned to the authenticated user on projects where they are a member. A task counts when `assigned_user_id` is the user or the user is in `task_assignees`. Tasks with `archived_at` set are never returned.

Optional arguments:

- `project_id`: limit the list to one project the user belongs to.
- `status`: `pending`, `in_progress`, `done`, or `blocked`. Omit it to return every status.

Each task includes its title, description, status, priority, due date, tags, project code and name, and milestone title. It also includes the quality fields described under "Task codes and QA review" below: `code`, `review_state`, `blocked_reason`, and `done_when`, and `size` and `actual_days` (see "Task size: estimate against actual"). Tasks with dependencies or propagations also include `links` (see "Links: depends on and propagation").

This tool uses the same `projects:read` OAuth scope as `list_my_projects`.

### open_task_board

Shows the authenticated user's tasks as an interactive card: overdue, today, this week (the next 7 days) and undated, plus tasks done today. The grouping is the same as Prisma Standup, so a task pinned on today's standup appears under today. Tasks on milestones the user's company cannot see are left out. The user can open a task to see its description and the milestone's timeline, mark it done, change its due date, priority, or assignees, and dictate a new task. The card writes through `update_task` and `create_task` and follows changes made by these tools within a few seconds, so after you change a task the card shows it without being reopened.

Optional argument:

- `project_id`: preselect one project the user belongs to.

Call this tool when the user wants to see their tasks or queue ("muéstrame mis tareas", "¿qué tengo hoy?"). Clients without card support receive the same list as text, with task ids.

While the card is open, it tells you which project is selected and which task is open. When the user says "esta tarea" or "marca esta como hecha", use that task's id.

If the card asks you to take a task by dictation (its microphone is not available), ask the user what the task is, propose the project, title, due date, and priority, wait for confirmation, then call `create_task` in that project's default milestone.

`get_board_snapshot` and `get_milestone_timeline` are internal tools used by the card. Do not call them; use `open_task_board`, `list_my_work_board`, or `list_project_tasks` instead.

This tool uses the same `projects:read` OAuth scope as `list_my_projects`. The card's edits need `tasks:write`; without it the card is read-only.

### open_meeting_mode

Runs a team meeting (standup, weekly review, or milestone review) as an interactive card. There is one card per project and milestone with open work. Each card shows:

1. The blocked tasks first, each with the reason it is blocked.
2. One load line per person, for example "Diego Paz: 2 aquí · 3 en el proyecto · 1 en curso · 1 vencida · 1 G 1 M". Unassigned work comes last.
3. The open tasks, in progress first, then by due date.

Done milestones and milestones the user's company cannot see are left out. From the card, the team changes statuses (blocking asks why, and the reason can be skipped), adds tasks to that card's milestone, logs decisions, and moves to the next card. The card writes through `update_task`, `create_task`, and `log_decision`, with the same permissions as those tools.

Optional arguments:

- `project_id`: only that project.
- `milestone_id`: only that milestone.

Call this tool when the user wants to run or prepare a meeting ("abramos la reunión", "repasemos los hitos", "¿qué está bloqueado?"). Clients without card support receive the same agenda as text, with the `project_id` and `milestone_id` of every card.

While the card is open, it tells you which card is open, its `project_id` and `milestone_id`, the blocked tasks, and the people on it with their `user_id`. When the user says "agrega una tarea para Diego", call `create_task` with that card's `project_id` and `milestone_id` and Diego's `user_id`. When they say "anota que el cliente aprobó", propose a `log_decision` with that card as the target and confirm it first, as that tool requires.

`get_meeting_cards` is an internal tool used by the card. Do not call it; use `open_meeting_mode` instead.

This tool uses the `projects:read` OAuth scope. Changes from the card need `tasks:write`, and decisions need `projects:write`. Without them, the card is read-only. Viewers see the card but cannot change it. Members can assign new tasks only to themselves; the card says so, and then you should not assign anyone else. Decisions follow the `log_decision` rule: the card shows "Decisión" only to those who govern the project: its owner and its admins. A role in the organization or in a partner company does not count.

### list_my_work_board

Returns the authenticated user's due-date work board (the same query as Prisma Standup). A task is included when it is assigned to the user, not archived, and either open inside the week horizon (through the next Monday, or two Mondays if `horizon_weeks` is 2), pinned on `standup_entries` for that Bogotá day, or completed that day.

Optional arguments:

- `for_date`: `YYYY-MM-DD`. Defaults to today in `America/Bogota`.
- `horizon_weeks`: `1` (default) or `2`.
- `mode`: `board` (default) or `picker` (open tasks due after the horizon, not yet pinned).

Each row includes title, status, priority, due date, completed_at, project name, milestone title, assignees, `pinned`, and `worked_user_ids` for that day. This tool returns data only. To show the user their tasks as a card, call `open_task_board` instead. Do not use it to write; keep `create_task` and `update_task`.

This tool uses the same `projects:read` OAuth scope as `list_my_projects`.

### get_task_queue

Returns the open task queue grouped by project. A task is open when its status is not `done` and `archived_at` is empty. The queue includes every open task on projects where the authenticated user is a member, not only tasks assigned to them.

Optional argument:

- `project_id`: limit the queue to one project the user belongs to. If that project has no open tasks, it is still returned with an empty task list.

Projects with no open tasks are omitted when `project_id` is not provided. Within each project, tasks are ordered by priority (`urgent`, `high`, `medium`, `low`) and then by due date.

This tool uses the same `projects:read` OAuth scope as `list_my_projects`.

### get_standup

Reads the authenticated user's rows in `standup_entries` whose `entry_date` is yesterday or today in `America/Bogota`. Each entry includes the note and the current task title, status, priority, and project.

Both days are always returned. An empty `entries` list means the user has no standup tasks for that day.

This tool uses the same `projects:read` OAuth scope as `list_my_projects`.

### get_task_history

Reads the full change history of one task the user can see, with no day limit, newest first. Use it to answer "why is this late?", "when did this start?" or "who moved it?".

Arguments:

- `task_id`: required.
- `limit`: optional, 1 to 100. Defaults to 50.
- `cursor`: optional. Pass the returned `next_cursor` to read older changes.

Each entry has its `id` (the `activity_id` for `set_change_reason`), the exact time, who made the change, the field, and the old and new values. Due date and status changes also include the reason when someone recorded it: a reason label, a note, the task that jumped ahead, and the linked decision. The `summary` gives when work started (first move to in progress), days in progress, and how many times and by how many days the due date was postponed.

This tool uses the `projects:read` OAuth scope.

### list_decisions

Reads the decision log of the user's projects. Each decision has its date, who decided (a person, a client or a committee), what was decided, the projects or milestones it moves, and how many task changes are linked to it.

Optional arguments:

- `project_id`: limit the log to one project.
- `milestone_id`: limit it to one milestone. Decisions for the whole project are included.
- `from` and `to`: inclusive `YYYY-MM-DD` bounds on the decision date.
- `limit`: 1 to 100. Defaults to 30.

If `decided_by_name` comes back `null`, the name could not be opened. Say so; do not guess it.

This tool uses the `projects:read` OAuth scope.

### log_decision

Records a decision in the decision log. Only those who govern the project can record one: its owner and its admins. Members and viewers cannot, even if they are admins of the organization or of a partner company.

Arguments:

- `summary`: required. What was decided. It is stored encrypted.
- `decided_by_name` or `decided_by_user_id`: at least one is required. Use `decided_by_name` for a client, a committee or someone outside Prisma, and `decided_by_user_id` for a project member from `list_project_members`. The name is stored encrypted. If the user did not say who decided, ask.
- `decided_on`: optional `YYYY-MM-DD`. Defaults to today in `America/Bogota`. It cannot be later than tomorrow.
- `targets`: required, 1 to 20 items of `{ project_id, milestone_id }`. Leave `milestone_id` out when the decision moves the whole project. Every target must be in the same organization.
- `activity_ids`: optional ids from `get_task_history` for the changes the decision caused. Linking them also requires the `tasks:write` OAuth scope.

Confirm the summary, who decided, the date and the targets before calling this tool. Do not say the decision was recorded unless the tool returns it.

This tool requires the `projects:write` OAuth scope.

### set_change_reason

Records why a due date or status change happened, after the fact. Get `activity_id` from `get_task_history`.

Arguments:

- `activity_id`: required.
- `reason_code`: optional. One of `client_scope`, `priority`, `dependency`, `estimate`, `blocked`, `capacity`, or `other`.
- `note`: optional short note. It is stored encrypted.
- `bumped_by_task_id`: optional. The task that jumped ahead.
- `decision_id`: optional, from `list_decisions` or `log_decision`. The decision must move this task's project or milestone.

At least one is required. Arguments you leave out keep their current value. Send `null` to clear one. Project owners and admins can explain any change. Members can explain only the changes they made or changes on tasks assigned to them. Viewers cannot.

This tool requires the `tasks:write` OAuth scope.

### get_my_events

Lists calendar events on tasks assigned to the authenticated user. A task counts when `assigned_user_id` is the user or the user is in `task_assignees`, and the task has a Google Calendar event. The user must belong to the project. Events on tasks with `archived_at` set are never returned.

Optional arguments:

- `project_id`: limit the list to one project the user belongs to.
- `from_date` and `to_date`: inclusive `YYYY-MM-DD` bounds on the event date.

Each event includes the task title and status, project code and name, date, whether it is all day, start and end times, location, and video-call URL. An empty list means the user has no matching events.

This tool uses the same `projects:read` OAuth scope as `list_my_projects`.

### create_milestone

Creates a milestone in a project the user can manage. The user must be a project owner or a project admin.

Arguments:

- `project_id`: required.
- `title`: required.
- `due_date`: optional date in `YYYY-MM-DD`.
- `status`: optional. One of `planned`, `in_progress`, `done`, `blocked`, or `archived`. Defaults to `planned`. `archived` stamps every task on that hito as archived.
- `organization_ids`: optional company ids already on the project. When the caller belongs to one company on the project, that company is stored and this can be omitted. When the caller belongs to two or more, omit it to leave the hito visible to every company on the project, or send the companies that should see the hito and its tasks. The list must include a company the caller belongs to.
- `kind`: optional type of work. `dev` (software: its tasks go through QA review when done), `ops` (operations, deployments, training), or `admin` (contracts, invoicing). Omit it when the user does not say.
- `client_organization_id`: optional. The client the milestone is for. It must be one of the project's client companies; any other id is rejected.

The returned milestone includes `kind`, `client_organization_id`, and `client_name`.

Confirm the project and title with the user before calling this tool. Do not say the milestone was created unless the tool returns it.

This tool requires the `projects:write` OAuth scope. If the call fails because that scope is missing, ask the user to reconnect Worb in their AI client so the permission is granted.

### create_task

Creates a task for a project the user belongs to as owner, admin, or member. Viewers cannot create tasks.

Arguments:

- `title`: required.
- `description`: required. Use an empty string when there is no description.
- `project_id`: required unless `parent_task_id` is set. When a parent is set and this is omitted, the project is copied from the parent.
- `milestone_id`: required unless `parent_task_id` is set and the parent already has a milestone. It must belong to the same project. When omitted with a parent, it is copied from the parent.
- `parent_task_id`: optional. Use it to create a subtask. Call this tool once per subtask, with the same parent, when the user asks for several subtasks of one task.
- `status`: optional. One of `pending`, `in_progress`, `done`, or `blocked`. Defaults to `pending`.
- `due_date`: optional date in `YYYY-MM-DD`. Without it, the task takes its milestone's due date when the milestone has one (see "Due dates inherited from the milestone").
- `priority`: optional. One of `low`, `medium`, `high`, or `urgent`. Defaults to `medium`.
- `assignee_user_ids`: optional user ids. Omit it to assign the authenticated user. Owners and admins may assign any project member. Members may only include themselves. The first id becomes the primary assignee.
- `tag_names`: choose these yourself from the title and description. Do not ask the user which tags to use, and do not omit them. Prefer tags already returned on that project's tasks. If none fit, use the project defaults: `bug`, `mejora`, `urgente`, and `documentación`. Send at least one. Add a new short name only when none of those describe the task. Names are trimmed, limited to 100 characters, and deduplicated.
- `blocked_reason`: optional. What or whom the task is waiting for, up to 1000 characters. Only with `status` `blocked`; otherwise the call is rejected.
- `done_when`: optional acceptance criteria, up to 20 items of `{ "text": "...", "done": false }` (text up to 300 characters). Use it when the user says how they will know the task is done.
- `depends_on`: optional ids of the tasks this one waits for, up to 20, from any project of the same organization that the user can see. Use the `id` returned by the list tools, not the code.
- `size`: optional estimate: `small` (up to 2 days of work), `medium` (up to 5), or `large` (up to 2 weeks). Send it when the user says how big the task is; do not invent one. Anything bigger than 2 weeks should be split into several tasks.

The returned task includes its `due_date` and `due_date_inherited`, its `code` (for example `AM-021`) when the project has a code prefix, plus `review_state`, `blocked_reason`, and `done_when`, and `links` when it has dependencies (see "Links: depends on and propagation"). If the task is created but its dependencies are not, the response has a `warning`: tell the user.

Confirm the project, milestone, title, and assignees before calling this tool. Choose the tags without a separate confirmation. Do not say the task was created unless the tool returns it.

This tool requires the `tasks:write` OAuth scope. If the call fails because that scope is missing, ask the user to reconnect Worb in their AI client so the permission is granted.

### update_task

Updates an existing task. The user must be an owner, admin, or member of the task's project. At least one change is required.

Arguments:

- `task_id`: required.
- `title`: optional.
- `status`: optional. One of `pending`, `in_progress`, `done`, or `blocked`.
- `description`: optional. Use an empty string to clear it.
- `milestone_id`: optional. It must belong to the task's project.
- `due_date`: optional date in `YYYY-MM-DD`. Send `null` to remove the due date. Omit it to keep the current date.
- `priority`: optional. One of `low`, `medium`, `high`, or `urgent`.
- `tag_names`: omit it unless the user asks to change tags. When they do, choose the new set yourself from tags already used on the project, or from `bug`, `mejora`, `urgente`, and `documentación`. Do not ask which tags to apply. Providing the array replaces the current tags. An empty array clears them.
- `assignee_user_ids`: optional. Adds those users. It does not remove existing assignees. Owners and admins may add any project member. Members may only add themselves.
- `remove_assignee_user_ids`: optional. Removes those users from `task_assignees`. Owners and admins may remove any assignee. Members may only remove themselves. If the same id is in both lists, it is removed. If the removed user is the primary assignee, the next remaining assignee becomes primary, or the primary assignee is cleared when nobody remains.
- `review_state`: optional. QA review of a done top-level task in a `dev` milestone: `in_review`, `propagating` (approved; the change goes to other projects), or `closed` (approved; nothing to propagate). Anyone who can edit the task may send it to `in_review` when it has no review yet. Only those who govern the project (its owner and admins) approve it or reopen the review, and only when every `done_when` item is done. To send a task back, set `status` to `in_progress` instead; that clears the review.
- `blocked_reason`: optional. What or whom the task is waiting for, up to 1000 characters. Only when the task is blocked or you also send `status` `blocked`. Send `null` to clear it. It is cleared automatically when the task stops being blocked.
- `done_when`: optional. Replaces the acceptance criteria (up to 20 items of `{ "text": "...", "done": true }`). Send the whole list with the items marked; `null` or `[]` clears it.
- `depends_on`: optional. Replaces the tasks this one waits for (up to 20 ids, same organization, that the user can see); `null` or `[]` clears it. Dependencies on tasks the user cannot see, set by someone else, are kept. Anyone who can edit the task may change them; a task cannot depend on itself, and a dependency that would make a cycle is rejected.
- `size`: optional. `small`, `medium`, or `large` (see `create_task`); `null` clears it. Through this tool, the same people who can update the task change it: owners, admins, and members of the project. A viewer who has the task assigned cannot change it here; they can in the web app, from My tasks. Every change is kept in the task history with who made it.

Confirm the task and the new values before calling this tool. Do not say the task was updated unless the tool returns it. The returned task includes `completed_at`, set when the status is `done` and cleared when it is reopened, and the quality fields `code`, `review_state`, `blocked_reason`, and `done_when`.

When the other changes are saved but the review state, the dependencies, or the size are not (for example, a member tries to approve), the tool says so: report both parts to the user. Closing the review (`closed`) of a task whose propagated copies are not all done fails with "Propagated tasks still open: N.". Approving with items of `done_when` not done fails with "Unchecked done_when criteria: N.".

This tool requires the `tasks:write` OAuth scope.

### propagate_task

Takes an approved change to other projects. For a done top-level task in a `dev` milestone whose review is `in_review` or `propagating`, it creates one linked task in each chosen project, "at that project's version". The new tasks copy the title, description, priority, tags, and assignees, start `pending`, and go to the chosen milestone or the project's default milestone. They are linked, not mirrors: each has its own status, dates, and assignees. The origin moves to `review_state` `propagating`, and it can only be closed once every propagated task is done (and approved, when it goes through review).

Arguments:

- `task_id`: required. The origin task.
- `targets`: required, 1 to 10 items of `{ "project_id", "milestone_id"?, "target_version"? }`. Projects of the same organization, other than the origin's. `milestone_id` must be an open milestone of that project. `target_version` is free text up to 40 characters, such as `Almanaque 1.4`. The same project with the same version is rejected as already propagated.

Who can use it: those who govern the origin project (its owner and admins), and only towards projects where they can create tasks (owner, admin, or member). Viewers of a target project cannot propagate to it.

It returns the origin (`task_id`, `code`, `review_state`) and one entry per created task with `task_id`, `code`, `project_name`, `milestone`, `target_version`, `status`, `assignees`, and `left_out`. Someone assigned to the origin is left out of a copy when they are not a member of that project (`not_member`), can only view it (`viewer`), or cannot see the chosen milestone (`milestone`). `warnings` says it in words: pass every one of them on to the user, who may want to add that person to the project or assign someone else.

Propagating approves the origin, so it also needs every `done_when` item done.

Confirm the target projects, milestones, and versions with the user before calling this tool. Do not say the change was propagated unless the tool returns the created tasks.

This tool requires the `tasks:write` OAuth scope.

### delete_task

Deletes a task. Only a project owner or admin can delete it. Members and viewers cannot.

Arguments:

- `task_id`: required.

Deleting a parent task also deletes its subtasks, and it cannot be undone. When the user wants a task out of the way because it will not be done or no longer matters, offer `archive_task` instead. Confirm the task with the user before calling this tool. Do not say it was deleted unless the tool returns `deleted_count` and the deleted tasks.

This tool requires the `tasks:write` OAuth scope.

### archive_task

Archives a task: it leaves every list, board, standup queue, and reminder, but it is not deleted, and its history stays. Its subtasks that are not archived yet are archived with it. It stays archived whatever happens to its status or its milestone, until someone restores it.

Who can archive: owners and admins of the project, any task; members, only the tasks they are on (or a subtask of one). A member can join a task first with a separate `update_task` call. Viewers cannot, not even on a task assigned to them.

Arguments:

- `task_id`: required.

It returns `archived`, the archived tasks (the one asked for first, then its subtasks), each with `id`, `code`, `title`, and `parent_task_id`, and their `count`. If the task is already archived, the call fails with "The task is already archived."

Confirm the task with the user before calling this tool. Do not say it was archived unless the tool returns it.

This tool requires the `tasks:write` OAuth scope.

### unarchive_task

Restores an archived task, with the subtasks that were archived with it. A subtask archived on its own stays archived. Who can restore: the same people who can archive.

Arguments:

- `task_id`: required.

It returns `restored`, the restored tasks, and their `count`. It fails, and says why, when the task is not archived, when its milestone is archived (restore the milestone and its tasks come back), or when its parent task is archived (restore the parent first).

This tool requires the `tasks:write` OAuth scope.

### list_archived_tasks

Lists the archived tasks of a project, newest first.

Arguments:

- `project_id`: required.
- `include_milestone_archives`: optional, `false` by default. Tasks archived together with their milestone are left out unless this is `true`; they come back with the milestone.
- `limit`: optional, 1 to 500, `100` by default.

Owners and admins see every archived task of the project. Members and viewers see the ones assigned to them or that they archived. Each task has `id`, `code`, `title`, `status`, `due_date`, `parent_task_id`, `milestone_id`, `archived_at`, `archived_by_name` (`null` when it was archived with its milestone), and `archived_with_milestone`. `has_more: true` means there are more than `limit`.

This tool requires the `projects:read` OAuth scope.

### get_weekly_report

Returns the weekly report of the user's projects, or of one project, for a period.

Optional arguments:

- `project_id`: one project the user belongs to. Any status is accepted when it is given.
- `from` and `to`: `YYYY-MM-DD`. By default, the last 7 days up to today in Bogotá. At most 62 days.

Without `project_id`, it covers the user's active and paused projects. It is an internal report: reserved projects are included by name, with `reserved: true`. Leave those out of anything written for people outside the team.

It returns `period`, `generated_at`, `generated_by`, and `projects`. Each project has:

- `current_milestone`: `title`, `due_date`, and `owner_name`. The current milestone is the oldest overdue open one, else the next one with a date.
- `done`: tasks closed inside the period, each with `completed_on` (the day in Bogotá). Tasks archived by hand are not counted; done tasks archived with their milestone are.
- `milestones_closed`: milestones closed in the period (done or archived), with `completed_on` and `owner_name`. An archived milestone without a closing day (archived before Prisma kept that day) is not listed.
- `in_progress` and `pending_blocked`: each item with `owners`, `due_date`, `overdue`, `blocked_reason`, and `missing_owner` / `missing_due` flags. `overdue` means due before the period ended, or before today when the period has not ended yet. Work still due later in a running period is in `pending_blocked` with its date and `overdue: false`.
- `dates_moved`: due dates moved in the period, with the old and new date, who moved it, and the reason when one was recorded.
- `no_progress`: when nothing was closed in the period, the `reason` and the `next_step`. A project whose start date falls inside the period is new and has none.
- `next_week`: the 7 days after the period. It is never empty: without dated work, it holds one line that says what to do.

Lists are capped; `*_more` fields count what was left out. Only milestones the user can see are used.

Write the report from this data only. Do not add dates, items, owners, or reasons that are not in it. When an item has `missing_owner` or `missing_due`, say so.

This tool requires the `projects:read` OAuth scope.

### get_executive_report

Returns the executive report of the projects the user governs, for a period. Read only.

Optional arguments:

- `project_id`: one project. Fails unless the user is the project's owner or admin.
- `organization_id`: the projects of one organization that the user governs. Do not send it together with `project_id`.
- `from` and `to`: `YYYY-MM-DD`. By default, from January 1 to today in Bogotá. At most 366 days, counting both ends.
- `version`: `full` (default) or `team`. `team` is the same report with no money at all: no amounts, no budget, no `over_budget` proposal, no money notes (`variant: "team"`). Everyone in a project gets the `team` version: members and viewers too.

Without `project_id` or `organization_id`, it covers every project the user governs (`full`), or every project the user is in (`team`); cancelled projects are left out. When a member or a viewer asks for the report of a project they do not govern, offer the `team` version.

It counts the top-level tasks of every milestone the user can see, archived milestones included, and leaves out tasks archived by hand. It returns:

- `period`, `today`, `horizon_to` (end of next month), `generated_at`, `generated_by`, and `scope` (`kind`, `id`, `name`).
- `headline`: `tasks_closed` (closed inside the period), `tasks_done` of `tasks_total`, `tasks_open`, `tasks_in_progress`, `tasks_blocked`, `tasks_overdue`, `tasks_due_soon` (from today to `horizon_to`), `milestones_closed` of `milestones_total`, `milestones_ready` (every task done, not closed yet), and `milestones_overdue`.
- `weeks`: tasks closed per week (Monday), with `by_org`.
- `organizations` and `projects`: each project with its percent done, overdue and closed tasks, `next` milestone, and `milestones` (each with `state`: `closed`, `ready`, `overdue`, `empty`, or `open`, plus `days_late` and `pct`).
- `risks`: overdue milestones, overdue tasks per project, open and closed tasks per person, what has no date, and blocked tasks.
- `upcoming`: milestones with a date up to `horizon_to`.
- `proposals`: `close_ready`, `redate_overdue`, `date_undated`, `load` (one person with 5 or more open tasks and at least 30% of them), and `over_budget` (actual cost above the budget).
- `closings`: milestones closed inside the period, with `completed_on`, `owner_name` (`null` when there is none), `tasks_done` of `tasks_total`, and `checklist` (`deliverables_accepted`, `signoff`, `lessons`) or `null`. `lessons_sealed: true` means the milestone has lessons that could not be opened: say so, do not say there are none.
- Money in USD only, up to the end of the period, `full` version only:
  - Budget against actual cost, per milestone with a budget: `budget_usd` (current), `budget_original_usd` (the baseline, the first budget set), `budget_changes` (each with `changed_on`, `from_usd`, `to_usd`, `by_name`, `decision_id` and `reason`, the decision that explains it), `actual_cost_usd` (paid plus to pay), `budget_variance_usd` (budget minus actual cost; negative means over budget) and `over_budget`. Per project, `budget_usd`, `budget_actual_cost_usd` and `budget_variance_usd` over its budgeted milestones.
  - Profit, apart: `income_usd`, `expense_usd` (paid), `profit_usd` (collected minus paid), and `pending_income_usd` / `pending_expense_usd`. Never put the budget next to the profit as if they were comparable.
  - Money fields are `null` where the user cannot see the project's money (`money_visible: false`). Moves in other currencies are not converted; `notes.other_currency_movements` counts them.
- `notes`: what was left out or could not be counted (tasks archived by hand, cancelled projects, archived milestones without a closing day, other currencies, projects whose money the user does not see).

It is an internal report: reserved projects come with their name and task titles, marked `reserved: true`. Leave those out of anything written for people outside the team.

Write the report from this data only. Do not add numbers, dates, or proposals that are not in it, and do not convert currencies. Say what `notes` says was left out.

This tool requires the `projects:read` OAuth scope.

### set_milestone_owner

Names the one person who answers for a milestone, or clears it.

Arguments:

- `milestone_id`: required.
- `owner_user_id`: required. A `user_id` from `list_project_members`, or `null` to leave the milestone without an owner.

The owner must be an owner, admin, or member of the project (not a viewer) and must see the milestone. Only the project's owners and admins can call this tool. A milestone the user cannot see fails with "Milestone not found."

It returns `milestone_id`, `owner_user_id`, and `owner_name`. The owner shows in `list_my_milestones`, `get_weekly_report`, the Prisma web app, and Prisma's one-page report for stakeholders.

Show the user the milestone and the person, and wait for their confirmation before calling this tool.

This tool requires the `projects:write` OAuth scope.

### create_event

Schedules a Google Calendar event on an existing task. The event is created on the authenticated user's connected Google Calendar, and the task stores `google_event_id`, `gcal_start_time`, `gcal_end_time`, `gcal_location`, and `gcal_meet_url`. The user must be an owner, admin, or member of the task's project. If the task already has an event, do not call this tool again.

Arguments:

- `task_id`: required.
- `date`: required, `YYYY-MM-DD`.
- `all_day`: optional. Set it to true for an all-day event. Start and end times are then omitted and stored empty.
- `start_time` and `end_time`: required unless `all_day` is true. Use `HH:MM`. If the end time is earlier than the start time, the event ends the next day.
- `time_zone`: optional. Defaults to `America/Bogota`.
- `location`: optional place. Omit it when the user does not give one.
- `meet_url`: optional video-call URL. Omit it when the user does not give one.
- `guest_names`: optional names of people to invite. Pass the names the user said. The tool searches those names among the project members and invites the email on each member's profile. Do not ask the user for email addresses. If a name matches more than one member, ask which person they mean and call the tool again with the full name.

Confirm the task, date, and whether it is all day before calling this tool. Do not say the event was created unless the tool returns `google_event_id`. If Google Calendar is not connected, tell the user to connect it in Worb.

This tool requires the `tasks:write` OAuth scope.

### update_event

Updates the Google Calendar event already stored on a task. The user must be an owner, admin, or member of the project. If the task has no event, use `create_event` instead.

Arguments:

- `task_id`: required.
- `date`: optional `YYYY-MM-DD`. Omit it to keep the current date.
- `all_day`: optional. Set it to true to make the event all day and clear the times. Set it to false only together with `start_time` and `end_time` when the event is currently all day.
- `start_time` and `end_time`: optional `HH:MM`. Omit both to keep the current times. Send both when changing the schedule of a timed event.
- `time_zone`: optional. Defaults to `America/Bogota`.
- `location`: optional. Omit it to keep the current place. Send an empty string to clear it.
- `meet_url`: optional. Omit it to keep the current video-call URL. Send an empty string to clear it.
- `guest_names`: optional. When provided, it replaces the guests. Names are resolved among the project members and invited with the profile email. An empty array removes the guests. Omit it to leave the guests unchanged. Do not ask the user for email addresses.

At least one change is required. Confirm the task and the new values before calling this tool. Do not say the event was updated unless the tool returns it.

This tool requires the `tasks:write` OAuth scope.

### delete_event

Deletes the Google Calendar event scheduled on a task and clears `google_event_id`, `gcal_start_time`, `gcal_end_time`, `gcal_location`, and `gcal_meet_url`. The task remains. The user must be an owner, admin, or member of the project.

Arguments:

- `task_id`: required.

Confirm the task before calling this tool. Do not say the event was deleted unless the tool returns `deleted_event_id`. If Google Calendar is not connected, tell the user to connect it in Worb.

This tool requires the `tasks:write` OAuth scope.

### list_project_members

Lists members of one project. The caller must belong to that project.

Arguments:

- `project_id`: required.

Owners and admins receive every member. Members and viewers receive only their own row. Each row includes `user_id`, `member_name`, `access_level`, and `organization_id`.

Use this tool before assigning someone else, so `assignee_user_ids` contains real project members.

This tool uses the `projects:read` OAuth scope.

### list_project_tasks

Lists tasks in one project. Tasks with `archived_at` set are never returned.

Arguments:

- `project_id`: required.
- `assignee_user_ids`: optional. Owners and admins use it to limit the list to those members. Omit it to list every task in the project. Members and viewers can only see their own tasks. If they pass another user's id, the tool rejects the call.
- `status`: optional. One of `pending`, `in_progress`, `done`, or `blocked`.

Each task includes its title, description, status, priority, due date and `due_date_inherited`, milestone, assignees, tags, and `archived_at`, plus `code`, `review_state`, `blocked_reason`, and `done_when` (see "Task codes and QA review"), `size` and `actual_days` (see "Task size: estimate against actual"), and `links` when it has dependencies or propagations.

This tool uses the `projects:read` OAuth scope.

### get_project_financials

Reports a project's income, expenses, and profit, per currency, client, and month, with what is still to collect and to pay. Without `project_id` it covers every project whose money the user can see, and adds `by_project`.

Optional arguments:

- `project_id`: one project. The answer then also lists the project's `clients` (`id` and `name`), needed for `create_income`.
- `client_organization_id`: only the moves of that client.
- `from` and `to`: `YYYY-MM-DD`, by the date of each move.

It returns `totals`, `by_client`, and `by_month` (and `by_project` without `project_id`). Each has one entry per currency with `income`, `expense`, `profit`, `margin_pct`, `income_pending`, `expense_pending`, and `movements`. Completed moves count as income or expense; pending ones count only as to collect or to pay. Cancelled moves and internal transfers are left out.

Who sees a project's money: only its owners and admins, who also register it. A role in the organization does not count. For a project whose money the user cannot see, the call fails with "Only the owners and admins of the project can see its finances."

This tool requires the `projects:read` OAuth scope.

### create_income

Registers money a client pays to a project.

Arguments:

- `project_id` and `client_organization_id`: required. The client must be one of the `clients` that `get_project_financials` returns for the project.
- `amount`: required, greater than zero.
- `currency`: optional, a 3-letter code; `USD` by default.
- `date`: optional, `YYYY-MM-DD`; today in Bogotá by default.
- `status`: optional, `collected` (default) or `pending`.
- `milestone_id`, `invoice_number`, and `description` (up to 300 characters): optional.
- `allow_duplicate`: optional. The same `invoice_number` of the same client is refused once registered; send `true` only after the user confirms it is a different payment.

It returns `income` with `id`, `amount`, `currency`, `status`, `date`, the client, the milestone, and `invoice_number`. Only owners and admins of the project. Show the user what you will register and wait for their confirmation before calling.

This tool requires the `projects:write` OAuth scope.

### create_expense

Registers money a project pays, for example an invoice from a vendor. The prisma-invoices skill describes how to go from an invoice the user shares to this call.

Arguments:

- `project_id` and `vendor_name`: required.
- `amount`: required, greater than zero.
- `currency`: optional, a 3-letter code; `USD` by default.
- `date`: optional, `YYYY-MM-DD`; today in Bogotá by default.
- `status`: optional, `paid` (default) or `pending`.
- `category`: optional, `operational`, `purchase`, `payroll`, `tax`, `marketing`, `shipping`, or `other`.
- `milestone_id`: optional, a milestone of the same project.
- `client_organization_id`: optional, the client the expense is charged to. By default, the milestone's client, or the project's client when it has only one.
- `invoice_number` and `description` (up to 300 characters): optional.
- `from_invoice`: optional. Send `true` when the data comes from reading an invoice; Prisma then marks the expense "Factura · Claude".
- `attachment`: optional, the invoice or receipt itself: `file_name`, `data_base64`, and optional `mime_type`. PDF, PNG, JPG, WEBP, or HEIC, up to 3 MB. Send it only when you have the exact bytes of the file; never rebuild or generate one.
- `allow_duplicate`: optional. The same `invoice_number` of the same vendor is refused once registered; send `true` only after the user confirms it is a different payment.

It returns `expense` and `attachment`: `saved`, `none`, or `failed`. With `failed` the expense is saved without the file, and the user can attach it in Prisma (Finanzas → Adjuntar factura). Only owners and admins of the project. Show the user what you will register and wait for their confirmation before calling.

This tool requires the `projects:write` OAuth scope.

## Task codes and QA review

- `code`: a short id per project, like `AM-021`, for tasks created after codes were turned on. Older tasks and projects without a prefix return `null`. Use the code when you mention a task to the user.
- `review_state`: `null`, `in_review`, `propagating`, or `closed`. Only done top-level tasks in `dev` milestones have one; a task marked done there goes to `in_review` on its own.
- `blocked_reason`: what a blocked task is waiting for, or `null`.
- `done_when`: the acceptance criteria as `[{ "text", "done" }]`, or `null`.

## Due dates inherited from the milestone

When a task in a milestone gets an assignee and has no due date, it takes the milestone's due date, if the milestone has one. This happens in the database, the same from the web app and from these tools: on `create_task` (the task is always assigned, to the caller when `assignee_user_ids` is omitted) and on `update_task` with new `assignee_user_ids`.

- `due_date_inherited: true` means the date comes from the milestone. While it does, the date moves when the milestone's date moves, or when the task moves to another milestone.
- A due date the user sets replaces it, and the flag turns `false`. Sending `due_date: null` clears it.
- Done tasks, archived tasks, tasks that already have a date, and tasks in a milestone without a date are not changed.
- A done or archived task keeps its date while the milestone moves. When it is reopened or restored, an inherited date takes the milestone's current date.
- `due_date_inherited: true` with `due_date: null` means the task follows a milestone that has no date right now. Say it has no date yet and will take the milestone's.

When you report a task with `due_date_inherited: true`, say the date is the milestone's. Do not set a due date only to copy the milestone's.

## Task size: estimate against actual

- `size`: the estimate, `small` (up to 2 days), `medium` (up to 5), `large` (up to 2 weeks), or `null` when nobody estimated it.
- `actual_days`: for done tasks, the days from the first time the task went to `in_progress` until it was completed, with one decimal. `0` means it started and finished the same day. `null` when the task is not done or never went through `in_progress` (no start is invented).
- `initial_size`: the first estimate, present only when the size was changed or cleared later. The app compares the actual days with this one.

When the user asks how good the estimates were, compare the first estimate (`initial_size` when present, else `size`) with `actual_days` using those ranges (within, over, or under), and say how many tasks have no measured days. Use `get_task_history` to see when the size changed.

## Links: depends on and propagation

Tasks that have links include a `links` object:

- `depends_on`: the tasks this one waits for. Each has `at_risk` and `risk` (`blocked`, `overdue`, or `later`, meaning it is due after this task).
- `blocks`: the tasks that wait for this one.
- `propagated_from`: the origin, with its `target_version`, when this task was propagated from another project.
- `propagations`: the propagated copies of this task, each with `target_version` and `closed`.
- `open_propagations`: how many copies are not done yet.
- `ready_to_close`: `true` when every copy is closed and this task is still `propagating`. Nothing closes on its own: tell the user it can be closed, and send `review_state` `closed` only if they ask.
- `at_risk`: true when any dependency puts this task at risk.

Each linked task has `visible`, `task_id`, `code`, `project`, `title`, `status`, `review_state`, and `due_date`. When the user cannot see the other task, `visible` is `false` and those fields are `null`: say that it is a task in a project they cannot see, and do not guess what it is.

## Rules

- Use these tools instead of guessing the user's projects, milestones, tasks, members, open queues, or standup.
- To show the user their tasks, call `open_task_board`. Use `list_my_work_board` when you need the rows as data.
- To run a meeting or review milestones with the team, call `open_meeting_mode`. Report the load lines and blocked reasons as the tool returns them.
- Never ask the user for their Worb password or access token.
- Only list and change data for the account authenticated through Worb OAuth.
- Report only the projects, milestones, tasks, members, standup entries, codes, and statuses returned by the tools.
- An empty list means the user has no matching projects, milestones, tasks, members, or standup entries.
- Do not use these tools to read or change another user's projects, milestones, tasks, or standup.
- To assign someone other than the caller, call `list_project_members` first and pass only returned `user_id` values.
- To create subtasks of an existing task, call `create_task` once per subtask with the same `parent_task_id`.
- After you move a task's due date later with `update_task`, you may ask the user why it moved and record the answer with `set_change_reason`. The question is optional; if the user skips it, record nothing.
- Report only the reasons and decisions returned by `get_task_history` and `list_decisions`. Do not guess why a task moved.
- When you set a task to `blocked`, ask what it is waiting for and send it as `blocked_reason`. The question is optional; if the user skips it, send only the status.
- Before approving a review (`review_state` `propagating` or `closed`), show the user the `done_when` items that are not done: it cannot be approved until they all are. Never mark an item done just to approve; mark it only when the user says it was verified.
- Before calling `propagate_task`, list the target projects with their milestone and version and ask the user to confirm.
- When a task has `links.at_risk`, mention which dependency puts it at risk and why (blocked, overdue, or due later). Report only the links the tools return.
- When a returned task has `due_date_inherited: true`, say its date comes from the milestone. Send `due_date` only when the user gives one.
- To get a task out of the way without losing it, use `archive_task`. Use `delete_task` only when the user asks to delete, and say that deleting cannot be undone. Archived tasks are not in the other list tools: use `list_archived_tasks` to find them.
- Send `size` only when the user gives an estimate or asks you to set one. Report `actual_days` as returned; do not compute days from other fields.
- Before `create_income` or `create_expense`, show the user what you will register (project, amount, currency, date, client or vendor, status, invoice number) and wait for their confirmation. Send `allow_duplicate: true` only after they confirm a repeated invoice number is a different payment.
- Report money per currency as `get_project_financials` returns it. Never add or convert amounts in different currencies.
- For a weekly or progress report, call `get_weekly_report` and write only what it returns. Keep each item in the period it came in, and always include next week.
- For an executive report (progress, risks, proposals and money over a longer period, for owners and admins), call `get_executive_report` and write only what it returns. Money is in USD; never add other currencies. Report budget against actual cost and profit as two separate things. For a member, or to share with the team, use `version: "team"`.
- Before `set_milestone_owner`, call `list_project_members` and pass only a returned `user_id` whose access level is owner, admin, or member.
- On every `create_task` call, decide `tag_names` from the task content. Reuse tags already on the project, or `bug`, `mejora`, `urgente`, and `documentación`. Do not ask the user to pick tags.
