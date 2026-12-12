# Blog Platform

**A full-stack blog application with user accounts, posts, comments, and role-aware pages.**

The repository is split into a React frontend and an Express/MongoDB backend.

## Features

- User registration and login.
- Role-aware pages and user management.
- Create, edit, view, and delete posts.
- Comments associated with posts and authors.
- Post search and pagination.
- Client-side routing, Redux state management, and form validation.

## Technology

| Area | Stack |
|---|---|
| Frontend | React 19, Create React App, React Router 7 |
| State | Redux 5, React Redux, Redux Thunk |
| Forms | React Hook Form, Yup |
| UI | Styled Components |
| Backend | Node.js, Express 5, MongoDB, Mongoose |
| Authentication | JWT, bcrypt, cookie-parser |

## Requirements

- Node.js and npm
- MongoDB

## Local development

### 1. Configure the backend

Create `backend/.env`:

```env
DB_CONNECTION_STRING=mongodb://127.0.0.1:27017/blog
```

Use your own database connection string and keep credentials out of Git.

### 2. Start the backend

```bash
cd backend
npm install
npm run dev
```

The API server listens on port `3001`.

### 3. Start the frontend

In a separate terminal:

```bash
cd frontend
npm install
npm start
```

The frontend development server uses the proxy configured for `http://localhost:3001`.

### Production build

```bash
cd frontend
npm run build
```

The backend is configured to serve the frontend build from `frontend/build`. Start it from the `backend` directory after building the client.

## Project status

An educational full-stack application. The repository includes a checked-in frontend build; regenerate it from the frontend source when making changes. Review authentication, authorization, session handling, and deployment configuration before production use.

## Русская версия

<details>
<summary>Описание на русском</summary>

**Blog Platform** — full-stack приложение блога с регистрацией пользователей, ролями, публикациями и комментариями.

### Возможности

- Регистрация и вход.
- Страницы с учётом ролей пользователей.
- Создание, редактирование, просмотр и удаление публикаций.
- Комментарии к публикациям.
- Поиск и пагинация.
- React Router, Redux и валидация форм.

### Запуск

Требуются Node.js, npm и MongoDB.

Создайте `backend/.env`:

```env
DB_CONNECTION_STRING=mongodb://127.0.0.1:27017/blog
```

Запустите backend:

```bash
cd backend
npm install
npm run dev
```

В отдельном терминале запустите frontend:

```bash
cd frontend
npm install
npm start
```

Сборка frontend:

```bash
npm run build
```

Проект носит учебный характер. Перед production-использованием требуется отдельная проверка безопасности авторизации, ролей и сессий.

</details>

## Author

Maksim Safonov
