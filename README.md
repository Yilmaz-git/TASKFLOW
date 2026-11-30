# TASKFLOW

A task management REST API developed with Node.js and Express.js.

## Technologies
- Node.js
- Express.js
- JavaScript
- JSON (file-based data storage)
- Postman (testing)

## Project Structure
```
TASKFLOW/
├── documentation/      # Project introduction document
├── screenshots/        # Postman test screenshots
├── src/
│   ├── controllers/    # Request handling logic
│   ├── data/           # tasks.json
│   ├── middleware/     # logger, validateTask
│   ├── routes/         # taskRoutes, reportRoutes
│   └── server.js
├── package.json
└── README.md
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Yilmaz-git/TASKFLOW.git
cd TASKFLOW
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm run dev     # development (nodemon)
npm start       # normal start
```

The server runs at `http://localhost:3000`.

## API Endpoints

### Tasks
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | List all tasks |
| GET | `/api/tasks/:id` | Get a task by ID |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

### Reports
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reports/completed` | Completed task count |
| GET | `/api/reports/pending` | Pending task count |
| GET | `/api/reports/summary` | General task summary |

## Query Parameters (GET /api/tasks)

| Parameter | Example | Description |
|---|---|---|
| `status` | `?status=pending` | Filter by status (`pending`, `in-progress`, `completed`) |
| `priority` | `?priority=high` | Filter by priority (`low`, `medium`, `high`) |
| `search` | `?search=dashboard` | Search in title and description |
| `sortBy`, `order` | `?sortBy=priority&order=desc` | Sort by `title`, `priority` or `createdAt` |
| `page`, `limit` | `?page=1&limit=10` | Pagination (limit: 1–100) |

Parameters can be combined:
`/api/tasks?status=pending&sortBy=priority&order=desc&page=1&limit=5`

## Example Request Body (POST / PUT)
```json
{
  "title": "Prepare API Documentation",
  "description": "Write documentation for TASKFLOW API",
  "assignee": "Zeynep",
  "priority": "high",
  "status": "pending"
}
```
`title`, `description`, `assignee` and `priority` are required when creating a task. `status` defaults to `pending`.

## Middleware
- **Logger:** logs the method, endpoint and timestamp of every request to the console.
- **Validation:** checks task fields and returns `400 Bad Request` with error messages for invalid data.

## Test Screenshots (Postman)

| Test | Screenshot |
|---|---|
| Create task | ![](screenshots/01-create-task.png) |
| Get all tasks | ![](screenshots/02-get-all-tasks.png) |
| Get task by ID | ![](screenshots/03-get-task-by-id.png) |
| Update task | ![](screenshots/04-update-task.png) |
| Delete task | ![](screenshots/05-delete-task.png) |
| Verify deletion | ![](screenshots/06-verify-task-deletion.png) |

### Additional Tests
| Test | Screenshot |
|---|---|
| Filter and sort | ![](screenshots/07-filter-sort.png) |
| Validation error (400) | ![](screenshots/08-validation-error.png) |
| Report summary | ![](screenshots/09-report-summary.png) |

## Documentation
The project introduction document is in [`documentation/TASKFLOW.docx`](documentation/TASKFLOW.docx).