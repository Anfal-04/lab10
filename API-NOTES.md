# API-NOTES — Books API

## 1. Resource design

**Resource:** `books` — a small catalogue of technical books.

| Field       | Type    | Rules                                       | Set by |
|-------------|---------|---------------------------------------------|--------|
| `id`        | integer | unique, auto-increment, never reused         | server |
| `title`     | string  | required, trimmed, 1–200 chars               | client |
| `author`    | string  | required, trimmed, 1–100 chars               | client |
| `year`      | integer | required, 1450 ≤ year ≤ current year         | client |
| `createdAt` | string  | ISO-8601 UTC timestamp                       | server |

Unknown fields in a POST body are **rejected**, not silently ignored, so a typo like `autor` fails loudly.

### Endpoints

| Method | Path              | Purpose                                   | Success |
|--------|-------------------|-------------------------------------------|---------|
| GET    | `/books`          | List books, **offset** pagination         | 200     |
| GET    | `/books/cursor`   | List books, **cursor** pagination         | 200     |
| GET    | `/books/:id`      | One book (target of the `Location` header) | 200     |
| POST   | `/books`          | Create a book (requires `Idempotency-Key`) | 201     |

### Ordering

Lists are sorted **newest first (`id DESC`)**. `id` is unique and strictly increasing, so it is a
stable, tie-free sort key — which is exactly what cursor pagination needs. Newest-first is also
the ordering where offset pagination visibly breaks when new rows are inserted (see §3).

### Response envelope

Success:
```json
{ "data": [ ... ], "pagination": { ... } }
```
Error (same shape everywhere):
```json
{ "error": { "code": "INVALID_PAGINATION", "message": "Invalid pagination parameters",
             "details": ["limit must be between 1 and 50"] } }
```
`code` is a stable machine-readable string; `message` is for humans; `details` lists every
problem at once so the client can fix them in one go.

### Status codes used

| Code | When |
|------|------|
| 200  | Successful GET |
| 201  | Book created (also returned when a retry is replayed) |
| 400  | Bad query params, bad cursor, malformed JSON, missing/invalid `Idempotency-Key` |
| 404  | Unknown route or book id |
| 409  | `Idempotency-Key` reused with a **different** body |
| 413  | Body larger than 10 kb |
| 422  | Body is valid JSON but fails field validation |

400 vs 422: 400 means "I couldn't understand the request", 422 means "I understood it, but the
data breaks the rules".

## 2. Offset pagination design (Task 2)

`GET /books?limit=10&offset=0`

| Param    | Default | Rules |
|----------|---------|-------|
| `limit`  | 10      | integer, 1–50 |
| `offset` | 0       | integer, ≥ 0 |

Validation (all return **400 `INVALID_PAGINATION`**):
- only digits are accepted — `abc`, `-1`, `1.5`, `1e3` are rejected (no silent `parseInt` coercion);
- `limit` outside 1–50 is rejected rather than silently clamped, so the client learns its mistake;
- a parameter given twice (`?limit=1&limit=2`) is rejected;
- unknown parameters (e.g. `page`) → **400 `UNKNOWN_QUERY_PARAM`**.

An `offset` past the end is **not** an error: it returns `200` with `data: []` and `hasMore: false`.

Response `pagination` block:
```json
{ "type": "offset", "limit": 3, "offset": 0, "total": 25, "hasMore": true,
  "next": "/books?limit=3&offset=3" }
```

## 3. Cursor pagination design (Task 3)

`GET /books/cursor?limit=10&cursor=<nextCursor>`

- First request has no `cursor`.
- The server returns `nextCursor`, an **opaque** base64url token encoding the last id on the page
  (`{"id":23}` → `eyJpZCI6MjN9`). Clients must treat it as a black box.
- The next page is "rows with `id < cursorId`", so it continues exactly after the last row seen,
  regardless of what was inserted in the meantime.
- `nextCursor` is `null` when there are no more rows.
- A cursor that is not valid base64url JSON with a positive integer id → **400 `INVALID_CURSOR`**.

```json
{ "type": "cursor", "limit": 3, "hasMore": true, "nextCursor": "eyJpZCI6MjN9" }
```

### Recorded comparison

Produced by `npm run compare` → [`evidence/pagination-comparison.txt`](evidence/pagination-comparison.txt).
Scenario: read page 1 (limit 5) → 3 new books are created → read page 2.

| | Page 1 ids | Page 2 ids | Rows repeated |
|---|---|---|---|
| Offset | 25, 24, 23, 22, 21 | **23, 22, 21**, 20, 19 | **3** |
| Cursor | 25, 24, 23, 22, 21 | 20, 19, 18, 17, 16 | **0** |

The 3 inserts pushed every row down 3 positions, so `offset=5` landed back on rows the user had
already seen. (With a delete instead, offset would **skip** rows.) The cursor says "after id 21",
which does not move when rows are added.

| Criterion | Offset | Cursor |
|---|---|---|
| Stable while data changes | ✗ duplicates / skips | ✓ |
| Jump to page N / show "page 3 of 9" | ✓ | ✗ only next/forward |
| `total` count | ✓ cheap here | not provided |
| Cost of deep pages in SQL | `OFFSET N` scans & discards N rows | `WHERE id < ?` uses the index |
| Client complexity | trivial | must store the token |
| Best for | admin tables, small/static lists | feeds, infinite scroll, large tables |

Honest note on speed: in this project both run over an in-memory array, and the measured timings
(~0.6 ms vs ~0.9 ms) actually favour offset because the cursor version filters the array. The
performance advantage of cursors only shows up with a real database index, which this lab does
not use.

## 4. POST design and idempotent retries (Task 4)

`POST /books` with header `Idempotency-Key: <client-generated unique string>` (e.g. a UUID).

Why: if the network drops after the server created the book but before the client got the 201,
the client retries. Without a key that creates a **duplicate** book.

Rules:
1. Header missing → **400 `MISSING_IDEMPOTENCY_KEY`**. Not 1–255 visible ASCII chars → **400**.
2. Server hashes the body (SHA-256) and looks the key up:
   - **new key** → validate, process, store `{hash, status, body, location}`, respond with
     `Idempotent-Replayed: false`;
   - **same key + same body** → return the **stored** response (same status, same book, same id)
     with `Idempotent-Replayed: true`; nothing new is created;
   - **same key + different body** → **409 `IDEMPOTENCY_KEY_REUSED`** (client bug).
3. A 422 validation failure is stored too, so retrying a bad request gives the same 422.
   To fix the data, the client sends it with a **new** key.
4. Node runs request handlers on one thread and this handler is fully synchronous, so two
   concurrent requests with the same key cannot both pass the "is it new?" check.

## 5. Known limitations

See [EVIDENCE.md](EVIDENCE.md#documented-limitation) — idempotency keys and data live in memory only.
