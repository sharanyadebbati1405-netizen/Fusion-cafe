# FUSION — A Healthy Lifestyle

The website for **FUSION Health Cafe**, a healthy-food delivery and nutrition-tracking brand. Visitors can browse the menu, filter and sort it, compare nutrition facts, add meals to a cart or wishlist, and look at subscription plans.

The frontend is a **React single-page app built with Vite**. All menu data comes from a small **Express REST API**. By default the app calls the deployed copy at `https://fusion-api-mu.vercel.app/api`.

> The site was migrated from plain HTML, CSS and vanilla JavaScript to React + Vite. Its pages, content, design and API are the same. Its `localStorage` keys are the same too, so existing visitors keep their cart, wishlist and theme. Old `*.html` URLs redirect to the new routes.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Scripts](#scripts)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Routes](#routes)
- [Menu & Data](#menu--data)
- [REST API](#rest-api)
- [Frontend Architecture](#frontend-architecture)
- [Styling & Theming](#styling--theming)
- [Deployment](#deployment)
- [Known Limitations](#known-limitations)

---

## Features

- **Menu browsing**: 65 dishes across 8 food categories, each with photos, price, rating and delivery time.
- **Search, filter and sort**: search by name, category or description, then sort by popularity, price, rating, protein or calories.
  - The Meals page keeps these settings in the URL, so a link like `/products?category=smoothies&q=mango&sort=protein` can be shared, and back/forward work.
- **Nutrition explorer**: calories, protein, carbs, fat, fiber and sugar for every meal, shown as macro bars.
- **Meal details** (`/meals/:id`): photo gallery, ingredients, preparation, health benefits, serving size, allergens, customisation options and 4 related meals. Unknown ids show a "not found" page.
- **Cart and wishlist**: saved in `localStorage` and kept in sync across open tabs. Totals always use live prices from the API, and coupons (`WELCOME50`, `HEALTHY10`, `FUSION20`) work.
- **Quick view**: an accessible dialog that previews a meal without leaving the listing. Esc closes it and focus returns to the button that opened it.
- **Subscription plans**: Weekly, Monthly and Diamond plans, with a comparison table.
- **Light and dark themes**: follows the system setting by default; the toggle choice is remembered. A tiny inline script applies the theme before React loads, so the page never flashes the wrong theme.
- **Polish**:
  - scroll-reveal animations and animated stat counters
  - auto-flipping 3D cards and a hover photo swap
  - toast notifications
  - a "truck honk" on the visitor's first interaction
  - all motion respects `prefers-reduced-motion`
- **Responsive layout**: works from 360px up. The mobile menu closes when you navigate or press Esc.
- **Graceful failure**: if the API can't be reached, pages show a clear error with a **Retry** button, never an empty grid. Loading placeholders appear while data loads.

## Tech Stack

| Concern       | Choice                                                                       |
| ------------- | ---------------------------------------------------------------------------- |
| Build tool    | Vite 8                                                                       |
| UI            | React 19 (function components + hooks), JavaScript + JSX                     |
| Routing       | React Router 7 (`createBrowserRouter`, route-level code splitting)           |
| State         | React Context + `useReducer` (cart / wishlist), Context for theme and toasts |
| Data fetching | `fetch` + custom hooks with an in-memory cache and `AbortController`         |
| Styling       | The original CSS files and CSS custom properties (no CSS framework)          |
| Icons         | SVG sprite (`public/images/icons/sprite.svg`) via an `<Icon />` component    |
| Lint / format | oxlint (Vite's default) + Prettier                                           |
| Backend       | Node.js, Express 4, CORS (unchanged; lives in `server/` and `fusionapi/`)    |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) `^20.19.0` or `>=22.12.0` (required by Vite 8)

### Run the app

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`). The app uses the **deployed API** unless you configure another one (see [Configuration](#configuration)).

### (Optional) Run the API locally

```bash
cd server
npm install
npm start        # or: npm run dev   (auto-restarts on change)
```

The API listens on `http://localhost:3000` (check: `http://localhost:3000/api/health`). Point the app at it with a `.env.local` file:

```bash
VITE_FUSION_API_BASE=http://localhost:3000/api
```

The API's `cors()` middleware accepts requests from any origin, so the Vite dev server can call it without extra setup.

## Scripts

| Command           | What it does                                       |
| ----------------- | -------------------------------------------------- |
| `npm run dev`     | Start the Vite dev server with hot reload          |
| `npm run build`   | Production build into `dist/`                      |
| `npm run preview` | Serve the production build locally                 |
| `npm run lint`    | Lint `src/` with oxlint                            |
| `npm run format`  | Format `src/` and `index.html` with Prettier       |

## Configuration

| Variable               | Where                                   | Default                                |
| ---------------------- | --------------------------------------- | -------------------------------------- |
| `VITE_FUSION_API_BASE` | `.env`, `.env.local` or the host's env  | `https://fusion-api-mu.vercel.app/api` |
| `PORT` (API)           | environment of `server/`                | `3000`                                 |

See `.env.example`. Vite reads `VITE_*` variables **at build time**, so set the variable in your hosting provider before building.

## Project Structure

```
Fusion-cafe/
├── index.html               # Vite entry; inline no-flash theme script in <head>
├── vite.config.js
├── vercel.json              # SPA rewrite → /index.html (deep links work on refresh)
├── .env.example             # VITE_FUSION_API_BASE
├── public/
│   ├── images/              # Product photos, banners, category images, icons/sprite.svg
│   ├── multimedia/truck.wav # Promo bar sound
│   └── _redirects           # Netlify SPA fallback
├── src/
│   ├── main.jsx             # Imports global CSS, mounts <App />
│   ├── App.jsx              # Providers + router (lazy-loaded pages, legacy *.html redirects)
│   ├── api/fusionApi.js     # REST client: cached lists, ApiError with status
│   ├── context/             # CartContext, ThemeContext, ToastContext, QuickViewContext
│   ├── hooks/               # useProducts, useProduct, useRelatedProducts, useCategories,
│   │                        # useCustomizations, useAsync, useCart, useToast, useTheme,
│   │                        # useQuickView, useReveal, useCountUp, useDebouncedValue,
│   │                        # useLocalStorage, useDocumentTitle
│   ├── utils/               # filterSort.js, cartSummary.js, format.js (₹ formatting)
│   ├── data/plans.js        # Subscription plan content
│   ├── components/
│   │   ├── layout/          # Layout, Navbar, NavDropdown, ThemeToggle, PromoBar, Footer,
│   │   │                    # PageHero (BannerHero, Breadcrumb), AuthLayout, LegacyRedirect
│   │   ├── product/         # ProductCard, FlipCard, NutritionCard, MacroBars, FilterToolbar,
│   │   │                    # ProductGrid, WishlistButton, productParts (Price, Badges, media…)
│   │   ├── category/        # CategoryCard
│   │   ├── cart/            # CartLine
│   │   ├── plans/           # PlanCard
│   │   └── ui/              # Icon, EmptyState, ErrorState, Skeleton, QuantityStepper,
│   │                        # StatCounter, ReviewCard, NewsletterForm
│   ├── pages/               # One component per route (see Routes)
│   └── styles/              # variables, style, components, animations, responsive, fixes
├── server/                  # Local Express API (unchanged)
└── fusionapi/               # Separate repo (jayaparakash/fusion-api): the Vercel API
```

## Routes

| Route           | Page             | Notes                                                                       |
| --------------- | ---------------- | --------------------------------------------------------------------------- |
| `/`             | Home             | Hero, featured categories, specials, best sellers, plans, reviews, newsletter |
| `/about`        | About            | Story, mission, promises, stats, timeline, team, carousel, Fusion Journal (`/about#journal`) |
| `/categories`   | Categories       | All categories with live item counts, plus weekly/monthly plans             |
| `/products`     | Meals            | Full menu; `?category=`, `?q=` and `?sort=` live in the URL                 |
| `/meals/:id`    | Meal Details     | Not-found state for unknown ids                                             |
| `/nutrition`    | Nutrition        | Nutrition explorer with macro bars                                          |
| `/subscription` | Subscriptions    | Plans + comparison table                                                    |
| `/cart`         | Cart             | Quantities, coupons, totals, checkout (demo)                                |
| `/profile`      | Profile          | Static demo, except Favorite Meals (from the wishlist)                      |
| `/login`        | Login            | Demo form                                                                   |
| `/signup`       | Sign Up          | Demo form with password-match check                                         |
| `*`             | 404              |                                                                             |

Old URLs redirect, keeping their query string: `index.html` → `/`, `products.html?category=wraps` → `/products?category=wraps`, `singlepage.html?id=X` → `/meals/X`, and so on for every old page.

## Menu & Data

All menu data lives in the API (`server/data/products.js`, copied to `fusionapi/data/products.js`). The frontend holds no product data.

| Slug                 | Name                       | Items |
| -------------------- | -------------------------- | ----: |
| `healthy-salads`     | Healthy Salads             | 10    |
| `veg-rice-bowls`     | Healthy Veg Ricebowls      | 4     |
| `non-veg-rice-bowls` | Healthy Non-Veg Ricebowls  | 6     |
| `sandwiches`         | Healthy Sandwiches         | 8     |
| `wraps`              | Wraps                      | 8     |
| `pancakes`           | Healthy Pancakes           | 6     |
| `smoothies`          | Healthy Smoothies & Shakes | 14    |
| `healthy-cakes`      | Healthy Cakes              | 9     |
| `weekly-plans`       | Weekly Plans *(plan)*      | n/a   |
| `monthly-plans`      | Monthly Plans *(plan)*     | n/a   |

**Total: 65 products.**

Each product has `id`, `name`, `categorySlug`, `category`, `icon`, `gradient`, `price`, `oldPrice`, macros (`calories`, `protein`, `carbs`, `fat`, `fiber`, `sugar`), `rating`, `ratingCount`, `deliveryTime`, `badges`, `special`, `description`, `ingredients`, `preparation`, `benefits`, `servingSize`, `allergens`, `image1` and `image2`.

Prices are in Indian Rupees (₹) and macros are in grams. Image paths are root-relative (`/images/...`) and are served from `public/`. Two products, `grilled-chicken-salad` and `schezwan-chicken-wrap`, have no photos and show their category icon banner instead.

## REST API

Base URL (production): `https://fusion-api-mu.vercel.app/api`
Base URL (local): `http://localhost:3000/api`

| Method | Endpoint                         | Query params            | Description                          |
| ------ | -------------------------------- | ----------------------- | ------------------------------------ |
| GET    | `/api/products`                  | `category`, `q`, `sort` | List products                        |
| GET    | `/api/products/:id`              | n/a                     | One product (404 if not found)       |
| GET    | `/api/products/:id/related`      | `limit` (default 4)     | Related products (same category first) |
| GET    | `/api/categories`                | n/a                     | All categories                       |
| GET    | `/api/categories/:slug`          | n/a                     | One category                         |
| GET    | `/api/categories/:slug/products` | `q`, `sort`             | Products in one category             |
| GET    | `/api/customizations`            | n/a                     | Base / bread options                 |
| GET    | `/api/health`                    | n/a                     | `{ status, products, categories }`   |

**`sort` values:** `price-low`, `price-high`, `rating`, `protein` (highest first) and `calories` (lowest first). With no `sort`, products are ordered by popularity (`ratingCount`). **`q`** searches name, category and description, ignoring case.

## Frontend Architecture

- **Data layer.** `src/api/fusionApi.js` wraps `fetch`.
  - The full product, category and customisation lists are fetched once per session and cached in memory. If a request fails, it's removed from the cache so Retry fetches again.
  - Every data hook is built on `useAsync` and returns `{ data, loading, error, retry }`.
  - Hooks cancel outdated requests with `AbortController`, so fast navigation can't show stale data.
  - The Meals and Nutrition pages filter and sort the cached list in the browser (`utils/filterSort.js`) for instant results. The search box waits 250 ms after typing stops before filtering.
- **Cart and wishlist.** `CartContext` uses `useReducer` and offers add, remove, setQty, increment, decrement, clear and toggleWishlist.
  - Both are saved to `localStorage` in exactly the format the old site used (table below).
  - A `storage` event listener keeps open tabs in sync.
  - Totals come from `utils/cartSummary.js`: free delivery from ₹999, otherwise ₹40, plus coupon discounts.
- **Pages** are lazy-loaded with `React.lazy` + `Suspense`. The page scrolls to the top on navigation, but not when only filters change. Each page sets its own `document.title`.
- **No HTML injection.** Product text is rendered by React, which escapes it automatically; `dangerouslySetInnerHTML` is never used.

### localStorage keys

| Key                  | Shape                      |
| -------------------- | -------------------------- |
| `fusion_cart_v1`     | `[{ "id": "...", "qty": 2 }]` |
| `fusion_wishlist_v1` | `["product-id", ...]`      |
| `fusion_theme`       | `"light"` or `"dark"`      |

## Styling & Theming

- The original stylesheets live in `src/styles/` and are imported globally, with their design tokens unchanged.
  - The primary colour is Deep Emerald `#1f6b4d`.
  - Headings use Georgia / Playfair Display; body text uses Segoe UI / Helvetica Neue / Arial.
- `fixes.css` holds a few small fixes, made during the migration, for overflow bugs inherited from the old CSS. Plan cards, two-field form rows and slide-in reveals no longer make the page wider than a 360px screen.
- The `Skeleton` loading placeholders use a CSS module, built only from existing tokens.
- Dark mode sets `data-theme="dark"` on `<html>`.

## Deployment

- **Frontend (Vercel):** import the repo, keep the Vite preset (build `npm run build`, output `dist`), and set `VITE_FUSION_API_BASE` if you're not using the default API. `vercel.json` sends every route to `index.html`, so a deep link like `/meals/chicken-doner-salad` works on refresh.
- **Frontend (Netlify):** build `npm run build`, publish `dist`. `public/_redirects` provides the same fallback.
- **API:** unchanged. `fusionapi/` is its own Git repository ([jayaparakash/fusion-api](https://github.com/jayaparakash/fusion-api)) and is deployed to Vercel separately.

## Known Limitations

- **Login, sign-up and newsletter are demo-only.** The forms show a success toast, but nothing is sent to a server and there is no authentication.
- **The profile page is static** placeholder content (except Favorite Meals).
- **There is no real checkout or payment.** "Proceed To Checkout" clears the cart and shows a toast.
- **Two copies of the API exist** (`server/` and `fusionapi/`), with the same data and routes. Any menu change must be made in both.
- `fusionapi/` is recorded in this repo as a Git submodule pointer, but there is no `.gitmodules` file. A fresh clone will therefore contain an empty `fusionapi/` folder. Clone `jayaparakash/fusion-api` into it separately.

---

© FUSION Health Cafe — *A Healthy Lifestyle*
