# LCDP Restaurant & Cafe API

REST API for cafe and restaurant management (`github.com/Maestrominds/lcdp-restaurant`) engineered with **Go**, **Fiber v2**, and **PostgreSQL (`pgx/v5`)**.

## Tech Stack

- Go 1.26
- GoFiber v2
- PostgreSQL & `pgx/v5`
- SQL Migrations (`db/`)

## Project Structure

- `main.go` — Fiber server bootstrap
- `internal/` — Handlers, services, and repository layer
- `db/` & `docs/` — Database schemas and API documentation

## Getting Started

```bash
git clone https://github.com/krishna-tech1/lcdp-restaurant-api.git
cd lcdp-restaurant-api && cp .env.example .env
go mod download && go run .
```

## License

Licensed under the [MIT License](./LICENSE).
