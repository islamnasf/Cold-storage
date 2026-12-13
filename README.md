# Cold Storage Management API

REST API for running a cold-storage warehouse: fridges, the chambers (ambers) inside them, price lists, clients with their rental terms, and expenses. Laravel 10 with JWT authentication.

## Features

- JWT authentication: register, login, update profile, profile, logout (`tymon/jwt-auth`).
- Users: own profile, list of active users, activate/deactivate a user, search.
- Fridges: create, list, show, update, delete.
- Ambers (chambers): nested under a fridge, full CRUD.
- Price lists: full CRUD.
- Clients: created against a fridge + amber + price + term; update, show, delete, search; renew a client's term or move them to a new price and term; filter persons vs dealers; list the clients of a term.
- Expenses: full CRUD.
- Form requests for validation and API resources for the JSON responses.

## Tech stack

- PHP 8.1+, Laravel 10
- MySQL (see `.env.example`)
- JWT authentication with `tymon/jwt-auth` (Sanctum is installed as well)

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env
php artisan migrate
php artisan serve
```

Authenticate with `POST /api/auth/login`, then send the returned token on every request:

```
Authorization: Bearer <token>
```

## Main endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | Create an account / get a token |
| GET | `/api/auth/profile` | Current user |
| GET/POST/PUT/DELETE | `/api/fridge` | Fridges CRUD |
| GET/POST/PUT/DELETE | `/api/amber/{fridge}` | Ambers inside a fridge |
| GET/POST/PUT/DELETE | `/api/price` | Price lists |
| GET/POST/PUT/DELETE | `/api/client` | Clients, including term renewal |
| GET/POST/PUT/DELETE | `/api/expense` | Expenses |
| GET | `/api/users` | Active users |
