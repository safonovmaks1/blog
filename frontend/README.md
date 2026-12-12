# Blog Frontend

This directory contains the React client for the [Blog Platform](../README.md).

## Responsibilities

- React application routes and page layouts.
- Login and registration forms.
- Posts, comments, and user-facing views.
- Redux state and asynchronous actions.
- Client-side session restoration.

## Technology

- React 19
- Create React App
- React Router 7
- Redux 5, React Redux, Redux Thunk
- React Hook Form and Yup
- Styled Components

## Development

Requirements: Node.js and npm.

```bash
npm install
npm start
```

The development proxy forwards API requests to `http://localhost:3001`. Start the backend in a separate terminal; see [backend instructions](../backend/README.md).

Create a production build:

```bash
npm run build
```

The generated `build/` directory is served by the backend in the production-style setup.

See the root README for the complete project overview.
