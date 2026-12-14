# Bank Service (Go)

> Historical learning/reference project (2022–2023), archived as read-only.

Backend banking service built in Go featuring:
- **API layer:** gRPC server, gRPC-Gateway HTTP proxy, Gin REST endpoints, and Swagger UI
- **Data layer:** PostgreSQL with `sqlc` type-safe queries, ACID transfers, and SQL migrations
- **Auth:** JWT and Paseto access/refresh token sessions
- **Tooling:** Docker multi-stage build, Docker Compose, Makefile automation, and GitHub Actions CI

## Database Schema

Designed with [dbdiagram.io](https://dbdiagram.io/) ([schema docs](https://dbdocs.io/AdamDomagalsky/Bank)):

![Database schema](bank/db/bank.png)

## Login and Session Handling

```mermaid
sequenceDiagram
alt 1. Login user
    Consumer->+API: POST /user/login {username, password}
    API->>-Consumer: 200 OK {access_token(10min), refresh_token(1day)}
end

alt 2. Refresh token
    Consumer->>+API: POST /tokens/renew_access {refresh_token}
    API->>-Consumer: 200 OK {access_token}
end
```
