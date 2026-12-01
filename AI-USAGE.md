# AI-USAGE

## Tool used
Claude (Anthropic), used as a coding assistant for this lab.

## What AI was used for
| Task | How AI helped | What I did / verified |
|------|---------------|-----------------------|
| 1 — API-NOTES.md | Suggested the resource fields, status-code table and error envelope | Reviewed every rule; checked the 400 vs 422 distinction against the course notes |
| 2 — Offset GET | Generated the validation helper (`parseIntParam`) | Tested `limit=0`, `-1`, `abc`, `500`, duplicated params and offset past the end |
| 3 — Cursor GET + comparison | Generated the cursor encode/decode and the comparison script | Ran `npm run compare` and confirmed offset repeats 3 rows while cursor repeats 0 |
| 4 — POST + idempotency | Proposed the Idempotency-Key design (store hash + response, 409 on mismatch) | Retried the same request and confirmed the same id is returned and the total does not grow |
| 5 — Evidence | Wrote the curl capture script | Ran it; every response in `evidence/http-evidence.txt` is real output |
| 6 — This file / Git | Drafted this file | Edited it, made the commits and pushed myself |

## What I checked myself (not trusting the AI blindly)
- The timing numbers in the comparison favour **offset**, not cursor. The AI's first draft implied
  cursor would be faster; the measured result showed that is only true with a database index, so the
  notes were corrected to say so honestly.
- The restart test showed the idempotency store does not survive a restart — this became the
  documented limitation instead of being hidden.

## Things I understand and can explain
- Why offset pagination duplicates/skips rows when data changes, and why a cursor does not.
- Why a POST retry without an idempotency key creates duplicates.
- Why the same key with a different body must be a 409, not a replay.

## Prompts used (summary)
1. "Design a books resource and pagination rules for API-NOTES.md."
2. "Write an Express GET /books handler with strict offset/limit validation."
3. "Add cursor pagination and a script that proves the difference with concurrent inserts."
4. "Add POST /books with validation and Idempotency-Key retry handling."
5. "Write a curl script that captures request/response evidence, including a limitation."

> Edit this file so it reflects what *you* actually did and asked — instructors check that it is honest.
