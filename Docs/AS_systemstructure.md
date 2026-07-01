# AS_systemstructure — UniMind Multilithic Architecture

> **Version:** 1.0  
> **Last updated:** 2026-06-17  
> **Author:** Adnan Shahria

---

## Table of Contents

1. [Overview — What is Multilithic?](#1-overview--what-is-multilithic)
2. [Why Not Monolithic or Micro-Frontend?](#2-why-not-monolithic-or-micro-frontend)
3. [The UniMind File Structure — Annotated](#3-the-unimind-file-structure--annotated)
4. [The Three Pillars of the Pattern](#4-the-three-pillars-of-the-pattern)
   - 4.1 [Multi-Entry HTML Shell Layer](#41-multi-entry-html-shell-layer)
   - 4.2 [Per-Shell React Application Trees](#42-per-shell-react-application-trees)
   - 4.3 [Mirrored Backend API Surface](#43-mirrored-backend-api-surface)
5. [The Full Request Lifecycle](#5-the-full-request-lifecycle)
   - 5.1 [Production (Cloudflare Pages)](#51-production-cloudflare-pages)
   - 5.2 [Development (Vite + Wrangler Proxy)](#52-development-vite--wrangler-proxy)
6. [Routing & SPA Fallback Strategy](#6-routing--spa-fallback-strategy)
7. [Build Pipeline — Vite Multi-Page Mode](#7-build-pipeline--vite-multi-page-mode)
8. [Backend — The Single Catch-All Worker Pattern](#8-backend--the-single-catch-all-worker-pattern)
9. [The Mirrored Directory Convention](#9-the-mirrored-directory-convention)
10. [Shared Layer — Contexts, Utils, CSS](#10-shared-layer--contexts-utils-css)
11. [Implementation Guide — Replicating This Architecture](#11-implementation-guide--replicating-this-architecture)
    - 11.1 [Step 1: Define Your Application Shells](#step-1-define-your-application-shells)
    - 11.2 [Step 2: Set Up Multi-Entry Vite](#step-2-set-up-multi-entry-vite)
    - 11.3 [Step 3: Create Entry Points & App Roots](#step-3-create-entry-points--app-roots)
    - 11.4 [Step 4: Implement the Rewrite Middleware](#step-4-implement-the-rewrite-middleware)
    - 11.5 [Step 5: Configure Cloudflare Pages Routing](#step-5-configure-cloudflare-pages-routing)
    - 11.6 [Step 6: Implement the Catch-All Worker](#step-6-implement-the-catch-all-worker)
    - 11.7 [Step 7: Mirror Your Page Structure in the Backend](#step-7-mirror-your-page-structure-in-the-backend)
    - 11.8 [Step 8: Register All Page Handlers](#step-8-register-all-page-handlers)
12. [Design Principles & Best Practices](#12-design-principles--best-practices)
13. [Gotchas & Anti-Patterns to Avoid](#13-gotchas--anti-patterns-to-avoid)
14. [Comparison Table](#14-comparison-table)

---

## 1. Overview — What is Multilithic?

UniMind is **not** a traditional Single-Page Application. It is also **not** a collection of independently deployed micro-frontends. It occupies a deliberate middle ground we call **"multilithic"**:

> **Multilithic** = Multiple independent SPA "shells" (each with their own HTML entry point, React tree, and routing context), **compiled into a single build artifact** and **deployed as one unit** to Cloudflare Pages.

The key mental model:

```
┌─────────────────────────────────────────────────────┐
│                 Single CF Pages Project              │
│                                                     │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐   │
│  │ index.html  │ │  auth.html  │ │  app.html   │   │
│  │  IndexApp   │ │  AuthApp    │ │  MainApp    │   │
│  │ LandingPage │ │ Login/Signup│ │ Dashboard,  │   │
│  │             │ │             │ │ Feed, Notes │   │
│  │             │ │             │ │ AI, etc.    │   │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘   │
│         │               │               │           │
│         └───────────┬───┘───────────────┘           │
│                     │                               │
│         ┌───────────▼───────────────┐               │
│         │   Shared Layer            │               │
│         │   - index.css             │               │
│         │   - ThemeContext           │               │
│         │   - tursoClient           │               │
│         │   - utils/*               │               │
│         └───────────────────────────┘               │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │  functions/[[route]].ts  (Catch-All Worker)  │   │
│  │  → _api-core/ (API handlers, page handlers) │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

Each shell is a **fully independent React application** with its own:
- HTML file (document-level concerns: `<title>`, fonts, viewport)
- Entry-point TSX file (React root mount)
- App-level component (BrowserRouter, routes, providers)

But they all share:
- A single CSS stylesheet (`index.css`)
- A common design system (Tailwind config, theme tokens)
- Shared utilities (`tursoClient`, `aiClient`, etc.)
- Shared React contexts (`ThemeContext`, etc.)
- A **single Cloudflare Pages deployment**

---

## 2. Why Not Monolithic or Micro-Frontend?

| Concern | Pure Monolith (1 SPA) | Micro-Frontend | **Multilithic (UniMind)** |
|---|---|---|---|
| **Bundle Size** | Every user loads the entire app bundle, even for the landing page | Each micro-app has its own deploy & bundle | Each shell loads **only its own code**. Landing page visitors never download the app dashboard JS |
| **Deployment Complexity** | Simple — one deploy | Complex — orchestrate N deploys, version contracts | Simple — **one `wrangler pages deploy`** |
| **Shared State / Design** | Trivial | Hard (module federation, shared runtime) | Trivial — same codebase, same `node_modules` |
| **SEO / Performance** | Hard to optimize per-section | Good per-app | Each HTML shell has its **own `<title>`, meta tags, and optimized bundle** |
| **Auth Isolation** | All routes in one router — hard to separate concerns | Natural isolation | Natural isolation — `auth.html` is a separate React tree from `app.html` |
| **Hosting** | One deployment | Multiple origins or a gateway | **One deployment, one origin** |

**The UniMind multilithic pattern gives you micro-frontend isolation without micro-frontend operational complexity.**

---

## 3. The UniMind File Structure — Annotated

```
UniMind/
├── frontend/                          # ─── FRONTEND MONOREPO WORKSPACE ───
│   ├── index.html                     # Shell 1: Landing page (public-facing)
│   ├── auth.html                      # Shell 2: Authentication flows
│   ├── app.html                       # Shell 3: The authenticated application
│   ├── vite.config.ts                 # Multi-entry Vite config + dev rewrite middleware
│   ├── package.json                   # Frontend dependencies (React, Vite, Tailwind, etc.)
│   │
│   └── src/
│       ├── entry-index.tsx            # React root for index.html → mounts IndexApp
│       ├── entry-auth.tsx             # React root for auth.html  → mounts AuthApp
│       ├── entry-app.tsx              # React root for app.html   → mounts MainApp
│       ├── index.css                  # SHARED global stylesheet
│       ├── vite-env.d.ts              # Vite type declarations
│       │
│       ├── apps/                      # ─── APPLICATION ROOTS (one per shell) ───
│       │   ├── IndexApp.tsx           # BrowserRouter + routes for landing page
│       │   ├── AuthApp.tsx            # BrowserRouter + routes for auth flows
│       │   └── MainApp.tsx            # BrowserRouter + routes for the main app (50+ routes)
│       │
│       ├── pages/                     # ─── PAGE COMPONENTS (feature-scoped) ───
│       │   ├── LandingPage.tsx        # Used by IndexApp
│       │   ├── AuthPageRoute.tsx      # Used by AuthApp
│       │   ├── FeedPage.tsx           # Used by MainApp
│       │   ├── SettingsPage.tsx       # Used by MainApp
│       │   ├── dashboard/             # Feature module: Dashboard
│       │   │   ├── DashboardPage.tsx
│       │   │   ├── WelcomeHeader.tsx
│       │   │   ├── StatsGrid.tsx
│       │   │   └── ...
│       │   ├── notes/                 # Feature module: Notes
│       │   ├── ai-tutor/             # Feature module: AI Tutor
│       │   ├── communities/          # Feature module: Communities
│       │   ├── messages/             # Feature module: Messaging
│       │   ├── planner/              # Feature module: Study Planner
│       │   ├── research/             # Feature module: Research
│       │   ├── leaderboard/          # Feature module: Leaderboard
│       │   ├── profile/              # Feature module: User Profile
│       │   ├── settings/             # Feature module: Settings sub-pages
│       │   └── admin/                # Feature module: Admin Panel
│       │
│       ├── components/               # ─── REUSABLE COMPONENTS ───
│       │   ├── app/                   # App shell UI (Sidebar, TopBar, AppLayout)
│       │   │   ├── AppLayout.tsx      # Layout wrapper with <Outlet /> for MainApp
│       │   │   ├── Sidebar.tsx
│       │   │   ├── TopBar.tsx
│       │   │   └── MobileBottomBar.tsx
│       │   ├── AuthPage/             # Auth-specific components
│       │   ├── HeroSection/          # Landing page hero
│       │   ├── feed/                  # Feed-specific components
│       │   ├── settings/             # Settings-specific components
│       │   ├── Navbar.tsx            # Landing page navbar
│       │   ├── Footer.tsx            # Landing page footer
│       │   └── ...                    # Shared modals, cards, sections
│       │
│       ├── contexts/                 # ─── SHARED REACT CONTEXTS ───
│       │   ├── ThemeContext.tsx       # Dark/light theme (used by ALL shells)
│       │   └── TopBarContext.tsx      # TopBar state (used by MainApp shell)
│       │
│       └── utils/                    # ─── SHARED UTILITIES ───
│           ├── tursoClient.ts        # Turso DB client (API calls + auth helpers)
│           ├── aiClient.ts           # AI API client
│           ├── imgbbUpload.ts        # Image upload utility
│           ├── communityRoles.ts     # Community role definitions
│           └── cn.ts                 # className merge utility (clsx + tailwind-merge)
│
├── functions/                        # ─── CLOUDFLARE PAGES FUNCTIONS (BACKEND) ───
│   ├── [[route]].ts                  # THE catch-all CF Pages function entry point
│   ├── cloudflare-env.d.ts           # Worker environment type declarations
│   │
│   └── _api-core/                    # Backend application core
│       ├── index.ts                  # Worker entry: request router (fetch handler)
│       ├── utils.ts                  # CORS headers, JWT verification, utilities
│       ├── pagesRouter.ts            # AUTO-GENERATED: aggregates all page-level API handlers
│       │
│       ├── routes/                   # ─── ROUTE HANDLERS (by concern) ───
│       │   ├── auth.ts               # /auth/* routes (login, signup, JWT)
│       │   ├── api.ts                # /api/* core data routes
│       │   ├── metadata.ts           # /api/metadata/* routes
│       │   ├── compress.ts           # /compress/* routes (media processing)
│       │   ├── aiProxy.ts            # AI provider proxy routes
│       │   ├── webSearch.ts          # Web search proxy routes
│       │   ├── imgbbProxy.ts         # Image hosting proxy
│       │   └── llamaparse.ts         # Document parsing routes
│       │
│       ├── api/                      # ─── PAGE-LEVEL API HANDLERS (mirrors frontend/src/pages/) ───
│       │   ├── LandingPage.ts
│       │   ├── AuthPageRoute.ts
│       │   ├── FeedPage.ts
│       │   ├── SettingsPage.ts
│       │   ├── dynamicHandler.ts     # Dynamic table CRUD handler
│       │   ├── dashboard/
│       │   │   ├── DashboardPage.ts  # GET /api/dashboard/data
│       │   │   ├── WelcomeHeader.ts
│       │   │   ├── StatsGrid.ts
│       │   │   └── ...
│       │   ├── notes/
│       │   ├── ai-tutor/
│       │   ├── communities/
│       │   ├── messages/
│       │   ├── planner/
│       │   ├── research/
│       │   ├── leaderboard/
│       │   ├── profile/
│       │   ├── settings/
│       │   └── admin/
│       │
│       └── pages/                    # ─── PAGE-LEVEL BUSINESS LOGIC (stubs/helpers) ───
│           ├── LandingPage.ts
│           ├── AuthPageRoute.ts
│           ├── FeedPage.ts
│           ├── SettingsPage.ts
│           ├── dashboard/
│           ├── notes/
│           └── ... (mirrors api/ structure)
│
├── database/                         # ─── DATABASE LAYER ───
│   ├── turso_schema.sql              # Full schema definition (Turso/LibSQL)
│   ├── schema/                       # Incremental schema files
│   ├── migrate_turso.js              # Migration script
│   └── local.db                      # Local SQLite for development
│
├── compression_service/              # ─── EXTERNAL SERVICE ───
│   ├── main.py                       # Python compression microservice
│   └── requirements.txt
│
├── scripts/                          # ─── DEV SCRIPTS ───
│   ├── dev-start.js                  # Pretty dev server launcher
│   ├── watch-db.js                   # Database change watcher
│   ├── push-secrets.js               # Secret deployment tool
│   └── ...                           # DB utilities, test scripts
│
├── dist/                             # ─── BUILD OUTPUT (deployed to CF Pages) ───
│   ├── index.html                    # Compiled landing page shell
│   ├── auth.html                     # Compiled auth shell
│   ├── app.html                      # Compiled app shell
│   ├── _redirects                    # CF Pages SPA rewrite rules
│   └── assets/                       # Vite-hashed JS/CSS bundles
│
├── package.json                      # Root workspace config + deploy scripts
├── wrangler.toml                     # Cloudflare Workers/Pages configuration
└── .dev.vars                         # Local environment variables (secrets)
```

---

## 4. The Three Pillars of the Pattern

### 4.1 Multi-Entry HTML Shell Layer

Each "application" begins with a plain HTML file at the **root of `frontend/`**:

```
frontend/
├── index.html      →  "/" (landing page, marketing, public)
├── auth.html       →  "/auth" (login, signup, OAuth)
└── app.html        →  "/app/*" (the authenticated SPA)
```

Each HTML file is a **complete standalone document** with its own:

- `<title>` — SEO and tab labeling (`UNIMIND - AI-Powered Academic Ecosystem` vs `UNIMIND - Workspace`)
- `<meta viewport>` — per-shell viewport rules
- Font preloads
- A `<script type="module">` pointing to its own entry-point TSX

```html
<!-- index.html -->
<script type="module" src="/src/entry-index.tsx"></script>

<!-- auth.html -->
<script type="module" src="/src/entry-auth.tsx"></script>

<!-- app.html -->
<script type="module" src="/src/entry-app.tsx"></script>
```

**Why this matters:** Vite sees each HTML file as a separate "page" in its multi-page build. Each gets its own JS chunk graph. The landing page bundle never includes dashboard components. The auth bundle never includes the heavy app code.

### 4.2 Per-Shell React Application Trees

Each entry-point TSX file creates a **completely independent React root**:

```
entry-index.tsx  →  IndexApp  →  BrowserRouter { "/" → LandingPage }
entry-auth.tsx   →  AuthApp   →  BrowserRouter { "/auth" → AuthPageRoute }
entry-app.tsx    →  MainApp   →  BrowserRouter { "/app/*" → AppLayout → 50+ routes }
```

These are **not** the same React tree. They do **not** share runtime state, router context, or component instances. They are separate React applications that happen to share source code.

**Critical design decision:** Each App component creates its own `<BrowserRouter>`. This means:
- `IndexApp` only knows about `/` and `/index.html`
- `AuthApp` only knows about `/auth` and `/auth.html`
- `MainApp` only knows about `/app/*` routes

Navigation **between shells** is done via full-page navigation (`window.location.href`), not React Router's `<Link>`. This is intentional — it forces a complete context reset (new JS bundle, fresh React tree, clean state).

### 4.3 Mirrored Backend API Surface

The backend (`functions/_api-core/`) mirrors the frontend page structure **exactly**:

```
Frontend Page                    →  Backend API Handler
───────────────────────────────  →  ──────────────────────────────────
src/pages/dashboard/             →  _api-core/api/dashboard/
  DashboardPage.tsx              →    DashboardPage.ts
  StatsGrid.tsx                  →    StatsGrid.ts
  WelcomeHeader.tsx              →    WelcomeHeader.ts

src/pages/notes/                 →  _api-core/api/notes/
  NotesPage.tsx                  →    NotesPage.ts
  NotesList.tsx                  →    NotesList.ts

src/pages/ai-tutor/              →  _api-core/api/ai-tutor/
  AITutorPage.tsx                →    AITutorPage.ts
```

This is **the mirrored directory convention** — it makes it trivially easy to locate the backend handler for any frontend component. If a developer is looking at `pages/dashboard/StatsGrid.tsx` and needs to find its API, they know it's at `_api-core/api/dashboard/StatsGrid.ts`.

---

## 5. The Full Request Lifecycle

### 5.1 Production (Cloudflare Pages)

```
User visits unimind.pages.dev/app/notes
                │
                ▼
┌──────────────────────────────────┐
│  Cloudflare Pages CDN            │
│  1. Check: is /app/notes a       │
│     static file? NO              │
│  2. Check _redirects:            │
│     "/app/* → /app.html 200"     │
│  3. Serve app.html (200 rewrite) │
└───────────────┬──────────────────┘
                │
                ▼
┌──────────────────────────────────┐
│  Browser loads app.html          │
│  1. Parse HTML, load fonts       │
│  2. Execute entry-app.tsx        │
│  3. Mount MainApp React tree     │
│  4. BrowserRouter reads          │
│     pathname "/app/notes"        │
│  5. Renders <AppLayout>          │
│     → <NotesPage />              │
└───────────────┬──────────────────┘
                │
                ▼
┌──────────────────────────────────┐
│  NotesPage component fires       │
│  fetch('/api/notes/data')        │
│                                  │
│  CF Pages Function catches:      │
│  functions/[[route]].ts          │
│  → _api-core/index.ts            │
│  → handleApiRoutes or            │
│    handleAllPagesRoutes           │
│  → api/notes/NotesPage.ts        │
│  → Returns JSON                  │
└──────────────────────────────────┘
```

### 5.2 Development (Vite + Wrangler Proxy)

```
User visits localhost:8788/app/notes
                │
                ▼
┌──────────────────────────────────┐
│  Wrangler Dev Server (:8788)     │
│  functions/[[route]].ts fires    │
│  1. "/app/notes" — not static,   │
│     not /api, not /auth/         │
│  2. Falls through to             │
│     context.next()               │
│  3. Wrangler proxies to Vite     │
│     dev server (:5173)           │
└───────────────┬──────────────────┘
                │
                ▼
┌──────────────────────────────────┐
│  Vite Dev Server (:5173)         │
│  Custom rewrite middleware:      │
│  1. req.url starts with "/app"   │
│     and has no file extension    │
│  2. Rewrite: req.url = "/app.html"│
│  3. Serve app.html with HMR     │
└───────────────┬──────────────────┘
                │
                ▼
   (Same React flow as production)

API calls (fetch('/api/...')) from the React app:
   Vite proxy config forwards /api/* → wrangler (:8788)
   → [[route]].ts → _api-core → handler → JSON response
```

**Key dev mechanism:** The Vite `configureServer` plugin rewrites `/app/*` requests to `/app.html` so that Vite's dev server correctly serves the right HTML shell for SPA sub-routes. Without this, refreshing `/app/notes` in dev would 404.

---

## 6. Routing & SPA Fallback Strategy

### The `_redirects` File

The build process produces a `_redirects` file in `dist/`:

```
/app/* /app.html 200
/* /index.html 200
```

**Rule ordering matters.** Cloudflare Pages processes these top-to-bottom:
1. Any request under `/app/*` serves `app.html` (200 rewrite, not redirect)
2. Everything else falls back to `index.html`

The `auth.html` shell doesn't need a `_redirects` entry because `/auth` is served by the Cloudflare Pages Function (the catch-all worker) which does its own routing.

### The Vite Dev Rewrite Middleware

In development, the equivalent of `_redirects` is handled by a custom Vite plugin:

```typescript
{
  name: 'rewrite-middleware',
  configureServer(server) {
    server.middlewares.use((req, res, next) => {
      if (req.url && req.url.startsWith('/app') && !req.url.includes('.')) {
        req.url = '/app.html'
      }
      if (req.url && req.url === '/auth') {
        req.url = '/auth.html'
      }
      next()
    })
  }
}
```

---

## 7. Build Pipeline — Vite Multi-Page Mode

The `vite.config.ts` uses Rollup's `input` option to declare multiple entry points:

```typescript
build: {
  outDir: '../dist',
  emptyOutDir: true,
  rollupOptions: {
    input: {
      main: './index.html',
      auth: './auth.html',
      app: './app.html'
    }
  }
}
```

**What this produces:**

```
dist/
├── index.html              # Compiled shell 1
├── auth.html               # Compiled shell 2
├── app.html                # Compiled shell 3
├── _redirects              # SPA fallback rules
└── assets/
    ├── main-[hash].js      # IndexApp bundle (small — just landing page)
    ├── main-[hash].css     # IndexApp styles
    ├── auth-[hash].js      # AuthApp bundle (small — just auth forms)
    ├── auth-[hash].css     # AuthApp styles
    ├── app-[hash].js       # MainApp bundle (larger — the full app)
    ├── app-[hash].css      # MainApp styles
    └── vendor-[hash].js    # Shared vendor chunks (React, etc.)
```

Vite automatically code-splits shared dependencies (React, react-dom, etc.) into common vendor chunks. If a module is imported by multiple entry points, Vite deduplicates it.

---

## 8. Backend — The Single Catch-All Worker Pattern

UniMind uses a **single Cloudflare Pages Function** with a catch-all route (`[[route]].ts`). This function acts as the gatekeeper for every request:

```
┌────────────────────────────────────────┐
│  [[route]].ts — The Gatekeeper         │
│                                        │
│  Is it a static asset?                 │
│  (.html, .js, .css, .png, etc.)        │
│  → YES: context.next() (let CF serve)  │
│                                        │
│  Is it /api/*, /auth/*, /compress/*,   │
│  or /status?                           │
│  → YES: Forward to _api-core worker    │
│                                        │
│  Anything else?                        │
│  → context.next() (SPA fallback)       │
└────────────────────────────────────────┘
```

Inside `_api-core/index.ts`, the worker uses a **chain-of-responsibility** pattern:

```typescript
// Try each handler in sequence — first non-null response wins
let response = await handleAiProxyRoutes(url, request, env);
if (response) return response;

response = await handleAuthRoutes(url, request, db, env);
if (response) return response;

response = await handleApiRoutes(url, request, db, env);
if (response) return response;

// ... more handlers ...

response = await handleAllPagesRoutes(url, request, db, env);
if (response) return response;

// Nothing matched
return new Response(JSON.stringify({ error: "Not Found" }), { status: 404 });
```

Each handler returns `null` if the request doesn't match its routes, or a `Response` if it does. This is elegant because:
- No complex routing framework needed
- Each handler is self-contained
- Order defines priority (auth before API before pages)

---

## 9. The Mirrored Directory Convention

This is the most distinctive aspect of the UniMind architecture. The backend directory structure under `_api-core/api/` **exactly mirrors** the frontend page structure under `src/pages/`:

```
src/pages/                          _api-core/api/
├── dashboard/                      ├── dashboard/
│   ├── DashboardPage.tsx    ←→    │   ├── DashboardPage.ts
│   ├── StatsGrid.tsx        ←→    │   ├── StatsGrid.ts
│   ├── WelcomeHeader.tsx    ←→    │   ├── WelcomeHeader.ts
│   ├── AISuggestions.tsx    ←→    │   ├── AISuggestions.ts
│   ├── QuickActions.tsx     ←→    │   ├── QuickActions.ts
│   └── UpcomingSchedule.tsx ←→    │   └── UpcomingSchedule.ts
├── notes/                          ├── notes/
│   ├── NotesPage.tsx        ←→    │   ├── NotesPage.ts
│   ├── NotesList.tsx        ←→    │   ├── NotesList.ts
│   └── workspace/           ←→    │   └── workspace/
│       ├── ChatPane.tsx     ←→    │       ├── ChatPane.ts
│       └── EditorPane/      ←→    │       └── EditorPane/
│           └── index.tsx    ←→    │           └── index.ts
└── ...                             └── ...
```

**The rule is simple:** For every frontend page/component file `src/pages/{path}/{Name}.tsx`, there exists a backend handler at `_api-core/api/{path}/{Name}.ts` that exposes the API route `GET/POST /api/{path}/{name}/data` (or similar).

### Why This Matters

1. **Navigability** — Any developer can instantly find the backend for any page
2. **Ownership** — Each feature module "owns" its full vertical slice
3. **Code generation** — The `pagesRouter.ts` is auto-generated by scanning this structure
4. **Onboarding** — New developers understand the mapping instantly

---

## 10. Shared Layer — Contexts, Utils, CSS

### Shared Across ALL Shells

| Resource | Path | Used By |
|---|---|---|
| Global CSS | `src/index.css` | All shells (imported by all entry points) |
| Theme system | `src/contexts/ThemeContext.tsx` | All shells |
| DB client | `src/utils/tursoClient.ts` | All shells that need data |
| AI client | `src/utils/aiClient.ts` | MainApp shell |
| className merge | `src/utils/cn.ts` | All components |

### Shell-Scoped Resources

| Resource | Path | Used By |
|---|---|---|
| TopBar context | `src/contexts/TopBarContext.tsx` | MainApp only |
| AppLayout | `src/components/app/AppLayout.tsx` | MainApp only |
| Sidebar | `src/components/app/Sidebar.tsx` | MainApp only |
| Landing Navbar | `src/components/Navbar.tsx` | IndexApp only |

This scoping is **implicit** — it's enforced by the import graph, not by configuration. `IndexApp` simply never imports `AppLayout`, so it's never included in the landing page bundle.

---

## 11. Implementation Guide — Replicating This Architecture

Here is a step-by-step guide to implementing the multilithic pattern from scratch in a new project.

### Step 1: Define Your Application Shells

Before writing any code, decide on your shells. Ask: **what are the fundamentally different "modes" a user experiences?**

Common shell breakdowns:

```
E-Commerce:    marketing.html | shop.html      | checkout.html | admin.html
SaaS:          landing.html   | auth.html      | app.html      | admin.html
Content:       index.html     | editor.html    | reader.html
```

**Rules of thumb:**
- Different authentication states → different shells
- Vastly different bundle requirements → different shells
- Different SEO needs → different shells
- Do NOT create a shell per "page" — that defeats the purpose. Group by **mode**.

### Step 2: Set Up Multi-Entry Vite

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [
    react(),
    {
      name: 'shell-rewrite-middleware',
      configureServer(server) {
        server.middlewares.use((req, res, next) => {
          // Rewrite SPA sub-routes to their shell HTML in dev mode
          if (req.url?.startsWith('/app') && !req.url.includes('.')) {
            req.url = '/app.html'
          }
          if (req.url?.startsWith('/auth') && !req.url.includes('.')) {
            req.url = '/auth.html'
          }
          // Add more rewrites for each shell...
          next()
        })
      }
    }
  ],
  build: {
    rollupOptions: {
      input: {
        main: './index.html',       // Shell 1
        auth: './auth.html',        // Shell 2
        app:  './app.html',         // Shell 3
        // Add more as needed
      }
    }
  }
})
```

### Step 3: Create Entry Points & App Roots

For each shell, create three files:

**1. The HTML shell:**
```html
<!-- app.html -->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>MyApp - Dashboard</title>
    <!-- Shell-specific meta tags, fonts, etc. -->
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/entry-app.tsx"></script>
  </body>
</html>
```

**2. The entry-point TSX:**
```tsx
// src/entry-app.tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import MainApp from './apps/MainApp'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <MainApp />
  </React.StrictMode>,
)
```

**3. The App root component:**
```tsx
// src/apps/MainApp.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom'
import { AppLayout } from '../components/app/AppLayout'
import { DashboardPage } from '../pages/dashboard/DashboardPage'
import { SettingsPage } from '../pages/settings/SettingsPage'

function MainApp() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/app" element={<AppLayout />}>
          <Route index element={<DashboardPage />} />
          <Route path="settings" element={<SettingsPage />} />
          {/* ... */}
        </Route>
      </Routes>
    </BrowserRouter>
  )
}

export default MainApp
```

### Step 4: Implement the Rewrite Middleware

The dev rewrite middleware (Step 2) handles development. For production on Cloudflare Pages, create a `_redirects` file (or use `_routes.json`):

```
# _redirects — placed in public/ so it copies to dist/
/app/*  /app.html  200
/auth/* /auth.html 200
/*      /index.html 200
```

**Important:** Order matters. More specific rules go first. The `200` status means "serve this file but keep the URL" (SPA rewrite), NOT a `301`/`302` redirect.

### Step 5: Configure Cloudflare Pages Routing

In `wrangler.toml`:

```toml
name = "my-project"
compatibility_date = "2024-01-01"
compatibility_flags = ["nodejs_compat"]
```

The `functions/` directory is auto-detected by Cloudflare Pages. You don't need to configure it manually.

### Step 6: Implement the Catch-All Worker

```typescript
// functions/[[route]].ts
import worker from './_api-core/index'

export const onRequest = async (context) => {
  const url = new URL(context.request.url)

  // Let static assets pass through to CF Pages CDN
  const staticExts = ['.html', '.js', '.css', '.png', '.svg', '.ico', '.woff', '.woff2']
  if (staticExts.some(ext => url.pathname.endsWith(ext))) {
    return context.next()
  }

  // Route API calls to the worker
  if (
    url.pathname.startsWith('/api') ||
    url.pathname.startsWith('/auth/')
  ) {
    return worker.fetch(context.request, context.env, context)
  }

  // Everything else: SPA fallback (CF Pages serves the right HTML via _redirects)
  return context.next()
}
```

### Step 7: Mirror Your Page Structure in the Backend

For every frontend feature module, create a corresponding backend module:

```
src/pages/dashboard/DashboardPage.tsx
                 ↕
_api-core/api/dashboard/DashboardPage.ts
```

Each handler follows a uniform pattern:

```typescript
// _api-core/api/dashboard/DashboardPage.ts
import { Client } from "@libsql/client/web"
import { corsHeaders, verifyToken } from "../../utils"

export const handleDashboardPageRoute = async (
  url: URL,
  request: Request,
  db: Client | null,
  env?: any
): Promise<Response | null> => {
  // Only handle our specific route
  if (url.pathname !== '/api/dashboard/data' || request.method !== 'GET') {
    return null  // Not our route — pass to next handler
  }

  // Auth check
  const payload = await verifyToken(request, env.JWT_SECRET)
  if (!payload) {
    return new Response(JSON.stringify({ error: "Unauthorized" }), {
      status: 401, headers: corsHeaders
    })
  }

  // Business logic
  const result = await db.execute({
    sql: "SELECT * FROM dashboard_data WHERE user_id = ?",
    args: [payload.userId]
  })

  return new Response(JSON.stringify({ success: true, data: result.rows }), {
    status: 200,
    headers: { ...corsHeaders, "Content-Type": "application/json" }
  })
}
```

### Step 8: Register All Page Handlers

Create a pages router that aggregates all handlers. This can be auto-generated:

```typescript
// _api-core/pagesRouter.ts
import { handleDashboardPageRoute } from "./api/dashboard/DashboardPage"
import { handleNotesPageRoute } from "./api/notes/NotesPage"
// ... import all handlers

export const handleAllPagesRoutes = async (url, request, db, env) => {
  let res = null

  res = await handleDashboardPageRoute(url, request, db, env)
  if (res) return res

  res = await handleNotesPageRoute(url, request, db, env)
  if (res) return res

  // ... all handlers

  return null
}
```

---

## 12. Design Principles & Best Practices

### 1. Shell Boundaries Are Navigation Boundaries

**Do:** Navigate between shells with full page loads:
```tsx
// In IndexApp (landing page), link to the app:
<a href="/app">Go to Dashboard</a>
// NOT: <Link to="/app"> (Link only works within the same BrowserRouter)
```

**Do:** Navigate within a shell using React Router:
```tsx
// In MainApp, navigate between app pages:
<Link to="/app/notes">Notes</Link>
```

### 2. Feature Modules Are Self-Contained Vertical Slices

Each feature directory (`pages/dashboard/`, `pages/notes/`, etc.) should contain:
- The page component
- All sub-components used only by that page
- Types/interfaces specific to that feature

**Do NOT** put feature-specific components in the top-level `components/` directory. That directory is for truly shared UI primitives.

### 3. The Backend Mirror Is a Convention, Not a Framework

There's no build tool enforcing the mirror. It's a team convention. If you're building a generator script, scan `src/pages/` recursively and scaffold `_api-core/api/` files automatically.

### 4. Each Handler Is an Independent Unit

Handlers should:
- Return `null` if the request doesn't match
- Return a complete `Response` if it does
- Be stateless (no module-level mutable variables)
- Handle their own auth verification

### 5. Shared Code Goes in `utils/`, Not in Feature Modules

If two feature modules need the same helper, promote it to `utils/`. But be judicious — not everything needs to be "shared". Some duplication is acceptable to maintain feature isolation.

### 6. Keep HTML Shells Minimal

HTML shells should contain **only**:
- Document metadata (`<title>`, `<meta>`, fonts)
- A `<div id="root"></div>`
- A single `<script>` tag

No inline styles, no inline scripts, no third-party CDN scripts. Everything goes through Vite's module system.

---

## 13. Gotchas & Anti-Patterns to Avoid

### ❌ Anti-Pattern: Sharing Router Context Between Shells

```tsx
// WRONG — this doesn't work. Each shell has its own BrowserRouter.
// You can't <Link> from IndexApp to a MainApp route.
<Link to="/app/notes">Go to Notes</Link>  // inside IndexApp
```

**Fix:** Use `<a href="/app/notes">` or `window.location.href = '/app/notes'` for cross-shell navigation.

### ❌ Anti-Pattern: Giant Monolithic CSS

Even though `index.css` is shared, don't let it grow unbounded. Use Tailwind utility classes and component-scoped styles. The shared CSS should contain:
- CSS custom properties (design tokens)
- Global resets
- Font declarations
- Utility classes that Tailwind doesn't cover

### ❌ Anti-Pattern: Importing App-Shell Components in Landing Shell

```tsx
// WRONG — this pulls MainApp's AppLayout into the landing page bundle
import { AppLayout } from '../components/app/AppLayout'  // inside LandingPage.tsx
```

**Fix:** Maintain strict import discipline. Landing page components import only from `components/` (shared) and their own directory.

### ❌ Anti-Pattern: Hardcoding URLs in API Handlers

```typescript
// WRONG
if (url.pathname === '/api/dashboard/data') { ... }
// This works but is fragile. Better:
const ROUTE = '/api/dashboard/data'
if (url.pathname === ROUTE && request.method === 'GET') { ... }
```

### ❌ Anti-Pattern: Skipping the `context.next()` Fallback

In the catch-all worker, always have a final `context.next()` for unmatched routes. Without it, Cloudflare Pages can't serve static files or apply `_redirects`.

### ⚠️ Gotcha: Vite Dev Server IPv4/IPv6

On Node 17+, Vite and Wrangler may default to different IP families (IPv6 vs IPv4), causing `ECONNRESET`. Force IPv4:

```typescript
server: {
  host: '127.0.0.1',  // Force IPv4
  port: 5173,
  strictPort: true,
}
```

### ⚠️ Gotcha: HMR Paths in the Catch-All Worker

The catch-all worker must pass through Vite's HMR paths (`/@*`, `/node_modules/*`, `/src/*`) in development, or HMR will break:

```typescript
if (
  url.pathname.startsWith('/@') ||
  url.pathname.startsWith('/node_modules') ||
  url.pathname.startsWith('/src/')
) {
  return context.next()
}
```

---

## 14. Comparison Table

| Feature | UniMind Multilithic | Next.js App Router | Create React App | Module Federation |
|---|---|---|---|---|
| **Entry Points** | Multiple HTML files | One (generated by Next) | One `index.html` | Multiple remotes |
| **Bundle Isolation** | Per-shell (automatic) | Per-route (via RSC) | None | Per-remote |
| **Deploy Unit** | Single CF Pages deploy | Single Vercel deploy | Single static deploy | N deploys + host |
| **Runtime Framework** | None (vanilla Vite) | Next.js runtime | CRA runtime | Webpack runtime |
| **SSR** | No (CSR only) | Yes (RSC/SSR) | No | Optional |
| **Backend Coupling** | Mirrored but decoupled | Tight (API routes in app/) | None | None |
| **Cross-Shell State** | None (intentional) | Shared via server | N/A (one app) | Shared store required |
| **Hosting** | Cloudflare Pages | Vercel / Node server | Any static host | Any, with config |
| **Complexity** | Low-Medium | Medium-High | Low | Very High |
| **Best For** | Products with distinct modes + edge hosting | Full-stack React with SSR | Simple SPAs | Enterprise micro-frontend |

---

> **The multilithic pattern is not a framework.** It's a file structure convention + a Vite multi-page build + a Cloudflare Pages catch-all worker. Its power comes from its simplicity: no custom runtime, no module federation, no build orchestration. Just plain files, clear conventions, and one deployment.
