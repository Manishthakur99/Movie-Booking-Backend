# Movie Booking Backend

A Node.js and Express REST API for managing a movie catalogue, theatres, screenings, users, bookings, and payment records. MongoDB stores application data, JWTs authenticate protected requests, and a separate notification service receives email notification requests.

The application is organized as a modular backend running in one process. Its seven route groups share controllers, validation/authentication middleware, service modules, and Mongoose models.

> Payments are simulated inside this application. There is no payment gateway, actual charge, refund integration, or verified payment webhook. Seat counts and access controls also have important limitations described in [implementation limitations](#implementation-limitations).

## Contents

- [Capabilities](#capabilities)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Local setup](#local-setup)
- [Environment variables](#environment-variables)
- [Authentication and roles](#authentication-and-roles)
- [API reference](#api-reference)
- [End-to-end example](#end-to-end-example)
- [Booking and payment lifecycle](#booking-and-payment-lifecycle)
- [Notification integration](#notification-integration)
- [Development and verification](#development-and-verification)
- [Deployment and operations](#deployment-and-operations)
- [Implementation limitations](#implementation-limitations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Documentation scope](#documentation-scope)

## Capabilities

| Module | Implemented behavior |
| --- | --- |
| Authentication | Signup, signin, JWT verification, authenticated password change |
| User administration | Admin-only update of user role and/or approval status |
| Movies | Public catalogue browsing and filtering, privileged create/update/delete |
| Theatres | Public browsing, privileged management, associate/remove movies |
| Shows | Public screening search and privileged create/update/delete |
| Bookings | Calculate cost from show price, create bookings, list records, update bookings |
| Payments | Record a simulated payment, update booking status, reduce a show's seat count |
| Notifications | Submit theatre and booking messages to an external notification API |

There is no frontend, seat-selection map, real payment processing, automatic expiry worker, refund workflow, password-reset email flow, or API documentation UI in the repository.

## Technology stack

These versions come from the committed `package-lock.json` at the revision documented below. `package.json` uses version ranges; `npm ci` installs the locked dependency tree.

| Dependency | Locked version | Purpose |
| --- | --- | --- |
| Express | `5.3.0` | HTTP routing and server |
| Mongoose | `9.12.1` | MongoDB connection, schemas, queries, and document persistence |
| body-parser | `2.4.0` | JSON and URL-encoded request parsing |
| bcrypt | `6.0.0` | Password hashing and comparison |
| jsonwebtoken | `9.0.3` | JWT signing and verification |
| Axios | `1.21.1` | HTTP calls to NotifiService |
| dotenv | `18.0.10` | Local environment-file loading |
| nodemon | `3.1.14` | Development process restart |

Use **Node.js 22 or later** for the setup in this README. The locked Mongoose/MongoDB driver packages require at least Node.js `20.19.0`, while some transitive dependencies accept `20` or `>=22`, excluding `21`. The project itself does not declare an `engines` field or pin a runtime version.

The source uses CommonJS (`require`/`module.exports`) and runs directly in Node.js. MongoDB is an external service. NotifiService is a separate application and is needed for actual notification submission/delivery, rather than for the core database/API flows.

## Repository structure

```text
Movie-Booking-Backend/
├── controllers/
│   ├── auth.controller.js       # Signup, signin, password change
│   ├── booking.controller.js    # Booking HTTP handlers
│   ├── movie.controllers.js     # Movie HTTP handlers
│   ├── payment.controller.js    # Simulated payment and confirmation notification
│   ├── show.controller.js       # Screening HTTP handlers
│   ├── theatre.controller.js    # Theatre and movie-association handlers
│   └── user.controller.js       # User role/status administration
├── middlewares/
│   ├── auth.middlewares.js      # Request checks, JWT authentication, role gates
│   ├── booking.middlewares.js   # Booking request/status checks
│   ├── movie.middlewares.js     # Movie create-request checks
│   ├── payment.middlewares.js   # Payment request checks
│   ├── show.middlewares.js      # Show create/update checks
│   ├── theatre.middleware.js    # Theatre and association request checks
│   └── user.middlewares.js      # User update-request check
├── models/
│   ├── booking.model.js
│   ├── movie.model.js
│   ├── payment.model.js
│   ├── show.model.js
│   ├── theatre.model.js
│   └── user.model.js
├── routes/
│   ├── auth.routes.js
│   ├── booking.routes.js
│   ├── movie.routes.js
│   ├── payment.routes.js
│   ├── show.routes.js
│   ├── theatre.routes.js
│   └── user.routes.js
├── services/
│   ├── booking.services.js      # Booking persistence and cost calculation
│   ├── email.service.js         # HTTP notification submission
│   ├── movie.service.js
│   ├── payment.service.js       # Simulated payment and inventory changes
│   ├── show.service.js
│   ├── theatre.service.js
│   └── user.service.js
├── utils/
│   ├── constants.js             # Roles, states, HTTP status constants
│   └── responsebody.js          # Shared middleware response templates
├── .gitignore
├── index.js                    # Configure routes, connect DB, start server
├── package-lock.json
├── package.json
└── README.md
```

Create `.env` locally. Git ignores `.env`, `node_modules/`, and `.DS_Store`. The documented revision contains no `.env.example`, seed script, migration framework, automated tests, CI workflow, Dockerfile, Compose file, or standalone `LICENSE` file.

## Architecture

### Components

```mermaid
flowchart LR
    Client[API client]
    DB[(MongoDB)]
    Notifi[External NotifiService]

    subgraph Backend[Movie Booking Backend process]
        HTTP[Express and body-parser]
        Routes[Seven route groups]
        Middleware[Validation and JWT role checks]
        Controllers[Controllers]
        Services[Domain services]
        Models[Mongoose models]
        Email[Email HTTP adapter]

        HTTP --> Routes
        Routes --> Middleware
        Middleware --> Controllers
        Controllers --> Services
        Services --> Models
        Controllers -->|Selected theatre and payment events| Email
        Email -->|Resolve recipient| Models
    end

    Client --> HTTP
    Models <--> DB
    Email -->|POST notification with five-second timeout| Notifi
```

Public routes reach their controllers without JWT middleware. Protected routes verify a token and load its user from MongoDB. Some routes additionally check the user's current role.

The service layer handles persistence and domain operations. It is not fully uniform: some services return `{ err, code }`, while others throw that object. Most controllers account for their service's convention, but several do not; those inconsistencies affect HTTP responses and are documented below.

[`services/email.service.js`](services/email.service.js) is an HTTP adapter, despite its name. It looks up the recipient and posts a notification request. This backend does not open an SMTP connection.

### Startup

1. Import routes, controllers, services, and models.
2. Load `.env` using `dotenv.config()`.
3. Create the Express app and register URL-encoded/JSON body parsers.
4. Register all seven route groups.
5. Await `mongoose.connect(process.env.DB_URL)`.
6. Once connected, listen on `process.env.PORT`.

The HTTP server starts **after** the initial database connection succeeds. An initial database connection failure is logged and terminates the process with exit code `1`. There is no application-level connection retry loop.

The code supplies no default HTTP port. Set `PORT` explicitly. No route is defined for `/`, `/health`, or `/ready`.

### Model relationships

```mermaid
erDiagram
    USER ||--o{ THEATRE : owns
    USER ||--o{ BOOKING : creates
    THEATRE }o--o{ MOVIE : lists
    THEATRE ||--o{ SHOW : hosts
    MOVIE ||--o{ SHOW : screens
    THEATRE ||--o{ BOOKING : referenced_by
    MOVIE ||--o{ BOOKING : referenced_by
    BOOKING ||--o{ PAYMENT : referenced_by
```

These are logical document references, not database-enforced foreign keys. The payment relationship permits multiple documents structurally: the service checks for an existing payment, but the schema defines no unique booking index.

Bookings do not reference a `showId`. Both booking creation and payment processing identify a show using the combination of `theatreId`, `movieId`, and the exact `timing` string.

## Data model

All six schemas enable `{ timestamps: true }`, adding `createdAt` and `updatedAt`. Mongoose also provides `_id` and its default `__v` version key. Default collection names are `users`, `movies`, `theatres`, `shows`, `bookings`, and `payments`.

| Model | Fields and constraints |
| --- | --- |
| `User` | Required unique `name`; required unique `email` with regex validation, lowercase conversion, and trimming; required `password` with minimum length 8; required enum `userRole`, default `CUSTOMER`; required enum `userStatus`, default `APPROVED` |
| `Movie` | Required `name` with minimum length 2; required `description` with minimum length 5; required string-array `casts`; required `trailerUrl`, `releaseDate`, `director`, and `poster`; required `language`, default `English`; required `releaseStatus`, default `RELEASED` |
| `Theatre` | Required `name` with minimum length 5; optional `description` and `address`; required `city`, numeric `pincode`, and `owner` reference to User; array `movies` referencing Movie |
| `Show` | Required `theatreId` and `movieId` references, string `timing`, numeric `noOfSeats`, and numeric `price`; optional string `format` |
| `Booking` | Required `theatreId`, `movieId`, and `userId` references; required string `timing`, numeric `noOfSeats`, and numeric `totalCost`; enum `status`, default `PROCESSING` |
| `Payment` | Required `booking` reference, numeric `amount`, and enum `status`, default `PENDING` |

Important schema details:

- `releaseDate` and `timing` are strings. No date/time format, timezone, or future-show validation is implemented.
- Movie `releaseStatus` is a string with a default, not an enum. Values mentioned in comments are not an enforced list.
- Show price, seat counts, and booking totals have no schema-level minimum or integer validation. Request checks do not make all these values positive integers.
- Movie `poster` is required by the schema even though the create middleware does not check it.
- Passwords are hashed with bcrypt cost factor `10` in the User save hook; they are compared through `isValidPassword()`.
- User name/email uniqueness is declared through indexes. Duplicate-key failures are not consistently mapped to a friendly conflict response.
- No application-defined compound indexes, TTL indexes, cascades, or transaction boundaries are configured.

## Local setup

### Prerequisites

- Git.
- Node.js 22 or later and npm.
- MongoDB reachable from the backend.
- `curl` for the examples below.
- Optionally, `mongosh` to provision the first local administrator.
- Optionally, a running [NotifiService](https://github.com/Manishthakur99/NotifiService) for notification submission and email delivery.

### 1. Clone and install

```bash
git clone https://github.com/Manishthakur99/Movie-Booking-Backend.git
cd Movie-Booking-Backend
npm ci
```

Run application commands from the repository root so `dotenv` can find `.env`.

### 2. Start MongoDB

Use an existing local MongoDB service or a hosted deployment. For a dedicated local development instance with an installed `mongod` binary:

```bash
mkdir -p /tmp/movie-booking-mongodb
mongod --dbpath /tmp/movie-booking-mongodb --bind_ip 127.0.0.1 --port 27017
```

Run it in another terminal. This example uses temporary storage; choose a durable data directory for anything you need to retain. If another MongoDB instance uses port `27017`, connect to that instance or select a different port and adjust `DB_URL`.

No seeding or migration command is required to begin creating records. The configured database user needs appropriate permissions to access/create the application's collections and indexes.

### 3. Create `.env`

```dotenv
PORT=3000
DB_URL=mongodb://127.0.0.1:27017/movie_booking_db
JWT_SECRET=replace-with-a-long-random-secret
NOTI_SERVICE=http://localhost:3001
```

Generate a secret locally, then copy the result into `JWT_SECRET`:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Do not use the placeholder secret or commit `.env`.

### 4. Start the backend

```bash
npm start
```

The package script runs `npx nodemon index.js`. For direct execution without the file watcher:

```bash
node index.js
```

Expected application messages for the example environment:

```text
Connected to MongoDB
Server is running on http://localhost:3000
```

Check a public endpoint:

```bash
curl -i http://localhost:3000/mba/api/v1/movies
```

A new database normally returns `200` with an empty movie array. The show-list endpoint instead returns `404` when no shows match.

### 5. Provision the first local administrator

There is no admin seed command. For a controlled local environment, create a normal account first:

```bash
curl -i -X POST http://localhost:3000/mba/api/v1/auth/signup \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Local Administrator",
    "email": "admin@example.com",
    "password": "LocalAdminPassword123!"
  }'
```

Then explicitly promote that account in your local development database:

```bash
mongosh "mongodb://127.0.0.1:27017/movie_booking_db" --eval \
  'db.users.updateOne({email: "admin@example.com"}, {$set: {userRole: "ADMIN", userStatus: "APPROVED"}})'
```

Use your actual configured database URI if it differs. The sample password is only an illustrative local credential. Once an administrator exists, the authenticated user-administration endpoint can manage other accounts' roles/statuses.

Public signup also accepts `ADMIN` and `CLIENT` role requests, setting their status to `PENDING`. The current code does not enforce approval when signing in or authorizing those roles. Treat that as an access-control defect rather than an administrator provisioning policy.

## Environment variables

| Variable | Purpose | Default / behavior |
| --- | --- | --- |
| `PORT` | HTTP listener port | No application default; set explicitly |
| `DB_URL` | Full MongoDB connection URI | No default; database name belongs in the URI |
| `JWT_SECRET` | Token signing and verification secret | Must be set consistently; signin falls back to `secret`, but verification has no corresponding fallback |
| `NOTI_SERVICE` | Origin/base URL of the external notification service | No default; use a base such as `http://localhost:3001`, without the notifications path or a trailing slash |

The notification adapter appends `/notiservice/api/v1/notifications` to `NOTI_SERVICE`. It uses a hard-coded five-second Axios timeout.

Missing notification configuration does not prevent API startup. Attempts to submit notifications fail and are logged. There is no notification-disable flag or configurable retry policy.

`DB_NAME`, SMTP credentials, currency, booking timeout, request rate limits, and allowed browser origins have no environment controls in this backend. SMTP credentials belong to the separate notification service if you use it.

## Authentication and roles

### Token transport

Signin returns a JWT in `data.token`. Send it on protected routes using this exact header:

```http
x-access-token: YOUR_JWT
```

`Authorization: Bearer ...` is not read by the authentication middleware.

The token contains `email`, `id`, and `role` claims and expires after `1d`. Authentication verifies the token and loads the current user from MongoDB. Role middleware looks up the current database role rather than relying solely on the role claim.

### Roles and approval states

| Value | Intended use / current behavior |
| --- | --- |
| `CUSTOMER` | Default signup role; may create bookings and use authenticated booking/payment routes |
| `CLIENT` | Shares catalogue/theatre/show management permissions with ADMIN |
| `ADMIN` | Has CLIENT management access plus user administration and all-bookings listing |
| `APPROVED` | Default customer status |
| `PENDING` | Assigned to a signup requesting any non-customer role |
| `REJECTED` | Valid user status value |

Customers cannot request a non-`APPROVED` status during signup. Non-customer signup requests have their status overwritten to `PENDING`.

**Approval is not enforced:** neither signin nor the role gates reject users because their status is `PENDING` or `REJECTED`. An authenticated user with database role `ADMIN`/`CLIENT` can reach the corresponding role-gated routes regardless of that status.

### Current authentication responses

| Condition | HTTP behavior |
| --- | --- |
| Missing `x-access-token` | `403` |
| Invalid token raising `JsonWebTokenError` | `401` |
| Expired token raising `TokenExpiredError` | Currently `500` |
| Token refers to a missing user | `404` |
| Role gate fails | `401` |
| Unknown signin email | `404` |
| Incorrect signin password | `401` |

Password change requires an existing valid token plus `oldPassword` and `newPassword`. This is not a forgotten-password recovery endpoint. There is no logout/revocation endpoint or explicit invalidation of existing tokens after a password change.

## API reference

### Base URL

```text
http://localhost:3000/mba/api/v1
```

Send JSON using `Content-Type: application/json`. IDs below are MongoDB ObjectIds. The user-administration prefix is singular: **`/user`**, not `/users`.

Access notation:

- **Public**: no token required.
- **Auth**: a valid token and existing user are required.
- **Manager**: Auth plus `ADMIN` or `CLIENT` database role.
- **Admin**: Auth plus `ADMIN` database role.

These labels describe route middleware. Additional ownership checks, and places where ownership checks are missing, are described alongside the endpoints.

### Authentication and user administration

| Method | Path | Access | Input / result |
| --- | --- | --- | --- |
| `POST` | `/auth/signup` | Public | Required `name`, `email`, `password`; optional `userRole`, `userStatus`; creates user with `201` |
| `POST` | `/auth/signin` | Public | Required `email`, `password`; returns identity, status, and token with `200` |
| `PATCH` | `/auth/reset` | Auth | Required `oldPassword`, `newPassword`; updates password with `200` |
| `PATCH` | `/user/:id` | Admin | At least one of `userRole`, `userStatus`; returns updated user with `200` |

Passwords must satisfy the User schema's minimum length of 8. Some validation failures on password change currently become `500` rather than a normalized validation response.

User documents returned by signup, password change, and admin update currently include the hashed `password` field. Consumers should not display/store that field unnecessarily; remove it at the API serialization boundary before public use.

### Movies

| Method | Path | Access | Input / result |
| --- | --- | --- | --- |
| `POST` | `/movies` | Manager | Required `name`, `description`, nonempty `casts`, `trailerUrl`, `releaseDate`, `director`, and schema-required `poster`; optional `language`, `releaseStatus`; `201` |
| `GET` | `/movies` | Public | Optional exact `name` filter; array in `data`; `200` |
| `GET` | `/movies/:id` | Public | One movie; `200` |
| `PUT` | `/movies/:id` | Manager | Schema fields to update; `200` |
| `PATCH` | `/movies/:id` | Manager | Schema fields to update; `200` |
| `DELETE` | `/movies/:id` | Manager | Deleted movie in `data`; `200` |

PUT and PATCH call the same `findByIdAndUpdate()` service; PUT does not perform a full document replacement. Update validators are enabled. Movie ID get/update/delete operations explicitly return `400` for malformed IDs and `404` for missing records.

The name filter is exact matching, not text search or a partial/case-insensitive search. Lists are not paginated or explicitly sorted.

### Theatres

| Method | Path | Access | Input / result |
| --- | --- | --- | --- |
| `POST` | `/theatres` | Manager | Required `name`, `city`, `pincode`; optional `description`, `address`, `movies`; owner is assigned from authenticated user; `201` |
| `GET` | `/theatres` | Public | Optional exact `name`, `city`, `pincode` filters; `200` |
| `GET` | `/theatres/:id` | Public | One theatre; `200` |
| `PUT` | `/theatres/:id` | Manager | Update schema fields; `200` |
| `PATCH` | `/theatres/:id` | Manager | Update schema fields; `200` |
| `DELETE` | `/theatres/:id` | Manager | Service result wrapped in `data`; `200` |
| `PATCH` | `/theatres/:id/movies` | Manager | Required nonempty `movieIds` array and `insert`; `200` with movies populated |
| `GET` | `/theatres/:id/movies` | Public | Theatre projection containing name, address, and populated movies; `200` |
| `GET` | `/theatres/:theatreId/movies/:movieId` | Public | Boolean association result in `data`; `200` |

For the movie-association endpoint, use JSON boolean `insert: true` to add movies and `insert: false` to remove them. Addition uses `$addToSet`; removal uses `$pull`. The middleware checks that `insert` is present, but does not enforce its boolean type or verify that each movie document exists.

PUT and PATCH use the same update implementation. Manager role is checked, but theatre ownership is not checked for mutations. General theatre updates forward schema fields without an ownership-field allowlist.

### Shows

| Method | Path | Access | Input / result |
| --- | --- | --- | --- |
| `POST` | `/shows` | Manager | Required `theatreId`, `movieId`, `timing`, `noOfSeats`, `price`; optional `format`; `201` |
| `GET` | `/shows` | Public | Optional `theatreId` and `movieId` filters; `200`, or `404` when none match |
| `PATCH` | `/shows/:id` | Manager | Update timing, seats, price, or format; normal requests cannot change theatre/movie; `200` |
| `DELETE` | `/shows/:id` | Manager | Deleted show document; `200` |

The create service verifies that the theatre exists and lists the movie. There is no single-show GET route and no PUT route. There is no uniqueness constraint on `(theatreId, movieId, timing)`.

Use the exact stored timing string when booking. Price changes after a booking do not recalculate that booking's stored `totalCost`, while changing/deleting a show can prevent later payment from finding its matching screening.

### Bookings

| Method | Path | Access | Input / result |
| --- | --- | --- | --- |
| `POST` | `/bookings` | Auth | Required `theatreId`, `movieId`, `timing`, `noOfSeats`; authenticated user assigned to booking; calculated total; `201` |
| `GET` | `/bookings` | Auth | Bookings whose `userId` matches the authenticated user; `200` |
| `GET` | `/bookings/all` | Admin | All bookings; `200` |
| `GET` | `/bookings/:id` | Auth + owner check | One booking belonging to the caller; `200`, or `401` for a different owner |
| `PATCH` | `/bookings/:id` | Auth + status gate | Intended input is `status`; currently forwards the complete body to the update query; `200` |

Creation checks theatre/movie association, finds the matching show, and calculates:

```text
totalCost = requested noOfSeats × matching show's price
```

It does not check available capacity or reserve/decrement seats. The controller overwrites any submitted `userId` with the authenticated user and the service overwrites any submitted `totalCost` with its calculation. Other schema fields, including `status`, are not comprehensively allowlisted during creation.

Booking detail access has no admin exception: an administrator who does not own the booking also receives `401`; administrators can instead use the all-bookings endpoint.

For PATCH, customers are rejected only when a truthy `status` is present and differs from `CANCELLED`. There is no ownership check and no field allowlist, so this endpoint currently allows broader changes than status cancellation. Cancellation does not restore inventory or perform a refund.

### Payments

| Method | Path | Access | Input / result |
| --- | --- | --- | --- |
| `POST` | `/payments` | Auth | Required valid `bookingId` and positive numeric `amount`; returns the updated booking with `200` on simulated success |
| `GET` | `/payments` | Auth | Admin sees all payments; other users see payments linked to their own bookings; `200` |
| `GET` | `/payments/:id` | Auth | Payment with its booking populated; no ownership check; normal result `200` |

The amount must be a JSON number and match the booking total exactly. No currency or numeric denomination is defined by the API. The create route does not verify that the authenticated user owns the booking.

There is no checkout session, payment-provider credential, webhook/callback route, refund endpoint, or external verification of funds. A callback-validation function exists in middleware but is not mounted on a route.

**Response inconsistency:** payment detail lookup returns `{ err, code }` for an invalid/missing ID, but its controller wraps that object as a successful `200` response. For example, an invalid ID can produce `success: true` with `data: {"err":"Invalid payment ID","code":400}`.

### Response envelope and errors

Most successful responses follow this shape:

```json
{
  "success": true,
  "err": {},
  "message": "Operation-specific message",
  "data": {}
}
```

Signin specifically returns:

```json
{
  "success": true,
  "err": {},
  "message": "Successfully logged in",
  "data": {
    "email": "customer@example.com",
    "role": "CUSTOMER",
    "status": "APPROVED",
    "token": "YOUR_JWT"
  }
}
```

`data` can be a document, array, boolean, or service-result object. Most failures use `success: false` with an `err` string or per-field object, but the contract has exceptions:

- Expired/cancelled payment responses use `410`/`402` and omit the usual `message` property.
- Deleting a missing theatre can return `200` and `success: true`, with an error/code object inside `data`.
- Payment detail errors can be wrapped inside a successful `200`, as described above.
- Some middleware/service failures reach Express without a custom global error formatter, so an error response is not guaranteed to be JSON.
- Malformed ID handling varies by module; do not assume all malformed IDs return `400`.

Common HTTP codes are `200`, `201`, `400`, `401`, `403`, `404`, `422`, and `500`. The simulated payment flow additionally uses `410` for an expired booking and has a `402` branch for cancellation after its internal payment-failure check.

## End-to-end example

Use a development database. Start the backend and provision/sign in the local administrator described above. Copy the token from signin into `ADMIN_TOKEN`:

```bash
curl -sS -X POST http://localhost:3000/mba/api/v1/auth/signin \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@example.com","password":"LocalAdminPassword123!"}'

export API_BASE='http://localhost:3000/mba/api/v1'
export ADMIN_TOKEN='paste-admin-token-here'
```

### 1. Create a movie and theatre

```bash
curl -sS -X POST "$API_BASE/movies" \
  -H 'Content-Type: application/json' \
  -H "x-access-token: $ADMIN_TOKEN" \
  -d '{
    "name": "Orbit",
    "description": "A journey through space.",
    "casts": ["Example Actor"],
    "trailerUrl": "https://example.com/trailer",
    "releaseDate": "2026-12-01",
    "director": "Example Director",
    "poster": "https://example.com/poster.jpg",
    "language": "English"
  }'

curl -sS -X POST "$API_BASE/theatres" \
  -H 'Content-Type: application/json' \
  -H "x-access-token: $ADMIN_TOKEN" \
  -d '{"name":"Galaxy Cinema","city":"Delhi","pincode":110001,"address":"Example Road"}'
```

Copy the two returned `data._id` values:

```bash
export MOVIE_ID='paste-movie-id-here'
export THEATRE_ID='paste-theatre-id-here'
```

### 2. Associate the movie and create a screening

```bash
curl -sS -X PATCH "$API_BASE/theatres/$THEATRE_ID/movies" \
  -H 'Content-Type: application/json' \
  -H "x-access-token: $ADMIN_TOKEN" \
  -d "{\"movieIds\":[\"$MOVIE_ID\"],\"insert\":true}"

curl -sS -X POST "$API_BASE/shows" \
  -H 'Content-Type: application/json' \
  -H "x-access-token: $ADMIN_TOKEN" \
  -d "{\"theatreId\":\"$THEATRE_ID\",\"movieId\":\"$MOVIE_ID\",\"timing\":\"2026-12-01 18:00\",\"noOfSeats\":100,\"price\":250,\"format\":\"2D\"}"
```

The URLs above are illustrative catalogue strings, not real media assets. Timing is also an illustrative exact-match string.

### 3. Register and sign in a customer

```bash
curl -sS -X POST "$API_BASE/auth/signup" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Local Customer","email":"customer@example.com","password":"LocalCustomerPassword123!"}'

curl -sS -X POST "$API_BASE/auth/signin" \
  -H 'Content-Type: application/json' \
  -d '{"email":"customer@example.com","password":"LocalCustomerPassword123!"}'

export CUSTOMER_TOKEN='paste-customer-token-here'
```

### 4. Create a booking

```bash
curl -sS -X POST "$API_BASE/bookings" \
  -H 'Content-Type: application/json' \
  -H "x-access-token: $CUSTOMER_TOKEN" \
  -d "{\"theatreId\":\"$THEATRE_ID\",\"movieId\":\"$MOVIE_ID\",\"timing\":\"2026-12-01 18:00\",\"noOfSeats\":2}"
```

The default booking state is `PROCESSING`, and the calculated total is `500`. No seats have been deducted at this point. Save its ID:

```bash
export BOOKING_ID='paste-booking-id-here'
```

### 5. Complete the simulated payment

```bash
curl -sS -X POST "$API_BASE/payments" \
  -H 'Content-Type: application/json' \
  -H "x-access-token: $CUSTOMER_TOKEN" \
  -d "{\"bookingId\":\"$BOOKING_ID\",\"amount\":500}"

curl -sS "$API_BASE/bookings/$BOOKING_ID" \
  -H "x-access-token: $CUSTOMER_TOKEN"

curl -sS "$API_BASE/payments" \
  -H "x-access-token: $CUSTOMER_TOKEN"
```

Complete this step promptly after creation to avoid the application's payment-time expiry check. A successful request returns the booking with status **`SUCCESSFULL`**, creates a Payment with status `SUCCESS`, and changes the example show's remaining count from `100` to `98`.

The response confirms the application's simulated flow. It does not confirm an actual charge or email delivery.

## Booking and payment lifecycle

### State values

| Entity | States |
| --- | --- |
| Booking | `PROCESSING`, `CANCELLED`, `SUCCESSFULL`, `EXPIRED` |
| Payment | `PENDING`, `FAILED`, `SUCCESS` |

The booking success spelling **`SUCCESSFULL`** is intentional here because it is the literal value in `utils/constants.js`. Do not replace it with `SUCCESSFUL` or the payment value `SUCCESS` in clients.

### Payment processing order

```mermaid
sequenceDiagram
    participant C as Authenticated client
    participant A as Payment controller
    participant S as Payment service
    participant D as MongoDB
    participant N as Notification service

    C->>A: POST bookingId and amount
    A->>S: Process simulated payment
    S->>D: Load booking
    alt Booking is already SUCCESSFULL
        S-->>A: Forbidden error
        A-->>C: 403
    else Booking age crosses expiry threshold
        S->>D: Save booking as EXPIRED
        S-->>A: Expired booking
        A-->>C: 410
    else Eligible for local payment flow
        S->>D: Find show and existing payment
        Note over S,D: Validate amount against stored total
        S->>D: Create PENDING payment
        S->>D: Save reduced show seat count
        S->>D: Save booking as SUCCESSFULL
        S->>D: Save payment as SUCCESS
        S-->>A: Updated booking
        A->>N: Submit notification asynchronously
        A-->>C: 200 with updated booking
    end
```

The diagram shows the main success/expiry paths. Missing bookings/shows, wrong amounts, existing payment records, and persistence failures can stop processing at the corresponding check. A separate cancellation branch exists after the service's internal payment amount check, but normal amount mismatch is rejected earlier with `400`.

### Expiry semantics

Expiry is checked only when a payment is attempted. There is no timer or cron job that changes old `PROCESSING` bookings automatically.

The implementation calculates:

```javascript
const minutes = Math.floor((Date.now() - booking.createdAt) / 1000 / 60);
if (minutes > 5) {
  // Save EXPIRED and return the booking.
}
```

Because it floors elapsed minutes and compares with `> 5`, the effective threshold is **six elapsed minutes**, although the returned message says five minutes. An untouched old booking can remain `PROCESSING` indefinitely until another operation changes it.

### Inventory and consistency

- Seats are counted, not individually selected or held.
- Booking creation does not verify availability or reserve inventory.
- Payment subtracts the requested count from the current show document and clamps a negative result to zero. A booking can therefore succeed even when its requested seats exceed capacity.
- Show, booking, and payment saves are sequential operations without a transaction. A source comment describing them as atomic does not make them atomic.
- The existing-payment check is not protected by a unique index or atomic claim. Concurrent requests can race.
- The payment service rejects an already `SUCCESSFULL` booking, but does not require the booking to be `PROCESSING`. A recently cancelled booking can still complete payment.
- Cancellation does not return seats to the show, undo a payment record, or refund money.

These behaviors require changes before the backend can provide reliable real-world inventory and payment guarantees.

## Notification integration

[`services/email.service.js`](services/email.service.js) resolves a User by ID, then sends:

```http
POST {NOTI_SERVICE}/notiservice/api/v1/notifications
Content-Type: application/json
```

```json
{
  "subject": "Your booking is Successful",
  "recepientEmails": ["customer@example.com"],
  "content": "Booking confirmation text"
}
```

The spelling **`recepientEmails`** is required by the companion service's contract.

Events that submit notifications are:

| Event | Recipient |
| --- | --- |
| Theatre created | Authenticated theatre creator |
| Theatre details updated | Theatre owner |
| Movies added to/removed from a theatre | Theatre owner |
| Simulated booking payment succeeds | Booking user |

The controller calls are not awaited. Notification failures are caught/logged inside the adapter and do not roll back the booking/theatre operation. No notification retry, durable outbox, correlation ID, or delivery status is stored in this backend. A process exit can interrupt a submission.

For local integration, run [NotifiService](https://github.com/Manishthakur99/NotifiService) separately on the configured origin, with its own database and email credentials. Its email delivery is a separate step after notification creation; a booking response does not establish delivery.

## Development and verification

### Commands

| Command | Behavior |
| --- | --- |
| `npm ci` | Install the committed dependency tree |
| `npm start` | Run `npx nodemon index.js` |
| `node index.js` | Run directly without the development watcher |
| `npm test` | Print `Error: no test specified` and exit with status `1` |

There is no compile/build step, lint script, formatter configuration, automated test suite, or configured coverage report.

### Suggested manual smoke check

1. Start MongoDB and the backend with explicit environment variables.
2. Verify public movie/theatre listing and the empty-show `404` behavior.
3. Register/sign in a customer and provision a designated local administrator.
4. Confirm unauthenticated protected access returns `403` and a customer cannot create a movie.
5. Create a movie with `poster`, a theatre, their movie association, and a show.
6. Create a booking with an exact timing match; check the server-calculated total.
7. Submit a wrong payment amount and confirm rejection.
8. Complete the simulated payment; check booking/payment states and remaining seats.
9. Verify user-scoped listing and the admin all-bookings endpoint.
10. If running NotifiService, inspect its record and downstream delivery separately.

Use disposable local data and controlled recipient addresses. Repeating requests can create extra bookings or trigger additional notification submissions.

### Verification performed for this README

Dependencies installed successfully with `npm ci --ignore-scripts`. **36 API/data checks** were performed against an isolated MongoDB **9.0.4** instance using Node.js **26.12.1**. They covered all seven route groups, including signup/signin/password change, role gates, user updates, movie/theatre/show setup, booking totals, payment amount checks, status changes, inventory updates, expiry, and the access-control/response inconsistencies described above.

Axios notification submissions were replaced with a stub, and their payload and five-second timeout configuration were checked. **No real email was sent and no real payment was processed.** The verification did not establish external notification delivery, concurrency safety, sustained-load behavior, or compatibility across other runtime/database versions. No automated tests were added to the repository.

## Deployment and operations

### Running the current application

1. Check out the intended source revision and run `npm ci`.
2. Supply `PORT`, `DB_URL`, and a strong `JWT_SECRET` through the deployment environment or a protected `.env` file.
3. Configure a reachable `NOTI_SERVICE` origin if notifications are required.
4. Start `node index.js` under the deployment platform's process supervisor and restart policy.
5. Wait for the database connection and listener messages, then perform controlled API checks.
6. Provision administrative access deliberately and address the access-control/inventory gaps before serving untrusted users.

The repository provides no Docker image, deployment manifest, infrastructure definition, or hosted-service configuration. `NODE_ENV=production` does not introduce additional authorization checks, enable real payments, or change the notification integration.

Use ingress/network controls and TLS appropriate to the deployment. The application has no configured CORS policy, request rate limiter, security-header middleware, or application-specific request-size policy beyond parser defaults.

### Scaling and persistence

The backend stores users/bookings/payment records in MongoDB, but its payment flow is not concurrency-safe. Adding instances can increase races in duplicate-payment checks and inventory updates. Resolve those issues before treating horizontal scaling as safe.

Deletion does not cascade through related collections. Removing movies, theatres, or shows can leave references in bookings, payment records, and association arrays. Plan retention and referential-integrity behavior explicitly.

### Observability and lifecycle

- Logs use `console.log`, `console.warn`, and `console.error`; there are no structured request logs, tracing, metrics, or alert integrations.
- There are no dedicated health/readiness endpoints. A public catalogue query exercises the database but is not a purpose-built probe.
- No `SIGTERM`/`SIGINT` handlers drain requests, wait for notification submissions, or close MongoDB gracefully.
- No periodic worker expires bookings, reconciles payments, repairs partial writes, or retries notification failures.
- Sensitive records are not redacted uniformly. Review logging and response serialization before operating with real user information.

Useful monitoring would include database availability, request error rates, notification submission failures, negative/oversold inventory attempts, stale processing bookings, and inconsistencies between booking and payment state.

## Implementation limitations

These are findings in the documented source revision and proposed improvements, rather than existing capabilities.

| Area | Current behavior / impact | Recommended improvement |
| --- | --- | --- |
| Privileged signup | Public signup accepts privileged roles; pending/rejected status is not enforced | Separate role requests from granted roles and enforce approval during authentication/authorization |
| Object ownership | Booking PATCH and payment create/detail lack owner checks; catalogue managers are not restricted to their own theatres | Enforce resource-level authorization for each mutation/read |
| Booking field control | PATCH forwards the whole body, while the customer gate examines only a truthy status | Allowlist editable fields and validate state transitions server-side |
| Client-supplied creation fields | Several create paths forward schema fields directly, including booking status | Build explicit server-owned input objects |
| Inventory | No availability check/hold at booking time; payment clamps negative inventory | Use atomic conditional inventory updates and an explicit reservation/expiry policy |
| Payment authenticity | Local amount equality is treated as success | Integrate a provider and verify server-side payment outcomes before confirmation |
| Payment consistency | Multiple sequential saves and non-unique existing-payment checks | Add transactions where appropriate, unique constraints, idempotency, and reconciliation |
| Cancellation | Can mutate another user's booking and does not restore seats; cancelled bookings can still pay | Authorize cancellation and implement a defined state machine with inventory/refund handling |
| Expiry | Checked only on payment; effective threshold differs from the message | Define one deadline and enforce it consistently, with cleanup if required |
| Password serialization | User responses expose the hash | Return explicit public user DTOs/projections without password data |
| JWT configuration | Signing has a fallback secret while verification does not; expired tokens become `500` | Validate configuration at startup and normalize token errors to authentication failures |
| Input validation | Incomplete numeric/type/date checks and inconsistent malformed-ID handling | Use centralized request schemas and consistent client-error mapping |
| Error contract | Some services return errors that controllers wrap as success | Standardize thrown/returned errors and add a global JSON error formatter |
| Notification reliability | Unawaited best-effort HTTP calls, no durable retry | Persist an outbox/event with retries and observable outcomes |
| Schema relationships | No show-combination uniqueness or database foreign-key enforcement; no cascades | Add appropriate indexes and explicit reference/deletion rules |
| List scale | No pagination or explicit ordering on lists | Add stable ordering, pagination, and indexes based on query patterns |
| Operational support | No health endpoints, graceful shutdown, CI, or automated regression suite | Add lifecycle support and tests around authorization, state changes, and concurrency |

## Troubleshooting

| Symptom | Cause / action |
| --- | --- |
| No listener after startup | The app waits for MongoDB first; inspect `DB_URL`, credentials, network access, and connection logs |
| Unexpected listener behavior or port error | There is no default `PORT`; set it explicitly and check for a port already in use |
| Protected route says `No token provided` | Send `x-access-token`; a Bearer authorization header is not consumed |
| Signin succeeds but protected access fails | Confirm `JWT_SECRET` is set consistently; signin's fallback is not shared by verification |
| Expired token gives `500` | Current middleware does not specially handle `TokenExpiredError`; obtain a new token |
| CUSTOMER cannot create movies/theatres/shows | These routes require ADMIN or CLIENT |
| PENDING privileged user can manage catalogue | Approval status is not enforced; fix the authorization defect before public use |
| Movie creation returns `422` for poster | `poster` is schema-required even though middleware does not check it |
| Show creation says movie is unavailable | Associate the movie with the theatre before creating its show |
| Booking cannot find a show | Match theatre ID, movie ID, and timing exactly; timing is a string |
| Empty show list returns `404` | This is current service behavior; movie/theatre lists can return empty arrays instead |
| Payment returns `400` for amount | Send a positive JSON number matching stored `totalCost` exactly |
| Payment returns `410` | Its payment-time age check marked the booking expired; create a new booking |
| Payment returns `403` on retry | The booking is already `SUCCESSFULL`; no second normal payment is accepted |
| Payment ID errors return `200` | Controller wraps a returned service error inside `data`; inspect the documented inconsistency |
| Email does not arrive | Check `NOTI_SERVICE`, adapter error logs, the companion service's record, and its delivery configuration |
| Seats were not reserved on booking | Inventory changes only during simulated payment; creation performs no hold |
| Wrong user cannot GET a booking, but can PATCH it | Detail read and update use different authorization paths; missing update ownership enforcement is a defect |
| `npm test` fails immediately | The script is a placeholder; use manual verification or add a real test suite |
| `GET /` returns `404` | No root route exists; use `/mba/api/v1/...` |

## Contributing

1. Describe the intended behavior, particularly when changing roles, booking transitions, inventory, or the payment contract.
2. Keep changes focused and follow the existing CommonJS route/controller/service/model organization.
3. Update the README for route, schema, environment, and lifecycle changes.
4. Validate against disposable MongoDB data and a stubbed notification adapter or controlled recipients.
5. Report the checks performed and remaining limitations in the pull request; the existing `npm test` script is not a passing test gate.

Prioritize automated regression coverage for approval enforcement, owner checks, field allowlists, token expiry, payment idempotency, overselling, cancellation, expiry boundaries, partial writes, and error-envelope consistency.

## License

`package.json` declares the license as `ISC` and the author as Manish Thakur. A standalone license file is absent at the documented revision. Add the intended license text and copyright notice to establish a complete repository-level license notice.

## Documentation scope

This README describes [Manishthakur99/Movie-Booking-Backend](https://github.com/Manishthakur99/Movie-Booking-Backend) at commit [`6574bc0b90a0e329ca11bc695b21e74174138318`](https://github.com/Manishthakur99/Movie-Booking-Backend/tree/6574bc0b90a0e329ca11bc695b21e74174138318), reviewed on November 29, 2026. Statements about implemented behavior come from that source and the verification described above. Proposed improvements are identified separately.
