# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Contains the ADOKA jewelry e-commerce website.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + TailwindCSS v4 + Framer Motion

## Project: ADOKA Jewelry Store

A luxury jewelry e-commerce site for the ADOKA brand ("EVERYDAY LUXURY"), targeting women.

### Brand
- Primary color: Sage Green (#8E9E6B)
- Secondary color: Vintage Cream (#F5F0E8)
- Logo: `attached_assets/adoka-logo-nobg.png`
- Style: Refined, boutique luxury (Swarovski/Pandora-level aesthetic)

### i18n System
- Languages: English (EN), French (FR), Arabic (AR)
- Translations: `src/i18n/translations.ts` — all UI strings in EN/FR/AR
- Context: `src/context/LanguageContext.tsx` — `useLanguage()` / `useT()` hooks
- RTL: Arabic sets `document.documentElement.dir = "rtl"` + Arabic system font automatically
- Persistence: `localStorage` key `adoka-lang`
- Switcher: "EN | FR | AR" in Navbar header (desktop) + drawer bottom (mobile)
- Scope: All UI chrome translated. Product names/descriptions come from DB (not translated).

### Pages
- `/` — Homepage (hero, featured products, collections, newsletter)
- `/shop` — Shop all with category filters
- `/collections/:slug` — Category collection page
- `/product/:id` — Product detail page
- `/cart` — Shopping bag
- `/checkout` — Multi-step checkout with COD + Card payment
- `/about` — Brand story
- `/contact` — Contact page

### API Endpoints
- `GET /api/products` — List products (optional: category, collection, featured, limit filters)
- `GET /api/products/featured` — Featured products
- `GET /api/products/:id` — Single product
- `GET /api/categories` — All categories
- `GET /api/collections` — All collections
- `GET /api/testimonials` — Customer testimonials

### Database Schema (PostgreSQL)
- `categories` — Rings, Necklaces, Bracelets, Earrings
- `collections` — Lumière, Eternal, Garden
- `products` — 18 seeded jewelry items
- `testimonials` — 5 customer reviews

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/adoka run dev` — run frontend locally

## Architecture Decisions

- Context-based i18n (no URL routing): language stored in localStorage, applied on mount via `applyLang()`. RTL/LTR and `lang` attribute set on `<html>` automatically.
- All translations in a single typed TS object (`translations.ts`) rather than JSON files, giving full autocomplete.
- `useT()` is a shorthand for `useLanguage().t` — components import just this hook.
- Care Kit free-gift promotion is hardcoded in the checkout flow (not DB-driven) — shown when card payment is selected.
- CollectionPage titles/subtitles come from `t.collections[slug]` (translation system) not a hardcoded map.

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
