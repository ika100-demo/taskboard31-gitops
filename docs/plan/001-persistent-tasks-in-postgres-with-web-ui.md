---
plan_id: 001-persistent-tasks-in-postgres-with-web-ui
spec: 001-persistent-tasks-in-postgres-with-web-ui
feature: Keep tasks in a Postgres database and show and create them on the website's start page
gitops_app: ika100-demo/taskboard31-gitops
status: draft
repos:
  - id: taskboard31-gitops
    shape: gitops-app
    summary: Declare the postgres database for the Task API and wire the website to the API
    acs: [AC-001.1, AC-001.3]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard31-api}
      - {env: {API_URL: 'http://taskboard31-api'}, component: taskboard31-web}
    depends_on: []
    done: false
  - id: taskboard31-api
    shape: service-python
    summary: Keep tasks in Postgres
    acs: [AC-001.1, AC-001.2]
    criteria:
      - "Given tasks created through `POST /tasks`, when the service restarts against the same database (or a new version starts against it), then `GET /tasks` returns `200` with every one of those tasks, each with the same `id`, `title` and `due_date` the create response returned, oldest first (system AC-001.1) (replaces AC-001.7)"
      - "Given `DATABASE_URL` points at an empty Postgres database, when the service starts, then it creates the tasks table itself, `/ready` answers `200` and `GET /tasks` returns `200` with `[]` (system AC-001.1)"
      - "Given the database is unreachable, when a client sends `GET /tasks`, then the response is `503` with the JSON body `{\"detail\": \"Database unavailable\"}` and never `200` with an empty array (system AC-001.2)"
      - "Given the database is unreachable, when a client sends a valid `POST /tasks`, then the response is `503` with the JSON body `{\"detail\": \"Database unavailable\"}`, and once the database is reachable again `GET /tasks` does not contain that task (system AC-001.2)"
      - "Given the database is unreachable, when `/ready` is requested, then it answers `503` (not ready) while `/health` still answers `200`; once the database is reachable again, `/ready` answers `200` and `GET /tasks` and `POST /tasks` work without a restart (system AC-001.2)"
    arguments: |
      Storage swap only: the `POST /tasks` / `GET /tasks` contract of spec 001 (fields, 422 body, ordering, ids) stays as it is.
      The connection comes from `DATABASE_URL` (set by the system's `uses: [postgres]`, PG* variables also present).
      Creation order must survive a restart: order by a stored creation sequence, not by the id.
      Each database call is bounded by a 5 s timeout (see Timeouts).
    depends_on: []
    done: false
  - id: taskboard31-web
    shape: web-nextjs
    summary: Show and create tasks on the start page
    acs: [AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given `GET /tasks` of the API returns tasks, when a person opens `/`, then the page lists every task in the order the API returned them (oldest first), each with its title and its `due_date` shown as `YYYY-MM-DD`, or no date when `due_date` is `null` (system AC-001.3)"
      - "Given `GET /tasks` of the API returns `[]`, when a person opens `/`, then the page shows \"No tasks yet.\" and the create form with a title field and an optional date input (system AC-001.4)"
      - "Given the start page, when a person enters the title \"Buy milk\" and the due date 2026-12-24 and submits, then the website sends `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2026-12-24\"}` (an empty date input is sent as `\"due_date\": null`), and on `201` the returned task appears at the end of the list without a manual reload and the form is emptied (system AC-001.5)"
      - "Given the create form, when a person submits an empty title or a title of only spaces, then \"Title is required\" is shown at the title field, the entered values stay in the form and no request is sent to the API (system AC-001.6)"
      - "Given the create form, when a person submits a title longer than 200 characters, then \"Title must be at most 200 characters\" is shown at the title field, the entered values stay and no request is sent; when the API answers `422`, the `msg` of each `detail` entry is shown at the field named by the last element of its `loc`, and the values stay (system AC-001.6)"
      - "Given the API is unreachable, slower than 5 s, or answers `GET /tasks` with anything but `200` and a JSON array, when a person opens `/`, then the page still loads with status `200` and shows \"Tasks could not be loaded. Please try again later.\" where the list would be (system AC-001.7)"
      - "Given the API is unreachable, slower than 5 s, or answers a valid create with a status other than `201` or `422` (for example `503`), when a person submits the form, then the page shows \"The task could not be saved. Please try again.\" and the entered values stay in the form (system AC-001.8)"
      - "Given the website runs with `API_URL` set, when it loads or creates tasks, then it calls the API at `API_URL` from the server side only; the browser never calls the API directly (system AC-001.3, AC-001.5)"
    arguments: |
      The start page `/` is the only page; English text. The API is reached through `API_URL` (server components /
      server actions or a route handler), never from the browser.
    depends_on: []
    done: false
gitops_pin: []
---

## Decomposition

Three repos, no build dependency between them. The gitops entry runs first (`before-merge`): it declares the `postgres` database, gives the Task API its connection (`DATABASE_URL` and `PG*`) and gives the website the in-cluster API address `API_URL` (A3, A4). The API swaps its in-memory store for Postgres; the website builds the start page against the unchanged task API contract below (A1). Because the contract is written here and does not change, the web and the API need no `depends_on`: both are built in parallel after the gitops entry.

No repo has to be created: `taskboard31-api` and `taskboard31-web` exist and are declared in `system.yaml`.

## taskboard31-gitops — Declare the postgres database for the Task API and wire the website to the API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.3 · **Depends on:** []

AC-001.1 needs a database that outlives API restarts and deployments: a new `postgres` resource of type `database`, used only by `taskboard31-api` (`uses: postgres`), which injects `DATABASE_URL` and `PGHOST`/`PGPORT`/`PGDATABASE`/`PGUSER`/`PGPASSWORD` from the connection Secret. AC-001.3 needs the website to reach the API inside the environment: `API_URL: http://taskboard31-api` (the API's ClusterIP Service on port 80). Both components run in `dev` only today; the database is rendered for every environment a using component runs in. The API keeps one replica (A10); no replicas operation.

## taskboard31-api — Keep tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2 · **Depends on:** []

The API owns durability (AC-001.1) and the outage behaviour (AC-001.2): `503` with a JSON body on both task endpoints and a `/ready` that reports not ready while the database is unreachable. Its first criterion ends with `(replaces AC-001.7)`, so the repo's spec 001 criterion AC-001.7 ("empty after restart") is marked superseded. The tasks start empty in the database (A2: no carry-over). Everything else of its spec 001 contract stays.

## taskboard31-web — Show and create tasks on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The website owns everything a person sees: the list, the empty state, the create form, its client-side title checks (A7), showing the API's `422` field errors at the field, and the two failure messages (A8, exact wording). It reads `API_URL` from its environment and calls the API from the server only (A4).

## Contract

Provider: `taskboard31-api`. Consumer: `taskboard31-web`, at `API_URL` (in-cluster, `http://taskboard31-api`). JSON in and out, `Content-Type: application/json`. No authentication (A9, API spec A10). The task contract is the one of `taskboard31-api` spec 001 (`docs/specs/001-create-and-list-tasks-in-memory/design.md`), unchanged except for the new `503`.

### `GET /tasks`

- `200` — JSON array of tasks, oldest first by creation, all tasks, no pagination. Empty board: `[]`.
  Task: `{"id": "<opaque non-empty string>", "title": "<string, as sent>", "due_date": "YYYY-MM-DD" | null}`; all three keys always present.
- `503` — database unreachable: `{"detail": "Database unavailable"}`. Never `200 []` during an outage.

### `POST /tasks`

Request body:

| Field | Type | Rule |
|---|---|---|
| `title` | string, required | 1 to 200 characters (Unicode code points), at least one non-whitespace character; stored and returned exactly as sent (never trimmed) |
| `due_date` | string or `null`, optional | calendar date `YYYY-MM-DD` (no time); absent and `null` both mean no due date; past dates accepted |
| other fields | — | ignored |

Responses:

- `201` — the created task, same shape as a list item.
- `422` — invalid input, nothing stored. Body (FastAPI format): `{"detail": [{"loc": ["body", "<field>"], "msg": "<text>", "type": "<rule>"}]}`; one entry per invalid field. The field is the last element of `loc` (`title` or `due_date`); a consumer also accepts `loc` given as a plain string field name.
- `503` — database unreachable: `{"detail": "Database unavailable"}`; nothing stored.

### Health

`/health` (liveness) answers `200` whenever the process runs. `/ready` answers `200` when the database is reachable and `503` when it is not; the website does not call either.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard31-api
    consumers: [taskboard31-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard31-api
    consumers: [taskboard31-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard31-api
    consumers: [taskboard31-web]
```

Rules no tool checks: a title of only whitespace is invalid (the website shows "Title is required"; the API answers `422` at `title`). Lengths count Unicode code points on both sides (the website counts with `[...title].length`, not `title.length`). `due_date` is a `YYYY-MM-DD` calendar date or `null`; the website's date input produces only that form or empty (sent as `null`). The website's own messages for its checks are "Title is required" (missing, empty, whitespace-only) and "Title must be at most 200 characters".

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "The task could not be saved. Please try again."
```

On a `422` from `POST /tasks` the website shows each entry's `msg` at the field its `loc` names and keeps the entered values. Any other create response than `201` or `422` (including `503`, any `5xx`, a body that is not the documented JSON, a network error or a timeout) is treated as unlisted: the page shows the form message "The task could not be saved. Please try again." and keeps the values. For `GET /tasks`, anything other than `200` with a JSON array (including `503`, a network error or a timeout) makes the page show "Tasks could not be loaded. Please try again later." in place of the list; the page itself still renders with `200`.

### Timeouts

- Website to API, `GET /tasks` and `POST /tasks`: 5 s per request, no retry (a retried create could store the task twice). On timeout or connection failure the website behaves as for an unlisted response (messages above).
- API to Postgres: 5 s to connect and 5 s per statement. On timeout or connection failure the task endpoints answer `503` `{"detail": "Database unavailable"}` and `/ready` answers `503` until a connection succeeds again; the API reconnects by itself, without a restart.
- Readiness probe: `/ready` checks the database with a timeout below the probe timeout (at most 2 s), so a slow database marks the pod not ready instead of hanging the probe.

## gitops-app PR

The gitops entry (postgres resource, `uses` for the API, `API_URL` for the website) lands before either component merges. Both components run in `dev` only, so there are no staging or prod pins (`gitops_pin: []`); each component's own merge pins its new image in `dev`. After Argo reconciles in `dev`, check that the postgres cluster is healthy and that the API pod has `DATABASE_URL` and the website pod has `API_URL`. After both merge: `/ready` of the API is `200`, a task created via the API survives an API pod restart, and `http://taskboard31-web.taskboard31-dev.localhost/` lists it.
