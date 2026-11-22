# Basic Online Skills Manager (BOSM)
 
BOSM is a web portal that CodeYourFuture (CYF) uses to coordinate **Basic Online Skills** courses. It tracks every course from the first request to completion, and connects the three groups involved:
 
| Role | Who they are | What they do in BOSM |
|---|---|---|
| **Commercial Partner** | Organisations that fund or request courses for their clients | Request new courses and track their status |
| **Outreach Partner** | Local organisations that host courses | Browse open opportunities, claim them, and add venue and contact details |
| **CYF Staff** | The CYF team | Run the pipeline: publish requests, confirm claims, mark courses running and completed, and manage partners, users and the audit log |
 
**Live app:** https://bosm.hosted.codeyourfuture.io
 
## How a course moves through BOSM
 
```mermaid
flowchart LR
    A[Commercial partner<br/>requests a course] --> B[request_pending]
    B -->|CYF staff: Publish| C[request_open]
    C -->|Outreach partner: Claim| D[request_claimed]
    D -->|CYF staff: Confirm| E[request_confirmed]
    E -->|CYF staff: Running| F[course_running]
    F -->|CYF staff: Complete| G[course_completed]
```
 
See [Course Lifecycle](#course-lifecycle) for the full details.
 
## Tech stack
 
| Area | Tools |
|---|---|
| Client | React 19, TypeScript, Vite, Tailwind CSS, React Router, Axios |
| Server | Node.js 24, Express 5, TypeScript, PostgreSQL (`pg`), Zod |
| Shared | `@bosm/shared` npm workspace with the enums used by both sides |
| Auth | Passwordless magic link, JWT in an httpOnly cookie, AWS SES for email |
| Testing | Vitest on both sides, Supertest (server), Testing Library (client) |
| API docs | Swagger UI at `/docs` on the server |
| Deployment | Docker images on CYF's Coolify |
 
## Contents
 
1. [Getting Started](#getting-started)
2. [Repository Structure](#repository-structure)
3. [Architecture](#architecture)
4. [Database Schema](#database-schema)
5. [Course Lifecycle](#course-lifecycle)
6. [Authentication](#authentication)
7. [API Reference](#api-reference)
8. [Frontend](#frontend)
9. [Testing and CI](#testing-and-ci)
10. [Deployment](#deployment)
11. [Contributing](#contributing)
12. [Glossary](#glossary)
## Design and prototypes
 
The user journeys were designed in Figma before development:
 
- [Commercial Partner prototype](https://www.figma.com/make/du3He66GOp6V2KLF6NAtUQ/Commercial-Partner-User-Journey?t=jp4eBfJFVN9VCzVd-1)
- [Outreach Partner prototype](https://www.figma.com/make/sJdd1T9QqUjHXSs4NWwQjS/Outreach-Partner-User-Journey?t=xcCGIw2Y7PiqTumD-1)
- [CYF Staff prototype](https://www.figma.com/make/1L5UjJkAyFvi52ZRiHj7qX/CYF-Staff-User-Journey?t=pdmH94EVYDZk5W7N-1)
---
 
## Getting Started
 
This page explains how to run BOSM on your own machine.
 
### Prerequisites
 
- **Node.js 24.22.3 or later** (the version is pinned in `.nvmrc`). Use [nvm](https://github.com/nvm-sh/nvm):
```bash
nvm install
nvm use
```
- **npm** (comes with Node)
- **PostgreSQL**, either installed locally or a development database your team gives you
- **Git**
### 1. Clone and install
 
BOSM is an **npm workspaces** monorepo. Install everything once, from the **repo root**:
 
```bash
git clone https://github.com/CodeYourFuture/Basic-Online-Skills-Manager.git
cd Basic-Online-Skills-Manager
nvm use
npm install
```
 
This installs the dependencies for `client`, `server` and `shared`, and links `@bosm/shared` into both apps.
 
### 2. Build the shared package
 
`@bosm/shared` is consumed as compiled JavaScript (`shared/dist`), so build it once after installing, and again whenever you change `shared/index.ts`:
 
```bash
npm run build -w shared
```
 
### 3. Set up a database
 
Create an empty Postgres database for development, then create the tables from the schema file:
 
```bash
psql "<your-database-url>" -f server/src/data/data-schema.sql
```
 
Then add some **fake** data so you can log in. Never use real people's details outside production.
 
```sql
INSERT INTO organisations (organisation_name, city, type, email_domain) VALUES
  ('dev cyf staff',  'London', 'cyf_staff',  'cyf-staff.example'),
  ('dev commercial', 'London', 'commercial', 'commercial.example'),
  ('dev outreach',   'London', 'outreach',   'outreach.example');
 
INSERT INTO users (email, organisation_id)
SELECT 'dev1@' || email_domain, id FROM organisations;
```
 
This gives you one login per role, for example `dev1@cyf-staff.example`.
 
### 4. Configure environment variables
 
#### Server: `server/.env`
 
```dotenv
DATABASE_URL=postgres://<user>:<password>@<host>:<port>/<database>
JWT_SECRET=<a long random string>
CLIENT_URL=http://localhost:5173
# PORT=3000          (optional, defaults to 3000)
# NODE_ENV=production (leave unset locally)
```
 
Generate a JWT secret with:
 
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```
 
Leave `NODE_ENV` unset locally. When it isn't `production`:
- the magic link is **printed in the server terminal** instead of emailed
- the database connection doesn't use SSL
- the session cookie works over plain `http://localhost`
#### Client: `client/.env`
 
```dotenv
VITE_API_BASE_URL=http://localhost:3000
```
 
Without this, the client falls back to the **production** API URL.
 
> Never commit `.env` files. They're already in `.gitignore`.
 
### 5. Run it
 
Use two terminals:
 
```bash
# Terminal 1
cd server
npm run dev        # http://localhost:3000
```
 
```bash
# Terminal 2
cd client
npm run dev        # http://localhost:5173
```
 
Check the server is up at http://localhost:3000/health. You should see `{"ok":true,"message":"Server is healthy"}`.
 
### 6. Log in
 
1. Open http://localhost:5173. You'll be redirected to `/login`.
2. Enter one of your fake users, for example `dev1@cyf-staff.example`.
3. Look in the **server terminal** for:
```
MAGIC LINK GENERATED FOR: dev1@cyf-staff.example
CLICK TO LOGIN: http://localhost:5173/verify?token=...
EXPIRES IN: 5 min
```
4. Open that link. You'll land on the dashboard for that user's role.
### Useful commands
 
| Where | Command | What it does |
|---|---|---|
| root | `npm install` | Install all workspaces |
| root | `npm run build -w shared` | Compile the shared package |
| `server/` | `npm run dev` | Start the API with auto-reload (`tsx watch`) |
| `server/` | `npm run build` | Compile to `server/dist` |
| `server/` | `npm run test` / `npm run test:run` | Tests in watch mode / once |
| `client/` | `npm run dev` | Start the Vite dev server |
| `client/` | `npm run build` | Type-check and build to `client/dist` |
| `client/` | `npm run test:run` | Build, then run the tests once |
| `client/` | `npm run lint` | Run ESLint |
| either | `npm run format` | Format the code with Prettier |
 
### API docs
 
With the server running, open http://localhost:3000/docs for the Swagger UI.
 
### Next steps
 
- [Repository Structure](#repository-structure) to find your way around the code
- [Contributing](#contributing) before you open your first pull request
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Repository Structure
 
BOSM is one repository with three npm workspaces: `client`, `server` and `shared`.
 
```
Basic-Online-Skills-Manager/
├── package.json          # Root: declares the workspaces
├── package-lock.json     # Root lock file used for installs and Docker builds
├── .nvmrc                # Node version (24.22.3)
├── .dockerignore         # Keeps node_modules, dist and .env out of Docker builds
├── .github/workflows/    # CI: server and client tests
├── client/               # React frontend
├── server/               # Express API
├── shared/               # @bosm/shared: enums used by both sides
├── docs/screenshots/     # Screenshots used in SCREENSHOTS.md
├── README.md
├── CONTRIBUTING.md
├── STRUCTURE.md
└── SCREENSHOTS.md
```
 
### `shared/`
 
```
shared/
├── index.ts         # OrganizationType and CourseStatus enums
├── package.json     # name: @bosm/shared, main: ./dist/index.js
└── tsconfig.json    # Compiles index.ts to dist/ (CommonJS + type declarations)
```
 
Both apps depend on it with `"@bosm/shared": "*"`, so a value like `CourseStatus.REQUEST_OPEN` means the same thing on the client and the server. See [Architecture](#the-shared-package).
 
### `server/`
 
```
server/
├── Dockerfile
├── package.json
├── tsconfig.json
├── vitest.config.ts
└── src/
    ├── index.ts              # Starts the server (reads .env, listens on PORT)
    ├── app.ts                # Express app: middleware, routes and role guards
    ├── api/                  # One file per endpoint handler
    ├── auth/
    │   ├── auth.router.ts    # /auth routes
    │   ├── auth.controller.ts# Request validation and responses
    │   └── auth.service.ts   # Token creation, verification and JWT
    ├── middleware/
    │   └── authMiddleware.ts # authorizeRole(): checks the JWT cookie and role
    ├── data/
    │   ├── connection.ts     # Postgres pool
    │   ├── data-schema.sql   # Table definitions
    │   └── dataType.ts       # TypeScript types for rows
    ├── constants/
    │   └── organisations.ts  # Organisation type helpers
    ├── lib/
    │   ├── email.ts          # Magic link email (AWS SES, or log locally)
    │   └── swagger.ts        # Swagger/OpenAPI config
    └── test/                 # Vitest + Supertest tests and helpers
```
 
| Folder | Rule of thumb |
|---|---|
| `api/` | One default-exported handler per file. Swagger reads the `@swagger` comments from this folder. |
| `auth/` | Everything about logging in. |
| `middleware/` | Code that runs before a handler, such as the role check. |
| `data/` | Database connection, schema and row types. |
| `lib/` | Server-only helpers. |
 
### `client/`
 
```
client/
├── Dockerfile
├── index.html
├── vite.config.ts            # Vite, Tailwind, licence file and test config
├── LicencesBuild.test.ts     # Checks the build generates the licence file
└── src/
    ├── main.tsx              # Mounts React with BrowserRouter
    ├── App.tsx               # All routes
    ├── index.css             # Tailwind and global styles
    ├── auth/authApi.ts       # Axios instance and auth API calls
    ├── components/           # Reusable UI (Sidebar, Layout, tables, modal, links)
    ├── pages/
    │   ├── home/             # Redirects to the right dashboard
    │   ├── login/            # Magic link request and verify pages
    │   ├── commercialPartner/
    │   ├── outreachPartner/
    │   └── cyfstaff/
    ├── lib/constants/        # Nav links, status colours, table styles
    ├── utils/                # formatDate, statusLabel
    ├── data/dataType.ts      # Client-side types (re-exports the shared enums)
    ├── assets/               # Logo and images
    └── test/setup.ts         # Testing Library setup
```
 
| Folder | Rule of thumb |
|---|---|
| `pages/` | A full screen, assembled from components. Grouped by role. |
| `components/` | Anything used on more than one page. |
| `lib/constants/` | Data that configures the UI but doesn't render anything. |
| `utils/` | Small pure functions. |
 
### Configuration files
 
| File | Purpose |
|---|---|
| `.nvmrc` | Pins the Node version for `nvm use` |
| `package.json` (root) | Declares the workspaces |
| `package-lock.json` (root) | Exact dependency versions for the whole repo |
| `tsconfig.json` | TypeScript settings for each workspace |
| `vitest.config.ts` / `vite.config.ts` | Test and build settings |
| `eslint.config.js` | Lint rules for the client |
| `Dockerfile` | How each app's production image is built. See [Deployment](#deployment). |
| `.dockerignore` (root) | Files Docker must never receive, such as `.env` |
| `.env` | Local secrets. Never committed. |
 
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Architecture
 
### Overview
 
```mermaid
flowchart LR
    U[Browser] -->|HTTPS| C[Client<br/>React app served by nginx]
    U -->|API calls with cookie| S[Server<br/>Express API]
    S --> DB[(PostgreSQL)]
    S -->|production only| SES[AWS SES<br/>magic link email]
    SH["@bosm/shared<br/>enums"] -.used by.-> C
    SH -.used by.-> S
```
 
- The **client** is a single-page React app. In production it's static files served by nginx.
- The **server** is an Express API. It holds all the business rules and is the only part that talks to the database.
- The **browser** calls the API directly. The session is a JWT stored in an **httpOnly cookie**, sent with every request (`withCredentials: true`).
- **`@bosm/shared`** holds the enums both sides must agree on.
### Request flow
 
Example: a CYF staff member opens the Request Pipeline.
 
```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Express app
    participant M as authorizeRole
    participant H as Handler
    participant D as PostgreSQL
 
    B->>A: GET /course-pipeline (cookie: token)
    A->>M: route guard
    M->>M: verify JWT (HS256, JWT_SECRET)
    M->>D: look up user, is_active, org type
    alt no token, invalid, expired or inactive
        M-->>B: 401 + redirectRoute "/login"
    else wrong role
        M-->>B: 403 + redirectRoute "/"
    else allowed
        M->>H: next() with req.user
        H->>D: SQL query
        D-->>H: rows
        H-->>B: 200 JSON
    end
```
 
On the client, an Axios interceptor in `authApi.ts` reads `redirectRoute` from a 401 or 403 response and sends the browser there.
 
### Server
 
- **Entry:** `index.ts` loads `.env` and starts `app.ts` on `PORT` (default 3000).
- **Global middleware** in `app.ts`:
  - `cors` allows only `CLIENT_URL` (default `http://localhost:5173`), with credentials
  - `express.json()` and `express.urlencoded()` parse request bodies
  - `cookie-parser` makes the session cookie available as `req.cookies.token`
  - `x-powered-by` is disabled
- **Routes:** each protected route is registered with `authorizeRole(<role>)` and a handler from `src/api/`. Auth routes are mounted under `/auth`. See [API Reference](#api-reference).
- **Validation:** request bodies are validated with **Zod**. Invalid input returns `400` with the first error message.
- **Writes use transactions:** every endpoint that changes data runs `BEGIN`, the change, an `audit_log` insert, then `COMMIT`. Any error runs `ROLLBACK`, so a change is never saved without its audit entry.
- **Errors:** unexpected errors are logged on the server and return a generic `500`, so internal details aren't sent to the browser.
### Database access
 
`data/connection.ts` creates a single `pg` connection pool from `DATABASE_URL`. The server won't start without it.
 
- In production (`NODE_ENV=production`) the pool uses SSL. Locally it doesn't.
- Handlers use parameterised queries (`$1`, `$2`), never string concatenation, to prevent SQL injection.
See [Database Schema](#database-schema) for the tables.
 
### The shared package
 
`shared/index.ts` defines two enums:
 
```ts
export enum OrganizationType {
  COMMERCIAL_PARTNER = "commercial",
  OUTREACH_PARTNER = "outreach",
  CYF_STAFF = "cyf_staff",
}
 
export enum CourseStatus {
  REQUEST_PENDING = "request_pending",
  REQUEST_OPEN = "request_open",
  REQUEST_CANCELLED = "request_cancelled",
  REQUEST_CLAIMED = "request_claimed",
  REQUEST_CONFIRMED = "request_confirmed",
  COURSE_RUNNING = "course_running",
  COURSE_COMPLETED = "course_completed",
}
```
 
How it's used:
- It's an npm workspace, linked into `node_modules/@bosm/shared`.
- It's compiled with `tsc` to `shared/dist` (CommonJS plus `.d.ts` types). `package.json` points `main` and `types` at `dist`.
- Plain Node can't run TypeScript `enum`s, so the **compiled** output is what the server uses at runtime.
- Both Dockerfiles build `shared` before building the app. See [Deployment](#deployment).
To add a value, edit `shared/index.ts`, run `npm run build -w shared`, and update anything that switches on the enum, such as the status colours in `client/src/lib/constants/statusStyles.ts`.
 
### Client
 
- **Routing:** `App.tsx` defines public routes (`/login`, `/verify`, `/`) and one protected section per role. See [Frontend](#frontend).
- **API calls:** a single Axios instance in `auth/authApi.ts` with `baseURL = VITE_API_BASE_URL` and `withCredentials: true`.
- **Session state:** after login, the user object (`id`, `email`, `orgType`, `organisationId`) is stored in `localStorage` under `user`. This only decides which pages and links to show. The server re-checks every request from the cookie.
- **Styling:** Tailwind CSS.
### Dates and time zones
 
- The server container runs with `TZ=UTC`, so timestamps and `DATE` values are handled in UTC all year.
- Calendar dates (`deadline`, `start_date`, `end_date`) are sent to the API as `YYYY-MM-DD` strings.
- The client shows dates as `DD/MM/YYYY` with `utils/formatDate.ts`, using the browser's local time zone. BOSM is used in the UK, so this means UK time.
- `formatDate.test.ts` covers UK summer time (BST) and another time zone.
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Database Schema
 
BOSM uses **PostgreSQL**. The full schema is in [`server/src/data/data-schema.sql`](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/server/src/data/data-schema.sql). All primary keys are UUIDs generated by `gen_random_uuid()` (from the `pgcrypto` extension).
 
### Relationships
 
```mermaid
erDiagram
    organisations ||--o{ users : "has"
    organisations ||--o{ courses : "requests (commercial_org_id)"
    organisations |o--o{ courses : "hosts (outreach_org_id)"
    users ||--o{ audit_log : "performs"
    users ||--o{ login_tokens : "has"
 
    organisations {
        uuid id PK
        text organisation_name UK
        text city
        text type
        text email_domain UK
        timestamptz created_at
    }
    users {
        uuid id PK
        text email UK
        uuid organisation_id FK
        boolean is_active
        timestamptz created_at
        timestamptz last_login_at
    }
    courses {
        uuid id PK
        text course_name
        uuid commercial_org_id FK
        uuid outreach_org_id FK
        text account_name
        text contract_name
        int trainee_target
        date deadline
        text city
        text status
        date start_date
        date end_date
        text venue_address
        text contact_name
        text contact_email
        text client_group_description
        text tech_level
        text goal
        text lunch_arrangement
        text expenses_notes
        text note
        timestamptz created_at
    }
    audit_log {
        uuid id PK
        uuid user_id FK
        text action
        text entity_type
        uuid entity_id
        timestamptz created_at
    }
    login_tokens {
        uuid id PK
        uuid user_id FK
        text token_hash UK
        timestamptz expires_at
        timestamptz used_at
        timestamptz created_at
    }
```
 
### Tables
 
#### `organisations`
 
Every partner, and CYF itself.
 
| Column | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `organisation_name` | TEXT | Required, unique. Stored in lowercase when created through the app. |
| `city` | TEXT | Required |
| `type` | TEXT | `commercial`, `outreach` or `cyf_staff` (`OrganizationType`) |
| `email_domain` | TEXT | Required, unique, for example `company.com` |
| `created_at` | TIMESTAMPTZ | Defaults to now |
 
#### `users`
 
People who can log in. A user's role comes from their organisation's `type`.
 
| Column | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `email` | TEXT | Required, unique. Used to log in. |
| `organisation_id` | UUID | References `organisations`. Set to NULL if the organisation is deleted. |
| `is_active` | BOOLEAN | Defaults to `true`. Inactive users can't log in, and their sessions stop working. |
| `created_at` | TIMESTAMPTZ | Defaults to now |
| `last_login_at` | TIMESTAMPTZ | Updated on each successful login |
 
#### `courses`
 
One row per course, from request to completion.
 
| Column | Type | Set by | Notes |
|---|---|---|---|
| `id` | UUID | | Primary key |
| `course_name` | TEXT | | Defaults to `Basic Online Skills` |
| `commercial_org_id` | UUID | Commercial partner | Required. References `organisations`. |
| `account_name` | TEXT | Commercial partner | Required |
| `contract_name` | TEXT | Commercial partner | Required |
| `trainee_target` | INTEGER | Commercial partner | Required, must be more than 0 |
| `deadline` | DATE | Commercial partner | Required |
| `city` | TEXT | Commercial partner | Required |
| `status` | TEXT | System and CYF staff | Defaults to `request_pending`. See [Course Lifecycle](#course-lifecycle). |
| `outreach_org_id` | UUID | Outreach partner (claim) | References `organisations`. NULL until claimed. |
| `start_date` | DATE | Outreach partner (claim) | |
| `end_date` | DATE | System | Set to start date + 21 days when claimed |
| `venue_address` | TEXT | Outreach partner (claim) | |
| `contact_name` | TEXT | Outreach partner (claim) | |
| `contact_email` | TEXT | Outreach partner (claim) | |
| `lunch_arrangement` | TEXT | Outreach partner (claim) | |
| `client_group_description` | TEXT | Outreach partner (claim) | Optional |
| `tech_level` | TEXT | Outreach partner (claim) | Optional |
| `goal` | TEXT | Outreach partner (claim) | Optional |
| `expenses_notes` | TEXT | Outreach partner (claim) | Optional |
| `note` | TEXT | Outreach partner (claim) | Optional |
| `created_at` | TIMESTAMPTZ | | Defaults to now |
 
Organisations referenced by a course can't be deleted (`ON DELETE RESTRICT`).
 
#### `audit_log`
 
A record of every change made through the app.
 
| Column | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `user_id` | UUID | Who made the change. References `users`. |
| `action` | TEXT | What happened (see below) |
| `entity_type` | TEXT | `course`, `organisation` or `user` |
| `entity_id` | UUID | The ID of the row that changed |
| `created_at` | TIMESTAMPTZ | When it happened |
 
Actions currently recorded:
 
| Action | Recorded when |
|---|---|
| `course_request.created` | A commercial partner requests a course |
| `course.claimed` | An outreach partner claims a course |
| `course.status_changed` | CYF staff change a course's status |
| `create_organisation` | CYF staff add a partner |
| `user.created` | CYF staff add a user |
| `Updated status to Active` / `Updated status to Inactive` | CYF staff activate or deactivate a user |
 
#### `login_tokens`
 
Single-use magic link tokens. See [Authentication](#authentication).
 
| Column | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `user_id` | UUID | References `users`. Deleted with the user. |
| `token_hash` | TEXT | SHA-256 hash of the token. The raw token is never stored. Unique. |
| `expires_at` | TIMESTAMPTZ | 5 minutes after creation |
| `used_at` | TIMESTAMPTZ | Set when the link is used. NULL means unused. |
| `created_at` | TIMESTAMPTZ | Defaults to now |
 
### Data rules
 
- **No real personal data outside production.** Development and staging databases use fake organisations and emails only.
- Dates without a time (`deadline`, `start_date`, `end_date`) use the `DATE` type. Moments in time use `TIMESTAMPTZ`.
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Course Lifecycle
 
Every course has a `status`, defined by the `CourseStatus` enum in `@bosm/shared`.
 
### Status flow
 
```mermaid
stateDiagram-v2
    [*] --> request_pending: Commercial partner requests a course
    request_pending --> request_open: CYF staff "Publish"
    request_open --> request_claimed: Outreach partner claims it
    request_claimed --> request_confirmed: CYF staff "Confirm"
    request_confirmed --> course_running: CYF staff "Running"
    course_running --> course_completed: CYF staff "Complete"
    course_completed --> [*]
```
 
### Who does what
 
| Step | Status after | Who | Where in the app | Endpoint |
|---|---|---|---|---|
| Request a course | `request_pending` | Commercial partner | Request New Course | `POST /commercial/requestedNewCourses` |
| Publish the request | `request_open` | CYF staff | Request Pipeline → course details → **Publish** | `PATCH /course/:id/status` |
| Claim the opportunity | `request_claimed` | Outreach partner | Find Opportunities → **Claim** | `POST /courses/:id/claim` |
| Confirm the claim | `request_confirmed` | CYF staff | Course details → **Confirm** | `PATCH /course/:id/status` |
| Start the course | `course_running` | CYF staff | Course details → **Running** | `PATCH /course/:id/status` |
| Finish the course | `course_completed` | CYF staff | Course details → **Complete** | `PATCH /course/:id/status` |
 
Every step writes an entry to the `audit_log`.
 
### Rules enforced by the server
 
- **New requests always start as `request_pending`.** The client can't choose the status.
- **Only open courses can be claimed.** Claiming fails with `409` if the course isn't `request_open` or already has an outreach partner.
- **Claiming sets the dates:** the outreach partner gives the start date, and the server sets `end_date` to start date + 21 days.
- **Staff can set** `request_open`, `request_confirmed`, `course_running` and `course_completed` through `PATCH /course/:id/status`. Any other value returns `400`.
- **`request_claimed` can only be reached by claiming.** Staff can't set it directly.
- `request_cancelled` exists in the enum and has a status colour, but no endpoint currently sets it. The Request Pipeline hides cancelled courses.
### Who can see a course
 
| Role | Can see |
|---|---|
| CYF staff | Every course |
| Commercial partner | Only courses their organisation requested |
| Outreach partner | Open opportunities (`request_open`), plus the courses their organisation hosts |
 
### Status colours
 
The badge colour for each status is set in `client/src/lib/constants/statusStyles.ts`. The label is the status with underscores replaced by spaces, for example `course running`.
 
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Authentication
 
BOSM has **no passwords**. Users log in with a **magic link** sent to their email. After that, a **JWT session token** in an **httpOnly cookie** proves who they are on every request.
 
### Login flow
 
```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant S as Server
    participant D as Database
    participant E as Email (AWS SES)
 
    U->>C: Enters email on /login
    C->>S: POST /auth/magic-link { email }
    S->>D: Find user by email
    alt user exists and is active
        S->>S: Create random token (32 bytes)
        S->>D: Save SHA-256 hash, expires in 5 min
        S->>E: Email link /verify?token=...
    end
    S-->>C: 200 "If an account exists, a link has been sent."
 
    U->>C: Clicks link → /verify?token=...
    C->>S: POST /auth/verify { token }
    S->>D: Find token by hash, check unused, not expired, user active
    S->>D: Mark token used, update last_login_at
    S-->>C: 200 + Set-Cookie: token=<JWT> (httpOnly)<br/>+ user + redirectRoute
    C->>C: Save user in localStorage
    C->>U: Go to the role's dashboard
```
 
### Step 1: Request a link
 
`POST /auth/magic-link` with `{ "email": "..." }`
 
- The email is validated with Zod, trimmed and lowercased. An invalid email returns `400`.
- **The response is always the same `200`** (`If an account exists, a link has been sent.`), whether or not the email exists or the user is active. This stops anyone discovering which emails are registered (email enumeration).
- If the user exists and is active, the server:
  1. creates a random 32-byte token
  2. stores only its **SHA-256 hash** in `login_tokens`, with `expires_at` = now + 5 minutes
  3. sends the raw token in a link: `${CLIENT_URL}/verify?token=<token>`
#### Where the link goes
 
| Environment | `NODE_ENV` | What happens |
|---|---|---|
| Local development | not `production` | The link is **printed in the server terminal** |
| Staging and production | `production` | The link is **emailed through AWS SES** (region `eu-west-1`, from `noreply@cyf.academy`) |
 
### Step 2: Verify the link
 
The `/verify` page reads the token from the URL and calls `POST /auth/verify` with `{ "token": "..." }`. The server also accepts `GET /auth/verify?token=...`.
 
The server hashes the token, finds it, and checks:
 
| Check | Error message (400) |
|---|---|
| Token exists and the user is active | `Invalid or expired link.` |
| `used_at` is NULL (not used before) | `Link has already been used.` |
| Less than 5 minutes old | `Link has expired.` |
 
If all checks pass, the server:
1. sets `used_at`, so the link can't be used again
2. updates the user's `last_login_at`
3. signs a **JWT** (valid for 24 hours) containing `id`, `email`, `orgType` and `organisationId`
4. sets it as a cookie called `token`
5. returns the user and a `redirectRoute`
The verify page uses a `useRef` guard so React Strict Mode doesn't send the single-use token twice in development.
 
#### Redirect after login
 
| Organisation type | `redirectRoute` | Lands on |
|---|---|---|
| `commercial` | `/commercial-partner` | Requested Courses |
| `outreach` | `/outreach-partner` | Find Opportunities |
| `cyf_staff` | `/cyf-staff` | Request Pipeline |
 
### The session cookie
 
| Setting | Production | Local | Why |
|---|---|---|---|
| `httpOnly` | yes | yes | JavaScript can't read the token, which protects it from XSS |
| `secure` | yes | no | HTTPS only in production. Localhost uses plain HTTP. |
| `sameSite` | `none` | `lax` | The client and API are on different subdomains in production |
| `maxAge` | 24 hours | 24 hours | Matches the JWT expiry |
 
The client sends the cookie automatically because Axios uses `withCredentials: true`. The server's CORS settings allow credentials only from `CLIENT_URL`.
 
### Protecting routes on the server
 
Every protected route uses `authorizeRole(role)` from `middleware/authMiddleware.ts`:
 
1. Reads `req.cookies.token`. If it's missing: `401`, `redirectRoute: "/login"`.
2. Verifies the JWT with `JWT_SECRET` (HS256 only). If it's invalid or expired: `401`, `redirectRoute: "/login"`.
3. **Looks the user up in the database** on every request. If the user is missing or inactive: `401`, `redirectRoute: "/login"`. This means deactivating a user takes effect immediately, even while their JWT is still valid.
4. Compares the organisation type with the required role. If it doesn't match: `403`, `redirectRoute: "/"`.
5. Puts the user on `req.user` (`id`, `email`, `orgType`, `organisationId`) and calls the handler.
Handlers also scope data to `req.user.organisationId`, so partners only see their own organisation's data. See [API Reference](#api-reference).
 
### Protecting routes on the client
 
- `ProtectedRoute` reads `user` from `localStorage`. With no user it redirects to `/login`. With the wrong role it redirects to `/`, and `HomePage` then sends the user to their own dashboard.
- The Axios interceptor follows the `redirectRoute` from any `401` or `403` response.
The client checks are for navigation only. **The server is the real security boundary**: changing `localStorage` doesn't give access to any data.
 
### Logout
 
`POST /auth/logout` clears the `token` cookie. The sidebar's **Logout** button calls it, removes `user` from `localStorage`, and goes to `/login`.
 
### Related settings
 
| Variable | Used for |
|---|---|
| `JWT_SECRET` | Signing and verifying session tokens. Must be long and random, and different in each environment. |
| `CLIENT_URL` | The link in the email, and the allowed CORS origin |
| `NODE_ENV` | `production` turns on email sending, the secure cookie and database SSL |
 
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## API Reference
 
All routes are defined in `server/src/app.ts` and `server/src/auth/auth.router.ts`. Handlers live in `server/src/api/`.
 
- **Base URL:** `http://localhost:3000` locally. In production, the backend URL is set in the client's `VITE_API_BASE_URL`.
- **Auth:** protected routes need the `token` cookie set at login. See [Authentication](#authentication).
- **Interactive docs:** Swagger UI at `/docs` on the server.
### Summary
 
| Method | Path | Role | Purpose |
|---|---|---|---|
| GET | `/` | Public | Welcome message |
| GET | `/health` | Public | Health check |
| GET | `/docs` | Public | Swagger UI |
| POST | `/auth/magic-link` | Public | Request a login link |
| POST | `/auth/verify` | Public | Verify a link and start a session |
| GET | `/auth/verify` | Public | Same, with `?token=` in the URL |
| POST | `/auth/logout` | Public | Clear the session cookie |
| GET | `/course-pipeline` | CYF staff | All active courses, grouped by status |
| GET | `/course-details/staff/:id` | CYF staff | Full details of any course |
| PATCH | `/course/:id/status` | CYF staff | Change a course's status |
| GET | `/organisations` | CYF staff | List organisations |
| POST | `/addPartner` | CYF staff | Create an organisation |
| GET | `/users` | CYF staff | List users |
| POST | `/partners/:id/users` | CYF staff | Add a user to an organisation |
| PATCH | `/users/:id/status` | CYF staff | Activate or deactivate a user |
| GET | `/audit-log` | CYF staff | All audit entries |
| GET | `/commercial-dashboard` | Commercial partner | Own organisation's courses |
| POST | `/commercial/requestedNewCourses` | Commercial partner | Request a new course |
| GET | `/course-details/commercial/:id` | Commercial partner | Details of an own course |
| GET | `/opportunities` | Outreach partner | Open courses to claim |
| POST | `/courses/:id/claim` | Outreach partner | Claim an open course |
| GET | `/outreach/courses` | Outreach partner | Courses own organisation hosts |
| GET | `/course-details/outreach/:id` | Outreach partner | Details of an open or own course |
 
### Common responses
 
| Status | Meaning | Body |
|---|---|---|
| `400` | Invalid input | `{ "error": "<first validation message>" }` |
| `401` | Not logged in, session expired, or user inactive | `{ "message": "...", "redirectRoute": "/login" }` |
| `403` | Logged in with the wrong role, or not the owner | `{ "message": "...", "redirectRoute": "/" }` from the role check, or `{ "error": "Forbidden" }` from an ownership check |
| `404` | Record not found | `{ "error": "... not found" }` |
| `409` | Conflict (duplicate, or course can't be claimed) | `{ "error": "..." }` |
| `500` | Unexpected server error (details are only logged) | `{ "error": "Internal Server Error" }` |
 
---
 
### Public and auth
 
#### `GET /health`
Returns `200` `{ "ok": true, "message": "Server is healthy" }`. Useful for uptime and deployment checks.
 
#### `POST /auth/magic-link`
Body: `{ "email": "user@example.com" }`
- `200` `{ "message": "If an account exists, a link has been sent." }`. Always the same response, to prevent email enumeration.
- `400` if the email is invalid.
#### `POST /auth/verify` and `GET /auth/verify?token=...`
Body (POST): `{ "token": "<raw token>" }`
- `200` `{ "message": "Authentication successful.", "user": { id, email, orgType, organisationId }, "redirectRoute": "/cyf-staff" }`, and sets the `token` cookie.
- `400` `{ "error": "Token is required." | "Invalid or expired link." | "Link has already been used." | "Link has expired." }`
#### `POST /auth/logout`
Clears the cookie. `200` `{ "message": "Logged out successfully" }`.
 
---
 
### CYF staff
 
#### `GET /course-pipeline`
All courses except cancelled ones, grouped by status and sorted by start date (no date last).
 
```json
{
  "request_pending": [ { "id": "...", "city": "London", "status": "request_pending", "deadline": "...", "start_date": null, "end_date": null, "created_at": "...", "commercial_org": "...", "outreach_org": null } ],
  "request_open": [],
  "request_claimed": [],
  "request_confirmed": [],
  "course_running": [],
  "course_completed": []
}
```
 
#### `GET /course-details/staff/:id`
`200` `{ "data": <course row + commercial_org + outreach_org> }`, or `404`.
 
#### `PATCH /course/:id/status`
Body: `{ "status": "request_open" | "request_confirmed" | "course_running" | "course_completed" }`
- `200` with the updated course. Writes `course.status_changed` to the audit log.
- `400` for any other status, `404` if the course doesn't exist.
#### `GET /organisations`
`200` array of `{ id, organisation_name, type, city, email_domain }`, sorted by name.
 
#### `POST /addPartner`
Body:
```json
{ "organisation_name": "Acme", "type": "commercial", "email_domain": "acme.com", "city": "London" }
```
- `type` must be `commercial`, `outreach` or `cyf_staff`.
- `email_domain` must be a bare domain (no `@` or `http://`).
- The name and domain are stored in lowercase.
- `201` `{ "organisation": { ... } }`. Writes `create_organisation` to the audit log.
- `409` if the name or domain already exists.
#### `GET /users`
`200` array of `{ id, email, organisation_name, is_active, last_login_at }`, sorted by organisation name.
 
#### `POST /partners/:id/users`
Body: `{ "email": "person@acme.com" }`. The organisation comes from the URL, never the body.
- `201` `{ id, email, organisation_id }`. Writes `user.created` to the audit log.
- `404` if the organisation doesn't exist, `409` if the email is already used.
#### `PATCH /users/:id/status`
Body: `{ "is_active": true | false }`
- `200` `{ "message": "User status updated and logged successfully" }`. Writes `Updated status to Active` or `Updated status to Inactive` to the audit log.
- `404` if the user doesn't exist.
- A deactivated user is blocked on their next request, even if their session hasn't expired.
#### `GET /audit-log`
`200` array of `{ id, user_id, user_email, action, entity_type, entity_id, created_at }`, newest first.
 
---
 
### Commercial partner
 
#### `GET /commercial-dashboard`
Courses requested by the user's own organisation, newest deadline first.
 
`200` `{ "data": [ { id, course_name, account_name, contract_name, trainee_target, deadline, city, status, start_date, end_date, outreach_partner } ] }`
 
#### `POST /commercial/requestedNewCourses`
Body:
```json
{ "account_name": "...", "contract_name": "...", "city": "London", "trainee_target": 20, "deadline": "2027-01-11" }
```
- `trainee_target` must be a positive whole number. `deadline` must be `YYYY-MM-DD`.
- The course is created as `request_pending` for the user's organisation.
- `201` with the new course. Writes `course_request.created` to the audit log.
#### `GET /course-details/commercial/:id`
`200` `{ "data": <course> }` only if the course belongs to the user's organisation. Otherwise `403`, or `404` if it doesn't exist.
 
---
 
### Outreach partner
 
#### `GET /opportunities`
All `request_open` courses, soonest deadline first.
 
`200` array of `{ id, city, trainee_target, status, deadline, commercial_org }`
 
#### `POST /courses/:id/claim`
Body:
```json
{
  "start_date": "2026-12-15",
  "venue_address": "...",
  "contact_name": "...",
  "contact_email": "contact@example.org",
  "lunch_arrangement": "...",
  "client_group_description": "optional",
  "tech_level": "optional",
  "goal": "optional",
  "expenses_notes": "optional",
  "note": "optional"
}
```
- Sets `outreach_org_id` to the user's organisation, `status` to `request_claimed`, and `end_date` to start date + 21 days.
- `201` on success. Writes `course.claimed` to the audit log.
- `404` if the course doesn't exist. `409` if it's already claimed or isn't `request_open`.
#### `GET /outreach/courses`
Courses hosted by the user's organisation, by start date.
 
`200` array of `{ id, course_name, partner_organisation, trainee_target, venue, start_date, end_date, status }`
 
#### `GET /course-details/outreach/:id`
`200` `{ "data": <course> }` if the course is `request_open` or hosted by the user's organisation. Otherwise `403`, or `404` if it doesn't exist.
 
---
 
### Documenting a new endpoint
 
Swagger reads `@swagger` comment blocks from `server/src/api/*.ts`. When you add an endpoint, add a comment block above the handler, and add a schema to `server/src/lib/swagger.ts` if it uses a new entity. The full guide is in [`server/src/api/README.md`](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/server/src/api/README.md).
 
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Frontend
 
The client is a React single-page app in `client/`. All routes are defined in `client/src/App.tsx`.
 
### Routes
 
| Path | Who | Page |
|---|---|---|
| `/login` | Everyone | Magic link login (`MagicLinkLogin`) |
| `/verify` | Everyone | Verifies the link from the email (`VerifyMagicLink`) |
| `/` | Everyone | Sends logged-in users to their dashboard, and others to `/login` (`HomePage`) |
| `/commercial-partner/requested-courses` | Commercial partner | Requested Courses |
| `/commercial-partner/request-new-course` | Commercial partner | Request New Course |
| `/outreach-partner/find-opportunities` | Outreach partner | Available Opportunities |
| `/outreach-partner/hosted-courses` | Outreach partner | My Hosted Courses |
| `/cyf-staff/request-pipeline` | CYF staff | Request Pipeline |
| `/cyf-staff/manage-partners` | CYF staff | Manage Partners |
| `/cyf-staff/manage-users` | CYF staff | Manage Users |
| `/cyf-staff/audit-log` | CYF staff | Audit Log |
 
`/commercial-partner`, `/outreach-partner` and `/cyf-staff` on their own redirect to the first page of that section.
 
#### How protection works
 
```
<Routes>
  /login, /verify, /                       public
  <Layout>                                 sidebar + page area
    <ProtectedRoute allowedRoles=[commercial]>  /commercial-partner/*
    <ProtectedRoute allowedRoles=[outreach]>    /outreach-partner/*
    <ProtectedRoute allowedRoles=[cyf_staff]>   /cyf-staff/*
```
 
`ProtectedRoute` reads the `user` saved in `localStorage` at login. See [Authentication](#protecting-routes-on-the-client).
 
### Pages by role
 
#### Login
 
- **Login** (`/login`): one email field and a **Send Login Link** button. After sending, it shows **Check your inbox**. The link is emailed in production, or printed in the server terminal locally.
- **Verify** (`/verify?token=...`): verifies the token, saves the user, and redirects to the dashboard. It shows an error and a link back to login if the token is missing, used or expired.
![Login page](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/docs/screenshots/Login.png?raw=true)
 
#### Commercial partner
 
| Page | What it does | API |
|---|---|---|
| **Requested Courses** | Table of the organisation's course requests, with status and dates | `GET /commercial-dashboard` |
| **Request New Course** | Form: account name, contract name, city, trainee target, deadline | `POST /commercial/requestedNewCourses` |
 
![Requested Courses](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/docs/screenshots/Requested%20Courses.png?raw=true)
 
#### Outreach partner
 
| Page | What it does | API |
|---|---|---|
| **Available Opportunities** | Open courses to browse, with a **Claim** form for venue, start date, contact and other details. The end date is calculated as start date + 21 days. | `GET /opportunities`, `POST /courses/:id/claim` |
| **My Hosted Courses** | Courses the organisation has claimed, with venue, dates and status | `GET /outreach/courses` |
 
![Available Opportunities](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/docs/screenshots/Available%20Opportunities.png?raw=true)
 
#### CYF staff
 
| Page | What it does | API |
|---|---|---|
| **Request Pipeline** | Courses grouped by status. **View details** opens a modal with all fields and the next action: **Publish**, **Confirm**, **Running** or **Complete**. | `GET /course-pipeline`, `GET /course-details/staff/:id`, `PATCH /course/:id/status` |
| **Manage Partners** | Searchable table of organisations (by name, city, type or domain), plus a form to add a partner | `GET /organisations`, `POST /addPartner` |
| **Manage Users** | Searchable table of users (by organisation, email or status), a form to add a user to an organisation, and an **Active / Inactive** dropdown on each row | `GET /users`, `POST /partners/:id/users`, `PATCH /users/:id/status` |
| **Audit Log** | Every recorded action: who, what, which record, and when | `GET /audit-log` |
 
![Request Pipeline](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/docs/screenshots/CYF%20dashboard.png?raw=true)
 
More screenshots are in [`SCREENSHOTS.md`](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/SCREENSHOTS.md).
 
### Shared components
 
| Component | Where | Purpose |
|---|---|---|
| `Layout` | `components/Layout/` | Sidebar on the left, page content on the right |
| `Sidebar` | `components/Sidebar/` | CYF logo, the nav links for the user's role, Licences and Privacy links, the user's email and **Logout** |
| `ProtectedRoute` | `components/ProtectedRoute.tsx` | Role-based route guard |
| `PageHeader` | `components/PageHeader.tsx` | Page title and description |
| `DataTable` | `components/DataTable.tsx` | Generic table driven by a column list |
| `CYFStaffTable` | `components/CYFStaffTable/` | Table used for each status group in the pipeline |
| `CourseCount` | `components/CourseCount/` | Count shown next to each status group |
| `CourseDetailsModal` | `components/CourseDetailsModal/` | Course details and staff action buttons |
| `LicencesLink` | `components/LicencesLink.tsx` | Opens `/third-party-licences.txt` |
| `PrivacyLink` | `components/PrivacyLink.tsx` | Opens the CYF privacy policy |
 
### Navigation links
 
The sidebar links come from `client/src/lib/constants/navLinks.ts`. The sidebar only shows links that start with the user's role path, such as `/cyf-staff/`. To add a page:
 
1. Create the page in `pages/<role>/` and export it from that folder's `index.ts`.
2. Add a `<Route>` inside the right role section in `App.tsx`.
3. Add an entry to `navLinks.ts`.
### Helpers and constants
 
| File | Purpose |
|---|---|
| `auth/authApi.ts` | The Axios instance (`baseURL` from `VITE_API_BASE_URL`, `withCredentials: true`), the 401/403 redirect interceptor, and the login, verify and logout calls |
| `utils/formatDate.ts` | Formats a date as `DD/MM/YYYY` in the browser's local time zone |
| `utils/statusLabel.ts` | Returns the badge style and readable text for a status |
| `lib/constants/statusStyles.ts` | Tailwind classes for each course status badge |
| `lib/constants/userOrPartnerStatusStyles.ts` | Badge styles for active and inactive users and partners |
| `lib/constants/tableHeaderStyle.ts` | Shared table header classes |
| `data/dataType.ts` | Client types, and a re-export of the shared enums |
 
### Licences and privacy
 
- `vite build` generates **`third-party-licences.txt`** in `dist/` (configured in `vite.config.ts` under `build.license`). It lists the licences of every library in the bundle. The sidebar's **Licences** link opens it, and `LicencesBuild.test.ts` checks it's generated.
- The sidebar's **Privacy** link opens CYF's privacy policy at https://codeyourfuture.io/privacy-policy/.
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Testing and CI
 
Both apps use **Vitest**. The server adds **Supertest** for HTTP tests, and the client adds **Testing Library** with **jsdom**.
 
### Running tests locally
 
#### Server
 
```bash
cd server
npm run test       # watch mode, re-runs on save
npm run test:run   # run once
```
 
- Config: `server/vitest.config.ts` (Node environment, globals on).
- The config sets a fixed test `JWT_SECRET`, so no real secret is needed.
- **No database is needed.** Tests mock `pg` with `vi.mock("../data/connection")`.
#### Client
 
```bash
cd client
npm run test       # build, then watch mode
npm run test:run   # build, then run once
```
 
- Config: the `test` section of `client/vite.config.ts` (jsdom, globals, setup file `src/test/setup.ts`).
- Both scripts run `npm run build` first, because `LicencesBuild.test.ts` checks the generated `dist/third-party-licences.txt`.
### What's covered
 
#### Server (`server/src/test/`)
 
| Test file | Covers |
|---|---|
| `app.test.ts` | `/`, `/health` and unknown routes (404) |
| `auth.router.test.ts` | Magic link request and verify: validation, errors, expired and used links |
| `getCoursePipeline.test.ts` | Pipeline grouping by status |
| `updateCourseStatus.test.ts` | Allowed transitions, validation, 404, audit entry, releasing the client on error |
| `requestNewCourse.test.ts` | Validation, forced `request_pending`, organisation taken from the token |
| `claimOpportunity.test.ts` | Claim rules: outreach only, course must exist, be open and not already claimed |
| `getAvailableOpportunities.test.ts`, `outreachCourses.test.ts` | Outreach lists |
| `getCommercialDashboard.test.ts` | Commercial list scoped to the organisation |
| `getStaffCourseDetails.test.ts`, `getCommercialCourseDetails.test.ts`, `getOutreachCourseDetails.test.ts` | Course details and ownership checks |
| `addPartner.test.ts`, `getOrganisations.test.ts` | Partners, including duplicate handling (409) |
| `addUserToPartner.test.ts`, `getUsers.test.ts`, `updateUserStatus.test.ts` | Users and activation |
| `getAuditLog.test.ts` | Audit log listing |
 
Many tests deliberately simulate a database failure to check the `500` response, so you'll see logged errors like `Database error: Error: DB down` in the output. That's expected.
 
**Test helpers** (`server/src/test/helpers/`):
 
| Helper | Purpose |
|---|---|
| `mockQueries.ts` → `withMockedQueries()` | Fakes database replies by **matching the SQL text**, not call order. It fails if an unexpected query runs, or an expected one doesn't. |
| `mockAuth.ts` → `mockAuthUserLookup()` | Fakes the user lookup done by `authorizeRole`, with a default staff user |
| `testSecret.ts` | The JWT secret used in tests. Must match `vitest.config.ts`. |
 
#### Client (`client/src/**/*.test.tsx`)
 
| Test file | Covers |
|---|---|
| `App.test.tsx` | The app renders |
| `pages/login/MagicLinkLogin.test.tsx` | Login form, loading state and errors |
| `pages/login/VerifyMagicLink.test.tsx` | Verify success, failure and missing token |
| `pages/outreachPartner/OutreachDashboard.test.tsx` | Opportunities list |
| `components/LicencesLink.test.tsx`, `components/PrivacyLink.test.tsx` | Footer links |
| `utils/formatDate.test.ts` | Date formatting, including UK summer time (BST) and another time zone |
| `LicencesBuild.test.ts` | The build generates the licence file |
 
### Continuous integration
 
Two GitHub Actions workflows in `.github/workflows/` run on every **pull request into `main` or `staging`**, and on every **push to `staging`**:
 
| Workflow | File | Steps |
|---|---|---|
| **Server Tests** | `test.yml` | Node 24 → `npm ci` in `server/` → `npx vitest run` |
| **Client Tests** | `client-test.yml` | Node 24 → `npm ci` in `client/` → `npm run test:run` (build + tests) |
 
A pull request should only be merged when both workflows pass.
 
### Writing tests
 
- Put server tests in `server/src/test/`, named after the handler (`<handler>.test.ts`).
- Mock the database. Never connect to a real one in tests.
- Prefer `withMockedQueries()` over chains of `mockResolvedValueOnce`, so tests don't break when query order changes.
- For write endpoints, test the success path, validation errors, and that a database error triggers `ROLLBACK` and releases the client.
- Put client tests next to the component (`Component.test.tsx`), and test what the user sees and does.
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Deployment
 
BOSM runs as **two Docker containers** on CYF's **Coolify** platform: one for the client and one for the server, each with a PostgreSQL database.
 
```mermaid
flowchart LR
    subgraph Coolify
        FE[Frontend app<br/>client/Dockerfile<br/>nginx, port 8080]
        BE[Backend app<br/>server/Dockerfile<br/>Node, port 3000]
        DB[(PostgreSQL)]
    end
    GH[GitHub repo] -->|build from repo root| FE
    GH -->|build from repo root| BE
    BE -->|internal network| DB
    BE -->|production email| SES[AWS SES]
```
 
### Environments
 
| Environment | Branch | Database | Data |
|---|---|---|---|
| **Production** | `main` | Production database | Real users and courses |
| **Staging** | `staging` | Separate staging database | Fake organisations and users only |
| **Local** | any | Your own development database | Fake data only |
 
- **Production URL:** https://bosm.hosted.codeyourfuture.io
- Staging runs on a separate Coolify server from production, so testing never touches real data.
- Environment-specific values (URLs, secrets, database connections) live in **Coolify environment variables**, never in the code. The same code runs in every environment.
### Docker images
 
Both Dockerfiles are **multi-stage** and must be built from the **repo root**, because they need the `shared/` workspace as well as their own folder.
 
#### Server (`server/Dockerfile`)
 
| Stage | What happens |
|---|---|
| **builder** (`node:24-alpine`) | Copies the root, `shared` and `server` package files → `npm ci` → copies the source → builds `shared`, then `server` |
| **production** (`node:24-alpine`) | Sets `TZ=UTC` → installs production dependencies only → copies `shared/dist` and `server/dist` from the builder → runs as the non-root `node` user → `node dist/index.js` on port 3000 |
 
#### Client (`client/Dockerfile`)
 
| Stage | What happens |
|---|---|
| **builder** (`node:24-alpine`) | Copies the root, `shared` and `client` package files → `npm ci` → copies the source → takes `VITE_API_BASE_URL` as a build argument → builds `shared`, then `client` |
| **production** (`nginx:1.27-alpine`) | Copies only `client/dist` → nginx on port 8080, with every route falling back to `index.html` for client-side routing → runs as the non-root `nginx` user |
 
The final client image contains only static files: no Node, no source code and no secrets.
 
#### `.dockerignore`
 
The root `.dockerignore` keeps `node_modules`, `dist`, `coverage`, logs, `.git` and **all `.env` files** out of the build, so local secrets can never end up in an image. The per-folder `client/.dockerignore` and `server/.dockerignore` aren't used, because builds run from the root.
 
#### Building locally
 
From the repo root:
 
```bash
docker build -f server/Dockerfile -t bosm-server .
docker build -f client/Dockerfile -t bosm-client --build-arg VITE_API_BASE_URL=http://localhost:3000 .
```
 
Quick checks:
 
```bash
# shared package loads in the server image (prints the enums)
docker run --rm bosm-server node -e "console.log(require('@bosm/shared'))"
 
# server starts (needs your env vars)
docker run --rm -p 3000:3000 --env-file ./server/.env bosm-server
 
# client serves the app on http://localhost:8080
docker run --rm -p 8080:8080 bosm-client
```
 
Containers started with `-p` keep running until you stop them (Ctrl+C or `docker stop`). A forgotten container still holds the port, for example 3000, and will answer instead of your `npm run dev` server.
 
### Coolify settings
 
Each app (frontend and backend, in both production and staging) needs these build settings under **Configuration → General → Build**:
 
| Setting | Frontend | Backend |
|---|---|---|
| Base Directory | `/` | `/` |
| Dockerfile Location | `/client/Dockerfile` | `/server/Dockerfile` |
| Exposed port | `8080` | `3000` |
 
> If Base Directory is set to `/client` or `/server`, the build fails with `COPY shared/ ./shared/ → "/shared": not found`, because Docker can't see the other workspace folders.
 
If the apps use **Watch Paths**, include `shared/**` for both, because a change in `shared` affects both apps.
 
### Environment variables
 
#### Backend
 
| Variable | Example | Build time | Runtime | Notes |
|---|---|---|---|---|
| `DATABASE_URL` | `postgres://<user>:<password>@<internal-host>:<port>/<db>` | ❌ | ✅ | Use Coolify's **internal** database URL. Secret. |
| `JWT_SECRET` | long random string | ❌ | ✅ | Different for each environment. Secret. |
| `CLIENT_URL` | `https://bosm.hosted.codeyourfuture.io` | ❌ | ✅ | No trailing slash. Used for CORS and the email link. |
| `NODE_ENV` | `production` | ❌ | ✅ | Turns on email, the secure cookie and database SSL |
| `PORT` | `3000` | ❌ | optional | Defaults to 3000 |
 
The server also needs **AWS credentials** that can send email through SES in `eu-west-1`. The AWS SDK reads them from its standard credential sources.
 
Secrets must have **Build time turned off** in Coolify. The server build doesn't need them, and build-time variables can leak into image history. Check the **Preview deployments** section as well: Coolify copies variables there with Build time on by default.
 
If the database rejects SSL connections, add `?sslmode=disable` to the end of `DATABASE_URL`.
 
#### Frontend
 
| Variable | Example | Build time | Runtime | Notes |
|---|---|---|---|---|
| `VITE_API_BASE_URL` | the backend's public URL | ✅ | ❌ | Vite bakes it into the JavaScript at build time. Changing it needs a **redeploy**, not just a restart. |
 
### Deploying a change
 
Merging doesn't redeploy automatically. After a merge:
 
1. Open CYF Coolify and find **Basic Online Skills Manager**.
2. Click **Redeploy** on the affected app:
   - client-only change → Frontend
   - server-only change → Backend
   - change in `shared`, or both → both
3. Watch **Deployment Logs** until the build finishes.
4. Smoke test: open the site, log in, and load a dashboard.
If a deployment fails, Coolify keeps the previous version running. Read the deployment log, fix the cause, and redeploy.
 
### Checks after deploying
 
| What | How |
|---|---|
| Backend is up | `GET https://<backend-url>/health` returns `{"ok":true,...}` |
| Server time zone | In Coolify's **Terminal** for the backend, `echo $TZ` prints `UTC` |
| Login works | Request a magic link and check the email arrives |
| Errors | Backend **Runtime Logs** in Coolify |
 
### Time zone
 
The server image sets `ENV TZ=UTC`, so timestamps and `DATE` values are handled in UTC all year, including UK summer time. See [Architecture](#dates-and-time-zones).
 
### Database
 
- The schema is in `server/src/data/data-schema.sql`. Run it once on a new, empty database.
- Production and staging each have their own database in Coolify. The backend connects over Coolify's internal network.
- Database **backups** use Coolify's built-in backups on the database resource (**Backups** tab): scheduled `pg_dump` copies, stored off the server in S3. Test a restore into a throwaway database from time to time.
- Keep connection details, hosts and ports in Coolify, and share them privately only. **Never put them in the repo, the wiki, issues or pull requests.** The repo is public.
### Logs
 
Application logs are in Coolify, under each app's **Runtime Logs**.
 
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Contributing
 
### Workflow
 
```mermaid
flowchart LR
    I[GitHub issue] --> B[Branch from main]
    B --> PR1[PR into staging]
    PR1 --> T[Deploy and test on staging]
    T --> PR2[PR same branch into main]
    PR2 --> R[Redeploy production]
```
 
1. **Pick an issue** from the project board and assign yourself.
2. **Create a branch from `main`.** Name it after the issue, for example `182-include-a-privacy-policy-in-the-app`. The **Create a branch** button on the issue does this for you.
```bash
git checkout main
git pull
git checkout -b <issue-number>-<short-description>
```
3. **Make your change**, with tests. Run `npm run format` before committing.
4. **Open a pull request into `staging`.** Once it's approved and merged, redeploy staging and test your change there.
5. **Open a pull request from the same branch into `main`.** Once it's approved and merged, redeploy production. See [Deployment](#deploying-a-change).
Rules:
- **Never commit directly to `main`.** It's protected.
- **Don't merge your own pull request.** Every PR needs at least one approval.
- Both CI workflows must pass. See [Testing and CI](#testing-and-ci).
- Don't merge `staging` into `main`. Always merge your own branch, so `main` only gets reviewed changes.
### Pull requests
 
Every PR should include:
 
1. **What changed and why**, with a link to the issue (`Closes #123`).
2. **How to test it**, including any extra steps: new environment variables, database changes, commands to run.
3. **Screenshots** for UI changes.
Before asking for a review:
- [ ] Tests pass locally (`npm run test:run` in `server` and/or `client`)
- [ ] `npm run build` works for what you changed
- [ ] Code is formatted (`npm run format`)
- [ ] New endpoints have Swagger comments
- [ ] No secrets, `.env` files, server addresses or real personal data in the code, PR or screenshots
#### Changes that need extra care
 
| If you change... | Also... |
|---|---|
| `shared/index.ts` | Rebuild it (`npm run build -w shared`), and test and redeploy **both** apps |
| A `Dockerfile` | Build the image locally from the repo root, and check whether the Coolify settings need updating |
| The database schema | Update `data-schema.sql`, write the SQL needed to change existing databases, and include it in the PR |
| Environment variables | Update [Getting Started](#getting-started) and [Deployment](#deployment), and tell whoever manages Coolify |
| An endpoint | Update its Swagger comment and the [API Reference](#api-reference) |
 
### Commit messages
 
Keep them short and clear. Suggested format:
 
```
feat: add course request form
fix: correct CORS origin for production
docs: update client README with test instructions
chore: bump dependencies
test: add claim opportunity tests
```
 
### Code style
 
- TypeScript everywhere, with `strict` on.
- **Prettier** for formatting (`npm run format`) and **ESLint** for the client (`npm run lint`).
- **Server:** one handler per file in `src/api/`. Validate input with Zod. Use parameterised SQL (`$1`). Wrap writes in a transaction with an `audit_log` entry. Return generic `500` errors and log the details.
- **Client:** pages in `pages/<role>/`, reusable pieces in `components/`, all API calls through the shared `api` instance from `auth/authApi.ts`, and Tailwind for styling.
- Use the enums from `@bosm/shared` instead of typing status or role strings by hand.
### Documenting endpoints
 
Add a `@swagger` comment block above each new handler in `server/src/api/`, and a schema in `server/src/lib/swagger.ts` for any new entity. Check it at http://localhost:3000/docs. The full guide is in [`server/src/api/README.md`](https://github.com/CodeYourFuture/Basic-Online-Skills-Manager/blob/main/server/src/api/README.md).
 
### Security and data
 
- **Never commit secrets.** `.env` files are git-ignored, so keep it that way.
- **No real personal data outside production.** Use fake emails and organisations in development, staging, tests and screenshots.
- **Don't share connection details** (database URLs, hosts, ports, keys) in issues, PRs, the wiki or Slack channels. Send them privately.
[Back to top](#basic-online-skills-manager-bosm)
 
---
 
## Glossary
 
| Term | Meaning |
|---|---|
| **BOSM** | Basic Online Skills Manager, this app |
| **Basic Online Skills** | The CYF course that BOSM coordinates. The default `course_name`. |
| **CYF** | CodeYourFuture |
| **Commercial partner** | An organisation that requests courses. Organisation type `commercial`. |
| **Outreach partner** | A local organisation that hosts courses. Organisation type `outreach`. |
| **CYF staff** | The CYF team who run the pipeline. Organisation type `cyf_staff`. |
| **Organisation type** | `OrganizationType` enum: `commercial`, `outreach` or `cyf_staff`. Decides a user's role. |
| **Course request** | A new course created by a commercial partner, starting as `request_pending` |
| **Opportunity** | A published course request (`request_open`) that outreach partners can claim |
| **Claim** | An outreach partner taking an opportunity, and adding the venue, start date and contact details |
| **Request Pipeline** | The CYF staff dashboard showing all active courses grouped by status |
| **Course status** | `CourseStatus` enum. See [Course Lifecycle](#course-lifecycle). |
| **Account name / contract name** | Commercial details entered with a course request |
| **Trainee target** | How many trainees the course aims for |
| **Deadline** | The date a commercial partner sets on a course request. Opportunities are listed soonest deadline first. |
| **Audit log** | The record of who changed what and when. See [Database Schema](#audit_log). |
| **Magic link** | A one-time login link emailed to the user. Valid for 5 minutes. See [Authentication](#authentication). |
| **JWT** | JSON Web Token: the signed session token, valid for 24 hours |
| **httpOnly cookie** | A cookie JavaScript can't read. Holds the JWT. |
| **Email enumeration** | Finding out which emails are registered from different responses. BOSM always gives the same response. |
| **`@bosm/shared`** | The shared workspace package with the enums used by both client and server |
| **npm workspaces** | npm's way of managing several packages (`client`, `server`, `shared`) in one repo |
| **Coolify** | The self-hosted platform CYF uses to build and run the Docker containers |
| **Staging** | A copy of the app with fake data, used to test changes before production |
| **Build time / runtime variable** | Coolify settings for whether an environment variable is available while the image is built, while the container runs, or both |
| **AWS SES** | Amazon Simple Email Service, used to send magic link emails in production |
| **Swagger** | Interactive API documentation at `/docs` on the server |
| **PII** | Personally identifiable information, such as names and emails. Only allowed in production. |
 
[Back to top](#basic-online-skills-manager-bosm)
 