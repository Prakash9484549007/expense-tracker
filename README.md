# Expense Tracker API

FastAPI-based expense tracker with user authentication, JWT access tokens, and per-user expense ownership.

## Features
- User registration with hashed passwords.
- JWT-based login flow.
- Expense CRUD scoped to the authenticated user.
- Summary endpoint with category breakdowns.

## Setup
```bash
pip install -r requirements.txt
```

Create a `.env` or export a secret key before running:
```bash
export SECRET_KEY="change-this-to-a-strong-random-value"
```

Run the API:
```bash
uvicorn main:app --reload
```

## Auth Flow (JWT)
1. Create a user: `POST /users/create`
2. Get a token: `POST /auth/token`
   - Use `username=<email>` and `password=<password>` with form encoding.
3. Authorize with `Authorization: Bearer <token>` for all expense routes.

## Example Requests
Create a user:
```bash
curl -X POST http://localhost:8000/users/create \
  -H "Content-Type: application/json" \
  -d '{"username":"demo","email":"demo@example.com","password":"supersecret"}'
```

Login:
```bash
curl -X POST http://localhost:8000/auth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=demo@example.com&password=supersecret"
```

Create an expense:
```bash
curl -X POST http://localhost:8000/expenses/add \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"category":"Food","amount":12.50,"description":"Lunch"}'
```
