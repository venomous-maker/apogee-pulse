# Changelog

Every release of apogee-pulse, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Uses the release of apogee-package made for grav 1.25.0 (it pinned the one before).

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-package 0.1.3, apogee-config 0.2.1, apogee-console 0.2.5, apogee-container 0.2.1, apogee-events 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-queue 0.3.4, grav-orbit 0.3.2, apogee-testing 0.1.2.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-console, apogee-package, apogee-queue.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-console, apogee-package, apogee-queue, grav-db, grav-orbit.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- Finer percentiles: about 170 latency buckets (each about 9% wider than the
  last), percentiles placed within their bucket and capped by its slowest
  request, and p75, p90 and p99.9 beside p50, p95 and p99 (`preciseLatency =
  false` for the old buckets). Minutes recorded before still read.
- Requests group by the matched route's pattern (`req.routeUri()`) when there is
  one, instead of a guess from the path.
- `PulsePackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring and commands moved here from the framework.
- Its tables as a migration (`CreatePulseTables`, run by `migrate`); the store's own
  table-making method uses the same definition.

### Dependencies

- Uses apogee-package 0.1.0, apogee-console 0.2.2, apogee-http 0.3.0, apogee-routing 0.3.0, apogee-queue 0.3.1, grav-orbit 0.3.0, apogee-testing 0.1.1 (from their GitHub tags).

## 0.1.2 (2026-11-21)

- Cheaper recording: one lock per request, buffers sharded by thread (four
  threads recording at once no longer wait on each other), and routes found in
  one pass (about 4 times faster).

## 0.1.1 (2026-11-21)

- A request that ends in an `HttpException` (a 404 from the router, say) is
  recorded with that status, not as a 500 failure.

## 0.1.0 (2026-11-21)

- `Pulse`: per-minute counts of requests (per route, status class and latency
  bucket), slow requests, slow queries, exceptions, jobs and queues, users,
  and server load and memory; buffered and flushed by a background thread;
  sampling, ignored paths, pruning.
- Memory and database (SQLite, MySQL, PostgreSQL) stores.
- The dashboard page and its JSON API, behind a gate.
