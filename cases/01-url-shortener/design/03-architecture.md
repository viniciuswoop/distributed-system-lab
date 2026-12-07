# Architecture — URL Shortener

> Status: **Draft**. The container view is in place. The decisions marked **Open** in [§9](#9-open-decisions) still need to be made before coding starts.
> Inputs: [Functional requirements](01-functional-requirements.md), [Non-functional requirements](02-non-functional-requirements.md).
> Views follow the [C4 model](https://c4model.com/): context (L1) and container (L2). Component and code levels aren't drawn.

## 1. Overview

A single .NET 10 API service handles both use cases: shorten (UC-1) and redirect (UC-2). It runs as several identical replicas behind a YARP load balancer. PostgreSQL is the source of truth for mappings, with a primary and a replica. Redis caches lookups for the read-heavy redirect path. Every service exports logs, metrics and traces through OpenTelemetry to a single `otel-lgtm` container (Prometheus, Loki, Tempo and Grafana).

The design follows *Simple first*: one deployable service, plain primary/replica replication, and no consensus or service-discovery tooling. Each element below is linked to the scenario that justifies it.

## 2. Diagrams

### 2.1 System context (L1)

![System context diagram](diagrams/system-context.drawio.png)

The two actors use the system in different ways. A **Publisher** (the *Client* in the FRs) creates short links. A **Visitor** opens them and gets a `302` to the original website.

### 2.2 Containers (L2)

![Container diagram](diagrams/container.drawio.png)

Source: `diagrams/container.drawio.png`. The diagram is embedded in the PNG, so the file opens directly in draw.io.

Dynamic views (numbered call sequences for shorten and redirect) will be added once the open decisions in §9 are settled, because they depend on them.

## 3. Containers

| Container | Technology | Responsibility | Instances | Driven by |
|---|---|---|---|---|
| Load balancer | YARP | Single entry point. Spreads requests across API replicas and stops routing to an unhealthy replica. | 1 | AVAIL-1, SCAL-1, SCAL-3, SCAL-4 |
| url-shortener-api | .NET 10 | Serves both use cases: validates and stores new mappings (UC-1), and resolves codes to `302`, `404` or `410` (UC-2). Stateless, so any replica can serve any request. | ≥ 2 | FR-1–FR-8, AVAIL-1 |
| Relational DB | PostgreSQL | Source of truth for code → long URL mappings. A primary accepts writes and a replica holds a copy through streaming replication. | primary + replica | AVAIL-3, SCAL-2 |
| Cache | Redis | In-memory store of recent lookups to keep redirect latency low. Not a source of truth: losing it costs latency, not data. | primary + replica | PERF-1, PERF-3, AVAIL-2 |
| Observability | grafana/otel-lgtm | Receives OTLP from the services and serves dashboards, logs and traces in Grafana. | 1 | OBS-1–OBS-5 |

**Connectivity.** Containers find each other by Docker Compose service name (Compose DNS). The API connects to PostgreSQL through an Npgsql multi-host connection string that lists both nodes. Patroni, Consul and other consensus or discovery tools are intentionally left out.

## 4. Relationships

| From | To | Purpose | Protocol |
|---|---|---|---|
| Publisher | Load balancer | Creates a short URL | HTTPS, `POST /urls` |
| Visitor | Load balancer | Opens a short URL | HTTPS, `GET /{code}` |
| Load balancer | url-shortener-api | Forwards requests to a healthy replica | HTTP |
| url-shortener-api | Relational DB | Reads and writes mappings | PostgreSQL wire protocol (Npgsql) |
| url-shortener-api | Cache | Reads and writes cached lookups | RESP |
| All containers | Observability | Export logs, metrics and traces | OTLP |

## 5. API

The contract follows the FRs directly. Paths and field names are working names, so change them freely.

### `POST /urls` — shorten (UC-1, FR-1, FR-5, FR-7)

Request:

```json
{ "url": "https://example.com/some/long/path", "expiresAt": "2027-01-31T00:00:00Z" }
```

`expiresAt` is optional. If it's left out, the link never expires (FR-5).

| Status | When | Body |
|---|---|---|
| `201 Created` | Mapping stored | `{ "code", "shortUrl", "expiresAt" }` |
| `400 Bad Request` | URL isn't absolute `http`/`https`, is longer than 2,048 characters, or `expiresAt` is malformed or in the past | Validation error with details (FR-7) |

A new code is created on every call, even for a URL that was shortened before (D-2). The call isn't idempotent.

### `GET /{code}` — redirect (UC-2, FR-4, FR-6, FR-8)

| Status | When |
|---|---|
| `302 Found` + `Location` | Code exists and hasn't expired (D-1) |
| `404 Not Found` | Code is unknown |
| `410 Gone` | Code exists but has expired. It never redirects. |

## 6. Data model

A single table, keyed by code. It follows from the FRs: mappings are immutable (no update or delete), a code is never reassigned (FR-2), and there's no deduplication by long URL (D-2), so no index on `long_url` is needed.

| Column | Type | Notes |
|---|---|---|
| `code` | `varchar(N)` | **Primary key.** `[0-9a-zA-Z]` (FR-3). N is set by E-10. |
| `long_url` | `varchar(2048)` | Validated at write time. |
| `created_at` | `timestamptz` | |
| `expires_at` | `timestamptz NULL` | `NULL` means the link never expires. |

The only access pattern is a lookup by primary key (redirect) plus a single-row insert (shorten).

Cache entries hold the same `long_url` and `expires_at` keyed by `code`, so the redirect path can return `302` or `410` without touching the database.

## 7. Failure handling

How the current containers relate to each availability scenario. Questions without an answer yet point to §9.

| Scenario | Fault | What the design provides | Still open |
|---|---|---|---|
| AVAIL-1 | One API replica crashes | ≥ 2 stateless replicas, and the load balancer stops routing to the dead one | Health-check interval and timeout, needed for the ≤ 10 s target |
| AVAIL-2 | Cache down | PostgreSQL holds every mapping, so redirects can fall back to it | Fail-fast behaviour on cache calls (O-3) |
| AVAIL-3 | PostgreSQL primary fails | The replica has a copy of the data, and Npgsql multi-host lists both nodes | How the replica becomes writable without Patroni, and which node redirects read from (O-2) |
| AVAIL-4 | Write flood | — | Where shorten traffic is limited or shed so redirects keep working (O-5) |

## 8. Tactics

| Tactic (SAiP) | Where | Scenarios |
|---|---|---|
| Redundancy: active replicas | url-shortener-api ×N behind YARP | AVAIL-1 |
| Redundancy: passive replica | PostgreSQL primary + replica | AVAIL-3 |
| Maintain multiple copies of data (caching) | Redis on the redirect path | PERF-1, PERF-3 |
| Load balancing | YARP | SCAL-1, SCAL-3, SCAL-4 |
| Horizontal scaling of a stateless service | url-shortener-api | SCAL-1, SCAL-3, SCAL-4 |
| Monitoring (logs, metrics, traces) | OpenTelemetry → otel-lgtm | OBS-1–OBS-5 |

## 9. Open decisions

These are decisions to settle before coding. Each one names the scenarios that force it. Significant ones become ADRs.

| ID | Decision | Forced by | Notes |
|---|---|---|---|
| O-1 | **How unique codes are generated**, and the code length (E-10) | FR-2, FR-3, SCAL-3 | Must give zero duplicates across replicas without serializing writes. If it relies on a store, add the relationship to §4 and the diagram. |
| O-2 | **Read routing and failover for PostgreSQL** | AVAIL-3, PERF-4, FR-4 | Do redirects read from the primary or the replica? If the replica, what happens when someone opens a code created moments earlier, before replication catches up? How is the replica promoted without Patroni? |
| O-3 | **Cache strategy** | PERF-1, PERF-4, AVAIL-2 | When entries are written (on read, on write, or both). Whether entry TTLs follow `expires_at`. Whether `404`s are cached. Timeouts so a dead cache fails fast. |
| O-4 | **Role of the Redis replica** | — | No scenario requires it yet (AVAIL-2 is met by falling back to PostgreSQL). Keep it and name the scenario it serves, or remove it. |
| O-5 | **Isolating writes from redirects** | AVAIL-4 | With one shared service, which container limits or sheds shorten traffic, and how? |
| O-6 | **Expired rows** | FR-6, SCAL-2 | Keep them or purge them. Purging an expired row turns its `410` into a `404`. |

## 10. Architecture decision records

| ADR | Decision | Status |
|---|---|---|
| 0001 `redirect-status-code` | Redirect with `302`, not `301` (D-1) | To write |
| 0002 `no-long-url-deduplication` | No deduplication by long URL (D-2) | To write |
| — | Single API service instead of separate shorten and redirect services | To write |
| — | PostgreSQL primary/replica with Npgsql multi-host, without Patroni | To write |
| — | One ADR for each of O-1 to O-6, once it's decided | — |

## Appendix: diagram follow-ups

These were noted during review of the container diagram, for a later pass.

- Draw the two actors' arrows to the load balancer, labelled as in §4.
- Label every relationship arrow with its purpose and protocol (§4).
- Tag the API boxes `[Container: .NET 10]` instead of `[Component: …]`.
- Rename the actors from "User" to Publisher and Visitor, to match L1.
- Fix the typos `otem-lgtm` → `otel-lgtm` and `Postgree` → `PostgreSQL`.
