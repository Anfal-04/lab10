# EVIDENCE — Request/response proof

All evidence was captured from the running server with real HTTP requests (Node `fetch`), not written by hand.
Each entry shows the equivalent `curl` command so it can be repeated manually.
Regenerate it any time with `npm run evidence` (and `npm run compare` for pagination).

- Full raw log (21 requests, headers + bodies): [`evidence/http-evidence.txt`](evidence/http-evidence.txt)
- Pagination comparison: [`evidence/pagination-comparison.txt`](evidence/pagination-comparison.txt)

## Summary of captured requests

| # | Request | Expected | Got |
|---|---------|----------|-----|
| 1 | `GET /books?limit=3` | 200, ids 25–23, `hasMore:true` | ✓ |
| 2 | `GET /books?limit=3&offset=3` | 200, ids 22–20 | ✓ |
| 3 | `GET /books?limit=10&offset=20` | 200, last 5 rows, `next:null` | ✓ |
| 4 | `GET /books?limit=10&offset=999` | 200, `data:[]` | ✓ |
| 5 | `GET /books?limit=0&offset=-1` | 400, both errors listed | ✓ |
| 6 | `GET /books?limit=500` | 400, max is 50 | ✓ |
| 7 | `GET /books?limit=abc` | 400 | ✓ |
| 8 | `GET /books?page=2` | 400 `UNKNOWN_QUERY_PARAM` | ✓ |
| 9 | `GET /books/cursor?limit=3` | 200, `nextCursor` | ✓ |
| 10 | `GET /books/cursor?limit=3&cursor=eyJpZCI6MjN9` | 200, ids 22–20 | ✓ |
| 11 | `GET /books/cursor?cursor=not-a-real-cursor` | 400 `INVALID_CURSOR` | ✓ |
| 12 | `POST /books` key `demo-001` | 201, id 26, `Location: /books/26`, `Idempotent-Replayed: false` | ✓ |
| 13 | same POST again (retry) | 201, **same id 26**, `Idempotent-Replayed: true` | ✓ |
| 14 | `GET /books?limit=2` | total 26 — only one copy created | ✓ |
| 15 | key `demo-001`, different body | 409 | ✓ |
| 16 | POST without key | 400 | ✓ |
| 17 | POST `{"title":"","year":"1999","isbn":"123"}` | 422, 4 details | ✓ |
| 18 | POST `year: 3000` | 422 | ✓ |
| 19 | POST broken JSON | 400 `MALFORMED_JSON` | ✓ |
| 20 | `GET /books/26` | 200 | ✓ |
| 21 | Retry `demo-001` **after restart** | — | 201, `Idempotent-Replayed: false` → limitation below |

### Key excerpt — the idempotent retry (requests 12 & 13)

```
$ curl -X POST http://localhost:3100/books -H 'Content-Type: application/json' \
       -H 'Idempotency-Key: demo-001' -d '{"title":"Release It!","author":"Michael Nygard","year":2007}'

HTTP/1.1 201 Created
Location: /books/26
Idempotent-Replayed: false
{"data":{"id":26,"title":"Release It!","author":"Michael Nygard","year":2007,"createdAt":"2026-12-01T04:15:03.181Z"}}

# exact same request again (simulated client retry)
HTTP/1.1 201 Created
Idempotent-Replayed: true
Location: /books/26
{"data":{"id":26,"title":"Release It!","author":"Michael Nygard","year":2007,"createdAt":"2026-12-01T04:15:03.181Z"}}
```
Same id, same `createdAt` — the second call did not create anything.

## Documented limitation

**Idempotency keys (and the books themselves) are stored only in process memory.**

Evidence (request 21): after restarting the server, retrying `Idempotency-Key: demo-001` returned
`Idempotent-Replayed: false` — the server had forgotten the key and processed the request as new.
In this lab it happened to get id 26 again only because the books were wiped too; with a real
persistent database the same retry would have created a **duplicate book**.

Consequences:
1. A client retry that arrives after a restart/crash/redeploy is not protected.
2. With more than one server instance, each has its own Map, so a retry hitting a different
   instance is not protected either.
3. Keys never expire, so the Map grows forever (memory leak under real traffic).
4. The body fingerprint is `SHA-256(JSON.stringify(body))`, so the same fields in a different
   order (`{"year":..,"title":..}`) count as a different body and return 409.

How it would be fixed in production: keep keys in a shared store (Redis or a DB table with a
unique index on the key) with a TTL of e.g. 24 h, write the key and the new book in the same
transaction, and fingerprint a canonical (key-sorted) form of the body.
