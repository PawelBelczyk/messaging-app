# Messaging App

A full-stack messaging application built as a portfolio project. It provides account registration and login, user profiles, conversations and message exchange through a JSON API and a separate React client.

The repository contains the **Ruby on Rails backend** and the frontend in the `messaging-client/` directory.

## Features

- User registration and login;
- Token-based authentication using JWT;
- User directory and profile endpoints;
- Conversation creation and membership;
- Fetching and sending messages within conversations;
- Protected application views in the React client.

## Tech stack

**Backend**
- Ruby 3.3.5;
- Ruby on Rails 8.1;
- PostgreSQL;
- BCrypt password hashing;
- JWT authentication;
- Minitest, Brakeman, Bundler Audit and RuboCop.

**Frontend**
- React 19;
- React Router 7;
- Vite 8;
- JavaScript;
- Fetch API.

## Repository structure

```text
messaging-app/
├── app/                    # Rails application
├── config/                 # Rails configuration and routes
├── db/                     # Migrations and database schema
├── test/                   # Rails tests
└── messaging-client/
    ├── src/
    │   ├── api/             # API request helpers
    │   ├── components/      # Shared UI components
    │   └── pages/           # Login, registration, chat and profile
    └── package.json
```

## Local development

### Requirements

- Ruby 3.3.5 and Bundler;
- PostgreSQL;
- Node.js compatible with the Vite version in `messaging-client/package.json`.

### 1. Start the backend

From the repository root:

```bash
bundle install
bin/rails db:prepare
bin/rails server
```

The API is configured to run locally at `http://localhost:3000`.

### 2. Start the frontend

In a second terminal:

```bash
cd messaging-client
npm install
```

Create `messaging-client/.env.local`:

```env
VITE_API_URL=http://localhost:3000
```

Then run:

```bash
npm run dev
```

Vite prints the local frontend URL in the terminal.

## Main API routes

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/register` | Create an account |
| POST | `/login` | Authenticate and receive a token |
| GET | `/users` | List users |
| GET | `/users/me` | Retrieve the current user |
| GET | `/users/:id` | Retrieve a user profile |
| PATCH | `/users/me` | Update the current profile |
| GET | `/conversations` | List conversations |
| POST | `/conversations` | Create a conversation |
| GET | `/conversations/:id/messages` | Retrieve conversation messages |
| POST | `/conversations/:id/messages` | Send a message |

Authenticated requests use the `Authorization: Bearer <token>` header.

## Tests and quality checks

From the repository root:

```bash
bin/rails test
bin/brakeman --no-pager
bin/bundler-audit
bin/rubocop
```

Frontend checks:

```bash
cd messaging-client
npm run build
npm run lint
```

The backend GitHub Actions workflow runs Rails tests, static security checks and RuboCop.

## Security and project status

This is a learning and portfolio application, not a production-ready messaging service. The implementation has not been independently security-audited. Production use would require, among other things, a hardened CORS policy, review of authentication and session handling, rate limiting, operational monitoring and a documented data-retention policy.

## Author

Paweł Belczyk — [GitHub](https://github.com/PawelBelczyk).