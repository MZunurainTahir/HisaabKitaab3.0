# HisaabKitab (حساب کتاب) – Group Expense Tracker, full-stack MERN edition

**CS-344 Web Engineering · Assignment 3 (MERN application)**
**Student:** Muhammad Zun U Rain Tahir · **CMS:** 527352 · **Class:** BESE 15 B · **Instructor:** Dr. Muhammad Khuram Shahzad
**Assigned idea:** #38 – Group Expense Tracker
**Assigned extra rule / data variant:** _<WRITE THE RULE YOUR INSTRUCTOR GAVE YOU HERE, and say where in the code it is implemented>_

## What it is
Friends on a trip share costs: one pays the hotel, another the fuel, and not everybody joins every activity. HisaabKitab records each expense, works out what each person really owes, and shrinks the settlement to the fewest payments.

It is the same app as my earlier assignments, rebuilt step by step:

| Stage | Folder | Stack |
|---|---|---|
| Assignment 1 | `assignment-1-client/` | HTML, CSS, JavaScript, `localStorage` |
| Assignment 2 | `assignment-2-php/` | PHP 8, PDO, SQLite, Fetch |
| **Assignment 3** | `assignment-3-mern/` (this folder) | **MongoDB, Express, React, Node** |

Git tags `assignment-1`, `assignment-2`, `assignment-3` mark each stage.

## What is new in Assignment 3
- **Real accounts** – passwords hashed with bcrypt, login gives a signed JWT.
- **Trips with roles** – *leader*, *member*, *viewer*, checked on the server for every request. Someone who is not in a trip gets 404, so they cannot even learn it exists.
- **New feature: payment confirmation.** Paying back is a workflow: the payer records a payment (*pending*), the receiver (or leader) *confirms* or *rejects* it. Only confirmed payments change balances.
- **Search and filter** by text, category, payer, date range and sort order, done in the database query.
- **Summary view** computed on the server: totals, budget, net balances, simplified debts, category and daily totals.
- Soft delete with **Undo**, activity log, dark mode, responsive layout.

## Run it

Requirements: Node 20 or newer. Nothing else for demo mode.

### Option 1 – demo mode, no database (30 seconds)
```bash
cd assignment-3-mern
npm run install:all
npm run demo            # builds React, starts the server with an in-memory store
```
Open http://localhost:5000 . Demo users (password `demo12345`): `zun` (leader), `ali` and `hira` (members), `bilal` (viewer). Data is lost on restart.

### Option 2 – with MongoDB (local or Atlas)
```bash
cd assignment-3-mern/server
cp .env.example .env        # then edit .env: set MONGODB_URI and a long random JWT_SECRET
npm install
SEED_PASSWORD=choose-a-password npm run seed     # demo users + demo trip (add --fresh to wipe first)
npm run dev                 # API on :5000
# second terminal
cd ../client && npm install && npm run dev       # React on :5173, proxies /api to :5000
```
Production style (one URL): `npm run build` in the root, then `npm start` – Express serves `client/dist`.

### Environment variables (`server/.env`, never committed)
| Name | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | signing key, 32+ characters in production |
| `JWT_EXPIRES_IN` | token life, default `7d` |
| `CLIENT_ORIGIN` | allowed CORS origin when client is served separately |
| `PORT`, `NODE_ENV` | usual |
| `STORE=memory` | demo mode without MongoDB |

## Tests
```bash
cd server && npm test      # unit + API contract tests, MongoDB tests, schema tests
cd client && npm test      # formatting helpers
```
- `unit.test.js` – money in paisa, all four split modes, balances, debt simplification, permissions.
- `contract.js` – one API suite (51 checks) covering normal and **unauthorized** operations: no token, bad token, NoSQL-injection attempts, viewer writes, member editing someone else's expense, non-member access, role changes, payment workflow, filters, validation. It runs against the in-memory repository (`api.memory.test.js`) **and** against a real MongoDB (`api.mongo.test.js`, using `mongodb-memory-server`, which downloads a MongoDB binary the first time).
- `models.test.js` – Mongoose validators without a database.

## REST API
Full table: [`docs/API.md`](docs/API.md), also served live at `GET /api/docs`. Short version:

`POST /api/auth/register|login` · `GET /api/auth/me` · `GET/POST /api/trips` · `GET/PATCH/DELETE /api/trips/:id` · `…/members` · `…/expenses` (+`?q=&category=&payer=&from=&to=&sort=`) · `…/expenses/:id/restore|repeat` · `…/summary` · `…/settlements` (+`/:id/confirm|reject`) · `…/activity`

## From PHP tables to MongoDB collections

| Assignment 2 (SQLite) | Assignment 3 (MongoDB / Mongoose) | Why |
|---|---|---|
| `users` | `users` collection (`User`): `username` unique, `passwordHash`, `displayName` | same idea, bcrypt instead of PHP `password_hash` |
| `trips` + `members` | `trips` collection (`Trip`) with **embedded** `members[]` `{name, userId?, role}` | members are always read with their trip and never exist alone |
| `expenses` + `expense_shares` | `expenses` collection (`Expense`) with **embedded** `shares[]` `{memberId, amount}` | shares belong to one expense; one read gets everything; validator checks shares sum to amount |
| `activity_log` | `activities` collection (`Activity`) | separate because it grows without limit |
| `deleted_at` column | `deletedAt` field (soft delete) | enables Undo |
| – | `settlements` collection (`Settlement`) `{from, to, amount, status}` | new in A3 |
| `trip_id` ownership check | `members[].userId` + `role` check per request | A2 had one owner per ledger, A3 has teams |

Money is stored as **integer paisa** everywhere (no floating-point). Indexes: `users.username` (unique), `expenses {tripId, deletedAt, date}`, `trips members.userId`.

## Security notes
- bcrypt password hashes, never returned by the API.
- JWT (HS256) with expiry; secret only from the environment, the server refuses to start in production without a strong one.
- zod validation on every body and query (unknown fields rejected), Mongoose validators as a second layer.
- Authorization on the server: role matrix + ownership check; the client only hides buttons.
- Search text is regex-escaped; object-shaped login values (`{"$ne": null}`) are rejected.
- helmet (CSP), CORS allow-list, body size limit, rate limit on login/register.
- `.env` is git-ignored; only `.env.example` is in the repo. Seed passwords come from the environment or are random and printed once.

## Screenshots
| | |
|---|---|
| Login | ![](docs/screenshots/01-login.png) |
| Trips | ![](docs/screenshots/03-trips.png) |
| Overview (leader) | ![](docs/screenshots/04-overview-leader.png) |
| Expenses + search | ![](docs/screenshots/08-search-filter.png) |
| Validation error | ![](docs/screenshots/06-validation-error.png) |
| Balances and payments | ![](docs/screenshots/12-balances-leader.png) |
| Member (limited) | ![](docs/screenshots/17-member-limited-actions.png) |
| Viewer (read only) | ![](docs/screenshots/19-viewer-readonly.png) |
| Empty / loading / error | ![](docs/screenshots/09-empty-state.png) ![](docs/screenshots/20-loading-state.png) ![](docs/screenshots/21-error-state.png) |
| Dark mode | ![](docs/screenshots/16-dark-mode.png) |
| Mobile | ![](docs/screenshots/22-mobile-overview.png) |

All 24 screenshots are in `docs/screenshots/`.

## Project layout
```
server/  src/{app,config,index}.js  routes/api.js  middleware/  lib/ (money, splits, balances, permissions)
         repo/{memory,mongo,models}.js  schemas.js  scripts/seed.js  test/
client/  src/{App,api,auth,toast}  pages/  components/  hooks/useTripData.js  lib/format.js  styles.css
docs/    API.md  DEPLOY.md  GIT_GUIDE.md  VIVA.md  screenshots/
```

## AI disclosure
I used Claude (Anthropic) as a coding assistant to help scaffold and write this assignment, and to generate the test suites and the documentation drafts. I ran the app, read the code, and can explain every part of it, including making a live change. _(Edit this paragraph so it matches what you actually did.)_

## Known limits
- Deployed link: _<paste your Render URL here, or delete this line if you demo locally>_.
- No password reset or email verification (out of scope).
