# Blog API

This directory contains the Express and MongoDB backend for the [Blog Platform](../README.md).

## Responsibilities

- Authentication and user registration.
- Post and comment API routes.
- MongoDB models and data access.
- Role-aware authorization middleware.
- JWT-based session handling.

## Development

Requirements: Node.js, npm, and MongoDB.

Create a `.env` file in this directory:

```env
DB_CONNECTION_STRING=mongodb://127.0.0.1:27017/blog
```

Install and start:

```bash
npm install
npm run dev
```

The API listens on port `3001`. Keep real database credentials and JWT secrets out of version control.

See the root README for the complete frontend/backend setup and project overview.
