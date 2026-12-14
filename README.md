# Forum API

This project is a RESTful forum backend built with Node.js, Hapi, and PostgreSQL. Users can register and authenticate, create discussion threads, read threads with their comments, add comments, and soft-delete their own comments.

## Features

- Register users with unique usernames and bcrypt-hashed passwords.
- Log in and issue JWT access and refresh tokens.
- Refresh access tokens and revoke refresh tokens on logout.
- Create threads for authenticated users.
- Read a thread with its comments.
- Add comments to a thread for authenticated users.
- Soft-delete comments written by the authenticated user. Deleted comments remain in the thread response with the content `**komentar telah dihapus**`.
- Translate application errors into consistent JSON responses.

## API Endpoints

### Health check

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns a simple server response |

### Users and authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/users` | Register a user |
| `POST` | `/authentications` | Log in and receive access and refresh tokens |
| `PUT` | `/authentications` | Exchange a refresh token for a new access token |
| `DELETE` | `/authentications` | Revoke a refresh token |

Register with:

```json
{
  "username": "sample_user",
  "password": "your-password",
  "fullname": "Sample User"
}
```

Usernames may contain letters, numbers, and underscores, and are limited to 50 characters. Login accepts a `username` and `password`. Refresh and logout requests accept a `refreshToken`.

### Threads

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/threads` | Create a thread (JWT required) |
| `GET` | `/threads/{threadId}` | Get a thread and its comments |

Create a thread with:

```json
{
  "title": "A discussion",
  "body": "What would you like to discuss?"
}
```

The API derives the thread owner from the access token. A thread response includes its title, body, date, username, and comments.

### Comments

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/threads/{threadId}/comments` | Add a comment (JWT required) |
| `DELETE` | `/threads/{threadId}/comments/{commentId}` | Soft-delete your own comment (JWT required) |

Add a comment with:

```json
{
  "content": "My contribution to the discussion"
}
```

The API derives the comment author from the access token. A user can only delete their own comments. Deletion marks the comment as deleted rather than removing its record.

### Authentication header

Use the `accessToken` returned by `POST /authentications` for protected thread and comment routes:

```text
Authorization: Bearer <accessToken>
```

Refresh tokens are stored in the `authentications` table. Logging out removes the submitted refresh token so it cannot be refreshed again.

## Project Structure

- `src/Interfaces/http/api` defines Hapi routes and handlers for users, authentications, threads, and comments.
- `src/Applications/use_case` implements the application flows for registration, authentication, threads, and comments.
- `src/Domains` contains entities and repository contracts.
- `src/Infrastructures/repository` implements PostgreSQL repositories.
- `src/Infrastructures/security` implements bcrypt password hashing and JWT operations.
- `src/Infrastructures/container.js` wires dependencies and use cases.
- `src/Infrastructures/http/createServer.js` configures Hapi, JWT authentication, and error handling.
- `migrations` creates the users, authentication tokens, threads, and comments tables.
- `src/**/_test` and `tests` contain unit, repository, and HTTP tests.

## Requirements

- Node.js and npm
- PostgreSQL

## Setup

Install dependencies:

```bash
npm install
```

Create a `.env` file in the project root:

```env
HOST=localhost
PORT=5000

PGHOST=localhost
PGPORT=5432
PGUSER=postgres
PGPASSWORD=your-password
PGDATABASE=forum_api

ACCESS_TOKEN_KEY=your-access-token-secret
REFRESH_TOKEN_KEY=your-refresh-token-secret
ACCESS_TOKEN_AGE=1800
```

Apply database migrations:

```bash
npm run migrate up
```

Start the development server:

```bash
npm run start:dev
```

Or start it directly:

```bash
npm start
```

The server listens on `localhost` outside production and `0.0.0.0` in production, using the configured `PORT`.

## Scripts

```bash
npm start             # Start the API server
npm run start:dev     # Start with Nodemon
npm test              # Run Jest tests
npm run test:watch    # Run Jest in watch mode with coverage
npm run migrate up    # Apply database migrations
npm run migrate down  # Roll back the latest migration
```

## Main Dependencies

- **Hapi**: HTTP server and routing
- **PostgreSQL (`pg`)**: persistent users, threads, comments, and refresh tokens
- **bcrypt**: password hashing and comparison
- **@hapi/jwt**: access and refresh token generation and validation
- **instances-container**: dependency injection
- **node-pg-migrate**: database schema migrations
- **Jest**: automated tests
