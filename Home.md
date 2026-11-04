Anole is a Zig server library: REST, WebSockets, gRPC, HTTP/3 and WebTransport
from one core, with TLS, auth, database connectors and observability built in.

Start with [Getting Started](Getting-Started), then read the guide for what you are building.

| Guide | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Install Zig, add Anole, write and run a first app. |
| [Routing](Routing) | Routes, parameters, middleware, requests and responses, errors. |
| [Validation](Validation) | Field rules, req.bind and 422 problem+json answers, typed handler inputs. |
| [Server](Server) | Listeners, TLS, HTTP/2 and HTTP/3, limits, timeouts, drain and restarts. |
| [Config](Config) | Typed settings, .env files, environment and deployment modes, trusted proxies. |
| [WebSocket](WebSocket) | WebSocket over HTTP/1.1, HTTP/2 and HTTP/3; the loop and callback APIs. |
| [WebTransport](WebTransport) | WebTransport sessions, streams and datagrams over HTTP/3. |
| [gRPC](gRPC) | gRPC services, gRPC-Web, Connect and JSON transcoding. |
| [Clients](Clients) | Outbound HTTP/1.1, HTTP/2, HTTP/3 and gRPC from a handler. |
| [Database](Database) | PostgreSQL, SQLite, MongoDB and Redis, and the opt-in caches. |
| [Messaging](Messaging) | Message brokers: NATS (publish, request/reply, handlers, JetStream) and Kafka. |
| [Storage](Storage) | Object storage: the S3 client for AWS S3, R2, MinIO, B2 and Supabase Storage. |
| [Email](Email) | Sending mail over SMTP: STARTTLS or TLS, HTML, attachments, a pool per core. |
| [Realtime](Realtime) | Server-sent events with topics and replay, and anole.watch for database changes. |
| [Jobs](Jobs) | Background jobs: queues, retries and backoff, delays, workers, durable stores. |
| [Cron](Cron) | Cron schedules on the job queue: one job per tick across instances, time zones. |
| [Webhooks](Webhooks) | Webhooks out (signed, retried) and in (verification presets for Stripe, GitHub, Slack). |
| [Net](Net) | Raw TCP and UDP servers on Anole's runtime and listeners, with TLS and the PROXY protocol. |
| [Resilience](Resilience) | Retries, retry throttling and circuit breakers for clients, databases and brokers. |
| [Auth](Auth) | JWT, OIDC sign-in, sessions, CSRF, API keys, roles and rate limits. |
| [Observability](Observability) | Access logs, Prometheus metrics, OpenTelemetry tracing, health checks. |
| [Logging](Logging) | JSON Lines and text logs, request logs, redaction. |
| [Console](Console) | The live console: anole console, c + Enter in development, commands, the control socket. |
| [Testing](Testing) | anole.testing: an in-memory client for routes and middleware. |
| [OpenAPI](OpenAPI) | OpenAPI 3.1 documents from typed routes, validator rules and gRPC services; /docs and zig build openapi. |
| [Templates](Templates) | The anole command line: anole new and anole init, the project templates. |
| [Lambda](Lambda) | The same app as an AWS Lambda function: deployment = .lambda and zig build lambda. |
| [From Fiber](From-Fiber) | Fiber's API next to Anole's. |
| [Migrating](Migrating) | What changes between releases and how to update an app. |
| [C ABI](C-ABI) | The C ABI that Node, Python and other languages build on. |

Also in the repository: the [README](https://github.com/xuckless/anole#readme) (features, build flags),
[CHANGELOG.md](https://github.com/xuckless/anole/blob/main/CHANGELOG.md), [SECURITY.md](https://github.com/xuckless/anole/blob/main/SECURITY.md)
and the [examples](https://github.com/xuckless/anole/tree/main/examples).

These pages are copied from [`docs/`](https://github.com/xuckless/anole/tree/main/docs) in the repository (commit [`2e7200e`](https://github.com/xuckless/anole/commit/2e7200e87625e62bb110c5742ce462bca468f396)). To change one, edit the file in `docs/` and open a pull request; edits made here are overwritten.
