# LabLink System Architecture & QA Review

> **Document Scope:** Independent technical architecture review, manual & edge-case QA test suite, and non-breaking hardening recommendations for **LabLink: Lab Equipment Booking System** (`Sane-K/LabLink-Lab-Equipment-Booking-System`).  
> **Review Basis:** Static inspection of backend services (`server/`), PostgreSQL schema & seed scripts (`db/`), frontend modules (`public/`), automated tests (`tests/`), and existing engineering docs (`docs/`).

---

## 1. Executive Summary & System Architecture

### 1.1 Purpose & Core Workflow

LabLink replaces ad-hoc equipment reservations (in-person sign-ups and WhatsApp messages) with a centralized web application for university lab inventory discovery, time-slotted booking requests, conflict prevention, and staff approval tracking.

The platform implements three primary user journeys:
1. **J1 — Browse & Discover Equipment (Public):** Anyone can search equipment by keyword, filter by category or live availability, inspect item specifications and lab floor routing, and view upcoming active/pending reservation windows.
2. **J2 — Submit Booking Requests (Student):** Authenticated `student` users submit time-bounded booking requests (`start_time`, `end_time`, `purpose`) for equipment not under maintenance and free of overlapping `Pending` or `Approved` slots.
3. **J3 — Review & Lifecycle Management (Staff & Student Owner):** Authenticated `staff` users review `Pending` requests (`Approve` or `Reject` with a mandatory reason) and mark `Approved` items as `Returned`. Students may `Cancel` their own `Pending` requests.

### 1.2 Technology Stack

| Layer | Technology | Implementation Details |
|---|---|---|
| **Runtime** | Node.js (20+ required) | Entry point `server/index.js`; CommonJS modules on the server |
| **Web Framework** | Express `^4.22.3` | App factory `createApp()` in `server/app.js` (decoupled from port binding for testing) |
| **Database** | PostgreSQL (15+ required) via `pg` `^8.23.1` | Raw parameterized SQL and explicit `BEGIN`/`COMMIT`/`ROLLBACK` transactions in `server/db.js` |
| **Authentication & Sessions** | `express-session` `^1.19.0`, `connect-pg-simple` `^10.0.0`, `bcryptjs` `^3.0.3` | Cookie `lablink.sid` (`httpOnly`, `sameSite: 'lax'`, `8h` TTL) stored in PostgreSQL `sessions` table; password hashing at bcrypt cost `10` |
| **Frontend** | Semantic HTML5, CSS3, Vanilla ES Modules | Unidirectional state-render pattern (`event -> state -> derive -> render()`) across `public/js/*.js`; local Three.js (`^0.187.0`) served via `/vendor/three*` |
| **Automated QA Tooling** | `node:test`, `pg-mem` `^3.0.14`, `playwright-core` `^1.65.2`, `axe-core` `^4.14.1` | In-memory PostgreSQL API test suite (`tests/api.test.js`), WCAG 2.1 A/AA scans (`tests/browser/a11y-scan.js`), keyboard navigation checks (`tests/browser/keyboard-check.js`), and PostgreSQL restart persistence checks (`tests/persistence-check.js`) |

### 1.3 System Architecture Flow

```mermaid
flowchart LR
    U["Browser Client<br/>(HTML + ES Modules)"] -->|"Same-origin HTTP + JSON<br/>Cookie: lablink.sid"| MW["Express App (server/app.js)<br/>Security Headers · 10kb JSON Limit<br/>Content-Type Guard (415) · Session"]
    MW -->|/api/login, /logout, /me| RA["Auth Router<br/>(server/routes/auth.js)"]
    MW -->|/api/equipment| RE["Equipment Router<br/>(server/routes/equipment.js)"]
    MW -->|/api/bookings| RB["Bookings Router<br/>(server/routes/bookings.js)"]
    RB --> VAL["Validation & State Rules<br/>(server/validation.js)"]
    RB --> AUTH["RBAC Middleware<br/>(server/middleware/auth.js)"]
    RA --> DB["PostgreSQL Pool & Tx Helper<br/>(server/db.js)"]
    RE --> DB
    RB -->|"FOR UPDATE row locks<br/>within transaction()"| DB
    MW -->|"connect-pg-simple"| SESS[("PostgreSQL: sessions")]
    DB --> TABLES[("PostgreSQL:<br/>users · equipment · bookings")]
```

### 1.4 Database Models & Constraints (`db/schema.sql`)

| Table | Key Columns | Constraints & Indexes |
|---|---|---|
| **`users`** | `id` (`SERIAL PK`), `name` (`VARCHAR(100)`), `email` (`VARCHAR(150)`), `password_hash` (`TEXT`), `role` (`VARCHAR(10)`), `created_at` (`TIMESTAMPTZ`) | `email UNIQUE`; `CHECK (role IN ('student', 'staff'))` |
| **`equipment`** | `id` (`SERIAL PK`), `name` (`VARCHAR(100)`), `category` (`VARCHAR(50)`), `lab_location` (`VARCHAR(100)`), `description` (`TEXT`), `under_maintenance` (`BOOLEAN DEFAULT false`) | Seeded with 8 items across 5 categories (`microcontrollers`, `electronics`, `sensors`, `cameras`, `laptops`) |
| **`bookings`** | `id` (`SERIAL PK`), `equipment_id` (`FK -> equipment`), `student_id` (`FK -> users`), `start_time` (`TIMESTAMPTZ`), `end_time` (`TIMESTAMPTZ`), `purpose` (`VARCHAR(300)`), `status` (`VARCHAR(10)`), `reject_reason` (`TEXT`), `decided_by` (`FK -> users`), `decided_at` (`TIMESTAMPTZ`), `created_at` (`TIMESTAMPTZ`) | `CHECK (char_length(purpose) BETWEEN 10 AND 300)`; `CHECK (status IN ('Pending', 'Approved', 'Rejected', 'Returned', 'Cancelled'))`; `CHECK (end_time > start_time)`; `CHECK (end_time - start_time <= INTERVAL '7 days')`; Indexes: `idx_bookings_equipment_time (equipment_id, start_time, end_time)` and `idx_bookings_status (status)` |
| **`sessions`** | Managed by `connect-pg-simple` | Auto-created at server startup (`createTableIfMissing: true` in `server/index.js`) |

### 1.5 Booking Lifecycle & Equipment Availability Logic

#### Booking Status State Machine (`server/validation.js`, `server/routes/bookings.js`)

```mermaid
stateDiagram-v2
    [*] --> Pending: "POST /api/bookings (student)"
    Pending --> Approved: "PATCH /status (staff)"
    Pending --> Rejected: "PATCH /status (staff + reason 3..300 chars)"
    Pending --> Cancelled: "PATCH /status (booking owner student)"
    Approved --> Returned: "PATCH /status (staff)"
    Rejected --> [*]
    Cancelled --> [*]
    Returned --> [*]
```

#### Key Business Rules Observed in Code
- **Derived Equipment Status (`server/routes/equipment.js`):** Equipment status is never persisted as a separate status string; it is computed per query via `STATUS_SQL` + `BUSY_JOIN`:
  1. `under_maintenance = true` $\rightarrow$ `'maintenance'` (highest precedence).
  2. Otherwise, any booking with `status = 'Approved' AND start_time <= now() AND end_time > now()` $\rightarrow$ `'booked'`.
  3. Otherwise $\rightarrow$ `'available'`.
  - *Important nuance:* A `Pending` booking covering `now()` does **not** set the catalog card to `'booked'`, although it **does** appear in `GET /api/equipment/:id`'s `upcoming` array and **does** block overlapping booking requests.
- **Overlap & Concurrency Control (`server/routes/bookings.js`):**
  - `POST /api/bookings` wraps validation, lock acquisition, overlap check, and insertion inside `transaction()`.
  - It executes `SELECT id, under_maintenance FROM equipment WHERE id = $1 FOR UPDATE` to serialize concurrent booking submissions targeting the same item.
  - Overlap predicate: `status IN ('Pending', 'Approved') AND start_time < $3 AND end_time > $2`. Touching boundary slots (`new.start_time === existing.end_time` or `new.end_time === existing.start_time`) are permitted (`201 Created`).
- **Validation Parity Note (`public/js/booking-form.js` vs `server/validation.js`):**
  - The client validates required dates, `end_time > start_time`, and `purpose` trimmed length (`10..300`), and sets `<input min="...">` to current local time.
  - Because `<form id="booking-form" novalidate>` disables native HTML5 form validation on submit, **future-start verification (`start > now`)** and the **7-day duration cap (`<= 7 * 24 * 3600 * 1000` ms)** are enforced exclusively on the server and surfaced via `400` field errors.

### 1.6 API Endpoint & Authorization Matrix

| Method | Endpoint | Auth / Role | Success | Error Responses |
|---|---|---|---|---|
| `GET` | `/health` | Public | `200 { ok: true }` | — |
| `POST` | `/api/login` | Public | `200` user object (no `password_hash`) | `400` missing fields, `401` invalid credentials |
| `POST` | `/api/logout` | Any (exempt from JSON header check) | `204` (clears `lablink.sid`) | `500` session store error |
| `GET` | `/api/me` | Logged in | `200` session user | `401` unauthenticated |
| `GET` | `/api/equipment` | Public | `200` catalog array | `400` search > 100 chars or invalid category |
| `GET` | `/api/equipment/:id` | Public | `200` item + `upcoming` bookings | `400` non-positive int ID, `404` not found |
| `POST` | `/api/bookings` | `student` | `201` + `Location` header | `400` field validation / missing item, `401`, `403`, `409` maintenance or overlap |
| `GET` | `/api/bookings/mine` | Logged in | `200` caller's bookings (`ORDER BY id DESC`) | `401` |
| `GET` | `/api/bookings` | `staff` | `200` bookings (`ORDER BY start_time`) | `400` unknown status, `401`, `403` |
| `PATCH` | `/api/bookings/:id/status` | `staff` (`Approved`/`Rejected`/`Returned`) or owner `student` (`Cancelled`) | `200` updated booking | `400` invalid ID/status/transition/reason, `401`, `403`, `404` |

---

## 2. Manual & Edge-Case QA Test-Case Suite

> **Test Execution Preconditions:**
> - Run against real PostgreSQL (`npm run db:setup -- --reset` followed by `npm start`) rather than `tests/mem-server.js` when testing the 7-day SQL `CHECK` constraint or `FOR UPDATE` row locking, because `tests/api.test.js` and `tests/mem-server.js` strip the PostgreSQL interval `CHECK` constraint for `pg-mem` compatibility.
> - Sample accounts from `db/seed.js`: `student@lablink.test`, `student2@lablink.test`, `staff@lablink.test`.
> - Seeded maintenance item: ID `4` (`Analog Oscilloscope`, `under_maintenance = true`).

### 2.1 Authentication, Session & Role-Based Access Control (RBAC)

| ID | Scenario | Preconditions & Inputs | Execution Steps | Expected Result | Automated Coverage |
|---|---|---|---|---|---|
| **TC-AUTH-01** | Case-insensitive email login & session regeneration | Seeded `student@lablink.test` | `POST /api/login` with `{ "email": "  STUDENT@LabLink.Test ", "password": "<valid>" }` | `200 OK`; returns `{ id, name, email, role }`; no `password_hash`; new `Set-Cookie: lablink.sid=...` (`HttpOnly`, `SameSite=Lax`) | Partial (`api.test.js` covers login & no hash) |
| **TC-AUTH-02** | Account enumeration resistance on login | Valid & non-existent emails | Submit wrong password for `student@lablink.test`, then submit `unknown@lablink.test` | Both return identical `401` with `{ "error": "Email or password is incorrect." }` | Partial (wrong password tested) |
| **TC-AUTH-03** | Non-string / whitespace-only login payload | Public client | `POST /api/login` with `{ "email": "   ", "password": 12345 }` | `400 Bad Request` with field errors for both `email` and `password` | Gap |
| **TC-AUTH-04** | Logout invalidates server session | Logged-in student cookie `C1` | Call `POST /api/logout` with `C1`, then call `GET /api/me` and `GET /api/bookings/mine` reusing `C1` | Logout returns `204` + clears cookie; subsequent requests with `C1` return `401` | Gap |
| **TC-AUTH-05** | Staff forbidden from creating student bookings | Logged in as `staff@lablink.test` | 1. Open `equipment.html?id=1` in UI.<br>2. Send direct `POST /api/bookings` with valid body. | 1. UI hides `#booking-form` and shows staff restriction note.<br>2. API returns `403` (`"Only students can do this."`) | Covered (`api.test.js`) |
| **TC-AUTH-06** | Student forbidden from staff queue & decisions | Logged in as `student@lablink.test` | 1. Navigate to `staff.html` in browser.<br>2. Send `GET /api/bookings` and `PATCH /api/bookings/:id/status` (`Approved`/`Rejected`/`Returned`). | 1. Client redirects to `index.html`.<br>2. API returns `403` on all endpoints | Covered (`api.test.js`) |
| **TC-AUTH-07** | Cross-student cancellation blocked (IDOR check) | Student A creates booking `#id` (`Pending`); Student B logs in | Student B sends `PATCH /api/bookings/:id/status` with `{ "status": "Cancelled" }` | `403 Forbidden` (`"You can only cancel your own bookings."`); booking remains `Pending` | Covered (`api.test.js`) |
| **TC-AUTH-08** | Staff attempts to cancel a student's booking | Student A creates booking `#id` (`Pending`); Staff logs in | Staff sends `PATCH /api/bookings/:id/status` with `{ "status": "Cancelled" }` | `403 Forbidden` (`"Only the student who made a booking can cancel it."`) | Gap |
| **TC-AUTH-09** | Client `sessionStorage` vs expired server cookie sync | Browser has `lablink-user` in `sessionStorage`, but session cookie deleted or server session expired | Open `my-bookings.html` or submit booking on `equipment.html?id=1` | Server returns `401`; `handleUnauthorized()` clears `sessionStorage` and redirects to `login.html?next=...` | Gap |

### 2.2 Equipment Catalog & Derived Availability (J1)

| ID | Scenario | Preconditions & Inputs | Execution Steps | Expected Result | Automated Coverage |
|---|---|---|---|---|---|
| **TC-CAT-01** | Combined search, category & `available=true` filters | Default 8 seeded items | `GET /api/equipment?search=oscilloscope&category=electronics&available=true` | `200 OK`; returns only `Digital Oscilloscope` (excludes `Analog Oscilloscope` under maintenance) | Covered (`api.test.js`) |
| **TC-CAT-02** | SQL `LIKE` wildcard literal escaping | Catalog seeded | `GET /api/equipment?search=%` and `GET /api/equipment?search=_` | `200 OK`; `%` returns `[]` (not all 8 items); `_` matches only items containing a literal underscore (none in seed -> `[]`) | Gap |
| **TC-CAT-03** | Search length boundary (`100` vs `101` chars) | Public client | Request `GET /api/equipment?search=<100 chars>` and `<101 chars>` | `100` chars -> `200 OK`; `101` chars -> `400` (`"Search text is too long (max 100 characters)."`) | Gap |
| **TC-CAT-04** | Unknown category & repeated query parameter handling | Public client | 1. `GET /api/equipment?category=robotics`<br>2. `GET /api/equipment?category=sensors&category=cameras` | 1. `400` (`Unknown category "robotics".`)<br>2. Verify behavior: Express turns repeated key into array -> `typeof category === 'string'` is false -> returns unfiltered `200` (known edge case) | Partial (unknown category covered) |
| **TC-CAT-05** | Equipment ID validation & 32-bit INT overflow | Public client | Request `GET /api/equipment/0`, `/abc`, `/-1`, `/1.5`, `/2147483648`, `/999` | `0`, `abc`, `-1`, `1.5`, `2147483648` -> `400`; `999` -> `404` | Partial (`abc` & `999` covered) |
| **TC-CAT-06** | `Pending` booking vs `Approved` booking catalog badge | Equipment `#3` has a `Pending` booking covering `now()` (seeded/inserted via DB) vs an `Approved` booking covering `now()` | 1. Query `GET /api/equipment` while `Pending` covers `now()`<br>2. Approve booking and re-query `GET /api/equipment` | 1. `status` remains `'available'` (and `upcoming` lists the `Pending` slot)<br>2. `status` transitions to `'booked'` and is excluded when `?available=true` | Gap |
| **TC-CAT-07** | Maintenance status precedence over active booking | Equipment `#3` has an active `Approved` booking covering `now()`; `under_maintenance` toggled to `true` in DB | Query `GET /api/equipment` and `GET /api/equipment/3` | Derived `status` is `'maintenance'` (not `'booked'`) | Gap |
| **TC-CAT-08** | Stale search request race condition in catalog UI | Open `index.html`; throttle network in DevTools | Type `"arduino"` (triggers slow request R1), immediately select category `"cameras"` (fast request R2) | `requestNo` guard discards late R1 response; UI displays only Cameras | Gap |

### 2.3 Double-Booking Prevention, Time Ranges & Validation (J2)

| ID | Scenario | Preconditions & Inputs | Execution Steps | Expected Result | Automated Coverage |
|---|---|---|---|---|---|
| **TC-BKG-01** | Valid booking creation & DB persistence | Logged-in student; equipment `#3`; `start = now + 24h`, `end = now + 27h`, `purpose` 21 chars | Submit via `equipment.html?id=3` or `POST /api/bookings` | `201 Created` with `Location: /api/bookings/:id`; `status: 'Pending'`; persists across server restart (`tests/persistence-check.js`) | Covered (`api.test.js`, `persistence-check.js`) |
| **TC-BKG-02** | Overlap matrix against `Pending` & `Approved` slots | Existing booking `[T+24h, T+28h]` (`Pending` or `Approved`) on equipment `#3` | Submit 5 separate requests:<br>a) Exact match `[T+24h, T+28h]`<br>b) Inside `[T+25h, T+27h]`<br>c) Enclosing `[T+23h, T+29h]`<br>d) Head overlap `[T+22h, T+25h]`<br>e) Tail overlap `[T+27h, T+30h]` | All 5 return `409 Conflict` with message specifying `pending` or `approved`; zero new rows written to `bookings` | Partial (tail overlap covered in `api.test.js`) |
| **TC-BKG-03** | Touching boundary slots (back-to-back reservations) | Existing booking `[T+24h, T+27h]` on equipment `#3` | Student 2 submits `[T+27h, T+29h]` and `[T+21h, T+24h]` | Both return `201 Created` (`start_time < $3 AND end_time > $2` treats exact equality as non-overlapping) | Partial (`T+27h` after-edge covered) |
| **TC-BKG-04** | Self-overlap vs multi-item concurrent booking | Student 1 has `Pending` booking on equipment `#3` for `[T+24h, T+27h]` | 1. Student 1 books equipment `#3` for `[T+25h, T+26h]`<br>2. Student 1 books equipment `#5` for `[T+25h, T+26h]` | 1. `409 Conflict` (cannot double-book same item)<br>2. `201 Created` (allowed to book a different item simultaneously) | Gap |
| **TC-BKG-05** | Re-booking slot freed by `Rejected`, `Cancelled`, or `Returned` | Booking on `#3` for `[T+40h, T+44h]` transitions to `Rejected`, another on `#5` to `Cancelled`, another on `#7` (`Approved`) to `Returned` | Submit new bookings for the exact same `[T+40h, T+44h]` slots | All three return `201 Created`; terminal statuses do not block availability | Gap |
| **TC-BKG-06** | Concurrent booking race condition (`FOR UPDATE` lock) | Real PostgreSQL running; equipment `#1` has no bookings in `[T+50h, T+53h]` | Fire 2 simultaneous `POST /api/bookings` (`Promise.all`) from Student 1 and Student 2 for `[T+50h, T+53h]` on `#1` | Exactly **one** returns `201 Created` and **one** returns `409 Conflict`; only 1 row exists in `bookings` | Gap (`pg-mem` cannot test real row lock contention) |
| **TC-BKG-07** | Equipment under maintenance blocked at UI & API | Equipment `#4` (`under_maintenance = true`) | 1. Open `equipment.html?id=4` as student.<br>2. Bypass UI via `POST /api/bookings` with `equipment_id: 4`. | 1. Form is hidden; maintenance notice displayed (Defect D-03 fix).<br>2. API returns `409 Conflict` | Covered (`api.test.js`, `keyboard-check.js`) |
| **TC-BKG-08** | Past start date, equal start/end, inverted range | Logged-in student; equipment `#1` | 1. `start = now - 1m`, `end = now + 2h`<br>2. `start = now + 2h`, `end = now + 2h`<br>3. `start = now + 5h`, `end = now + 3h` | 1. `400` (`fields.start_time`: `"Start must be in the future."`)<br>2. `400` (`fields.end_time`: `"End must be after the start."`)<br>3. `400` (`fields.end_time`: `"End must be after the start."`) | Partial (past start & inverted range covered) |
| **TC-BKG-09** | 7-day maximum duration boundary (PostgreSQL + JS parity) | Real PostgreSQL running; logged-in student | 1. Submit `end - start` = exactly `7 days` (`168 * 3600 * 1000` ms)<br>2. Submit `end - start` = `7 days + 1 minute` (via `equipment.html` UI and API) | 1. `201 Created` (both JS and PostgreSQL `CHECK` accept exact `<= 7 days`)<br>2. `400` (`fields.end_time`: `"A booking can be at most 7 days."`), highlighted in UI | Partial (8 days tested in `pg-mem` only; exact boundary & real PG `CHECK` untested) |
| **TC-BKG-10** | `purpose` trimming & boundary lengths (`9`, `10`, `300`, `301`) | Logged-in student; valid future dates | 1. `"   123456789   "` (15 raw, 9 trimmed)<br>2. `"0123456789"` (10 chars)<br>3. `"  " + "a".repeat(300) + "  "` (304 raw, 300 trimmed)<br>4. `"a".repeat(301)` | 1. `400` (`fields.purpose`)<br>2. `201 Created`<br>3. `201 Created` (trimmed 300-char string fits `VARCHAR(300)`)<br>4. `400` (`fields.purpose`) | Partial (`"short"` tested) |
| **TC-BKG-11** | Invalid `equipment_id` formats & non-existent ID | Logged-in student | Test `equipment_id`: `0`, `-1`, `1.5`, `"abc"`, `2147483648`, `999` | `0`, `-1`, `1.5`, `"abc"`, `2147483648` -> `400` (`Equipment id must be a positive whole number.`); `999` -> `400` (`This equipment does not exist.`) | Partial (`999` covered) |
| **TC-BKG-12** | Malformed/unparseable date strings | Logged-in student | Send `start_time: "not-a-date"`, `end_time: null` | `400` with `fields.start_time` (`"...not a valid date."`) and `fields.end_time` (`"...is required."`) | Gap |

### 2.4 Staff Review Workflow & State Transitions (J3)

| ID | Scenario | Preconditions & Inputs | Execution Steps | Expected Result | Automated Coverage |
|---|---|---|---|---|---|
| **TC-LIFE-01** | Approve `Pending` and record audit metadata | Booking `#id` in `Pending` | Staff clicks `Approve` on `staff.html` (or `PATCH /api/bookings/:id/status` `{ "status": "Approved" }`) | `200 OK`; `status = 'Approved'`; `reject_reason = null`; `decided_by = staff.id`; `decided_at` populated | Covered (`api.test.js`) |
| **TC-LIFE-02** | Reject `Pending` reason length bounds (`2`, `3`, `300`, `301` chars) | Booking `#id` in `Pending` | Staff calls `PATCH` with `status: 'Rejected'` and `reason` of `""`, `"ab"`, `"abc"`, `"a".repeat(300)`, `"a".repeat(301)` | `""`, `"ab"`, `301` chars -> `400`; `"abc"` & `300` chars -> `200`; `reject_reason` displayed in `my-bookings.html` | Partial (missing reason & valid reason covered) |
| **TC-LIFE-03** | Mark `Approved` as `Returned` (including early return) | Booking `#id` in `Approved` for `[now+1h, now+48h]` or active `[now-1h, now+5h]` | Staff clicks `Mark returned` in `Approved` tab | `200 OK`; `status = 'Returned'`; item immediately shows `available` in catalog and time slot becomes re-bookable | Partial (transition covered; early return slot release untested) |
| **TC-LIFE-04** | Invalid state transitions matrix | Bookings in `Pending`, `Approved`, `Rejected`, `Returned`, `Cancelled` | Attempt: `Pending -> Returned`, `Pending -> Pending`, `Approved -> Cancelled`, `Approved -> Rejected`, `Rejected -> Approved`, `Rejected -> Returned`, `Returned -> Approved`, `Cancelled -> Approved` | All return `400 Bad Request`; no DB mutation | Partial (`Approved -> Cancelled` & `Rejected -> Returned` covered) |
| **TC-LIFE-05** | Unknown booking ID & invalid status filter | Logged-in staff | 1. `PATCH /api/bookings/99999/status` `{ "status": "Approved" }`<br>2. `GET /api/bookings?status=Archived` | 1. `404 Not Found`<br>2. `400 Bad Request` (`Unknown status "Archived".`) | Gap |

### 2.5 Protocol, Security & UI Resilience

| ID | Scenario | Preconditions & Inputs | Execution Steps | Expected Result | Automated Coverage |
|---|---|---|---|---|---|
| **TC-SEC-01** | Content-Type enforcement (`415`) & JSON size limit (`413`) | API server running | 1. `POST /api/bookings` with `Content-Type: text/plain`<br>2. `POST /api/bookings` with valid JSON payload `> 10 KB` (e.g., 12 KB `purpose` field) | 1. `415 Unsupported Media Type`<br>2. `413 Payload Too Large` (`"Request body is too large."`) | Partial (`415` on `/api/login` covered) |
| **TC-SEC-02** | Malformed JSON error hiding (`400`) & 500 masking | API server running | Send `{bad-json` with `Content-Type: application/json` | `400 Bad Request` (`"Request body is not valid JSON."`), no stack trace leaked | Covered (`api.test.js`) |
| **TC-SEC-03** | Open-redirect prevention on `login.html?next=` | Browser on `login.html` | Visit `login.html?next=https://evil.example` and `login.html?next=//evil.example`, then log in as student | `safeNext` regex rejects external URLs; redirects to `index.html` | Gap |
| **TC-SEC-04** | Stored XSS safety in `purpose` and `reject_reason` | Student submits booking with `purpose: "<img src=x onerror=alert(1)> valid text"` | View booking on `staff.html` (and reject with `<script>alert(2)</script>`), then view on `my-bookings.html` | Raw strings rendered harmlessly as literal text via `textContent`; zero script execution | Gap |
| **TC-SEC-05** | WCAG 2.1 A/AA & keyboard-only operation | App running on real PostgreSQL | Run `node tests/browser/a11y-scan.js chrome` and `node tests/browser/keyboard-check.js chrome` | `0` axe-core violations across all 6 pages; skip link first, visible focus on all stops, keyboard student journey passes | Covered (`evidence/quality/`) |

---

## 3. Actionable, Non-Breaking Recommendations for Future Updates

All recommendations below are **additive or hardening improvements** that preserve existing API contracts, URL structures, and database data.

### 3.1 Security Hardening

1. **Add Rate Limiting on `POST /api/login` (`server/routes/auth.js`):**
   - *Observation:* Currently `POST /api/login` performs `bcrypt.compare` on every request without throttling or IP/email backoff, making credential-stuffing or CPU-exhaustion (bcrypt DoS) trivial.
   - *Recommendation:* Introduce an in-memory or Postgres-backed rate limiter (e.g., `express-rate-limit` capped at ~10–15 failed attempts per 15-minute window per IP/email) returning `429 Too Many Requests` without altering `200`/`400`/`401` shapes for legitimate requests.
2. **Require `application/json` (or `Origin` Check) on `POST /api/logout` (`server/app.js`, `public/js/api.js`):**
   - *Observation:* `server/app.js` line 44 explicitly exempts `req.path !== '/logout'` from the `application/json` CSRF guard because `logoutRequest()` in `public/js/api.js` sends `POST` with no body or `Content-Type` header.
   - *Recommendation:* Update `logoutRequest()` to send `{}` (`request('POST', '/api/logout', {})`) and remove the `/logout` exemption in `server/app.js`, giving `POST /api/logout` the same cross-site form-submission protection as all other mutating routes.
3. **Add `Content-Security-Policy` & Production `HSTS` Headers (`server/app.js`):**
   - *Observation:* `app.js` sets `X-Content-Type-Options`, `X-Frame-Options`, and `Referrer-Policy`, which is solid baseline protection, but omits `Content-Security-Policy` and `Strict-Transport-Security`.
   - *Recommendation:* When `NODE_ENV === 'production'`, emit `Strict-Transport-Security: max-age=31536000; includeSubDomains`. Gradually adopt a strict `Content-Security-Policy` (`default-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`) after moving the inline `<script type="module">` and `<style>` blocks in `public/landing.html` into external JS/CSS files.
4. **Verify Session Secret Strength & Session Sync on Protected Pages (`server/app.js`, `public/js/session.js`):**
   - *Observation:* `createApp` validates only truthiness of `SESSION_SECRET`; weak secrets (like short dev strings) would be accepted in `NODE_ENV=production`. Also, `requireUser()` checks `sessionStorage` synchronously without verifying the cookie via `GET /api/me`, which can leave UI state briefly stale if a session expires.
   - *Recommendation:* Enforce `sessionSecret.length >= 32` when `NODE_ENV === 'production'`, and perform a lightweight background `getMe()` sync on protected page boot (`my-bookings.html`, `staff.html`, `equipment.html`) to reconcile `sessionStorage` immediately if the cookie expired.

### 3.2 Data Integrity & Auditability

5. **Database-Level Exclusion Constraint for Overlap Prevention (`db/schema.sql`):**
   - *Observation:* Double-booking prevention currently relies on `SELECT ... FOR UPDATE` on `equipment` in `server/routes/bookings.js`. While effective for `POST /api/bookings`, any direct SQL insert, future batch script, or new endpoint bypassing that route could still insert overlapping active rows.
   - *Recommendation:* In PostgreSQL (via a future additive migration), enable `btree_gist` and add:
     ```sql
     ALTER TABLE bookings
       ADD CONSTRAINT no_overlapping_active_bookings
       EXCLUDE USING gist (
         equipment_id WITH =,
         tstzrange(start_time, end_time, '[)') WITH &&
       )
       WHERE (status IN ('Pending', 'Approved'));
     ```
     Notice `[)` (half-open interval) matches the existing touching-boundary logic (`start_time < $3 AND end_time > $2`) identically!
6. **Preserve Approval Audit History When Marking Returned (`db/schema.sql`, `server/routes/bookings.js`):**
   - *Observation:* Currently `PATCH /api/bookings/:id/status` overwrites `decided_by` and `decided_at` on `Returned` (`SET status = $2, reject_reason = $3, decided_by = $4, decided_at = now()`). If Staff A approves a booking and Staff B marks it returned, the record of who originally approved it and when is lost.
   - *Recommendation:* Add nullable `returned_by INT REFERENCES users(id)` and `returned_at TIMESTAMPTZ` columns (or an append-only `booking_audit_log` table) so approval metadata remains immutable after `Approved`.
7. **Reject Non-Scalar Query Parameters Explicitly (`server/routes/equipment.js`):**
   - *Observation:* Repeated query parameters (e.g., `?category=sensors&category=cameras`) are parsed by Express into an array, causing `typeof req.query.category === 'string'` to evaluate `false` and silently drop the filter.
   - *Recommendation:* Return `400 Bad Request` if `Array.isArray(req.query.search)` or `Array.isArray(req.query.category)`, making query validation strict and predictable.

### 3.3 Performance & Operational Readiness

8. **Add Targeted Partial & Composite Indexes (`db/schema.sql`):**
   - *Observation:* `idx_bookings_equipment_time` indexes all rows, including historical `Returned`, `Rejected`, and `Cancelled` bookings. Meanwhile, `GET /api/bookings/mine` filters on `student_id` and sorts by `id DESC` without an index on `student_id`.
   - *Recommendation:* Add:
     - `CREATE INDEX idx_bookings_active_window ON bookings (equipment_id, start_time, end_time) WHERE status IN ('Pending', 'Approved');` (keeps overlap and `BUSY_JOIN` scans fast as history grows).
     - `CREATE INDEX idx_bookings_student_id ON bookings (student_id, id DESC);` (accelerates `GET /api/bookings/mine`).
     - Optional `pg_trgm` GIN index on `equipment (name, description)` if the catalog grows past hundreds of items.
9. **Add Optional Pagination to Booking Lists (`server/routes/bookings.js`):**
   - *Observation:* `GET /api/bookings` and `GET /api/bookings/mine` return unbounded result sets. Over multiple academic terms, `GET /api/bookings?status=Returned` will grow linearly.
   - *Recommendation:* Support optional `?limit=` (default e.g. `100`, capped) and `?offset=` query parameters while preserving the default JSON array contract for existing clients.
10. **Cache Headers for Local Vendor Assets & Graceful Shutdown (`server/app.js`, `server/index.js`):**
    - *Observation:* `/vendor/three` and `/vendor/three-addons` serve static library files on every reload without `maxAge` caching, and `server/index.js` lacks `SIGINT`/`SIGTERM` handlers to close the HTTP server and `pg` pool (`getPool().end()`) cleanly.
    - *Recommendation:* Pass `{ maxAge: '7d' }` to `express.static` for `/vendor/three*` (and consider `compression()` middleware or proxy gzip for `three.module.js`), and add graceful `SIGTERM`/`SIGINT` shutdown hooks in `server/index.js`.
    - *Also note in `tests/api.test.js` vs `db/schema.sql`:* Consider adding a dedicated integration test suite or CI job targeting a real PostgreSQL container so the `CHECK (end_time - start_time <= INTERVAL '7 days')` constraint, `connect-pg-simple` session persistence, and `FOR UPDATE` concurrency locking are verified continuously alongside `pg-mem` unit runs.
