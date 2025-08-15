# Simple Bank Backend (simple-bank-be) 🏦

This is the backend for the Simple Bank app. It works **only** with the [simple-bank-fe frontend](https://github.com/tDm213/simple-bank-fe).

## Prerequisites

- Node.js >= 16
- npm

## Setup

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd simple-bank-be
   ```
2. Install dependencies:
```bash
npm install
```
3. Create a .env file based on .env.example and configure your database.

Generate Prisma client before first run:

```bash
npx prisma generate
```

Run migrations (if needed):

```bash
npx prisma migrate dev
```

Start the server:

```bash
npm run dev
```

The API will run at http://localhost:3001/api.

# Usage
Make sure the simple-bank-fe frontend is running.

Access the API endpoints via the frontend interface.

Authentication is handled via JWT tokens stored in the frontend.

**Base URL:** `http://localhost:3001/api`

| Endpoint                        | Method | Description                       |
|---------------------------------|--------|-----------------------------------|
| `/auth/signup`                   | POST   | Signup new user                   |
| `/auth/login`                    | POST   | Login user                        |
| `/user/me`                       | GET    | Get current user info             |
| `/transactions/send`             | POST   | Send money to another user        |
| `/transactions/request`          | POST   | Request money from another user   |
| `/transactions/request/approve`  | POST   | Approve a pending request         |
| `/transactions/request/reject`   | POST   | Reject a pending request          |
| `/transactions/history`          | GET    | Get transaction history           |

✍️ Author Made by @tDm213