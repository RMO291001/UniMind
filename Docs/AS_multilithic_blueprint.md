# AS — The Multilithic Architecture Blueprint

> **A universal implementation guide for building multi-shell web applications on a single deployment.**
>n
> This document is project-agnostic. It teaches the **pattern**, not a specific product.
> Use it as the foundational reference when starting any new project.
>
> Created by Adan Shahria — June 2026

---

## Table of Contents

1. [What Is This Document?](#1-what-is-this-document)
2. [The Core Concept in 60 Seconds](#2-the-core-concept-in-60-seconds)
3. [When Should You Use This?](#3-when-should-you-use-this)
4. [The Universal Project Structure](#4-the-universal-project-structure)
5. [Architecture — The 7 Layers](#5-architecture--the-7-layers)
   - 5.1 [Layer 1: HTML Shells](#51-layer-1-html-shells)
   - 5.2 [Layer 2: Entry Points & React Roots](#52-layer-2-entry-points--react-roots)
   - 5.3 [Layer 3: Application Roots (The Router Layer)](#53-layer-3-application-roots-the-router-layer)
   - 5.4 [Layer 4: Pages & Feature Modules](#54-layer-4-pages--feature-modules)
   - 5.5 [Layer 5: Shared Foundation (CSS, Contexts, Utils)](#55-layer-5-shared-foundation-css-contexts-utils)
   - 5.6 [Layer 6: The Backend Worker](#56-layer-6-the-backend-worker)
   - 5.7 [Layer 7: The Database Layer](#57-layer-7-the-database-layer)
6. [The Build Pipeline — Vite Multi-Page Mode](#6-the-build-pipeline--vite-multi-page-mode)
7. [Routing — The Three-Layer System](#7-routing--the-three-layer-system)
8. [The Dynamic CRUD Handler](#8-the-dynamic-crud-handler)
9. [Authentication Pattern](#9-authentication-pattern)
10. [Environment Variables — The Three Channels](#10-environment-variables--the-three-channels)
11. [The Mirrored Directory Convention](#11-the-mirrored-directory-convention)
12. [The Design Token System](#12-the-design-token-system)
13. [The Complete Request Lifecycle](#13-the-complete-request-lifecycle)
14. [Worked Example A: E-Commerce Platform](#14-worked-example-a-e-commerce-platform)
15. [Worked Example B: SaaS Dashboard](#15-worked-example-b-saas-dashboard)
16. [Worked Example C: Educational Platform](#16-worked-example-c-educational-platform)
17. [Step-by-Step: Starting a New Project](#17-step-by-step-starting-a-new-project)
18. [Conventions & Rules](#18-conventions--rules)
19. [Anti-Patterns & Gotchas](#19-anti-patterns--gotchas)
20. [Checklists](#20-checklists)

---

## 1. What Is This Document?

This is the **canonical guide** for implementing the **multilithic architecture pattern** — a system where multiple independent Single-Page Applications (shells) are compiled into a single build artifact and deployed as one unit to Cloudflare Pages.

**Who is this for?**
- A developer who has never seen this pattern before and needs to build a new project using it
- A team onboarding new members onto a project that uses this pattern
- You, starting your next project, 6 months from now, when you've forgotten the details

**What this document is NOT:**
- A reference for any specific product (no feature names, no product-specific business logic)
- A framework or library — this is a set of conventions and configurations
- Opinionated about your UI framework beyond React + Vite (you could adapt this to Vue/Svelte)

---

## 2. The Core Concept in 60 Seconds

Imagine you're building an application with a **marketing site**, a **login page**, and a **dashboard**. In a traditional SPA, these are all routes inside one giant React app. Every visitor downloads the dashboard code even if they only came to read your marketing page.

The multilithic pattern says: **make each of those a separate HTML file, with its own React tree, but keep them in the same codebase and deploy them together.**

```
┌──────────────────────────────────────────┐
│         ONE Cloudflare Pages Deploy       │
│                                          │
│  ┌────────────┐ ┌────────────┐ ┌──────────────┐
│  │ index.html │ │ auth.html  │ │  app.html    │
│  │ LandingApp │ │ AuthApp    │ │  DashboardApp│
│  │ ~40KB JS   │ │ ~25KB JS   │ │  ~300KB JS   │
│  └────────────┘ └────────────┘ └──────────────┘
│         │              │              │
│         └──────────────┼──────────────┘
│                        │
│              Shared: CSS, utils, types
│                        │
│         ┌──────────────▼──────────────┐
│         │  Backend Worker              │
│         │  (Cloudflare Pages Function) │
│         │  Single catch-all handler    │
│         └─────────────────────────────┘
└──────────────────────────────────────────┘
```

**Result:**
- Marketing visitors load 40KB, not 300KB
- Each shell has its own `<title>`, meta tags, and SEO
- One `wrangler pages deploy` ships everything
- Shared code (themes, utilities, types) is written once

---

## 3. When Should You Use This?

### ✅ Use This Pattern When:

| Situation | Why It Fits |
|---|---|
| You have 2–5 **distinct user modes** (marketing, auth, dashboard, admin) | Each mode becomes a shell with its own bundle |
| You want **one deployment** (no microservice orchestration) | `wrangler pages deploy dist` — done |
| Your team is **< 20 people** | Convention over infrastructure; everyone works in one repo |
| You need **per-section SEO** | Each shell has its own `<title>`, `<meta>`, and optimized bundle |
| You want **bundle isolation** without micro-frontend complexity | Landing page visitors never download dashboard code |
| You're deploying to **Cloudflare Pages, Netlify, or Vercel** | One origin, one CDN, one billing account |

### ❌ Don't Use This Pattern When:

| Situation | Better Alternative |
|---|---|
| 30+ developers working on independent features | Module Federation / Micro-Frontends |
| You need SSR / Server Components for SEO-heavy pages | Next.js App Router, Remix, Astro |
| Your app is truly one simple SPA with no distinct modes | Standard Vite SPA (skip the multi-shell complexity) |
| Different features require different frameworks (React + Vue) | Micro-Frontends with Module Federation |
| You need real-time streaming server rendering | Next.js, Remix |

---

## 4. The Universal Project Structure

This is the skeleton every multilithic project should follow. Copy it. The directory names are conventions, not framework requirements.

```
my-project/
│
│   ═══ ROOT (Workspace, deployment, orchestration) ═══
│
├── package.json                     # NPM workspace root
│                                    #   "workspaces": ["frontend"]
│                                    #   Scripts: dev, build, deploy
│
├── wrangler.toml                    # Cloudflare Pages config
├── .dev.vars                        # 🔒 Backend secrets (DB URL, JWT secret, API keys)
├── .gitignore                       # node_modules, .dev.vars, .env, dist/
│
│   ═══ FRONTEND (The entire client-side application) ═══
│
├── frontend/
│   │
│   │  ── Shell HTML Files (one per user mode) ──
│   ├── index.html                   # Shell 1: Public-facing pages
│   ├── auth.html                    # Shell 2: Authentication flows
│   ├── app.html                     # Shell 3: Authenticated application
│   ├── admin.html                   # Shell 4: Admin panel (optional)
│   │
│   │  ── Build & Tooling ──
│   ├── vite.config.ts               # Multi-entry config + dev rewrite middleware
│   ├── package.json                 # Frontend dependencies
│   ├── tsconfig.json
│   ├── tailwind.config.js           # Design tokens
│   ├── postcss.config.js
│   │
│   │  ── Static Assets ──
│   ├── public/
│   │   ├── favicon.png
│   │   └── _redirects               # SPA rewrite rules for production
│   │
│   │  ── Source Code ──
│   └── src/
│       │
│       │  ── Entry Points (one per shell) ──
│       ├── entry-index.tsx           # Creates React root → mounts IndexApp
│       ├── entry-auth.tsx            # Creates React root → mounts AuthApp
│       ├── entry-app.tsx             # Creates React root → mounts MainApp
│       ├── entry-admin.tsx           # Creates React root → mounts AdminApp
│       │
│       │  ── Shared Stylesheet ──
│       ├── index.css                 # Design tokens, themes, utilities
│       │
│       │  ── Application Roots (one per shell) ──
│       ├── apps/
│       │   ├── IndexApp.tsx          # BrowserRouter + routes for shell 1
│       │   ├── AuthApp.tsx           # BrowserRouter + routes for shell 2
│       │   ├── MainApp.tsx           # BrowserRouter + routes for shell 3
│       │   └── AdminApp.tsx          # BrowserRouter + routes for shell 4
│       │
│       │  ── Feature Modules ──
│       ├── pages/
│       │   ├── LandingPage.tsx       # Used by IndexApp
│       │   ├── PricingPage.tsx       # Used by IndexApp
│       │   ├── AuthPage.tsx          # Used by AuthApp
│       │   │
│       │   ├── {feature-a}/          # Feature module A
│       │   │   ├── FeatureAPage.tsx  # Main page component
│       │   │   ├── SubComponentA.tsx # Private sub-component
│       │   │   └── SubComponentB.tsx # Private sub-component
│       │   │
│       │   ├── {feature-b}/          # Feature module B
│       │   ├── {feature-c}/          # Feature module C
│       │   ├── settings/             # Settings sub-pages
│       │   └── admin/                # Admin pages
│       │
│       │  ── Reusable Components ──
│       ├── components/
│       │   ├── app/                  # Shell 3 chrome (sidebar, topbar, layout)
│       │   │   ├── AppLayout.tsx
│       │   │   ├── Sidebar.tsx
│       │   │   └── TopBar.tsx
│       │   ├── landing/              # Shell 1 components (hero, footer, navbar)
│       │   ├── auth/                 # Shell 2 components (forms, OAuth buttons)
│       │   └── shared/               # Cross-shell (modals, buttons, cards)
│       │
│       │  ── Shared Contexts ──
│       ├── contexts/
│       │   ├── ThemeContext.tsx       # Used by ALL shells
│       │   └── AuthContext.tsx        # Used by shells that need auth state
│       │
│       │  ── Shared Utilities ──
│       └── utils/
│           ├── apiClient.ts          # HTTP client with JWT auth
│           ├── cn.ts                 # className merge utility
│           └── constants.ts          # App-wide constants
│
│   ═══ BACKEND (Cloudflare Pages Functions) ═══
│
├── functions/
│   ├── [[route]].ts                 # Catch-all entry point
│   ├── cloudflare-env.d.ts          # Type declarations
│   │
│   └── _api-core/                   # Backend application code
│       ├── index.ts                 # Worker fetch handler (chain of responsibility)
│       ├── utils.ts                 # CORS, JWT, password hashing
│       │
│       ├── routes/                  # Handlers grouped by concern
│       │   ├── auth.ts              # /auth/register, /auth/login
│       │   └── api.ts               # /api/* core routes
│       │
│       └── api/                     # Page-level handlers (mirrors pages/)
│           ├── dynamicHandler.ts    # Generic CRUD for any table
│           ├── {feature-a}/
│           │   └── FeatureAPage.ts  # Mirrors pages/{feature-a}/FeatureAPage.tsx
│           └── {feature-b}/
│               └── FeatureBPage.ts
│
│   ═══ DATABASE ═══
│
├── database/
│   ├── schema.sql                   # Full canonical schema
│   └── migrations/                  # Incremental migrations
│
│   ═══ BUILD OUTPUT ═══
│
└── dist/                            # What gets deployed
    ├── index.html                   # Compiled shell 1
    ├── auth.html                    # Compiled shell 2
    ├── app.html                     # Compiled shell 3
    ├── admin.html                   # Compiled shell 4
    ├── _redirects                   # SPA rewrite rules
    └── assets/                      # Hashed JS/CSS bundles
```

---

## 5. Architecture — The 7 Layers

### 5.1 Layer 1: HTML Shells

A **shell** is a standalone HTML file that serves as the entry point for one user experience mode. Each shell loads its own JavaScript bundle. Each has its own `<title>`, `<meta>` tags, and fonts.

**How many shells do you need?** One per fundamentally different user mode:

| User Mode | Shell | Reasoning |
|---|---|---|
| Visitor browsing your marketing site | `index.html` | Lightweight, SEO-optimized, no auth required |
| User logging in or registering | `auth.html` | Separate from both marketing and app, minimal bundle |
| Authenticated user using the product | `app.html` | Full-featured SPA, largest bundle |
| Admin managing the system | `admin.html` | Sensitive, separate from user-facing code |

**Template for a shell HTML file:**

```html
<!doctype html>
<html lang="en" class="dark">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/png" href="/favicon.png" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>YOUR APP — Page Title</title>
    <meta name="description" content="SEO description for this shell" />

    <!-- Font preloads -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/entry-{shell}.tsx"></script>
  </body>
</html>
```

**Rules:**
- ✅ Only document-level concerns (`<meta>`, `<title>`, `<link>`, font preloads)
- ✅ Exactly one `<div id="root"></div>`
- ✅ Exactly one `<script type="module">`
- ❌ No inline CSS or inline JS
- ❌ No CDN script tags (everything through Vite's module system)

### 5.2 Layer 2: Entry Points & React Roots

Each shell has a corresponding entry-point TSX file that creates an independent React root:

```tsx
// src/entry-app.tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import MainApp from './apps/MainApp'
import './index.css'                        // ← Shared stylesheet

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <MainApp />
  </React.StrictMode>,
)
```

**Every entry-point file does exactly three things:**
1. Imports its App component
2. Imports the shared stylesheet
3. Calls `ReactDOM.createRoot` and renders the App

Nothing else. No logic. No providers. Those go in the App component.

### 5.3 Layer 3: Application Roots (The Router Layer)

Each App component owns its own `<BrowserRouter>` and defines the routes for its shell:

```tsx
// src/apps/MainApp.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom'
import { ThemeProvider } from '../contexts/ThemeContext'
import { AppLayout } from '../components/app/AppLayout'
import { DashboardPage } from '../pages/dashboard/DashboardPage'
import { SettingsPage } from '../pages/settings/SettingsPage'

function MainApp() {
  return (
    <ThemeProvider>
      <BrowserRouter>
        <Routes>
          <Route path="/app" element={<AppLayout />}>
            <Route index element={<DashboardPage />} />
            <Route path="settings" element={<SettingsPage />} />
            {/* Add your feature routes here */}
          </Route>
        </Routes>
      </BrowserRouter>
    </ThemeProvider>
  )
}

export default MainApp
```

**Critical rule: Each shell has its own BrowserRouter.** This means:

```tsx
// ✅ CORRECT — Navigate between shells with full page loads
<a href="/auth">Login</a>
window.location.href = '/app'

// ❌ WRONG — React Router's <Link> only works within one BrowserRouter
<Link to="/auth">Login</Link>   // This will NOT work from IndexApp
```

**Why?** Full page navigation between shells:
- Loads a completely new HTML document
- Bootstraps a fresh React tree
- Downloads only that shell's bundle
- Clears all in-memory state (prevents stale data leaks)

### 5.4 Layer 4: Pages & Feature Modules

Every feature lives in a self-contained directory under `src/pages/`:

```
src/pages/
├── dashboard/                    # Feature module
│   ├── DashboardPage.tsx         # The page component (orchestrator)
│   ├── StatsGrid.tsx             # Sub-component (private to this feature)
│   ├── RecentActivity.tsx        # Sub-component
│   └── QuickActions.tsx          # Sub-component
│
├── products/                     # Another feature module
│   ├── ProductsPage.tsx
│   ├── ProductCard.tsx
│   ├── ProductFilters.tsx
│   └── types.ts                  # Feature-specific types
│
├── orders/                       # Another feature module
│   ├── OrdersPage.tsx
│   ├── OrderTimeline.tsx
│   └── OrderDetailModal.tsx
```

**The Page Component Pattern:**

```tsx
// pages/dashboard/DashboardPage.tsx
export const DashboardPage = () => {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // 1. Get auth token
    // 2. Fetch from /api/dashboard/data
    // 3. Set state
  }, [])

  return (
    <div>
      <StatsGrid stats={data?.stats} />
      <RecentActivity items={data?.recentItems} />
      <QuickActions />
    </div>
  )
}
```

**Component ownership rules:**

| Component lives in... | Can be used by... | Example |
|---|---|---|
| `pages/{feature}/` | That feature only | `StatsGrid.tsx` inside `dashboard/` |
| `components/app/` | App shell only | `Sidebar.tsx`, `AppLayout.tsx` |
| `components/landing/` | Landing shell only | `HeroSection.tsx`, `Navbar.tsx` |
| `components/shared/` | Any shell, any feature | `Modal.tsx`, `Button.tsx`, `Card.tsx` |

### 5.5 Layer 5: Shared Foundation (CSS, Contexts, Utils)

**CSS Design Tokens (`index.css`):**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --bg-main: #f8fafc;
    --text-main: #0f172a;
    --color-primary-rgb: 59 130 246;
    --color-primary-glow-rgb: 96 165 250;
  }

  .dark {
    --bg-main: #0b1121;
    --text-main: #f8fafc;
  }
}

@layer utilities {
  .glass-panel {
    @apply bg-white/5 backdrop-blur-md shadow-xl;
    border: 1px solid rgba(255, 255, 255, 0.08);
  }
}
```

**Theme Context (shared across all shells):**

```tsx
// contexts/ThemeContext.tsx
export const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState(() =>
    localStorage.getItem('app-theme') || 'dark'
  )

  useEffect(() => {
    document.documentElement.classList.remove('dark', 'light')
    document.documentElement.classList.add(theme)
    localStorage.setItem('app-theme', theme)
  }, [theme])

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}
```

**Why localStorage for cross-shell state?** When a user navigates from `app.html` to `index.html`, a new React tree mounts. There's no shared runtime. But `localStorage` persists across page loads, so the new shell reads the same theme/token/preferences.

**API Client (`utils/apiClient.ts`):**

```tsx
const API_URL = '' // Same origin — no prefix needed

export async function apiGet(path: string) {
  const token = localStorage.getItem('auth_token')
  const res = await fetch(`${API_URL}${path}`, {
    headers: token ? { Authorization: `Bearer ${token}` } : {}
  })
  return res.json()
}

export async function apiPost(path: string, body: any) {
  const token = localStorage.getItem('auth_token')
  const res = await fetch(`${API_URL}${path}`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {})
    },
    body: JSON.stringify(body)
  })
  return res.json()
}
```

### 5.6 Layer 6: The Backend Worker

The backend is a single Cloudflare Pages Function that catches all non-static requests:

**The Catch-All (`functions/[[route]].ts`):**

```typescript
import worker from './_api-core/index'

export const onRequest = async (context: any) => {
  const url = new URL(context.request.url)

  // Static assets → CDN
  const staticExts = ['.html','.js','.css','.png','.svg','.ico','.woff','.woff2','.ttf','.map']
  if (
    staticExts.some(e => url.pathname.endsWith(e)) ||
    url.pathname.startsWith('/@') ||             // Vite HMR
    url.pathname.startsWith('/node_modules') ||  // Vite dev imports
    url.pathname.startsWith('/src/')             // Vite source maps
  ) {
    return context.next()
  }

  // API and auth → Worker
  if (
    url.pathname.startsWith('/api') ||
    url.pathname.startsWith('/auth/')
  ) {
    return worker.fetch(context.request, context.env as any, context as any)
  }

  // Everything else → CDN (SPA fallback via _redirects)
  return context.next()
}
```

**The Router (`_api-core/index.ts`):**

```typescript
import { createClient } from "@libsql/client/web"
import { corsHeaders } from "./utils"
import { handleAuthRoutes } from "./routes/auth"
import { handleDynamicRoute } from "./api/dynamicHandler"

export interface Env {
  TURSO_DATABASE_URL: string
  TURSO_AUTH_TOKEN: string
  JWT_SECRET?: string
}

export default {
  async fetch(request: Request, env: Env, ctx: any): Promise<Response> {
    const url = new URL(request.url)

    // CORS preflight
    if (request.method === "OPTIONS") {
      return new Response(null, { headers: corsHeaders })
    }

    // DB client (lazy creation)
    const db = (env.TURSO_DATABASE_URL && env.TURSO_AUTH_TOKEN)
      ? createClient({ url: env.TURSO_DATABASE_URL, authToken: env.TURSO_AUTH_TOKEN })
      : null

    // Chain of responsibility — first non-null response wins
    let response: Response | null

    response = await handleAuthRoutes(url, request, db, env)
    if (response) return response

    // Add more handlers here as your app grows:
    // response = await handleOrderRoutes(url, request, db, env)
    // if (response) return response

    response = await handleDynamicRoute(url, request, db, env)
    if (response) return response

    return new Response(JSON.stringify({ error: "Not Found" }), {
      status: 404,
      headers: { ...corsHeaders, "Content-Type": "application/json" }
    })
  }
}
```

**Each handler follows a uniform interface:**

```typescript
export async function handleSomeRoute(
  url: URL,
  request: Request,
  db: Client | null,
  env: Env
): Promise<Response | null> {
  // Return null if this isn't our route
  if (url.pathname !== '/api/some/endpoint') return null

  // Handle the request and return a Response
  return new Response(JSON.stringify({ data: "..." }), {
    status: 200,
    headers: { ...corsHeaders, "Content-Type": "application/json" }
  })
}
```

### 5.7 Layer 7: The Database Layer

Use **Turso** (edge SQLite via LibSQL) for a fully serverless database:

```typescript
const db = createClient({
  url: env.TURSO_DATABASE_URL,
  authToken: env.TURSO_AUTH_TOKEN,
})

const result = await db.execute({
  sql: "SELECT * FROM products WHERE category = ? AND price < ?",
  args: ["electronics", 500]
})

// result.rows = [{ id: "...", name: "...", price: 299 }, ...]
```

**Schema conventions:**
- **IDs:** `TEXT PRIMARY KEY` (UUIDs via `crypto.randomUUID()`)
- **Timestamps:** `DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL`
- **Foreign keys:** `REFERENCES {table}(id) ON DELETE CASCADE`
- **JSON data:** Stored as `TEXT`, parsed in application code
- **Booleans:** `BOOLEAN DEFAULT 0` (SQLite integers)

---

## 6. The Build Pipeline — Vite Multi-Page Mode

### Vite Configuration (Copy This Exactly)

```typescript
// frontend/vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [
    react(),
    {
      name: 'shell-rewrite-middleware',
      configureServer(server) {
        server.middlewares.use((req, res, next) => {
          // Dev-mode SPA rewrites — equivalent of _redirects in production
          const rewrites: Record<string, string> = {
            '/app':   '/app.html',
            '/auth':  '/auth.html',
            '/admin': '/admin.html',
            // Add a line for each shell (except index, which is the default)
          }
          for (const [prefix, html] of Object.entries(rewrites)) {
            if (req.url?.startsWith(prefix) && !req.url.includes('.')) {
              req.url = html
              break
            }
          }
          next()
        })
      }
    }
  ],
  build: {
    outDir: '../dist',
    emptyOutDir: true,
    rollupOptions: {
      input: {
        main:  './index.html',      // Shell 1
        auth:  './auth.html',       // Shell 2
        app:   './app.html',        // Shell 3
        admin: './admin.html',      // Shell 4 (if you have one)
      }
    }
  },
  server: {
    host: '127.0.0.1',             // Force IPv4 (prevents ECONNRESET on Node 17+)
    port: 5173,
    strictPort: true,
    proxy: {
      '/api':   { target: 'http://127.0.0.1:8788', changeOrigin: true },
      '/auth/': { target: 'http://127.0.0.1:8788', changeOrigin: true },
    }
  }
})
```

### The `_redirects` File (Production SPA Fallback)

```
# frontend/public/_redirects
# Order matters! Most specific rules first.

/app/*   /app.html   200
/admin/* /admin.html  200
/*       /index.html  200
```

The `200` means "serve this file but keep the URL in the browser" — it's a rewrite, not a redirect.

### Build Output

```
dist/
├── index.html           # Shell 1 — <script src="/assets/main-a1b2c3.js">
├── auth.html            # Shell 2 — <script src="/assets/auth-d4e5f6.js">
├── app.html             # Shell 3 — <script src="/assets/app-g7h8i9.js">
├── admin.html           # Shell 4 — <script src="/assets/admin-j0k1l2.js">
├── _redirects
└── assets/
    ├── main-a1b2c3.js   # Landing bundle (small)
    ├── auth-d4e5f6.js   # Auth bundle (small)
    ├── app-g7h8i9.js    # App bundle (large)
    ├── admin-j0k1l2.js  # Admin bundle (medium)
    ├── vendor-m3n4o5.js # Shared vendor chunk (React, react-dom)
    └── *.css            # Per-shell stylesheets
```

Vite automatically deduplicates shared dependencies (React, Tailwind) into a common vendor chunk.

---

## 7. Routing — The Three-Layer System

Your app has three routing layers, each responsible for a different scope:

```
LAYER 1: CDN (_redirects)           → Which HTML shell to serve
LAYER 2: React Router               → Which page component to render
LAYER 3: Backend Route Matching      → Which API handler to invoke
```

### Layer 1 — CDN Routing

The `_redirects` file tells Cloudflare Pages which HTML file to serve for any given URL:

```
/app/*   /app.html   200     ← Any /app/... URL serves the app shell
/admin/* /admin.html  200     ← Any /admin/... URL serves the admin shell
/*       /index.html  200     ← Everything else serves the landing shell
```

**`/auth` doesn't need a `_redirects` entry** because it's handled by the Pages Function catch-all worker.

### Layer 2 — React Router (Per Shell)

Each shell's App component defines its own routes:

```tsx
// IndexApp — Shell 1
<Routes>
  <Route path="/" element={<LandingPage />} />
  <Route path="/pricing" element={<PricingPage />} />
  <Route path="*" element={<LandingPage />} />
</Routes>

// MainApp — Shell 3
<Routes>
  <Route path="/app" element={<AppLayout />}>
    <Route index element={<DashboardPage />} />
    <Route path="orders" element={<OrdersPage />} />
    <Route path="orders/:id" element={<OrderDetailPage />} />
    <Route path="settings" element={<SettingsPage />} />
    <Route path="settings/profile" element={<ProfileSettingsPage />} />
  </Route>
</Routes>
```

### Layer 3 — Backend Route Matching

Each handler checks if the URL matches its route and returns `null` if it doesn't:

```typescript
// Explicit route matching
if (url.pathname === '/api/orders/summary' && request.method === 'GET') {
  // Handle it
  return new Response(...)
}
return null  // Not our route — pass to next handler

// Dynamic route matching (generic CRUD)
if (pathParts[1] === 'api' && pathParts[2] === 'dynamic') {
  const table = pathParts[3]  // /api/dynamic/{table}
  // Handle CRUD for any table
}
```

---

## 8. The Dynamic CRUD Handler

The most powerful pattern in this architecture. A **single handler** provides full CRUD for **any database table**:

```
GET    /api/dynamic/{table}?eq_{col}={val}&order={col}&limit=10
POST   /api/dynamic/{table}          body: { field1: val1 }
PUT    /api/dynamic/{table}          body: { id: "...", field1: newval }
DELETE /api/dynamic/{table}?eq_{col}={val}
```

### Security Layers (Non-Negotiable)

Every request passes through these checks in order:

```
1. Table Name Validation    — Only alphanumeric + underscore allowed
2. Column Name Validation   — Same regex check for all column names
3. JWT Verification         — Extract user identity from Bearer token
4. Row-Level Security (RLS) — Only access rows you own
5. Auto User ID Injection   — INSERT automatically sets owner field
6. Auto UUID Generation     — New rows get crypto.randomUUID()
```

### Row-Level Security Configuration

You must define RLS rules per table. Here's the pattern:

```typescript
// Define which column represents "ownership" for each table
const RLS_RULES: Record<string, { ownerColumn: string; type: 'direct' | 'subquery' }> = {
  // Direct ownership: column = userId
  'orders':          { ownerColumn: 'user_id',    type: 'direct' },
  'cart_items':      { ownerColumn: 'user_id',    type: 'direct' },
  'saved_addresses': { ownerColumn: 'user_id',    type: 'direct' },
  'preferences':     { ownerColumn: 'user_id',    type: 'direct' },

  // Content created by user
  'reviews':         { ownerColumn: 'author_id',  type: 'direct' },
  'posts':           { ownerColumn: 'author_id',  type: 'direct' },

  // Indirect ownership via subquery
  'messages':        { ownerColumn: 'conversation_id IN (SELECT conversation_id FROM members WHERE user_id = ?)', type: 'subquery' },
}

// Public tables (allow GET without auth)
const PUBLIC_READ_TABLES = ['products', 'categories', 'promotions']
```

### Query Syntax Reference

| URL Parameter | SQL Generated | Example |
|---|---|---|
| `eq_{col}={val}` | `WHERE {col} = ?` | `?eq_status=active` |
| `neq_{col}={val}` | `WHERE {col} != ?` | `?neq_status=cancelled` |
| `ilike_{col}={val}` | `WHERE {col} LIKE '%val%'` | `?ilike_name=phone` |
| `eq_{col}=null` | `WHERE {col} IS NULL` | `?eq_deleted_at=null` |
| `order={col}` | `ORDER BY {col}` | `?order=created_at` |
| `dir=asc\|desc` | `ASC` or `DESC` | `?dir=desc` |
| `limit={n}` | `LIMIT {n}` | `?limit=20` |

These can be **combined**:
```
GET /api/dynamic/orders?eq_user_id=abc&eq_status=pending&order=created_at&dir=desc&limit=10
```

---

## 9. Authentication Pattern

### The Full Flow

```
┌──────────┐  POST /auth/register    ┌──────────────────────────┐
│  Auth    │ ──────────────────────→ │  routes/auth.ts           │
│  Shell   │  { email, password,     │  1. Validate input        │
│          │    name }               │  2. Generate salt (16 bytes)│
│          │                         │  3. PBKDF2 hash (100K iter)│
│          │ ←────────────────────── │  4. INSERT into users      │
│          │  { success, user }      │  5. Return user object     │
│          │                         └──────────────────────────┘
│          │
│          │  POST /auth/login       ┌──────────────────────────┐
│          │ ──────────────────────→ │  routes/auth.ts           │
│          │  { email, password }    │  1. Lookup user by email   │
│          │                         │  2. Verify PBKDF2 hash     │
│          │ ←────────────────────── │  3. Sign JWT (7-day expiry)│
│          │  { token, user }       │  4. Return token + user    │
│          │                         └──────────────────────────┘
│          │
│  Stores to localStorage:
│    auth_token  = JWT string
│    auth_user   = JSON user object
│
│  Navigates: window.location.href = '/app'
└──────────┘

┌──────────┐  GET /api/orders       ┌──────────────────────────┐
│  App     │ ──────────────────────→ │  api/orders/OrdersPage.ts │
│  Shell   │  Authorization:         │  1. verifyToken(request)   │
│          │  Bearer {JWT}          │  2. Extract userId          │
│          │                         │  3. Query: WHERE user_id=? │
│          │ ←────────────────────── │  4. Return rows            │
│          │  { success, data }     └──────────────────────────┘
└──────────┘
```

### JWT Structure

```
Header:  { alg: "HS256", typ: "JWT" }
Payload: { userId: "uuid-here", email: "user@example.com", exp: <now + 7 days> }
Signature: HMAC-SHA256(header.payload, JWT_SECRET)
```

### Password Storage

```
Register:
  salt = crypto.getRandomValues(16 bytes) → hex string
  hash = PBKDF2(password, salt, 100000 iterations, SHA-256)
  store in DB: "salt:hash"

Login:
  [salt, storedHash] = user.password_hash.split(':')
  computedHash = PBKDF2(inputPassword, salt, 100000 iterations, SHA-256)
  valid = (computedHash === storedHash)
```

All crypto is done via Web Crypto API (`crypto.subtle`) which is available in Cloudflare Workers.

---

## 10. Environment Variables — The Three Channels

```
┌──────────────────────────────────────────────────────────┐
│                  CHANNEL 1: Frontend                      │
│  File: frontend/.env                                      │
│  Access: Browser JS via import.meta.env.VITE_*           │
│  Only VITE_* prefixed vars are exposed to the browser    │
│                                                          │
│  VITE_APP_NAME=MyApp                                     │
│  VITE_PUBLIC_API_KEY=pk_abc123   (browser-safe keys only)│
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│                  CHANNEL 2: Backend (Dev)                  │
│  File: .dev.vars (root)                                   │
│  Access: context.env in Workers, loaded by wrangler dev  │
│  NEVER exposed to browser                                │
│                                                          │
│  TURSO_DATABASE_URL=libsql://myapp.turso.io              │
│  TURSO_AUTH_TOKEN=eyJhbGci...                            │
│  JWT_SECRET=super_secret_key_here                        │
│  OPENAI_API_KEY=sk-...                                   │
│  STRIPE_SECRET_KEY=sk_live_...                           │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│                  CHANNEL 3: Backend (Prod)                 │
│  Location: Cloudflare Dashboard → Pages → Settings       │
│  Or: wrangler pages secret put JWT_SECRET                │
│  Same variable names as .dev.vars                        │
│  Encrypted at rest                                       │
└──────────────────────────────────────────────────────────┘
```

**The Iron Rule:** If it would be a security incident for the value to appear in browser DevTools, it goes in `.dev.vars` / CF Dashboard — NOT in `frontend/.env`.

---

## 11. The Mirrored Directory Convention

For every frontend page file, create a corresponding backend handler file at the same relative path:

```
Frontend                              Backend
═════════════════════                ═════════════════════════════
src/pages/                            _api-core/api/
├── dashboard/                        ├── dashboard/
│   └── DashboardPage.tsx    ←───→   │   └── DashboardPage.ts
├── orders/                           ├── orders/
│   ├── OrdersPage.tsx       ←───→   │   ├── OrdersPage.ts
│   └── OrderDetail.tsx      ←───→   │   └── OrderDetail.ts
├── products/                         ├── products/
│   └── ProductsPage.tsx     ←───→   │   └── ProductsPage.ts
└── settings/                         └── settings/
    └── SettingsPage.tsx     ←───→       └── SettingsPage.ts
```

**Why?** When a developer is looking at `pages/orders/OrdersPage.tsx` and needs its API, they know it's at `_api-core/api/orders/OrdersPage.ts`. Always. No searching. No guessing.

**Backend handler template:**

```typescript
// _api-core/api/orders/OrdersPage.ts
import { Client } from "@libsql/client/web"
import { corsHeaders, verifyToken } from "../../utils"

export const handleOrdersPageRoute = async (
  url: URL, request: Request, db: Client | null, env?: any
): Promise<Response | null> => {
  if (url.pathname !== '/api/orders/data' || request.method !== 'GET') {
    return null   // Not our route
  }

  const payload = await verifyToken(request, env.JWT_SECRET)
  if (!payload) {
    return new Response(JSON.stringify({ error: "Unauthorized" }), {
      status: 401, headers: corsHeaders
    })
  }

  const result = await db!.execute({
    sql: "SELECT * FROM orders WHERE user_id = ? ORDER BY created_at DESC",
    args: [payload.userId]
  })

  return new Response(JSON.stringify({ success: true, data: result.rows }), {
    status: 200,
    headers: { ...corsHeaders, "Content-Type": "application/json" }
  })
}
```

**When to use the mirrored handler vs. the dynamic CRUD handler:**

| Use Dynamic CRUD (`/api/dynamic/{table}`) when... | Use a Dedicated Handler when... |
|---|---|
| Simple single-table SELECT/INSERT/UPDATE/DELETE | You need JOINs across tables |
| Standard filtering (eq, neq, ilike, order, limit) | You need aggregations (COUNT, SUM, GROUP BY) |
| No complex business logic | You have custom validation or transformation |
| Rapid prototyping — get data flowing fast | You need transactions |

---

## 12. The Design Token System

### How It Works

```
CSS Custom Properties     →  Tailwind Config      →  Component Classes
(defined in index.css)       (maps vars to tokens)    (use the tokens)
```

**Step 1 — Define tokens in CSS:**
```css
:root {
  --bg-main: #f8fafc;
  --color-primary-rgb: 59 130 246;
}
.dark {
  --bg-main: #0b1121;
}
```

**Step 2 — Map tokens in Tailwind:**
```javascript
// tailwind.config.js
colors: {
  background: 'var(--bg-main)',
  primary: {
    DEFAULT: 'rgb(var(--color-primary-rgb) / <alpha-value>)',
  },
}
```

**Step 3 — Use tokens in components:**
```tsx
<div className="bg-background text-white border border-primary/20">
```

**Never hardcode colors.** Use tokens. When the theme changes, everything updates automatically.

### Cross-Shell Theme Persistence

Themes persist via `localStorage`. Each shell's `ThemeProvider` reads the same key on mount:

```
Shell 1 (IndexApp): ThemeProvider reads localStorage('app-theme') → applies to <html>
User navigates to /app → FULL PAGE LOAD
Shell 3 (MainApp): ThemeProvider reads localStorage('app-theme') → applies same theme
```

No shared runtime needed. The CSS class on `<html>` activates the right custom properties.

---

## 13. The Complete Request Lifecycle

### Production: User Visits `/app/orders`

```
1. DNS → Cloudflare CDN edge server
2. CDN checks _redirects: /app/* → /app.html (200 rewrite)
3. Browser loads app.html → downloads app-[hash].js + vendor-[hash].js
4. React boots: entry-app.tsx → MainApp → BrowserRouter
5. Router matches /app/orders → renders <OrdersPage />
6. OrdersPage calls apiGet('/api/orders/data')
7. CF Pages Function catches /api/orders/data
   → [[route]].ts → _api-core/index.ts → handleOrdersPageRoute()
8. Handler verifies JWT → queries Turso → returns JSON
9. OrdersPage renders order cards
```

### Development: Same URL, Different Path

```
1. Browser → localhost:8788/app/orders
2. Wrangler dev (:8788) → [[route]].ts → /app/orders not /api → context.next()
3. Wrangler proxies to Vite (:5173)
4. Vite rewrite middleware: /app/orders → /app.html
5. Vite serves app.html with HMR injected
6. React boots, renders OrdersPage
7. OrdersPage calls fetch('/api/orders/data')
8. Vite proxy: /api → http://127.0.0.1:8788 → Wrangler → Worker → Handler
9. Same response as production
```

---

## 14. Worked Example A: E-Commerce Platform

### Shell Design

| Shell | File | URL | Purpose |
|---|---|---|---|
| Storefront | `index.html` | `/` | Product catalog, marketing, SEO |
| Auth | `auth.html` | `/auth` | Login, register, password reset |
| Customer | `app.html` | `/app/*` | Cart, orders, wishlist, settings |
| Seller | `seller.html` | `/seller/*` | Seller dashboard, inventory, analytics |

### Feature Modules

```
src/pages/
├── StorefrontPage.tsx          # IndexApp — product grid, categories
├── ProductDetailPage.tsx       # IndexApp — /product/:slug
├── AuthPage.tsx                # AuthApp
│
├── cart/                       # MainApp — Customer
│   ├── CartPage.tsx
│   ├── CartItem.tsx
│   └── CartSummary.tsx
│
├── orders/                     # MainApp — Customer
│   ├── OrdersPage.tsx
│   ├── OrderTimeline.tsx
│   └── OrderDetailModal.tsx
│
├── wishlist/                   # MainApp — Customer
│   └── WishlistPage.tsx
│
├── checkout/                   # MainApp — Customer
│   ├── CheckoutPage.tsx
│   ├── AddressForm.tsx
│   └── PaymentStep.tsx
│
├── seller-dashboard/           # SellerApp
│   ├── SellerDashboardPage.tsx
│   ├── SalesChart.tsx
│   └── RevenueStats.tsx
│
├── inventory/                  # SellerApp
│   ├── InventoryPage.tsx
│   ├── ProductEditor.tsx
│   └── StockAlert.tsx
│
└── settings/                   # Shared (both apps)
    └── SettingsPage.tsx
```

### Database Schema (Key Tables)

```sql
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  name TEXT NOT NULL,
  role TEXT DEFAULT 'customer',    -- 'customer', 'seller', 'admin'
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
  id TEXT PRIMARY KEY,
  seller_id TEXT REFERENCES users(id),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  price REAL NOT NULL,
  stock INTEGER DEFAULT 0,
  category TEXT,
  images TEXT,                     -- JSON array of URLs
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
  id TEXT PRIMARY KEY,
  user_id TEXT REFERENCES users(id),
  status TEXT DEFAULT 'pending',   -- 'pending','confirmed','shipped','delivered'
  total REAL NOT NULL,
  items TEXT NOT NULL,             -- JSON array of {product_id, qty, price}
  shipping_address TEXT,           -- JSON object
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE cart_items (
  user_id TEXT REFERENCES users(id),
  product_id TEXT REFERENCES products(id),
  quantity INTEGER DEFAULT 1,
  PRIMARY KEY (user_id, product_id)
);
```

### Dynamic CRUD RLS

```typescript
const RLS_RULES = {
  'orders':     'user_id',
  'cart_items':  'user_id',
  'wishlist':    'user_id',
}
const PUBLIC_READ = ['products', 'categories']
```

---

## 15. Worked Example B: SaaS Dashboard

### Shell Design

| Shell | File | URL | Purpose |
|---|---|---|---|
| Marketing | `index.html` | `/` | Landing, pricing, features, blog |
| Auth | `auth.html` | `/auth` | Login, register, SSO |
| App | `app.html` | `/app/*` | The SaaS product (workspaces, projects, analytics) |
| Admin | `admin.html` | `/admin/*` | Super-admin panel |

### Feature Modules

```
src/pages/
├── LandingPage.tsx             # IndexApp
├── PricingPage.tsx             # IndexApp
├── AuthPage.tsx                # AuthApp
│
├── workspace/                  # MainApp
│   ├── WorkspacePage.tsx
│   ├── WorkspaceSelector.tsx
│   └── InviteModal.tsx
│
├── projects/                   # MainApp
│   ├── ProjectsPage.tsx
│   ├── ProjectBoard.tsx
│   ├── TaskCard.tsx
│   └── TaskDetailModal.tsx
│
├── analytics/                  # MainApp
│   ├── AnalyticsPage.tsx
│   ├── ChartWidget.tsx
│   └── DateRangePicker.tsx
│
├── billing/                    # MainApp
│   ├── BillingPage.tsx
│   ├── PlanComparison.tsx
│   └── InvoiceHistory.tsx
│
├── integrations/               # MainApp
│   ├── IntegrationsPage.tsx
│   └── IntegrationCard.tsx
│
├── team/                       # MainApp
│   ├── TeamPage.tsx
│   └── MemberRow.tsx
│
└── admin/                      # AdminApp
    ├── AdminDashboard.tsx
    ├── UserManagement.tsx
    └── SystemHealth.tsx
```

### Database Schema (Key Tables)

```sql
CREATE TABLE organizations (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  plan TEXT DEFAULT 'free',       -- 'free','pro','enterprise'
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  name TEXT NOT NULL,
  org_id TEXT REFERENCES organizations(id),
  role TEXT DEFAULT 'member',     -- 'owner','admin','member','viewer'
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE projects (
  id TEXT PRIMARY KEY,
  org_id TEXT REFERENCES organizations(id),
  name TEXT NOT NULL,
  status TEXT DEFAULT 'active',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  project_id TEXT REFERENCES projects(id),
  assigned_to TEXT REFERENCES users(id),
  title TEXT NOT NULL,
  status TEXT DEFAULT 'todo',     -- 'todo','in_progress','review','done'
  priority TEXT DEFAULT 'medium',
  due_date DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### RLS for Multi-Tenant SaaS

```typescript
// SaaS RLS is org-scoped, not user-scoped
const rlsClause = `org_id IN (SELECT org_id FROM users WHERE id = ?)`
```

---

## 16. Worked Example C: Educational Platform

### Shell Design

| Shell | File | URL | Purpose |
|---|---|---|---|
| Landing | `index.html` | `/` | Course catalog, instructor profiles |
| Auth | `auth.html` | `/auth` | Student/instructor login |
| Student | `app.html` | `/app/*` | Course viewer, assignments, grades |
| Instructor | `teach.html` | `/teach/*` | Course builder, grade management |

### Feature Modules

```
src/pages/
├── LandingPage.tsx             # IndexApp
├── CoursePreview.tsx            # IndexApp — /course/:slug (public view)
├── AuthPage.tsx                # AuthApp
│
├── my-courses/                 # MainApp (student)
│   ├── MyCoursesPage.tsx
│   └── CourseCard.tsx
│
├── course-viewer/              # MainApp (student)
│   ├── CourseViewerPage.tsx
│   ├── LessonPlayer.tsx
│   ├── QuizWidget.tsx
│   └── ProgressBar.tsx
│
├── assignments/                # MainApp (student)
│   ├── AssignmentsPage.tsx
│   ├── SubmissionForm.tsx
│   └── GradeDisplay.tsx
│
├── course-builder/             # TeachApp (instructor)
│   ├── CourseBuilderPage.tsx
│   ├── LessonEditor.tsx
│   ├── QuizBuilder.tsx
│   └── MediaUploader.tsx
│
├── gradebook/                  # TeachApp (instructor)
│   ├── GradebookPage.tsx
│   ├── StudentRow.tsx
│   └── GradeModal.tsx
│
└── settings/                   # Shared
    └── SettingsPage.tsx
```

---

## 17. Step-by-Step: Starting a New Project

### Step 1: Create the Project Skeleton

```bash
mkdir my-project && cd my-project
npm init -y
mkdir -p frontend/src/{apps,pages,components,contexts,utils} frontend/public
mkdir -p functions/_api-core/{routes,api}
mkdir -p database scripts
```

### Step 2: Configure the Root Workspace

```json
// package.json
{
  "name": "my-project",
  "private": true,
  "workspaces": ["frontend"],
  "scripts": {
    "dev": "concurrently --raw \"npm run dev --workspace=frontend\" \"wrangler pages dev frontend/public --port 8788\"",
    "build": "npm run build --workspace=frontend",
    "deploy": "npm run build && wrangler pages deploy dist"
  },
  "devDependencies": {
    "concurrently": "^9.0.0",
    "wrangler": "^4.0.0"
  },
  "dependencies": {
    "@libsql/client": "^0.17.0"
  }
}
```

### Step 3: Configure the Frontend Workspace

```json
// frontend/package.json
{
  "name": "my-project-frontend",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^7.0.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^6.0.0",
    "typescript": "^5.0.0",
    "vite": "^8.0.0",
    "tailwindcss": "^3.3.0",
    "postcss": "^8.4.0",
    "autoprefixer": "^10.4.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0"
  }
}
```

### Step 4: Create Shell HTML Files

Create `index.html`, `auth.html`, and `app.html` in `frontend/` following the template from [Section 5.1](#51-layer-1-html-shells). Each one points to its own entry TSX file.

### Step 5: Create Entry Points

Create `entry-index.tsx`, `entry-auth.tsx`, `entry-app.tsx` in `frontend/src/` following the template from [Section 5.2](#52-layer-2-entry-points--react-roots).

### Step 6: Create App Components

Create `IndexApp.tsx`, `AuthApp.tsx`, `MainApp.tsx` in `frontend/src/apps/` following the template from [Section 5.3](#53-layer-3-application-roots-the-router-layer).

### Step 7: Copy the Vite Config

Copy the exact Vite configuration from [Section 6](#6-the-build-pipeline--vite-multi-page-mode). Update the shell rewrites and proxy rules for your project.

### Step 8: Create the `_redirects` File

```
# frontend/public/_redirects
/app/* /app.html 200
/* /index.html 200
```

### Step 9: Implement the Backend

Copy the catch-all worker from [Section 5.6](#56-layer-6-the-backend-worker). Copy the auth handler template. Copy the dynamic CRUD handler.

### Step 10: Create the Wrangler Config

```toml
# wrangler.toml
name = "my-project"
compatibility_date = "2024-01-01"
compatibility_flags = ["nodejs_compat"]
```

### Step 11: Create the `.dev.vars` File

```
TURSO_DATABASE_URL=libsql://my-project.turso.io
TURSO_AUTH_TOKEN=your-token-here
JWT_SECRET=generate-a-strong-random-string
```

### Step 12: Create Your Database Schema

Write your `database/schema.sql` and run it against Turso.

### Step 13: Start Building Features

For each new feature:
1. Create `frontend/src/pages/{feature}/{FeatureName}Page.tsx`
2. Add route in the appropriate App component
3. Create `functions/_api-core/api/{feature}/{FeatureName}Page.ts`
4. Register handler in the chain (or use dynamic CRUD)

---

## 18. Conventions & Rules

### The 10 Commandments

1. **Shell boundaries are hard boundaries.** Cross-shell navigation = `window.location.href`. Always.

2. **Feature modules own their vertical slice.** A page + its sub-components + its backend handler = one feature directory on each side.

3. **The shared layer is import-graph enforced.** If you delete `entry-app.tsx`, nothing in `IndexApp`'s import graph should break.

4. **Every handler returns `Response | null`.** Not `void`. Not `throw`. Return `null` to pass to the next handler.

5. **The dynamic handler is your default.** Write a custom handler only when you need joins, aggregations, or complex business logic.

6. **CSS tokens flow top-down.** CSS vars → Tailwind config → utility classes → component styles. Never hardcode colors.

7. **Environment variables have clear channels.** Browser-safe = `VITE_*`. Backend-only = everything else.

8. **Themes persist via localStorage.** Not cookies, not API calls. This works cross-shell without shared runtime.

9. **The mirrored directory is a convention, not a framework.** No tool enforces it. Your team enforces it.

10. **One deploy = one `wrangler pages deploy dist`.** If you need more than one deploy command, you've broken the pattern.

---

## 19. Anti-Patterns & Gotchas

### ❌ Cross-Shell `<Link>` Components

```tsx
// BROKEN — Link only works within one BrowserRouter
<Link to="/auth">Login</Link>  // Inside IndexApp

// ✅ FIX
<a href="/auth">Login</a>
```

### ❌ Importing Shell-Scoped Components in Wrong Shell

```tsx
// BROKEN — Pulls Sidebar.tsx into the landing page bundle
import { Sidebar } from '../components/app/Sidebar'  // Inside LandingPage.tsx

// ✅ FIX — Landing page should never import app shell components
```

### ❌ Hardcoding Colors

```tsx
// BROKEN — Won't adapt to theme changes
className="bg-[#0b1121]"

// ✅ FIX
className="bg-background"
```

### ⚠️ IPv4/IPv6 Mismatch

Node 17+ defaults to IPv6. Wrangler uses IPv4. Always set `host: '127.0.0.1'` in Vite config.

### ⚠️ `_redirects` Order Matters

```
# ✅ CORRECT — Specific before general
/app/* /app.html 200
/* /index.html 200

# ❌ BROKEN — General catches everything first
/* /index.html 200
/app/* /app.html 200     ← Never reached
```

### ⚠️ Missing Static Asset Pass-Through in Worker

The catch-all worker MUST pass through `.js`, `.css`, `.png`, `/@*`, `/node_modules/*`, `/src/*`. If it doesn't, Vite HMR breaks and static assets get 404'd.

### ⚠️ JWT Expiry on Shell Transition

When navigating between shells, `localStorage` persists but the JWT might be expired. Always handle 401 responses in your API client:

```typescript
if (response.status === 401) {
  localStorage.removeItem('auth_token')
  window.location.href = '/auth'
}
```

### ⚠️ Forgetting `context.next()` Fallback

Without `return context.next()` at the end of `[[route]].ts`, Cloudflare Pages can't serve static assets or apply `_redirects`. Your entire site breaks.

---

## 20. Checklists

### New Project Checklist

- [ ] Define shells (which user modes need separate HTML files?)
- [ ] Create shell HTML files in `frontend/`
- [ ] Create entry-point TSX files in `frontend/src/`
- [ ] Create App components in `frontend/src/apps/`
- [ ] Configure `vite.config.ts` with multi-entry + rewrite middleware
- [ ] Create `frontend/public/_redirects` with SPA rules
- [ ] Create `functions/[[route]].ts` (catch-all worker)
- [ ] Create `functions/_api-core/index.ts` (router)
- [ ] Create `functions/_api-core/utils.ts` (CORS + JWT)
- [ ] Create `functions/_api-core/routes/auth.ts` (registration + login)
- [ ] Create `functions/_api-core/api/dynamicHandler.ts` (generic CRUD)
- [ ] Write `database/schema.sql`
- [ ] Create `wrangler.toml`
- [ ] Create `.dev.vars` with DB credentials and JWT secret
- [ ] Create `.gitignore` (exclude `.dev.vars`, `.env`, `node_modules`, `dist`)
- [ ] Create `package.json` with workspace scripts
- [ ] Run `npm install` and `npm run dev` to verify

### New Feature Checklist

- [ ] Create `frontend/src/pages/{feature}/{FeatureName}Page.tsx`
- [ ] Create sub-components in the same directory
- [ ] Add route in the appropriate App component (`MainApp.tsx`, etc.)
- [ ] Decide: dynamic CRUD (`/api/dynamic/{table}`) or dedicated handler?
- [ ] If dedicated: create `functions/_api-core/api/{feature}/{FeatureName}Page.ts`
- [ ] If dedicated: register handler in `_api-core/index.ts` chain
- [ ] If new table: add to `database/schema.sql` and migrate
- [ ] If new table with dynamic CRUD: add RLS rules to `dynamicHandler.ts`
- [ ] Test: does the page load? Does the API respond? Is auth enforced?

### New Shell Checklist

- [ ] Create `{shell}.html` in `frontend/`
- [ ] Create `entry-{shell}.tsx` in `frontend/src/`
- [ ] Create `{Shell}App.tsx` in `frontend/src/apps/`
- [ ] Add to `vite.config.ts` → `rollupOptions.input`
- [ ] Add rewrite rule in `configureServer` middleware
- [ ] Add to `frontend/public/_redirects`
- [ ] Verify cross-shell navigation works (`<a href>`, not `<Link>`)

### Pre-Deploy Checklist

- [ ] All environment variables set in Cloudflare Dashboard
- [ ] `npm run build` completes without errors
- [ ] `dist/` contains all shell HTML files
- [ ] `dist/_redirects` has correct SPA rules
- [ ] `dist/assets/` has hashed JS/CSS bundles
- [ ] Run `wrangler pages deploy dist`
- [ ] Verify each shell loads at its URL
- [ ] Verify API calls work (check browser Network tab)
- [ ] Verify auth flow (register → login → use app → logout)

---

> **This document is your starting point, not your ceiling.** As your project grows, you'll add more shells, more feature modules, more handlers. The pattern scales because it's convention-based — no framework to fight, no runtime to manage, no orchestration to maintain. Just files, conventions, and one deploy.
