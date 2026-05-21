# ADOKA — Everyday Luxury

A full-stack luxury jewelry e-commerce site built with React + Vite (frontend) and Express 5 (backend), using PostgreSQL for data and pnpm workspaces to manage the monorepo.

---

## Project Structure

```
workspace/
├── artifacts/
│   ├── adoka/          # Frontend — React + Vite + TailwindCSS v4 + Framer Motion
│   └── api-server/     # Backend — Express 5 REST API
├── lib/
│   ├── db/             # Database schema (Drizzle ORM) + migrations
│   ├── api-spec/       # OpenAPI specification (YAML)
│   ├── api-zod/        # Generated Zod validation schemas (from OpenAPI)
│   └── api-client-react/ # Generated React Query hooks (from OpenAPI)
├── scripts/            # Utility scripts (seed database, etc.)
├── pnpm-workspace.yaml # Workspace package catalog + overrides
├── tsconfig.base.json  # Shared TypeScript strict settings
└── package.json        # Root dev tooling (TypeScript, Prettier, ESLint)
```

---

## Brand

| Property       | Value                  |
|----------------|------------------------|
| Brand name     | ADOKA                  |
| Tagline        | EVERYDAY LUXURY        |
| Primary color  | Sage Green `#8E9E6B`   |
| Background     | Vintage Cream `#F5F0E8`|
| Typography     | Serif headings + system sans |
| Target market  | Women, Moroccan market |

---

## Pages

| Route                 | Description                                   |
|-----------------------|-----------------------------------------------|
| `/`                   | Homepage — hero, featured products, newsletter |
| `/shop`               | Shop all with category filters                |
| `/collections/:slug`  | Collection landing page                       |
| `/product/:id`        | Product detail with size guide, reviews       |
| `/cart`               | Shopping bag                                  |
| `/checkout`           | Multi-step checkout (COD + Card payment)      |
| `/about`              | Brand story                                   |
| `/contact`            | Contact page                                  |

---

## API Endpoints

All endpoints are prefixed with `/api`.

| Method | Path                         | Description                         |
|--------|------------------------------|-------------------------------------|
| GET    | `/api/healthz`               | Health check                        |
| GET    | `/api/products`              | List products (filters: category, collection, featured, limit) |
| GET    | `/api/products/featured`     | Featured products only              |
| GET    | `/api/products/:id`          | Single product                      |
| GET    | `/api/categories`            | All product categories              |
| GET    | `/api/collections`           | All collections                     |
| GET    | `/api/testimonials`          | Customer testimonials               |

---

## Database Schema (PostgreSQL)

| Table          | Description                                |
|----------------|--------------------------------------------|
| `categories`   | Rings, Necklaces, Bracelets, Earrings      |
| `collections`  | Lumière, Eternal, Garden                   |
| `products`     | 18 seeded jewelry products                 |
| `testimonials` | 5 customer reviews                         |

Managed with **Drizzle ORM**. Schema files live in `lib/db/src/schema/`.

---

## Internationalization (i18n)

The site supports three languages with full RTL support for Arabic.

| Language | Code | Notes                                    |
|----------|------|------------------------------------------|
| English  | EN   | Default                                  |
| French   | FR   |                                          |
| Arabic   | AR   | Sets `dir="rtl"` on `<html>` automatically |

All UI strings are in `artifacts/adoka/src/i18n/translations.ts`.
Language preference is persisted in `localStorage` under the key `adoka-lang`.

---

## Gift-with-Purchase Logic

When a customer selects **Credit Card** payment:
- The **ADOKA Signature Care Kit** (product ID 13) is automatically added to their order for **free (0 DH)**
- Eligibility condition: cart must contain at least one other paid product
- If the customer switches back to Cash on Delivery, the free gift is removed
- The gift appears in the order summary with a strikethrough price and a FREE badge
- The Thank You page will not re-offer the Care Kit as an upsell if it was already received

---

## Running Locally

### Prerequisites

- **Node.js** v20 or v24
- **pnpm** v9+ (`npm install -g pnpm`)
- **PostgreSQL** database (local or hosted)

### 1. Install dependencies

```bash
pnpm install
```

### 2. Configure environment variables

Create a `.env` file in `artifacts/api-server/` (see Environment Variables section below).

### 3. Push the database schema

```bash
pnpm --filter @workspace/db run push
```

### 4. Seed the database

```bash
pnpm --filter @workspace/scripts run seed
```

### 5. Start the API server

```bash
pnpm --filter @workspace/api-server run dev
```

The API will be available at `http://localhost:8080`.

### 6. Start the frontend

```bash
pnpm --filter @workspace/adoka run dev
```

The frontend will be available at `http://localhost:5173` (or the port Vite assigns).

> **Note:** The frontend expects the API server to be running. In development, Vite proxies `/api` requests to the API server automatically via the shared reverse proxy config. If running standalone, update `VITE_API_BASE_URL` or configure a Vite proxy in `vite.config.ts`.

---

## Environment Variables

### API Server (`artifacts/api-server/.env`)

| Variable         | Required | Description                                                   |
|------------------|----------|---------------------------------------------------------------|
| `DATABASE_URL`   | Yes      | PostgreSQL connection string. Format: `postgresql://user:password@host:5432/dbname` |
| `SESSION_SECRET` | Yes      | Secret key for session signing. Use a long random string (32+ chars). |
| `PORT`           | Yes      | Port the API server listens on. Default: `8080`               |
| `NODE_ENV`       | No       | Set to `production` for production builds. Default: `development` |

### Frontend (`artifacts/adoka/.env`)

The frontend is a static Vite build. No secrets are needed in the frontend env. If you are self-hosting the API on a different domain, set:

| Variable           | Required | Description                                    |
|--------------------|----------|------------------------------------------------|
| `VITE_API_BASE_URL`| No       | Base URL of the API server (e.g., `https://api.yourdomain.com`). Leave empty if API is served from the same domain under `/api`. |

---

## Key Commands

```bash
# Install all workspace dependencies
pnpm install

# Full TypeScript check across all packages
pnpm run typecheck

# Build all packages
pnpm run build

# Regenerate API hooks + Zod schemas from OpenAPI spec
pnpm --filter @workspace/api-spec run codegen

# Push DB schema changes (development only — use migrations in production)
pnpm --filter @workspace/db run push

# Run API server in development mode (with auto-rebuild)
pnpm --filter @workspace/api-server run dev

# Run frontend in development mode
pnpm --filter @workspace/adoka run dev
```

---

## Deployment

The project is designed for deployment on **Replit** using its built-in PostgreSQL and secrets management. It can also be deployed to any Node.js host:

1. Set the environment variables listed above on your host
2. Build the API: `pnpm --filter @workspace/api-server run build`
3. Build the frontend: `pnpm --filter @workspace/adoka run build` (outputs to `artifacts/adoka/dist/`)
4. Serve the frontend `dist/` folder as static files (Nginx, Vercel, Netlify, etc.)
5. Run the API server: `node artifacts/api-server/dist/index.mjs`
6. Configure your reverse proxy to route `/api/*` to the API server

---

## Modifying the Code

### Adding a new product
Insert a row directly into the `products` table, or modify `scripts/src/seed.ts` and re-run `pnpm --filter @workspace/scripts run seed`.

### Adding a new page
1. Create a new file in `artifacts/adoka/src/pages/`
2. Add a `<Route>` in `artifacts/adoka/src/App.tsx`

### Adding a new API endpoint
1. Add the route in `artifacts/api-server/src/routes/`
2. Document it in `lib/api-spec/openapi.yaml`
3. Run codegen: `pnpm --filter @workspace/api-spec run codegen`

### Changing translations
Edit `artifacts/adoka/src/i18n/translations.ts`. All three languages (EN, FR, AR) must have the same keys.

### Changing brand colors
The primary color (`#8E9E6B`) and background (`#F5F0E8`) are used as inline styles throughout. Search for these hex values to update them globally.

---

## Tech Stack Summary

| Layer        | Technology                              |
|--------------|-----------------------------------------|
| Frontend     | React 19, Vite 7, TailwindCSS v4, Framer Motion |
| Routing      | Wouter (lightweight React router)       |
| Data fetching| TanStack Query (React Query v5)         |
| Backend      | Express 5, Node.js 24                   |
| Database     | PostgreSQL + Drizzle ORM                |
| Validation   | Zod v4                                  |
| API contract | OpenAPI 3.1 + Orval codegen             |
| Monorepo     | pnpm workspaces                         |
| Language     | TypeScript 5.9 (strict mode)            |
