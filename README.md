# 📝 Todo App

A simple full-stack Todo application.

## Stack
- **Backend:** Node.js + Express (in-memory storage)
- **Frontend:** Vanilla HTML/CSS/JS

## Setup

### Backend
```bash
cd backend
npm install
npm start
```
Server runs on: http://localhost:3001

### Frontend
Open `frontend/index.html` in your browser.
(Or use Live Server in VS Code)

## API Endpoints
| Method | URL | Description |
|--------|-----|-------------|
| GET | /todos | Get all todos |
| POST | /todos | Create todo `{text}` |
| PATCH | /todos/:id | Toggle done |
| DELETE | /todos/:id | Delete todo |
