# Task Board | Day 003: Connect Express Routes

**Lyrcon Solutions | Full Stack Internship**  
**Assignment date:** 30 December 2026  
**Project:** React + Vite, Express, Node.js, SQLite

## Overview

Day 003 extends the existing Day 001 and Day 002 Task Board. The goal is to provide predictable API responses for listing tasks, retrieving one task, creating a task, and updating its status. The application uses database-assigned IDs to distinguish tasks even when their titles are identical.

The work was completed on a separate local copy to preserve the previous assignment.

## Technology

- Node.js v24.24.0 (local version reported during Day 002)
- Express
- SQLite via `node:sqlite`
- React with Vite
- Node.js built-in test runner (`node --test`)

## Features

- List all tasks and retrieve a task by ID.
- Create tasks with validated, trimmed titles.
- Update task status using its ID and expected version.
- Reject stale updates with HTTP 409 and return the current saved task.
- Reject blank titles and invalid statuses with HTTP 400.
- Return HTTP 404 for unknown task IDs.
- Preserve the earlier delete, reverse-list, and database-persistence behavior.

## Task record

Example response (illustrative timestamp and ID):

```json
{
  "id": 1,
  "title": "Draft landing page",
  "status": "To do",
  "created_at": "2026-12-30T05:00:00.000Z",
  "version": 1
}
```

The database assigns `id`; the API sets `created_at` and the initial status. A successful PATCH increments `version`.

## API routes

| Method | Route | Expected success | Important failure |
| --- | --- | --- | --- |
| GET | `/tasks` | 200, task list | 500 on server error |
| GET | `/tasks/:id` | 200, one task | 400 invalid ID; 404 missing ID |
| POST | `/tasks` | 201, saved task | 400 blank title |
| PATCH | `/tasks/:id` | 200, updated task | 400 invalid input; 404 missing ID; 409 stale version |
| DELETE | `/tasks/:id` | 204 | 404 missing ID |

### Example create and update

Create:

```http
POST /tasks
Content-Type: application/json

{"title":"Prepare internship report"}
```

Use the returned `id` and `version` to update that exact record:

```http
PATCH /tasks/1
Content-Type: application/json

{"status":"In progress","version":1}
```

The ID above is illustrative. Use the ID returned by your own POST request.

## Installation and running

Requires Node.js **24.16.0 or later**.

From the project's `server` folder:

```powershell
npm install
node start.js
```

API base URL: `http://localhost:3001`  
Task list: `http://localhost:3001/tasks`

From the existing Vite frontend folder, in another terminal:

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite. The existing Vite proxy should forward `/tasks` requests to port 3001.

> **Database path:** `start.js` must point to a writable local SQLite file. Do not include the live database in the submission ZIP.

## Testing

Run from the `server` folder:

```powershell
node --test api.test.js
node --test store.test.js
node duplicate-title-test.js
```

Save evidence:

```powershell
node --test api.test.js > day003-api-results.txt
node --test store.test.js > day003-regression-results.txt
node duplicate-title-test.js > day003-duplicate-title-results.txt
```

### Day 003 API suite: 12 response checks

`api.test.js` covers:

1. GET empty list (200)
2. POST a task (201)
3. POST a second task with the same title (201, distinct ID)
4. GET task list (200)
5. GET task detail (200)
6. POST spaces-only title (400)
7. POST tab/newline-only title (400)
8. PATCH valid status (200)
9. PATCH invalid status (400)
10. PATCH stale version (409)
11. GET missing ID (404)
12. PATCH missing ID (404)

The test also compares final stored task statuses for two identical titles. These 12 checks run inside one `node:test` test block, so the runner may report **1 test passed** rather than 12 separate tests.

**Reported result:** All tests passed, as confirmed during the internship work. Attach terminal output as the actual evidence; do not replace it with expected results.

### Failure and recovery

On a separate test database, updating by `title` changes both rows when titles match. The corrected query uses the task's stable ID and expected version:

```sql
UPDATE tasks
SET status = ?, version = version + 1
WHERE id = ? AND version = ?;
```

This targets only the intended record and rejects stale edits.

### Day 002 regression

`store.test.js` checks persistence after reopening a file, rollback on a failed transaction, duplicate ID rejection, stale-version protection, duplicate-title isolation, and one In progress task after restart.

**Reported result:** Previous tests continued to pass. Keep the saved test output with the submission.

## Evidence and submission

Include the changed project files and evidence such as:

- `server.js`, `store.js`, `start.js`, `api.test.js`, `store.test.js`, `duplicate-title-test.js`
- React source files (`App.jsx` and related files)
- Package manifests and this README
- `day003-api-results.txt`, `day003-regression-results.txt`, `day003-duplicate-title-results.txt`
- Screenshots showing the task board and API results, if available
- Completed assessment: `Full-Stack-D003-YourName.pdf`

**Exclude:** `node_modules/`, `.env`, `tasks.db`, other temporary databases, `*-wal`, and `*-shm` files.

## Learning outcomes

- Designed predictable request/response contracts in Express.
- Distinguished invalid input (400) from missing records (404).
- Traced database-generated task IDs across create, detail, list, and update operations.
- Used version-based concurrency control to prevent lost updates.
- Verified that earlier database behavior still works after adding new routes.

---

**Intern:** [Viraj Vasava]  

