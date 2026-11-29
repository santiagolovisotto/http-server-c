# http-server-c

A minimal HTTP/1.1 server written in C using only the C standard library
and POSIX APIs. No external dependencies.

> **Status:** work in progress. See the roadmap below.

## Why this project

I work mostly with Java/Spring Boot and .NET, where the HTTP layer is
hidden behind frameworks. This project is my attempt to understand what
happens underneath: sockets, request framing, partial reads, concurrency,
and the failure modes of a network-facing program.

## Scope

**Supported (planned):**
- `GET` and `HEAD`
- Static file serving from a configurable document root
- `/health` endpoint
- Fixed-size thread pool with a bounded connection queue
- Hard limits on request line, headers, and request duration
- Graceful shutdown on `SIGINT`/`SIGTERM`

**Non-goals:** TLS, HTTP/2, chunked transfer encoding, request bodies,
compression, caching, range requests. Requests using unsupported features
are rejected with the appropriate status code.

## Build

_To be filled in during Sprint 0._

## Usage

_To be filled in during Sprint 1._

## Design decisions

_Will document the concurrency model, memory ownership rules, and
security choices as they are implemented._

## Roadmap

- [ ] Sprint 0: project skeleton, Makefile, sanitizers, CI, Docker
- [ ] Sprint 1: accept connections and respond with a fixed 200
- [ ] Sprint 2: request parsing and routing
- [ ] Sprint 3: concurrency (thread pool)
- [ ] Sprint 4: hardening, benchmarks, polish

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
