# Week 3 - CRUD Todo API

By Albert Adu
Forked from skenpo2/week3-crud-todo-api

## How to run
1. `npm install`
2. `node app.js`
3. Server runs on http://localhost:3002

## Routes
- `GET /todos` - Get all todos
- `GET /todos/:id` - Get single todo, 404 if not found
- `GET /todos/active` - Bonus: filter !completed
- `GET /todos/completed` - Filter completed
- `POST /todos` - Create todo. Validation: `task` is required, returns 400 if missing
- `PATCH /todos/:id` - Update todo
- `DELETE /todos/:id` - Delete todo, returns 204
