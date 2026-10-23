Anole is a Zig server library: REST, WebSockets, gRPC, HTTP/3 and WebTransport
from one core, with TLS, auth, database connectors and observability built in.

Start with [Getting Started](Getting-Started), then read the guide for what you are building.

| Guide | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Install Zig, add Anole, write and run a first app. |
| [Routing](Routing) | Routes, parameters, middleware, requests and responses, errors. |
| [Server](Server) | Listeners, TLS, HTTP/2 and HTTP/3, limits, timeouts, drain and restarts. |
| [WebSocket](WebSocket) | WebSocket over HTTP/1.1, HTTP/2 and HTTP/3; the loop and callback APIs. |
| [WebTransport](WebTransport) | WebTransport sessions, streams and datagrams over HTTP/3. |
| [gRPC](gRPC) | gRPC services, gRPC-Web, Connect and JSON transcoding. |
| [Clients](Clients) | Outbound HTTP/1.1, HTTP/2, HTTP/3 and gRPC from a handler. |
| [Database](Database) | PostgreSQL, SQLite, MongoDB and Redis, and the opt-in caches. |
| [Auth](Auth) | JWT, OIDC sign-in, sessions, CSRF, API keys, roles and rate limits. |
| [Observability](Observability) | Access logs, Prometheus metrics, OpenTelemetry tracing, health checks. |
| [From Fiber](From-Fiber) | Fiber's API next to Anole's. |
| [Migrating](Migrating) | What changes between releases and how to update an app. |
| [C ABI](C-ABI) | The C ABI that Node, Python and other languages build on. |

Also in the repository: the [README](https://github.com/xuckless/anole#readme) (features, build flags),
[CHANGELOG.md](https://github.com/xuckless/anole/blob/main/CHANGELOG.md), [SECURITY.md](https://github.com/xuckless/anole/blob/main/SECURITY.md)
and the [examples](https://github.com/xuckless/anole/tree/main/examples).

These pages are copied from [`docs/`](https://github.com/xuckless/anole/tree/main/docs) in the repository (commit [`f8e8fc1`](https://github.com/xuckless/anole/commit/f8e8fc1ca175db7bdd76b5c247480cf4a8907326)). To change one, edit the file in `docs/` and open a pull request; edits made here are overwritten.
