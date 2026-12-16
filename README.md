# Health Checker — Distributed Service Monitoring

Health Checker monitors HTTP endpoints at scale. Services register with their own check interval; a scheduler claims due checks, workers execute them through a Redis Streams queue, results are appended to PostgreSQL, and status changes are pushed live to connected clients over WebSocket.

## At a glance

| | |
|---|---|
| **Endpoints** | 6 HTTP/WebSocket routes under `/api/v1` plus Swagger UI |
| **Database** | PostgreSQL — 3 tables: `users`, `services`, `health_checks` |
| **Queue** | Redis Streams with a consumer group; scheduler ticks every 1s and workers share the stream |
| **Check timeout** | 5s per probe; 2xx responses are recorded as `UP`, everything else as `DOWN` |
| **Recorded history** | Status and latency (ms) for every check |
| **Tests** | 92 Go test functions across 20 test files, including scheduler → stream → worker integration tests |
| **Load harness** | Built-in Go tool that registers services and a mock target; defaults to 1,000 services / 20 workers and accepts arbitrary counts |

## Features

- **Service registration** — register any HTTP URL with a custom check interval in seconds.
- **Distributed scheduling** — the scheduler atomically claims due services in PostgreSQL and advances `next_run_at`, then enqueues check jobs onto a Redis Stream.
- **Worker pool** — workers consume from the shared consumer group, call the target with a 5-second timeout, record the result, and acknowledge the message.
- **Status history** — every probe stores status, latency, and timestamp in an append-only `health_checks` table with paginated API access.
- **Real-time WebSocket updates** — clients connect to `/api/v1/services/ws` and receive a broadcast whenever a service flips between `UP` and `DOWN`.
- **JWT authentication** — register and log in to receive a JWT; service and history routes are protected.
- **Swagger documentation** — interactive OpenAPI docs at `/swagger/index.html`.
- **Containerized stack** — Docker Compose brings up the API, PostgreSQL, and Redis together.

## API overview

Base path: `/api/v1`.

| Method | Route | Description |
|---|---|---|
| `POST` | `/auth/register` | Create a user account |
| `POST` | `/auth/login` | Obtain a JWT |
| `POST` | `/services` | Register a service (`name`, `url`, `check_interval`) |
| `GET` | `/services` | List registered services |
| `GET` | `/services/:serviceId/health-checks` | Paginated check history and latency |
| `GET` | `/services/ws` | WebSocket stream of status-change events |
| `GET` | `/swagger/*any` | Swagger UI |

WebSocket status-change payload:

```json
{
  "ServiceID": 1,
  "OldStatus": "UP",
  "NewStatus": "DOWN",
  "Timestamp": "2025-12-31T14:30:00Z"
}
```

## Load testing

A Go load-test tool lives in `loadtest/`:

```bash
go run loadtest/main.go -services 1000 -concurrency 20
```

It starts a mock target server, registers the requested number of services concurrently, reports elapsed time, throughput, and success/failure counts, then stays alive for 30 seconds so the workers can process checks.

| Flag | Default | Purpose |
|---|---|---|
| `-services` | 1000 | Number of services to register |
| `-concurrency` | 20 | Concurrent registration workers |
| `-api` | `http://localhost:8080/api/v1` | API base URL |
| `-mock-port` | 9090 | Port for the mock target server |
| `-duration` | 30 | Seconds to wait and observe health checks |

Example for a larger run: `go run loadtest/main.go -services 5000 -concurrency 50`.

## Stack

| Layer | Technology |
|---|---|
| Language | Go 1.24 |
| HTTP | Gin |
| Database | PostgreSQL with pgx/v5 and SQL migrations |
| Queue / stream | Redis Streams (`go-redis`) |
| Auth | JWT |
| Real-time | WebSocket (`golang.org/x/net/websocket`) |
| Observability | Zap structured logging, request logging middleware |
| Docs | Swagger / OpenAPI |

## Quick start

```bash
git clone https://github.com/PandaX185/health-checker.git
cd health-checker
docker compose up -d
```

The API listens on `:8080`; Swagger UI is at `http://localhost:8080/swagger/index.html`.

Running locally instead of Docker:

```bash
# Start PostgreSQL and Redis, set DATABASE_URL and REDIS_URL, then:
go run cmd/main.go
```

Required environment variables:

```env
PORT=:8080
DATABASE_URL=postgres://user:password@localhost:5432/health_checker?sslmode=disable
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_secret_key
```

## How it works

```
Scheduler (1s tick)
    │ claims due services, advances next_run_at
    ▼
Redis Stream "health_checks"
    │ consumer group "health_checkers"
    ▼
Workers ──► HTTP probe (5s timeout) ──► PostgreSQL health_checks
    │
    └─ status changed? ──► Event bus ──► WebSocket hub ──► connected clients
```

## Testing

```bash
go test ./...                      # unit tests
go test -tags=integration ./...    # integration tests (PostgreSQL + Redis running)
```

The 92 tests cover auth, middleware, handlers, repository, scheduler, worker, WebSocket hub, event bus, and an end-to-end scheduler → stream → worker flow.

## License

No license file is included in this repository.
