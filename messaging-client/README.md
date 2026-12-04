# Messaging App — frontend

React client for the [Messaging App](https://github.com/PawelBelczyk/messaging-app), a full-stack messaging project backed by a Ruby on Rails JSON API.

The client provides the account and application interface, while authentication, user data, conversations and messages are handled by the backend.

## Features

- Login and account registration;
- Protected routes for authenticated views;
- Conversation and user interfaces;
- Message list and message composition;
- Profile view;
- Centralized API request helper with bearer-token support.

## Tech stack

- React 19;
- React Router 7;
- JavaScript (ES modules);
- Vite 8;
- Fetch API;
- Oxlint.

## Local development

### Requirements

- Node.js compatible with the Vite version in `package.json`;
- A running instance of the Rails API.

Install dependencies:

```bash
npm install
```

Create `.env.local` in this directory:

```env
VITE_API_URL=http://localhost:3000
```

The value is the base URL of the Rails backend. Do not add a trailing slash unless the API helper is updated to normalize it.

Start the development server:

```bash
npm run dev
```

## Available scripts

```bash
npm run dev      # Start Vite development server
npm run build    # Create production build
npm run preview  # Preview the production build locally
npm run lint     # Run Oxlint
```

## Project structure

```text
src/
├── api/
│   ├── api.js
│   ├── auth.js
│   ├── conversations.js
│   ├── messages.js
│   └── users.js
├── components/
│   ├── ConversationList.jsx
│   ├── MessageInput.jsx
│   ├── MessageList.jsx
│   ├── Navbar.jsx
│   ├── ProtectedRoute.jsx
│   └── UserList.jsx
├── pages/
│   ├── Chat.jsx
│   ├── Home.jsx
│   ├── Login.jsx
│   ├── Profile.jsx
│   └── Register.jsx
└── App.jsx
```

## Project status

Portfolio project. The frontend requires the companion Rails API for authentication and messaging functionality.

## Author

Paweł Belczyk — [GitHub](https://github.com/PawelBelczyk).