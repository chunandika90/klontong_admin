# Klontong Admin

Product admin for a small Indonesian grocery shop (*toko klontong*). Shop staff log in, see stock at a glance, and add, edit, archive or restore the products they sell online.

Built as a lead engineer take-home test (brief: `Test Skill - IT.pdf`, 8-hour limit, required stack Nuxt 3 + Pinia + NestJS + PostgreSQL or MongoDB). The brief asks for a tool that non-technical shop staff can use, and for clear technical decisions and trade-offs.

Indonesian README: [README.id.md](README.id.md). Design notes: [ARCHITECTURE.md](ARCHITECTURE.md). Manual test report: [UAT.md](UAT.md).

![Dashboard](docs/screenshots/02-dashboard.png)

## At a glance

- **What it is:** Product admin for a small grocery shop: stock overview, product CRUD, archive and restore.
- **Stack:** Nuxt 3, Vue 3, Pinia, Tailwind CSS, NestJS 10, TypeORM, PostgreSQL 15, Docker, GitHub Actions.
- **My role:** Built alone as a full-stack technical test: design, backend, frontend, Docker setup, UAT checklist.
- **How it was built:** 3 of the 5 commits made before the 1 Dec 2026 README update were made with Claude Code (Anthropic's AI coding agent) and carry its co-author tag. I set the requirements, then reviewed, tested and shipped each change.
- **Period:** Jun – Nov 2026.

## The problem

A toko klontong usually tracks products in a notebook or a spreadsheet. Once it sells online, it needs one list of products with a unique SKU, price, stock, weight and dimensions (for shipping), a photo, and an on/off switch for what is for sale. Staff who are not technical need to find a product fast, fix a price, and see what is running low.

## Features

- Email and password login with JWT. Two roles: `admin` and `staff`.
- Dashboard: total, active, low-stock (under 10) and archived counts, a low-stock list, the 5 newest products, and a product count per category.
- Product list with server-side pagination, search by name or SKU (400 ms debounce), filter by category and active status, and sort by name, price, stock or date. Filters and the page are kept in the URL, so the back button and a shared link restore the same view.
- Create and edit in a modal form, plus separate create, edit and detail pages. The edit modal updates the row before the server answers and rolls back if the request fails.
- Archive (soft delete) and restore. Archived products keep their row and SKU.
- Duplicate SKU returns HTTP 409 with a readable message.
- Offline banner in the navbar.
- Swagger docs at `/api/docs`.
- Seeder with 8 categories, 100 products and 2 users.

Admin-only buttons (add, edit, archive) are hidden for `staff` in the UI. The API does not check roles yet; see Limitations.

| Login | Product list | Create product |
|---|---|---|
| ![Login](docs/screenshots/01-login.png) | ![Product list](docs/screenshots/03-product-list.png) | ![Create product](docs/screenshots/04-create-product.png) |

Screenshots were taken on a local run with the seed data. Product images come from picsum.photos, so they are random photos.

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        SPA["Nuxt 3 SPA (ssr: false)<br/>pages, Pinia stores,<br/>services/api.ts"]
    end
    subgraph Backend["NestJS API (/api)"]
        MW["ValidationPipe, 30 s timeout,<br/>global exception filter"]
        AUTH["auth module<br/>register, login, me (JWT)"]
        PROD["products module<br/>CRUD, stats, archive, restore"]
        CAT["categories module"]
        HEALTH["GET /api/health"]
    end
    DB[("PostgreSQL 15<br/>users, categories, products")]

    SPA -- "Bearer JWT over HTTP (JSON)" --> MW
    MW --> AUTH & PROD & CAT
    AUTH & PROD & CAT -- TypeORM --> DB
```

- Frontend: the product list and categories go through Pinia stores (`products`, `categories`), which call a thin service layer (`services/*.ts`) that adds the Bearer token. Login, register, the dashboard and the create, edit and detail pages call `$fetch` directly with the token from the `auth` store. The token and user are kept in `localStorage`.
- Backend: one NestJS module per domain. Controllers only route and apply `JwtAuthGuard`; services hold the logic and the TypeORM queries.
- Docker Compose runs three containers: `postgres` (host port 5433), `backend` (host port 4001), `frontend` (host port 4000). The backend start script waits for the database, runs the seeder (it skips rows that already exist), then starts the API.

## Data model

There are no migration files. Tables come from the TypeORM entities with `synchronize` on (`DB_SYNC`, default `true`) and snake_case column names (`SnakeNamingStrategy`).

```mermaid
erDiagram
    categories ||--o{ products : has
    users {
        int id PK
        varchar_100 email UK
        varchar_100 name
        varchar password "bcrypt, 10 rounds"
        enum role "admin | staff, default staff"
        timestamp created_at
        timestamp updated_at
    }
    categories {
        int id PK
        varchar name UK
        varchar description "nullable"
        timestamp created_at
        timestamp updated_at
    }
    products {
        int id PK
        int category_id FK
        varchar_20 sku UK
        varchar_200 name
        text description "nullable"
        decimal weight "10,2 grams"
        decimal width "10,2 cm"
        decimal length "10,2 cm"
        decimal height "10,2 cm"
        varchar image "URL, nullable"
        bigint price "rupiah, no decimals"
        boolean is_active "default true"
        int stock "default 0"
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "soft delete"
    }
```

## Stack

| Layer | Tools |
|---|---|
| Frontend | Nuxt 3 (SPA mode), Vue 3, Pinia, Tailwind CSS, VueUse |
| Backend | NestJS 10, TypeORM 0.3, Passport JWT, class-validator, bcryptjs, Swagger |
| Database | PostgreSQL 15 |
| Tests | Jest (backend unit tests) |
| Tooling | Docker Compose, GitHub Actions (build backend, build frontend, `docker compose build`) |

## Run locally

### Option A: Docker Compose

Not tested for this README (Docker was not available on the machine used). From the repo root:

```bash
docker-compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:4000 |
| API | http://localhost:4001/api |
| Swagger | http://localhost:4001/api/docs |

`docker-compose down -v` removes the database volume.

### Option B: Node.js and a local PostgreSQL

Tested on macOS with Node.js 22 and PostgreSQL 17 on port 5432 (user `postgres`, password `postgres`, database `klontong`, the values in `apps/backend/.env.example`). The project targets Node.js 20+ and PostgreSQL 15+.

1. Create the database:

   ```sql
   CREATE DATABASE klontong;
   ```

2. Backend (port 3001). Start it once before seeding, because the tables are created by `synchronize` on start:

   ```bash
   cd apps/backend
   npm ci
   cp .env.example .env
   npm run start:dev
   ```

3. Seed, in a second terminal:

   ```bash
   cd apps/backend
   npm run seed
   ```

   Expected output: `Seeded 8 categories`, `Seeded 100 new products`, `Seeded users`.

4. Frontend (port 3000):

   ```bash
   cd apps/frontend
   npm ci
   cp .env.example .env
   npm run build
   PORT=3000 node .output/server/index.mjs
   ```

   `npm run dev` does not start with the versions in `package-lock.json` (Nuxt 3.21.8): it fails with `No entry found in rollupOptions.input`, a Nuxt dev-server issue with `ssr: false`. The production build above works and is what the Docker image runs.

5. Open http://localhost:3000 and log in with a seeded account:

   | Email | Password | Role |
   |---|---|---|
   | admin@klontong.com | admin123 | admin |
   | staff@klontong.com | staff123 | staff |

   These are demo accounts created by the seeder. Change them before any real use.

### Tests

```bash
cd apps/backend
npm test
```

5 unit tests on `ProductsService` (duplicate SKU on create, create, not found on archive, archive). They mock the repository and do not need a database.

## Environment variables

Backend (`apps/backend/.env`):

| Variable | Example value | Notes |
|---|---|---|
| `NODE_ENV` | `development` | `development` turns on SQL logging |
| `PORT` | `3001` | API port |
| `DB_HOST`, `DB_PORT` | `localhost`, `5432` | Docker Compose exposes its Postgres on host port 5433 |
| `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | `postgres`, `postgres`, `klontong` | |
| `DB_SYNC` | `true` | `false` turns off TypeORM `synchronize` |
| `JWT_SECRET` | long random string | Must be set; see Limitations |
| `JWT_EXPIRES_IN` | `7d` | |
| `FRONTEND_URL` | `http://localhost:3000` | CORS origin |
| `CORS_ORIGINS` | `http://localhost:3000,http://localhost:4000` | Optional, comma-separated; overrides `FRONTEND_URL` |

Frontend (`apps/frontend/.env`):

| Variable | Example value | Notes |
|---|---|---|
| `NUXT_PUBLIC_API_BASE` | `http://localhost:3001/api` | API base URL used by the browser |

## API

Base URL `http://localhost:3001/api` (Docker: `http://localhost:4001/api`). Full schema in Swagger.

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/health` | none | Health check |
| POST | `/auth/register` | none | Create a user, returns a JWT |
| POST | `/auth/login` | none | Returns a JWT |
| GET | `/auth/me` | JWT | Current user |
| GET | `/products` | JWT | List with `page`, `limit`, `search`, `categoryId`, `isActive`, `sortBy`, `sortOrder` |
| GET | `/products/stats` | JWT | Dashboard numbers |
| GET | `/products/:id` | JWT | Product detail |
| POST | `/products` | JWT | Create |
| PATCH | `/products/:id` | JWT | Update |
| DELETE | `/products/:id` | JWT | Archive (soft delete) |
| PATCH | `/products/:id/restore` | JWT | Restore |
| GET | `/categories` | JWT | All categories |
| GET | `/categories/:id` | JWT | One category |
| POST | `/categories` | JWT | Create category |

List responses use `{ data, meta: { total, page, limit, totalPages } }`. Errors use `{ statusCode, message, path, timestamp }`.

## Technical decisions

- **PostgreSQL over MongoDB.** Products belong to categories and SKUs must be unique; a relational schema with a unique index fits. Reasoning in ARCHITECTURE.md.
- **SKU uniqueness at two levels.** Create and update check the SKU inside a transaction, and the `products.sku` unique index is the backstop. The global exception filter turns a PostgreSQL `23505` error into HTTP 409, so a race between two requests still gives a clean error.
- **Soft delete.** `DELETE` sets `deleted_at` (TypeORM `@DeleteDateColumn`), and `restore` clears it. Archived rows stay in the unique SKU index, so an archived SKU cannot be reused by mistake.
- **Strict input.** A global `ValidationPipe` with `whitelist` and `forbidNonWhitelisted` rejects unknown fields. Sort columns are checked against an allow-list before they go into the query.
- **Money as integer rupiah.** `price` is a `bigint`; weight and dimensions are `decimal(10,2)`. The service converts them back to numbers in responses.
- **SPA mode.** `ssr: false` because every page is behind login; there is nothing to render for search engines.
- **Service layer between stores and HTTP.** Pinia stores keep state (including list filters) and `services/*.ts` only make requests. Several pages bypass it and call `$fetch` directly (see Limitations).
- **30-second request timeout** on every route through a global interceptor.
- **Seeder is idempotent.** It looks up each category, SKU and email before inserting, so the Docker start script can run it on every start.

## Limitations

Listed so a reader knows what is missing. Most of them are also in README.id.md and ARCHITECTURE.md.

- **No role checks on the API.** `staff` can call create, update, archive and restore directly; only the UI hides the buttons.
- **`POST /auth/register` accepts a `role` field**, so anyone who can reach the API can register as `admin`.
- **JWT secret has a fallback.** If `JWT_SECRET` is not set, the backend signs tokens with a fixed string from the source code. The token lives in `localStorage`, so an XSS bug would expose it.
- No rate limiting on login, no Helmet security headers, no refresh tokens.
- No migration files; schema changes rely on `synchronize`. The `migration:run` script points at a `migrations` folder that does not exist.
- Search uses `LIKE '%term%'` with no trigram index; fine for 100 products, slow for 100k.
- Tests cover only `ProductsService` with mocks. No integration or frontend tests. A Playwright smoke-test scaffold exists on the `chore/playwright-e2e` branch and is not merged.
- Images are plain URLs; there is no upload.
- `npm run dev` for the frontend fails with the locked Nuxt version (see Run locally).
- Frontend code is not consistent about API calls: some pages use the store and service layer, others call `$fetch` and build the `Authorization` header themselves. `composables/useRequest.ts` (abort on unmount, retry with backoff) is not used by any page.
- `apps/frontend/components/ProductForm.vue` and `components/products/ProductForm.vue` are identical copies. `apps/backend/entrypoint.sh` and `src/database/seeds/seed.ts` are older versions of `docker-start.sh` and `run-seed.ts` and are not used.
