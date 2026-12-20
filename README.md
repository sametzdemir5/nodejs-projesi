# TaskFlow · Task management API

**Node.js** · **Express 4** · **REST** · **JSON file storage**

TaskFlow tracks who owns a task, its priority and its current status. The API exposes five endpoints and saves tasks to a local JSON file, so you can try the full workflow without setting up a database.

[Turkish API guide](./TaskFlow/README.md) · [Routes](./TaskFlow/routes/tasks.js) · [Controller](./TaskFlow/controllers/taskController.js)

## Start the server

Install Node.js and npm. The application lives in the **TaskFlow** subdirectory.

```bash
git clone https://github.com/sametzdemir5/nodejs-projesi.git
cd nodejs-projesi/TaskFlow
npm install
npm start
```

Open [localhost:3000/api/tasks](http://localhost:3000/api/tasks) to read the current list. For writes, use Postman with the body set to **raw → JSON**.

## Create your first task

Send `POST /api/tasks` with this body.

```json
{
  "title": "Review the product page",
  "assignee": "Samet",
  "priority": "yüksek"
}
```

A successful request returns **201 Created** with the saved task. Copy the generated `id` and use it in place of `:id` below. If you omit `status`, the controller sets it to `beklemede` (pending).

| Method | Path | Result |
| --- | --- | --- |
| `POST` | `/api/tasks` | Create a task and return it with its ID and creation time |
| `GET` | `/api/tasks` | List all tasks |
| `GET` | `/api/tasks/:id` | Read one task |
| `PUT` | `/api/tasks/:id` | Merge the supplied fields into the saved task |
| `DELETE` | `/api/tasks/:id` | Remove one task and return a confirmation |

The three ID-based operations return `404` when no matching task exists.

## Implementation notes

[server.js](./TaskFlow/server.js) parses JSON, runs the request logger and mounts the task router. The controller reads and writes [tasks.json](./TaskFlow/data/tasks.json) synchronously. This course project is designed for local practice with sample data. It has no authentication or concurrent write protection.
