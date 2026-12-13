# ADR-0003: Generate short codes from leased number blocks, encoded in base 62

- **Status:** Proposed
- **Diagram:** `diagrams/shorten-sequence.drawio.svg` (architecture §6.3)
- **Date:** 2026-12-13
- **Settles:** O-1 in `03-architecture.md`. Details in architecture §6.
- **Scenarios:** FR-2, FR-3, PERF-2, SCAL-3, AVAIL-3

## Context

Every shorten request needs a new code (FR-1, D-2: no deduplication), and no code may ever be given twice, even after it expires (FR-2). Codes use `[0-9a-zA-Z]` (FR-3). The API runs as several identical replicas, and SCAL-3 asks for two things at once: **zero duplicate codes** across replicas, and **constant cost per write** as replicas are added. A single shared counter hit on every write, or a check-then-insert against storage, fails one of the two.

The book-scale dataset reaches 365 billion links after 10 years (E-5), so the code space must hold at least that.

## Decision

1. Every link gets a unique 64-bit number. The code is that number in base 62 (`0-9a-zA-Z`), with **no padding**: codes start at 1 character and grow as numbers grow. Book scale (365 billion links) needs at most 7 characters (62⁷ ≈ 3.52 trillion).
2. Numbers come from a PostgreSQL `SEQUENCE` object, `code_block_seq`, with `INCREMENT BY 1000`. It is a sequence, not a counter table: it takes no row lock and never repeats a value, even when the transaction that called `nextval` rolls back. Each API replica leases a block of 1,000 numbers with one `nextval`, hands them out from memory with an atomic increment, and prefetches the next block when 80 % of the current one is used.
3. A replica discards its blocks whenever it reconnects after losing the primary, so a promoted replica that missed recent `nextval` calls can't make two replicas share a block.
4. `code` stays the primary key as a backstop. A unique violation means a bug: the replica discards its block, retries once with a new one, and increments `code_collisions_total`.

## Why a unique ID encoded in base 62

The real choice is between two ways of getting a unique code: **make the code unique by construction** (give every link a unique number and encode it), or **pick a code and check it** (hash the URL or pick a random code, then retry if it's taken). This ADR chooses the first, for these reasons:

1. **No collisions, so no read before write.** Two different IDs can never give the same code, because base 62 encoding is one-to-one. A hash or a random code can collide, so every write either checks the database first or inserts and retries on conflict. That extra round trip, and the retry loop that grows as the code space fills, is exactly the cost SCAL-3 rules out. With unique IDs a write is always one `INSERT`.
2. **It fits the no-dedup decision (D-2).** The only reason to hash the long URL is to give the same URL the same code. D-2 rejected that, so a hash would need a salt to make repeat URLs different, and it would bring the collision cost without the benefit.
3. **Short codes.** A code is as long as its ID needs: 4 characters for a 10M-link lab dataset, at most 7 for 365 billion links. A hash truncated to 7 characters is always 7 long, and a random code needs extra length to keep collisions rare.
4. **Base 62 is the natural alphabet.** `[0-9a-zA-Z]` is every URL-safe character that needs no escaping (FR-3). Base 64 would add `+` and `/` (or `-` and `_`), which are awkward or reserved in URLs.
5. **Simple and reversible.** Encoding is repeated division by 62 and decoding is repeated multiplication. Both are a few lines, easy to unit test, and need no library or secret.
6. **Uniqueness is the sequence's job.** Making IDs unique across replicas is a well-known problem with well-known answers. Here a PostgreSQL `SEQUENCE` leased in blocks gives it without a new container and without coordination on each write.

**What it costs** (details under Consequences): codes are predictable and can be enumerated, code generation depends on the sequence on the PostgreSQL primary, and IDs have gaps after crashes and deploys.

## Alternatives considered

| Option | How it works | Why not chosen |
|---|---|---|
| **Hash of the long URL**, truncated to 7 chars, collisions resolved by retrying with a salt (the book's first approach) | `hash(url)` → first 7 base-62 chars. On collision, add a salt and hash again. | Hashing exists to give the same URL the same code, which D-2 rejected. Without dedup, the same URL submitted twice needs a salt anyway, so the hash adds nothing over a random code. Every write also needs a collision check or a retry loop. |
| **Random 7-char code**, insert and retry on primary key conflict | Pick 7 random chars, `INSERT`, retry on unique violation. | The runner-up: simple, no coordination, and codes aren't guessable. But the retry rate grows as the space fills (about 10 % of writes at book end state), each retry is another database round trip, and correctness rests entirely on the database constraint. If storage is ever partitioned by something other than code, that constraint is no longer enforced in one place. It also teaches less about distributed ID generation, which is a stated goal of this case. |
| **One sequence value per link** (`DEFAULT nextval(...)`) | The database assigns each row's number on insert. | Simplest of all, and fine at lab scale. But every write goes through the one sequence on the primary, and the number only exists after the insert, which ties code generation to a single storage node. Block leasing keeps the same guarantee while touching the sequence 1,000 times less and keeps working if storage is partitioned. |
| **Snowflake-style IDs** (timestamp + worker id + counter) | Each replica builds 64-bit IDs from the clock and its own worker id. | 64 bits is 11 base-62 characters, not 7. It also needs a way to give each replica a unique worker id and depends on clocks not going backwards, both harder than leasing blocks. |
| **Redis `INCRBY`** for blocks | Same as the decision, but the counter lives in Redis. | Redis is a cache here, not a source of truth (§3). If it lost its counter on restart or failover, it would hand out blocks again and break FR-2. Using PostgreSQL adds no new dependency. |
| **Pre-generated key service** (a separate service hands out unused codes) | Codes are generated ahead of time and stored, and replicas take batches. | A new container and a new store to keep in sync, for the same result block leasing gives with one sequence. Not *Simple first*. |

## Consequences

**Positive**
- Zero duplicates by construction, not by retry: a sequence never repeats, blocks don't overlap, base 62 is one-to-one.
- A shorten costs one `INSERT`. The sequence is touched once per 1,000 links, so cost per write stays flat as replicas are added (SCAL-3, PERF-2).
- No new container or dependency. The diagram only gains a note on the existing API → PostgreSQL relationship.
- Codes are as short as they can be: 4 characters at lab scale, at most 7 at book scale.

**Negative (accepted)**
- **Codes are predictable.** Consecutive codes let anyone walk through links. Acceptable while links have no owners and nothing is private. Fix if needed later: a keyed one-to-one shuffle of the numbers before encoding.
- **Code length varies** (1 to 7 characters at book scale). Nothing depends on a fixed length; the column is `varchar(11)`, enough for any 64-bit number.
- **Gaps.** A crash, restart or deploy loses the unused rest of each replica's blocks (up to 2,000 numbers with the prefetched block). Codes don't need to be dense, so this is harmless.
- **A central sequence remains**, on the PostgreSQL primary. Leasing stops while the primary is down, but so does every insert, so shorten was already failing fast (AVAIL-3).
- **Failover needs a rule** (decision 3). It depends on how failover ends up working, which is still open (O-2).

## How we'll know it works

- SCAL-3: compare every returned code with the store at the end of the run; duplicates must be 0, and `code_collisions_total` must stay 0.
- PERF-2: shorten traces show one database span, apart from the occasional block lease.
- AVAIL-3 fault run: after failover, every replica has leased a new block and no duplicate was stored.
