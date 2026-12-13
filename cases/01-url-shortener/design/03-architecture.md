# Architecture — URL Shortener

> Status: **Draft**. The container view is in place. Code generation is proposed in [§6](#6-short-code-generation). The decisions still **Open** in [§9](#9-open-decisions) need to be made before coding starts.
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

The dynamic view for shorten is in [§6.3](#63-algorithm). The one for redirect will be added once O-2 and O-3 in §9 are settled, because it depends on them.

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
| url-shortener-api | Relational DB | Reads and writes mappings; leases blocks of code numbers (§6) | PostgreSQL wire protocol (Npgsql) |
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

## 6. Short code generation

> Status: **Proposed**, recorded in [ADR-0003](adr/0003-short-code-generation.md). Settles O-1.

This section answers one question: when `POST /urls` arrives at any replica, how does that replica pick a code that no other replica will ever pick, without asking anyone on every request?

### 6.1 The idea in one paragraph

Every link gets a unique **number**, and the code is just that number written in base 62. Uniqueness comes from the numbers, not from the codes. To avoid a database call per link, each API replica **leases a block of 1,000 numbers** from a PostgreSQL sequence, hands them out from memory one by one, and leases a new block when it runs out. Two replicas can never hold the same block, because a PostgreSQL sequence never returns the same value twice. So two replicas can never produce the same number, and therefore never the same code (FR-2, SCAL-3).

```
 PostgreSQL sequence         replica A                 replica B
 (INCREMENT BY 1000)
   nextval ─────────────►  block [0 … 999]
   nextval ──────────────────────────────────────►  block [1000 … 1999]
                            0 → "0"                   1000 → "g8"
                            1 → "1"                   1001 → "g9"
                            …                         …
                            999 → "g7"               (exhausted) ─► nextval
```

### 6.2 From number to code: base 62 (E-10)

**Alphabet:** `0-9a-zA-Z` in that order, so each character stands for a digit value: `0`=0 … `9`=9, `a`=10 … `z`=35, `A`=36 … `Z`=61 (FR-3).

**Encoding** is the same thing as writing a number in base 10 or base 2, just with 62 digits:

1. Divide the number by 62. The **remainder** (0 to 61) is one digit: look up its character.
2. Repeat with the **quotient** until the quotient is 0.
3. The remainders come out from the least significant digit to the most significant one, so **read them in reverse** to get the code.

Each remainder becomes **one character** of the code; the code is all the remainders together. Worked example, number 1,000,000:

| Step | Division | Quotient | Remainder | Character |
|---|---|---|---|---|
| 1 | 1,000,000 ÷ 62 | 16,129 | 2 | `2` |
| 2 | 16,129 ÷ 62 | 260 | 9 | `9` |
| 3 | 260 ÷ 62 | 4 | 12 | `c` |
| 4 | 4 ÷ 62 | 0 | 4 | `4` |

Read bottom to top: **`4c92`**. Check: 4·62³ + 12·62² + 9·62 + 2 = 1,000,000.

Decoding (code → number) runs the other way: start at 0, and for each character from left to right, multiply by 62 and add its value. The redirect path doesn't need it, because it looks up the code itself (§7), but tests use it to check that encoding is one-to-one.

**Length is not fixed.** A code is as long as its number needs, with no padding, and gets one character longer each time the numbers pass a power of 62:

| Numbers | Code length | Reached when |
|---|---|---|
| 0 – 61 | 1 | First links |
| up to 3,843 (62² − 1) | 2 | |
| up to 238,327 (62³ − 1) | 3 | |
| up to 14.8 million (62⁴ − 1) | 4 | Lab dataset (E-6, about 10 million links) |
| up to 916 million (62⁵ − 1) | 5 | |
| up to 56.8 billion (62⁶ − 1) | 6 | |
| up to 3.52 trillion (62⁷ − 1) | 7 | Book scale after 10 years (E-5, 365 billion) |
| up to 2⁶³ − 1 (largest `bigint`) | 11 | Never in practice |

So book scale needs **at most 7 characters**, the lab dataset at most 4, and the column holds up to 11 so the sequence can never outgrow it. Because there's no padding, each number has exactly one code (no leading zeros), and codes stay as short as possible.

### 6.3 Algorithm

The shorten flow end to end (a dynamic view):

![Shorten flow sequence diagram](diagrams/shorten-sequence.drawio.svg)

Source: `diagrams/shorten-sequence.drawio.svg`. It opens directly in draw.io. The participants are the parts of one API replica (`Api`, `Validator`, `IdAllocator`) plus the `Client` and `Postgres`. The steps below follow the diagram's labels from top to bottom.

**Setup (once, in the schema migration):**

```sql
CREATE SEQUENCE code_block_seq START 0 MINVALUE 0 INCREMENT BY 1000;
```

Each `nextval` returns the first number of a fresh block of 1,000. This is a PostgreSQL `SEQUENCE` object, not a counter table (`UPDATE counters SET value = value + 1000`). A counter table would lock its row until the transaction commits, so concurrent leases would queue behind each other, and a rolled-back transaction would hand its value out again. A sequence takes no row lock and never repeats a value.

**Per replica, in memory:** `next` (the next number to hand out) and `end` (one past the last number of the current block).

**On each `POST /urls`:**

1. **`Validate(Url)`:** `Api` asks `Validator` to check the request (FR-7). **[Invalid]** → `BadRequest` (`400`). Nothing else happens, so no ID is used.
2. **[valid] `NextIdAsync`:** `Api` asks `IdAllocator` for the next ID. The allocator atomically increments `next` (a lock-free `Interlocked.Increment` in .NET). If `next < end`, that's the ID.
3. **[range exhausted] `nextrange` → `rangestart`:** only when the block is used up, `IdAllocator` runs `SELECT nextval('code_block_seq')` on `Postgres` and gets back the start of a fresh block. It sets `next` = that value and `end` = value + 1,000, then hands out the first ID. Only one thread per replica leases at a time; the others wait for it. To keep this off the request's critical path, the replica leases the next block in the background once 80 % of the current one is used.
4. **`Base62.Encode`:** `Api` turns the `id` into the code (§6.2), for example `1000` → `g8`.
5. **`insert` → `ok`:** `Api` inserts the row (`code`, `long_url`, `created_at`, `expires_at`) on the `Postgres` primary.
6. **`Created`:** `Api` returns `201` with the code and short URL to the `Client`.

A write therefore costs one `INSERT`, the same as any other single-row insert. The sequence is called once per 1,000 links: about 2 calls/s across all replicas at book-scale peak (E-2), and one call every few seconds at lab scale.

### 6.4 Why this guarantees zero duplicates

- A PostgreSQL sequence is non-transactional: once `nextval` returns a value, no later call returns it again, even if the transaction that asked for it rolls back.
- Blocks don't overlap, because every value returned is a multiple of 1,000 and each block covers exactly that value up to the next multiple.
- Within a replica, the atomic increment gives each number to exactly one request.
- Base 62 encoding is a one-to-one mapping, so different numbers always give different codes.
- **Backstop:** `code` is the primary key. If a duplicate ever reached the database it would be rejected, never stored (see 6.5 for when that can happen).

### 6.5 Failure handling

| Situation | What happens | Effect |
|---|---|---|
| A replica crashes, restarts or is redeployed | The unused part of its blocks is lost. The new process leases a fresh block. | Gaps in the numbers, at most 2,000 per replica (current plus prefetched block). Harmless: codes don't need to be dense, and 3.52 trillion leaves plenty of room. |
| The `INSERT` fails (timeout, constraint, primary down) | The request fails (`503` while the primary is down, per AVAIL-3). The number is not reused. | One more gap. |
| PostgreSQL primary is down | No new block can be leased, but no insert could succeed either, so shorten is already failing fast (AVAIL-3). Redirects don't use this path at all (AVAIL-4). | No new failure mode. |
| Failover to the replica | With asynchronous replication, the newest `nextval` calls may not have reached the replica before it was promoted, so the new primary could hand out a block that a running replica already holds. **Rule:** whenever a replica reconnects after losing its connection to the primary, it discards its current and prefetched blocks and leases new ones. | Prevents two replicas from sharing a block after failover. Ties into O-2. |
| A duplicate reaches the database anyway | The primary key rejects it (unique violation). The replica discards its block, leases a new one, retries the insert once, and increments a `code_collisions_total` metric that should always read 0. | Never stores a duplicate. A non-zero metric points straight at a bug, which is what SCAL-3 checks. |

### 6.6 What this design accepts

- **Codes are predictable.** Codes from the same replica are consecutive, so anyone can guess other valid codes and walk through links. This is acceptable for now because links have no owners and nothing is private (FR §5). If it ever matters, a keyed one-to-one shuffle of the numbers can be applied to the number before encoding, without changing anything else in this design.
- **Codes don't follow creation order globally.** Replica B can hand out `g8` before replica A hands out `5`. Nothing depends on order.
- **A central sequence remains.** It is touched once per 1,000 writes, so it's not a bottleneck, but it lives on the PostgreSQL primary. If storage is ever partitioned, the sequence stays on one node (or moves to a small dedicated store), and the replicas keep leasing blocks from it the same way.

The alternatives (hash of the long URL, random codes, one sequence value per link, Snowflake IDs, a Redis counter) and why they were not chosen are in [ADR-0003](adr/0003-short-code-generation.md).

### 6.7 How the experiments check it

- **SCAL-3:** every code returned during the run is compared against the store, and the count of duplicates must be 0. `code_collisions_total` must stay 0.
- **PERF-2:** the trace for a shorten shows a single database span (the `INSERT`), except on the rare request that waits for a block lease. Block lease latency gets its own metric.
- **Fault experiments (AVAIL-3):** after a failover, check that every replica leased a new block and that no duplicate was stored.

## 7. Data model

A single table, keyed by code. It follows from the FRs: mappings are immutable (no update or delete), a code is never reassigned (FR-2), and there's no deduplication by long URL (D-2), so no index on `long_url` is needed.

| Column | Type | Notes |
|---|---|---|
| `code` | `varchar(11)` | **Primary key.** `[0-9a-zA-Z]` (FR-3). Length varies with the number: at most 7 at book scale, 11 is the limit for any `bigint` (E-10, §6.2). |
| `long_url` | `varchar(2048)` | Validated at write time. |
| `created_at` | `timestamptz` | |
| `expires_at` | `timestamptz NULL` | `NULL` means the link never expires. |

The only access pattern is a lookup by primary key (redirect) plus a single-row insert (shorten).

Cache entries hold the same `long_url` and `expires_at` keyed by `code`, so the redirect path can return `302` or `410` without touching the database.

## 8. Tactics

| Tactic (SAiP) | Where | Scenarios |
|---|---|---|
| Redundancy: active replicas | url-shortener-api ×N behind YARP | AVAIL-1 |
| Redundancy: passive replica | PostgreSQL primary + replica | AVAIL-3 |
| Maintain multiple copies of data (caching) | Redis on the redirect path | PERF-1, PERF-3 |
| Increase resource efficiency: number blocks leased in bulk, codes made in memory | url-shortener-api (§6) | PERF-2, SCAL-3 |
| Load balancing | YARP | SCAL-1, SCAL-3, SCAL-4 |
| Horizontal scaling of a stateless service | url-shortener-api | SCAL-1, SCAL-3, SCAL-4 |
| Monitoring (logs, metrics, traces) | OpenTelemetry → otel-lgtm | OBS-1–OBS-5 |

## 9. Open decisions

These are decisions to settle before coding. Each one names the scenarios that force it. Significant ones become ADRs.

| ID | Decision | Forced by | Notes |
|---|---|---|---|
| O-1 | ~~How unique codes are generated, and the code length (E-10)~~ | FR-2, FR-3, SCAL-3 | **Proposed** in §6 and [ADR-0003](adr/0003-short-code-generation.md). |
| O-2 | **Read routing and failover for PostgreSQL** | AVAIL-3, PERF-4, FR-4 | Do redirects read from the primary or the replica? If the replica, what happens when someone opens a code created moments earlier, before replication catches up? How is the replica promoted without Patroni? |
| O-3 | **Cache strategy** | PERF-1, PERF-4, AVAIL-2 | When entries are written (on read, on write, or both). Whether entry TTLs follow `expires_at`. Whether `404`s are cached. Timeouts so a dead cache fails fast. |
| O-4 | **Role of the Redis replica** | — | No scenario requires it yet (AVAIL-2 is met by falling back to PostgreSQL). Keep it and name the scenario it serves, or remove it. |
| O-5 | **Isolating writes from redirects** | AVAIL-4 | With one shared service, which container limits or sheds shorten traffic, and how? |
| O-6 | **Expired rows** | FR-6, SCAL-2 | Keep them or purge them. Purging an expired row turns its `410` into a `404`. |
