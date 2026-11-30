---
spec_id: 001-persistent-tasks-in-postgres-with-web-ui
title: Persistent tasks in Postgres with web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with web UI

## Problem

The taskboard31 Task API keeps tasks in memory only, so every restart or new version of the API wipes the board, and nobody can rely on it for real work. The only way to see or add tasks today is to call the API by hand; the website exists but shows no tasks. Keeping tasks in a Postgres database and giving people a page to see and create tasks makes the taskboard usable for the first time.

## Stories

As a taskboard user, I want my tasks to still be there after the service restarts or is updated, so that I do not lose what I wrote down.
**Repos:** taskboard31-gitops, taskboard31-api

As a taskboard user, I want to see all tasks on the website, so that I do not need to call the API by hand.
**Repos:** taskboard31-gitops, taskboard31-web, taskboard31-api

As a taskboard user, I want to create a task with a title and an optional due date on the website, so that I can add work to the board in a browser.
**Repos:** taskboard31-web, taskboard31-api

## Acceptance criteria

- **AC-001.1** Given tasks created through `POST /tasks` of the Task API, when the API restarts or a new API version is deployed, then `GET /tasks` still returns `200` with every one of those tasks, each with the same `id`, `title` and `due_date`, in creation order (oldest first).
- **AC-001.2** Given the Task API cannot reach its database, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with a JSON error body, no task is created, and the API's readiness check reports not ready until the database is reachable again.
- **AC-001.3** Given tasks exist, when a person opens the website's start page (`/`), then the page shows every task with its title and its due date (or no date when it has none), oldest first, matching what `GET /tasks` of the API returns.
- **AC-001.4** Given no task exists, when a person opens the start page, then the page shows the message "No tasks yet." and the form to create a task.
- **AC-001.5** Given the start page, when a person enters the title "Buy milk" and the due date 2026-12-24 in the create form and submits it, then the new task appears in the list on the page without a manual reload, the form is emptied, and `GET /tasks` of the API contains a task with `"title": "Buy milk"` and `"due_date": "2026-12-24"`.
- **AC-001.6** Given the create form, when a person submits it with an empty title, a title of only spaces, or a title longer than 200 characters, then the page shows an error message at the title field ("Title is required" or "Title must be at most 200 characters"), the entered values stay in the form, and no task is created.
- **AC-001.7** Given the website cannot reach the Task API, when a person opens the start page, then the page still loads and shows the message "Tasks could not be loaded. Please try again later." instead of the list.
- **AC-001.8** Given the website cannot reach the Task API or the API answers with an error other than `422`, when a person submits a valid create form, then the page shows the message "The task could not be saved. Please try again." and the entered values stay in the form.

## Non-goals

- Editing, completing or deleting tasks, in the API or on the website.
- Filtering, searching, sorting options or pagination of the task list.
- Users, sign-in, ownership or authentication, for the website or the API: both stay open as the API is today; authentication is a later spec.
- Carrying over tasks held in the in-memory API at the moment of the switch.
- Database backups and restore (a later spec can add them).

## Assumptions

- **A1** The task API contract stays as it is (fields `id`, `title`, `due_date`; `POST /tasks`, `GET /tasks`; `422` for invalid input; oldest first; no pagination); only storage changes (other option: a new versioned API; affects AC-001.1, AC-001.3, AC-001.5).
- **A2** Tasks held in memory when the database version is deployed are not carried over: the in-memory board already loses them on every restart, so the switch starts with an empty database (other option: a one-off copy of the in-memory tasks; affects AC-001.1).
- **A3** The system declares one Postgres database used only by the Task API; the website never talks to the database, only to the API (other option: the website reads the database directly; affects AC-001.3, AC-001.5).
- **A4** The website reaches the API inside the environment through configuration set by the system (an API address), not through the API's public hostname (other option: the browser calls the API's public hostname directly; affects AC-001.3, AC-001.5, AC-001.7).
- **A5** A database outage answers `503` with a JSON error and makes the API not ready; it never answers with an empty list (other option: `500`; affects AC-001.2).
- **A6** The task list and create form are on the website's start page `/`, in English (other option: a separate `/tasks` page; affects AC-001.3 to AC-001.8).
- **A7** The website checks the title rules (1 to 200 characters, not only whitespace) before sending, and also shows the API's `422` field error at the matching field if one comes back; the due date is picked with a date input and is optional (other option: only server-side checks; affects AC-001.6).
- **A8** Error and empty-state wording is exactly as quoted in the criteria (other option: other wording; affects AC-001.4, AC-001.6, AC-001.7, AC-001.8).
- **A9** The website, like the API, needs no sign-in in any environment, consistent with the API's decision (taskboard31-api spec 001, A10) (other option: a login in front of the website; affects AC-001.3, AC-001.5).
- **A10** The Task API keeps one replica; with the database, several replicas would now share tasks, but scaling is not part of this spec (other option: two replicas; affects AC-001.1).

## Notes for the architect

- The component spec of taskboard31-api will change the behaviour of its active criterion AC-001.7 ("tasks are empty after restart"): that spec's new criterion must end with `(replaces AC-001.7)` and mark the old one superseded.

## Open questions

<!-- Only what may not be decided by default (spec 149): security or access, money, destroying or migrating data, or a request too ambiguous to build. Approval is refused while any is open. Strike answered ones (~~…~~) and fold the answer into the criteria. -->

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-11-30 created
- 2026-11-30 priority P1 proposed: P1: normal bug or feature
- 2026-11-30 approved
- 2026-11-30 building
- 2026-11-30 done
