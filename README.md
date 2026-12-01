# Books API Lab

Express REST API for a `books` resource demonstrating validated offset pagination, cursor
pagination, and a validated POST with idempotent retries.

## Run
```bash
npm install
npm start                 # open http://localhost:3000 in the browser for the tester page
npm run compare           # Task 3 — writes evidence/pagination-comparison.txt
npm run evidence          # Task 5 — writes evidence/http-evidence.txt
```
Requires Node 18+ (uses built-in `fetch`; curl is not needed).

## Try it
```bash
curl "http://localhost:3000/books?limit=5&offset=0"
curl "http://localhost:3000/books/cursor?limit=5"
curl -X POST http://localhost:3000/books \
  -H "Content-Type: application/json" -H "Idempotency-Key: my-key-1" \
  -d '{"title":"Release It!","author":"Michael Nygard","year":2007}'
```

## Files
| File | Task |
|------|------|
| `API-NOTES.md` | 1 — resource & pagination design (+ comparison, POST design) |
| `src/app.js` → `GET /books` | 2 — offset pagination with validation |
| `src/app.js` → `GET /books/cursor`, `scripts/compare-pagination.js` | 3 — cursor pagination + recorded comparison |
| `src/app.js` → `POST /books` | 4 — validation + idempotent retry |
| `EVIDENCE.md`, `evidence/`, `scripts/capture-evidence.js` | 5 — request/response evidence + limitation |
| `AI-USAGE.md` | 6 — AI usage statement |
