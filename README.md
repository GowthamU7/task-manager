# Task Manager API

A RESTful task management API built with Node.js and Express. Supports full CRUD operations for tasks and users, with authentication, data validation, and persistent storage via MongoDB.

## Features

- User accounts with secure authentication (JWT)
- Create, read, update, and delete tasks
- Filter tasks by completion status
- Pagination support for task listing
- Input validation and error handling
- Async/await throughout — no callback hell

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Framework | Express |
| Database | MongoDB + Mongoose |
| Authentication | JWT (JSON Web Tokens) |
| Password Hashing | bcrypt |
| Validation | Mongoose schema validation |

## Getting Started

### Prerequisites
- Node.js v14+
- MongoDB (local or Atlas connection string)

### Installation

```bash
# Clone the repository
git clone https://github.com/GowthamU7/task-manager.git
cd task-manager

# Install dependencies
npm install

# Create environment config
# Create a config/dev.env file with:
# PORT=3000
# MONGODB_URL=mongodb://127.0.0.1:27017/task-manager-api
# JWT_SECRET=your_secret_key_here

# Start the server
npm run dev
```

## API Endpoints

### Users

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/users` | Create a new user |
| POST | `/users/login` | Login and receive JWT |
| POST | `/users/logout` | Logout current session |
| GET | `/users/me` | Get current user profile |
| PATCH | `/users/me` | Update user profile |
| DELETE | `/users/me` | Delete user account |

### Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/tasks` | Create a new task |
| GET | `/tasks` | Get all tasks (with filters) |
| GET | `/tasks/:id` | Get task by ID |
| PATCH | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |

### Query Parameters for GET /tasks

```
GET /tasks?completed=true        # Filter by completion status
GET /tasks?limit=10&skip=0       # Pagination
GET /tasks?sortBy=createdAt:desc # Sorting
```

## Project Structure

```
task-manager/
├── src/
│   ├── index.js        # Express server entry point
│   ├── models/         # Mongoose models (User, Task)
│   ├── routers/        # Express route handlers
│   └── middleware/     # Auth middleware
├── play/               # Scratch files for testing ideas
└── package.json
```

## Key Implementation Details

- **Authentication middleware** — JWT verification runs before any protected route, keeping auth logic separate from business logic
- **User-task ownership** — tasks are linked to their creator, so users can only read and modify their own tasks
- **Cascading deletes** — deleting a user automatically removes all their associated tasks via Mongoose middleware
- **Schema validation** — invalid data is rejected at the model layer before it reaches the database

## What I Learned

This project solidified my understanding of REST API design patterns — specifically how to structure routes, separate concerns between models and controllers, and handle auth in a stateless way. The user-task ownership model was a useful exercise in thinking about data relationships and access control before I applied the same patterns in more complex production systems.
