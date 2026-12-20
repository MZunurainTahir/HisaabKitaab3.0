# HisaabKitab REST API

Base URL: `/api`. JSON in, JSON out. Protected routes need `Authorization: Bearer <token>` (from register/login). Live copy of this list: `GET /api/docs`.

| Method | Path | Who may call | What it does / status codes |
|---|---|---|---|
| POST | `/api/auth/register` | public | Create account → 201 {token,user} · 409 username taken · 422 invalid |
| POST | `/api/auth/login` | public | Sign in → 200 {token,user} · 401 wrong credentials |
| GET | `/api/auth/me` | any user | Who am I → 200 |
| GET | `/api/trips` | any user | My trips → 200 |
| POST | `/api/trips` | any user | Create trip (optionally {demo:true}) → 201 |
| GET | `/api/trips/:tripId` | trip member | Trip + members + my role → 200 · 404 not a member |
| PATCH | `/api/trips/:tripId` | leader | Rename / set budget → 200 · 403 |
| DELETE | `/api/trips/:tripId` | leader | Delete trip → 204 · 403 |
| POST | `/api/trips/:tripId/members` | leader | Add member (guest or linked account) → 201 · 409 duplicate |
| PATCH | `/api/trips/:tripId/members/:memberId` | leader | Change role → 200 · 409 last leader |
| DELETE | `/api/trips/:tripId/members/:memberId` | leader | Remove member → 200 · 409 in use |
| GET | `/api/trips/:tripId/expenses` | trip member | List with ?q=&category=&payer=&from=&to=&sort= → 200 |
| POST | `/api/trips/:tripId/expenses` | leader, member | Create → 201 · 422 validation · 403 viewer |
| GET | `/api/trips/:tripId/expenses/:id` | trip member | One expense → 200 · 404 |
| PUT | `/api/trips/:tripId/expenses/:id` | leader, or creator | Correct → 200 · 403 · 422 |
| DELETE | `/api/trips/:tripId/expenses/:id` | leader, or creator | Soft delete → 200 · 403 |
| POST | `/api/trips/:tripId/expenses/:id/restore` | leader, or creator | Undo delete → 200 |
| POST | `/api/trips/:tripId/expenses/:id/repeat` | leader, member | Copy dated today → 201 |
| GET | `/api/trips/:tripId/summary` | trip member | Totals, balances, simplified debts, categories → 200 |
| GET | `/api/trips/:tripId/settlements` | trip member | Payments with status → 200 |
| POST | `/api/trips/:tripId/settlements` | leader, or payer | Propose a payment → 201 · 403 |
| POST | `/api/trips/:tripId/settlements/:id/confirm` | leader, or receiver | Confirm → 200 · 403 · 409 already resolved |
| POST | `/api/trips/:tripId/settlements/:id/reject` | leader, or receiver | Reject → 200 · 403 · 409 |
| GET | `/api/trips/:tripId/activity` | trip member | Activity log → 200 |
| DELETE | `/api/trips/:tripId/activity` | leader | Clear log → 204 |
| GET | `/api/health` | public | Liveness check → 200 |

## Error format
```json
{ "error": { "code": "VALIDATION", "message": "Please fix the highlighted fields", "fields": { "amount": "Enter a positive amount" } } }
```

| Status | Meaning |
|---|---|
| 400 | malformed JSON or malformed id |
| 401 | missing / invalid / expired token, wrong password |
| 403 | logged in, but your role in this trip does not allow it |
| 404 | not found, **or you are not a member of that trip** (existence is not leaked) |
| 409 | conflict (duplicate username/member, last leader, already-resolved payment) |
| 413 | body too large |
| 422 | validation failed (zod, server-side) |
| 429 | rate limit (auth routes) |

## Roles per trip
| Action | Leader | Member | Viewer |
|---|---|---|---|
| Read trip, expenses, balances | yes | yes | yes |
| Add expense | yes | yes | no |
| Edit / delete expense | any | only own | no |
| Propose payment | any | only as payer | no |
| Confirm / reject payment | any | only as receiver | no |
| Add / remove members, change roles, budget, delete trip | yes | no | no |
