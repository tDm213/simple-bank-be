# 🏦 Simple Bank - Backend

A simple banking API built with **Node.js and Express**, designed to work **only with the [simple-bank-fe](https://github.com/tDm213/simple-bank-fe) frontend**.  

Provides endpoints for authentication, user management, transactions, and pending requests.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)

---

## Features

- ✅ User authentication with JWT  
- ✅ Signup and login  
- ✅ View user info and balance  
- ✅ Send money to other users  
- ✅ Request money from other users  
- ✅ Approve or reject pending requests  
- ✅ Transaction history  
- ✅ Works seamlessly with the [simple-bank-fe](https://github.com/tDm213/simple-bank-fe) frontend  

> ⚠️ **Important:** This backend is built specifically for **simple-bank-fe** and may not work with other frontends without modifications.

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/tDm213/simple-bank-be.git
cd simple-bank-be
```
Install dependencies:

```bash
npm install
```

Create a .env file based on .env.example:
```
PORT=3001
JWT_SECRET=your_jwt_secret
DATABASE_URL=your_database_url
```

Start the server:

```bash
npm run dev
```

The API will run at http://localhost:3001/api.

Usage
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