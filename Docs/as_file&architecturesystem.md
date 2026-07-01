# AS — File Structure & Architecture System

> **The definitive blueprint for building multilithic web applications on a single Cloudflare Pages deployment.**
>
> This document is both a **living reference for UniMind** and a **replication guide for future projects**.
>
> Version 2.0 — 2026-06-17 — Adnan Shahria

---

## Table of Contents

1. [Philosophy — The Multilithic Paradigm](#1-philosophy--the-multilithic-paradigm)
2. [Architecture at 30,000 Feet](#2-architecture-at-30000-feet)
3. [The UniMind File Structure — Complete Annotated Tree](#3-the-unimind-file-structure--complete-annotated-tree)
4. [Layer 1 — HTML Shells (The Entry Surface)](#4-layer-1--html-shells-the-entry-surface)
5. [Layer 2 — Entry Points & React Application Roots](#5-layer-2--entry-points--react-application-roots)
6. [Layer 3 — Page & Component Architecture](#6-layer-3--page--component-architecture)
7. [Layer 4 — Shared Foundation (CSS, Contexts, Utils)](#7-layer-4--shared-foundation-css-contexts-utils)
8. [Layer 5 — The Vite Build Pipeline](#8-layer-5--the-vite-build-pipeline)
9. [Layer 6 — The Backend Worker (Cloudflare Pages Functions)](#9-layer-6--the-backend-worker-cloudflare-pages-functions)
10. [Layer 7 — The Dynamic CRUD Handler](#10-layer-7--the-dynamic-crud-handler)
11. [Layer 8 — Authentication System](#11-layer-8--authentication-system)
12. [Layer 9 — Environment Variable Flow](#12-layer-9--environment-variable-flow)
13. [Layer 10 — The Mirrored Directory Convention](#13-layer-10--the-mirrored-directory-convention)
14. [Layer 11 — Database & Schema Design](#14-layer-11--database--schema-design)
15. [Layer 12 — Theming & Design Token System](#15-layer-12--theming--design-token-system)
16. [The Complete Request Lifecycle](#16-the-complete-request-lifecycle)
17. [Routing — Deep Dive](#17-routing--deep-dive)
18. [Replication Guide — Building This From Scratch](#18-replication-guide--building-this-from-scratch)
19. [Design Commandments](#19-design-commandments)
20. [Anti-Patterns & Gotchas](#20-anti-patterns--gotchas)
21. [Decision Matrix — When to Use This Pattern](#21-decision-matrix--when-to-use-this-pattern)
22. [Appendix — Reference Diagrams](#22-appendix--reference-diagrams)

---

## 1. Philosophy — The Multilithic Paradigm

### What Problem Are We Solving?

Modern web applications face a fundamental tension:

| Force | Pulls Toward |
|---|---|
| **Developer experience** — shared code, one deploy, one CI/CD | Monolith |
| **User experience** — fast loads, bundle isolation, per-section SEO | Micro-frontends |
| **Operational simplicity** — no gateway, no orchestration, no shared runtime | Monolith |
| **Auth separation** — landing page ≠ auth ≠ app ≠ admin | Micro-frontends |

**Multilithic resolves this tension.** It is the architectural assertion that:

> *You can have the isolation benefits of micro-frontends without the operational cost, by compiling multiple independent SPA shells into a single deployment artifact.*

### The Core Insight

The browser doesn't care if your JavaScript came from one codebase or twenty. It only cares about:
1. Which HTML document was served
2. Which `<script>` tags that document contains
3. What those scripts render

By giving each "application mode" its own HTML document and its own React root, we get **true runtime isolation** — each shell has its own BrowserRouter, its own component tree, its own bundle. But because they live in the same repository and share the same `node_modules`, we get **full development-time integration** — shared types, shared utilities, shared design tokens, one `npm install`.

### Naming Convention

Throughout this document:

| Term | Meaning |
|---|---|
| **Shell** | An HTML file + its React entry point + its App component. A self-contained SPA. |
| **Feature Module** | A directory under `src/pages/` that contains a page and all its sub-components |
| **Vertical Slice** | A feature module + its mirrored backend handler(s) = full-stack feature |
| **The Worker** | The Cloudflare Pages Function catch-all (`functions/[[route]].ts`) |
| **API Core** | `functions/_api-core/` — the backend application logic |

---

## 2. Architecture at 30,000 Feet

```
                        ┌─────────────────────────────┐
                        │      USER'S BROWSER          │
                        └──────────┬──────────────────-┘
                                   │
                    ┌──────────────▼──────────────┐
                    │     CLOUDFLARE PAGES CDN     │
                    │                              │
                    │  _redirects SPA rewrites:    │
                    │  /app/*  → app.html  (200)   │
                    │  /*      → index.html (200)  │
                    └──────┬───────────┬───────────┘
                           │           │
              ┌────────────▼──┐   ┌────▼──────────────────────────┐
              │  STATIC ASSETS │   │  PAGES FUNCTION [[route]].ts  │
              │  .html .js .css│   │                                │
              │  .png .woff    │   │  Catches: /api/* /auth/*       │
              │  Served by CDN │   │           /compress/* /status   │
              └────────────────┘   │                                │
                                   │  Delegates to _api-core/       │
                                   └────────────┬──────────────────-┘
                                                │
                              ┌─────────────────▼─────────────────┐
                              │         _api-core/index.ts         │
                              │                                    │
                              │  Chain of Responsibility Router:   │
                              │  1. handleAiProxyRoutes            │
                              │  2. handleImgbbProxyRoutes         │
                              │  3. handleWebSearchRoutes          │
                              │  4. handleAuthRoutes               │
                              │  5. handleApiRoutes                │
                              │  6. handleLlamaParseRoutes         │
                              │  7. handleMetadataRoutes           │
                              │  8. handleCompressRoutes           │
                              │  9. handleDynamicRoute ← generic   │
                              │ 10. handleAllPagesRoutes ← per-page│
                              │ 11. 404 fallback                   │
                              └──────────────┬────────────────────-┘
                                             │
                                   ┌─────────▼─────────┐
                                   │   TURSO EDGE DB    │
                                   │   (LibSQL/SQLite)  │
                                   └───────────────────-┘
```

### The Three Dimensions of the Architecture

```
 ┌─────────────────────────────────────────────────────────────────────┐
 │                        DEPLOYMENT DIMENSION                         │
 │                     (One Cloudflare Pages Project)                   │
 │                                                                     │
 │  ┌────────────────────────────────────────────────────────────────┐  │
 │  │                     SHELL DIMENSION                            │  │
 │  │          (Multiple Independent SPA Shells)                     │  │
 │  │                                                                │  │
 │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │  │
 │  │  │ index.html   │  │  auth.html   │  │  app.html    │        │  │
 │  │  │ IndexApp     │  │  AuthApp     │  │  MainApp     │        │  │
 │  │  │ (Landing)    │  │ (Auth flows) │  │ (Dashboard,  │        │  │
 │  │  │              │  │              │  │  Feed, Notes, │        │  │
 │  │  │              │  │              │  │  AI, etc.)    │        │  │
 │  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘        │  │
 │  │         └─────────────────┼─────────────────┘                │  │
 │  │                           │                                   │  │
 │  │  ┌────────────────────────▼──────────────────────────────┐   │  │
 │  │  │              FEATURE SLICE DIMENSION                   │   │  │
 │  │  │          (Vertical Frontend + Backend Pairs)           │   │  │
 │  │  │                                                        │   │  │
 │  │  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐  │   │  │
 │  │  │  │  Dashboard   │ │    Notes     │ │  AI Tutor    │  │   │  │
 │  │  │  │  ┌────────┐  │ │  ┌────────┐  │ │  ┌────────┐  │  │   │  │
 │  │  │  │  │Frontend│  │ │  │Frontend│  │ │  │Frontend│  │  │   │  │
 │  │  │  │  ├────────┤  │ │  ├────────┤  │ │  ├────────┤  │  │   │  │
 │  │  │  │  │Backend │  │ │  │Backend │  │ │  │Backend │  │  │   │  │
 │  │  │  │  └────────┘  │ │  └────────┘  │ │  └────────┘  │  │   │  │
 │  │  │  └──────────────┘ └──────────────┘ └──────────────┘  │   │  │
 │  │  └────────────────────────────────────────────────────────┘   │  │
 │  └────────────────────────────────────────────────────────────────┘  │
 └─────────────────────────────────────────────────────────────────────┘
```

---

## 3. The UniMind File Structure — Complete Annotated Tree

> Every file in the project, its purpose, and its relationship to the architecture.

```
UniMind/
│
│   ╔═══════════════════════════════════════════════════════════╗
│   ║  ROOT — Workspace, deployment, and orchestration layer   ║
│   ╚═══════════════════════════════════════════════════════════╝
│
├── package.json                        # NPM workspace root
│                                       #   "workspaces": ["frontend"]
│                                       #   Scripts: dev, dev:full, build, deploy, db:watch
│
├── wrangler.toml                       # Cloudflare Workers/Pages config
│                                       #   name, compatibility_date, KV bindings
│
├── .dev.vars                           # 🔒 Backend-only secrets (Turso URL/token, API keys)
│                                       #   Loaded by wrangler dev → injected into context.env
│                                       #   NEVER exposed to the frontend
│
├── .gitignore                          # Excludes: node_modules, .dev.vars, .env, dist/, scratch/
│
│   ╔═══════════════════════════════════════════════════════════╗
│   ║  FRONTEND — The entire client-side application           ║
│   ╚═══════════════════════════════════════════════════════════╝
│
├── frontend/
│   │
│   │  ── SHELL HTML FILES ──────────────────────────────────────
│   │  Each file = one SPA shell. Vite treats each as a separate
│   │  entry point in multi-page mode.
│   │
│   ├── index.html                      # Shell 1: Landing page
│   │                                   #   <title>UNIMIND - AI-Powered Academic Ecosystem</title>
│   │                                   #   <script src="/src/entry-index.tsx">
│   │
│   ├── auth.html                       # Shell 2: Authentication
│   │                                   #   <title>UNIMIND - Authenticate</title>
│   │                                   #   <script src="/src/entry-auth.tsx">
│   │
│   ├── app.html                        # Shell 3: Main application
│   │                                   #   <title>UNIMIND - Workspace</title>
│   │                                   #   <script src="/src/entry-app.tsx">
│   │
│   │  ── BUILD & TOOLING ──────────────────────────────────────
│   │
│   ├── vite.config.ts                  # Multi-entry Vite config
│   │                                   #   - rollupOptions.input: { main, auth, app }
│   │                                   #   - rewrite-middleware plugin (dev SPA fallback)
│   │                                   #   - proxy config (/api→wrangler, /auth/→wrangler)
│   │                                   #   - server.host: '127.0.0.1' (force IPv4)
│   │
│   ├── package.json                    # Frontend workspace package
│   ├── tsconfig.json                   # TypeScript config
│   ├── tsconfig.node.json              # Node-side TS (vite.config)
│   ├── tailwind.config.js              # Tailwind theme extensions
│   ├── postcss.config.js               # PostCSS (Tailwind + autoprefixer)
│   ├── .eslintrc.cjs                   # ESLint rules
│   ├── .env                            # 🔒 Frontend env vars (VITE_* prefix)
│   ├── .env.example                    # Template for .env
│   │
│   │  ── PUBLIC ASSETS ────────────────────────────────────────
│   │
│   ├── public/
│   │   └── logo.png                    # Favicon/logo (copied to dist as-is)
│   │
│   │  ── SOURCE CODE ──────────────────────────────────────────
│   │
│   └── src/
│       │
│       │  ── ENTRY POINTS ──────────────────────────────────────
│       │  One per shell. Each creates an independent React root.
│       │
│       ├── entry-index.tsx             # ReactDOM.createRoot → <IndexApp />
│       ├── entry-auth.tsx              # ReactDOM.createRoot → <AuthApp />
│       ├── entry-app.tsx               # ReactDOM.createRoot → <MainApp />
│       │
│       │  ── SHARED GLOBAL STYLESHEET ──────────────────────────
│       │
│       ├── index.css                   # Imported by ALL entry points
│       │                               #   @tailwind base/components/utilities
│       │                               #   CSS custom properties (design tokens)
│       │                               #   7 theme variants (dark, midnight-ocean, etc.)
│       │                               #   6 accent color schemes
│       │                               #   3 font size scales
│       │                               #   Scrollbar variants
│       │                               #   Glass morphism utilities
│       │                               #   Animation keyframes
│       │
│       ├── vite-env.d.ts               # Vite type declarations
│       │
│       │  ── APPLICATION ROOTS ─────────────────────────────────
│       │  One per shell. Each owns a BrowserRouter.
│       │
│       ├── apps/
│       │   ├── IndexApp.tsx            # Routes: / → LandingPage
│       │   ├── AuthApp.tsx             # Routes: /auth → AuthPageRoute
│       │   └── MainApp.tsx             # Routes: /app/* → AppLayout → 50+ child routes
│       │                               #   - /app → DashboardPage
│       │                               #   - /app/feed → FeedPage
│       │                               #   - /app/notes → NotesPage
│       │                               #   - /app/ai → AITutorPage
│       │                               #   - /app/communities → CommunitiesPage
│       │                               #   - /app/messages → MessagesPage
│       │                               #   - /app/planner → PlannerPage
│       │                               #   - /app/research → ResearchPage
│       │                               #   - /app/leaderboard → LeaderboardPage
│       │                               #   - /app/settings/* → 17 settings sub-pages
│       │                               #   - /app/profile/:id → ProfilePage
│       │                               #   - /app/admin → AdminPanel
│       │
│       │  ── FEATURE MODULES (PAGES) ──────────────────────────
│       │  Each directory = one feature. Contains the page component
│       │  + all sub-components private to that feature.
│       │
│       ├── pages/
│       │   ├── LandingPage.tsx                 # IndexApp shell
│       │   ├── AuthPageRoute.tsx                # AuthApp shell
│       │   ├── FeedPage.tsx                     # MainApp shell
│       │   ├── SettingsPage.tsx                 # MainApp shell
│       │   │
│       │   ├── dashboard/                       # Feature: Dashboard
│       │   │   ├── DashboardPage.tsx            #   Main page (data fetcher + grid layout)
│       │   │   ├── WelcomeHeader.tsx            #   "Good morning, {name}" banner
│       │   │   ├── StatsGrid.tsx                #   4-card stats display
│       │   │   ├── PinnedResources.tsx          #   Recent notes cards
│       │   │   ├── AISuggestions.tsx             #   AI-generated action cards
│       │   │   ├── UpcomingSchedule.tsx          #   Task timeline
│       │   │   └── QuickActions.tsx              #   Action buttons grid
│       │   │
│       │   ├── notes/                           # Feature: Notes
│       │   │   ├── NotesPage.tsx
│       │   │   ├── NotesList.tsx
│       │   │   ├── NotesHeader.tsx
│       │   │   ├── NotesFilter.tsx
│       │   │   ├── FolderGrid.tsx
│       │   │   ├── FolderBreadcrumbs.tsx
│       │   │   ├── CreateNoteModal.tsx
│       │   │   ├── CreateFolderModal.tsx
│       │   │   ├── FlashcardsStudyModal.tsx
│       │   │   ├── data.ts                      #   Type definitions & mock data
│       │   │   ├── types.ts                     #   TypeScript interfaces
│       │   │   ├── fileExtractor.ts             #   PDF/DOCX text extraction
│       │   │   └── workspace/                   #   Sub-feature: Note Workspace
│       │   │       ├── index.tsx
│       │   │       ├── NoteWorkspaceModal.tsx
│       │   │       ├── ChatPane.tsx
│       │   │       ├── SourcesPane.tsx
│       │   │       ├── StudioPane.tsx
│       │   │       ├── studioUtils.ts
│       │   │       └── EditorPane/
│       │   │           ├── index.tsx
│       │   │           ├── FlashcardsTab.tsx
│       │   │           ├── MermaidViewer.tsx
│       │   │           └── SlideCarousel.tsx
│       │   │
│       │   ├── ai-tutor/                        # Feature: AI Tutor
│       │   ├── communities/                     # Feature: Communities
│       │   ├── messages/                        # Feature: Messaging
│       │   ├── planner/                         # Feature: Study Planner
│       │   ├── research/                        # Feature: Research
│       │   ├── leaderboard/                     # Feature: Gamification
│       │   ├── profile/                         # Feature: User Profiles
│       │   ├── settings/                        # Feature: Settings (17 sub-pages)
│       │   └── admin/                           # Feature: Admin Panel
│       │
│       │  ── REUSABLE COMPONENTS ───────────────────────────────
│       │  Shared across pages within a shell, or across shells.
│       │
│       ├── components/
│       │   ├── app/                             # MainApp shell chrome
│       │   │   ├── AppLayout.tsx                #   <Sidebar> + <TopBar> + <Outlet />
│       │   │   ├── Sidebar.tsx                  #   Desktop nav (19KB — feature-rich)
│       │   │   ├── TopBar.tsx                   #   Search, notifications, user menu
│       │   │   └── MobileBottomBar.tsx          #   Mobile-only bottom nav
│       │   │
│       │   ├── AuthPage/                        # Auth shell components
│       │   ├── HeroSection/                     # Landing page hero
│       │   ├── feed/                            # Feed-specific components
│       │   ├── settings/                        # Settings-specific components
│       │   │
│       │   ├── Navbar.tsx                       # Landing page navigation bar
│       │   ├── Footer.tsx                       # Landing page footer
│       │   ├── ActionModal.tsx                  # Reusable action modal
│       │   ├── ConfirmModal.tsx                 # Reusable confirmation dialog
│       │   ├── CustomSelect.tsx                 # Styled dropdown select
│       │   └── ...                              # (Feature showcase components, etc.)
│       │
│       │  ── SHARED CONTEXTS ───────────────────────────────────
│       │
│       ├── contexts/
│       │   ├── ThemeContext.tsx                  # Theme + accent + font + scrollbar + compact
│       │   │                                    #   Used by ALL shells
│       │   │                                    #   Persists to localStorage
│       │   │                                    #   Applies CSS classes to <html>
│       │   │
│       │   └── TopBarContext.tsx                 # TopBar collapse/fullscreen state
│       │                                        #   Used by MainApp shell ONLY
│       │
│       │  ── SHARED UTILITIES ──────────────────────────────────
│       │
│       └── utils/
│           ├── tursoClient.ts                   # THE frontend data layer
│           │                                    #   Supabase-compatible query builder API
│           │                                    #   .from(table).select().eq().order()
│           │                                    #   Routes to /api/* and /api/dynamic/*
│           │                                    #   Built-in auth helpers (getUser, signIn, signOut)
│           │                                    #   In-memory metadata cache (5min TTL)
│           │
│           ├── aiClient.ts                      # AI API wrapper (multi-provider)
│           ├── imgbbUpload.ts                   # Image upload to ImgBB
│           ├── communityRoles.ts                # Role hierarchy definitions
│           └── cn.ts                            # clsx + tailwind-merge utility
│
│   ╔═══════════════════════════════════════════════════════════╗
│   ║  BACKEND — Cloudflare Pages Functions                    ║
│   ╚═══════════════════════════════════════════════════════════╝
│
├── functions/
│   ├── [[route]].ts                             # THE catch-all entry point
│   │                                            #   Every request hits this first
│   │                                            #   Filters: static → CDN, api → worker, else → CDN
│   │
│   ├── cloudflare-env.d.ts                      # Type declarations for CF globals
│   ├── tsconfig.json                            # Backend TypeScript config
│   │
│   └── _api-core/                               # Backend application code
│       │                                        # The underscore prefix tells CF Pages
│       │                                        # NOT to treat this as a route directory
│       │
│       ├── index.ts                             # Worker fetch handler (chain-of-responsibility)
│       │                                        #   Creates Turso DB client
│       │                                        #   Tries each handler in priority order
│       │                                        #   Returns first non-null Response
│       │
│       ├── utils.ts                             # Shared backend utilities
│       │                                        #   CORS headers
│       │                                        #   JWT sign/verify (HMAC-SHA256 via Web Crypto)
│       │                                        #   PBKDF2 password hashing (100K iterations)
│       │                                        #   UUID generation
│       │
│       ├── pagesRouter.ts                       # AUTO-GENERATED aggregator
│       │                                        #   Imports all page-level handlers
│       │                                        #   Calls each in sequence, returns first match
│       │
│       ├── routes/                              # ── ROUTE HANDLERS BY CONCERN ──
│       │   ├── auth.ts                          # /auth/register, /auth/login → JWT
│       │   ├── api.ts                           # /api/feed, /api/tasks, /api/flashcards, ...
│       │   ├── metadata.ts                      # /api/metadata/* (institution/major registry)
│       │   ├── compress.ts                      # /compress/* (media processing)
│       │   ├── aiProxy.ts                       # /api/ai/* → OpenAI/Groq proxy
│       │   ├── webSearch.ts                     # /api/web-search → Brave/SearX proxy
│       │   ├── imgbbProxy.ts                    # /api/imgbb → ImgBB upload proxy
│       │   └── llamaparse.ts                    # /api/llamaparse → document parsing
│       │
│       ├── api/                                 # ── PAGE-LEVEL API HANDLERS ──
│       │   │                                    #   MIRRORS frontend/src/pages/ exactly
│       │   ├── dynamicHandler.ts                # Generic CRUD for any table
│       │   │                                    #   GET /api/dynamic/{table}?eq_col=val&order=col
│       │   │                                    #   POST /api/dynamic/{table} → INSERT
│       │   │                                    #   PUT /api/dynamic/{table} → UPDATE
│       │   │                                    #   DELETE /api/dynamic/{table}?eq_col=val
│       │   │                                    #   Row-Level Security per table
│       │   │                                    #   SQL injection prevention (alphanumeric validation)
│       │   │
│       │   ├── LandingPage.ts
│       │   ├── AuthPageRoute.ts
│       │   ├── FeedPage.ts
│       │   ├── SettingsPage.ts
│       │   ├── dashboard/                       # Mirrors pages/dashboard/
│       │   │   ├── DashboardPage.ts             #   GET /api/dashboard/data
│       │   │   ├── WelcomeHeader.ts
│       │   │   ├── StatsGrid.ts
│       │   │   ├── AISuggestions.ts
│       │   │   ├── QuickActions.ts
│       │   │   ├── RecentActivity.ts
│       │   │   └── UpcomingSchedule.ts
│       │   ├── notes/                           # Mirrors pages/notes/
│       │   ├── ai-tutor/                        # Mirrors pages/ai-tutor/
│       │   ├── communities/                     # Mirrors pages/communities/
│       │   ├── messages/                        # Mirrors pages/messages/
│       │   ├── planner/                         # Mirrors pages/planner/
│       │   ├── research/                        # Mirrors pages/research/
│       │   ├── leaderboard/                     # Mirrors pages/leaderboard/
│       │   ├── profile/                         # Mirrors pages/profile/
│       │   ├── settings/                        # Mirrors pages/settings/
│       │   └── admin/                           # Mirrors pages/admin/
│       │
│       └── pages/                               # ── BUSINESS LOGIC STUBS ──
│           ├── LandingPage.ts                   #   Extractable logic for page handlers
│           ├── dashboard/                       #   (mirrors api/ structure)
│           └── ...
│
│   ╔═══════════════════════════════════════════════════════════╗
│   ║  DATABASE — Schema, migrations, and tooling              ║
│   ╚═══════════════════════════════════════════════════════════╝
│
├── database/
│   ├── turso_schema.sql                         # Full canonical schema (20+ tables)
│   ├── schema/                                  # Incremental schema changesets
│   ├── migrate_turso.js                         # Run migrations against Turso
│   ├── migrate.js                               # Generic migration runner
│   ├── local.db                                 # Local SQLite for offline dev
│   ├── data/                                    # Seed data
│   └── *.js                                     # Migration scripts (add_*, alter_*)
│
│   ╔═══════════════════════════════════════════════════════════╗
│   ║  SERVICES — External microservices                       ║
│   ╚═══════════════════════════════════════════════════════════╝
│
├── compression_service/
│   ├── main.py                                  # Python FastAPI compression service
│   └── requirements.txt                         # Python dependencies
│
│   ╔═══════════════════════════════════════════════════════════╗
│   ║  SCRIPTS — Development tooling                           ║
│   ╚═══════════════════════════════════════════════════════════╝
│
├── scripts/
│   ├── dev-start.js                             # Pretty dev launcher (ASCII art, service status)
│   ├── watch-db.js                              # Database change watcher
│   ├── push-secrets.js                          # Deploy secrets to CF
│   └── *.js                                     # DB utilities, seeders, checkers
│
│   ╔═══════════════════════════════════════════════════════════╗
│   ║  BUILD OUTPUT — What gets deployed to Cloudflare Pages   ║
│   ╚═══════════════════════════════════════════════════════════╝
│
└── dist/
    ├── index.html                               # Compiled Shell 1 (landing)
    ├── auth.html                                # Compiled Shell 2 (auth)
    ├── app.html                                 # Compiled Shell 3 (app)
    ├── _redirects                               # SPA rewrite rules
    ├── logo.png                                 # Static assets from public/
    └── assets/
        ├── main-[hash].js                       # IndexApp bundle (small)
        ├── main-[hash].css                      # IndexApp styles
        ├── auth-[hash].js                       # AuthApp bundle (small)
        ├── auth-[hash].css                      # AuthApp styles
        ├── app-[hash].js                        # MainApp bundle (large)
        ├── app-[hash].css                       # MainApp styles
        └── vendor-[hash].js                     # Shared vendor chunk (React, etc.)
```

---

## 4. Layer 1 — HTML Shells (The Entry Surface)

### What They Are

Each HTML shell is a **complete standalone HTML document**. It is the absolute entry point for a user experience mode. The browser loads this document, parses its `<script>` tag, and that script bootstraps an entire independent React application.

### UniMind's Three Shells

| Shell | File | URL Pattern | Purpose | Bundle Weight |
|---|---|---|---|---|
| **Landing** | `index.html` | `/` | Marketing, SEO, conversion | ~50KB JS |
| **Auth** | `auth.html` | `/auth` | Login, registration | ~30KB JS |
| **App** | `app.html` | `/app/*` | The full authenticated SPA | ~400KB JS |

### What Goes in a Shell HTML File

```html
<!doctype html>
<html lang="en" class="dark">
  <head>
    <!-- Document-level concerns ONLY -->
    <meta charset="UTF-8" />
    <link rel="icon" type="image/png" href="/logo.png" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
    <title>UNIMIND - AI-Powered Academic Ecosystem</title>

    <!-- Font preloads (shell-specific if needed) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=..." rel="stylesheet">
  </head>
  <body class="bg-slate-950 text-slate-50 antialiased font-poppins">
    <div id="root"></div>
    <script type="module" src="/src/entry-index.tsx"></script>
  </body>
</html>
```

### The Rule of Shell Minimalism

A shell HTML file should contain **nothing** beyond:
1. `<meta>` tags (charset, viewport, SEO)
2. `<title>` — unique per shell for SEO and tab identification
3. `<link>` tags for fonts and favicon
4. A single `<div id="root"></div>`
5. A single `<script type="module">` pointing to the entry TSX

No inline CSS. No inline JS. No CDN libraries. Everything else goes through Vite's module system for proper tree-shaking and cache-busting.

---

## 5. Layer 2 — Entry Points & React Application Roots

### The Three-File Chain

Each shell follows an identical pattern:

```
{shell}.html  →  entry-{shell}.tsx  →  {Shell}App.tsx
```

**Step 1 — HTML loads the entry point:**
```html
<script type="module" src="/src/entry-app.tsx"></script>
```

**Step 2 — Entry point creates a React root:**
```tsx
// entry-app.tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import MainApp from './apps/MainApp.tsx'
import './index.css'                        // ← Shared CSS imported here

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <MainApp />
  </React.StrictMode>,
)
```

**Step 3 — App component creates the router and context tree:**
```tsx
// apps/MainApp.tsx
function MainApp() {
  return (
    <ThemeProvider>                          // ← Shared context
      <Toaster ... />                       // ← Shared UI utility
      <BrowserRouter>                       // ← Shell-SPECIFIC router
        <Routes>
          <Route path="/app" element={<AppLayout />}>
            <Route index element={<DashboardPage />} />
            <Route path="feed" element={<FeedPage />} />
            // ... 50+ routes
          </Route>
        </Routes>
      </BrowserRouter>
    </ThemeProvider>
  )
}
```

### Critical Design Decision: Separate BrowserRouters

Each App component creates its own `<BrowserRouter>`. This is **intentional and non-negotiable** because:

1. **Bundle isolation** — IndexApp never imports DashboardPage, so it's never bundled
2. **State isolation** — Auth state machine doesn't share context with app navigation state
3. **Clean failure boundaries** — A crash in MainApp doesn't affect the landing page
4. **Cross-shell navigation forces a full page load** — which clears stale state, expired tokens, and memory leaks

### Cross-Shell Navigation

```tsx
// ✅ CORRECT — Full page navigation between shells
<a href="/app">Go to Dashboard</a>
window.location.href = '/auth';

// ❌ WRONG — React Router Link only works within one BrowserRouter
<Link to="/auth">Login</Link>   // This will 404 inside IndexApp
```

---

## 6. Layer 3 — Page & Component Architecture

### Feature Module Pattern

Each feature lives in its own directory under `src/pages/`:

```
src/pages/dashboard/
├── DashboardPage.tsx         # The page component (data fetcher + layout)
├── WelcomeHeader.tsx         # Sub-component: greeting banner
├── StatsGrid.tsx             # Sub-component: stat cards
├── PinnedResources.tsx       # Sub-component: recent notes
├── AISuggestions.tsx         # Sub-component: AI action cards
├── UpcomingSchedule.tsx      # Sub-component: task timeline
└── QuickActions.tsx          # Sub-component: quick action buttons
```

**The Page Component is the orchestrator:**
```tsx
// DashboardPage.tsx
export const DashboardPage = () => {
  const [stats, setStats] = useState([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // 1. Get user from tursoClient
    // 2. Fetch /api/dashboard/data with JWT
    // 3. Map data to component props
  }, []);

  return (
    <motion.div ...>
      <WelcomeHeader userName={userName} />
      <StatsGrid stats={stats} />
      <div className="grid grid-cols-1 xl:grid-cols-3 gap-6">
        <div className="xl:col-span-2">
          <PinnedResources resources={pinnedResources} />
          <QuickActions />
        </div>
        <div>
          <AISuggestions suggestions={aiSuggestions} />
          <UpcomingSchedule upcomingTasks={upcomingTasks} />
        </div>
      </div>
    </motion.div>
  );
};
```

### Component Ownership Rules

| Component Location | Used By | Example |
|---|---|---|
| `src/pages/{feature}/` | That feature only | `DashboardPage.tsx`, `StatsGrid.tsx` |
| `src/components/app/` | MainApp shell only | `AppLayout.tsx`, `Sidebar.tsx` |
| `src/components/AuthPage/` | AuthApp shell only | Auth form components |
| `src/components/{Shared}.tsx` | Multiple features/shells | `ActionModal.tsx`, `ConfirmModal.tsx` |

**The rule:** If a component is used by exactly one feature, it lives inside that feature's directory. If it's shared, it goes in `components/`.

### The AppLayout Wrapper

```tsx
// components/app/AppLayout.tsx
export const AppLayout = () => (
  <TopBarProvider>
    <div className="flex h-[100dvh] ...">
      {/* Background effects */}
      <div className="fixed inset-0 bg-grid-pattern ..." />

      {/* Sidebar — Desktop only */}
      <div className="hidden md:block"><Sidebar /></div>

      {/* Main area */}
      <div className="flex-1 flex flex-col ...">
        <TopBar />
        <main className="flex-1 overflow-y-scroll ...">
          <Outlet />    {/* ← React Router renders the matched child route here */}
        </main>
      </div>

      {/* Mobile bottom nav */}
      <MobileBottomBar />
    </div>
  </TopBarProvider>
);
```

---

## 7. Layer 4 — Shared Foundation (CSS, Contexts, Utils)

### 7.1 The Design Token System (`index.css`)

UniMind uses **CSS custom properties** as design tokens, overridden per theme via class names on `<html>`:

```css
/* Base light mode */
:root {
  --bg-main: #f8fafc;
  --text-main: #0f172a;
  --color-white-rgb: 0 0 0;              /* Inverted for light mode */
  --color-primary-rgb: 59 130 246;
  --color-primary-glow-rgb: 96 165 250;
}

/* Dark mode (applied via class="dark" on <html>) */
.dark {
  --bg-main: #0b1121;
  --text-main: #f8fafc;
  --color-white-rgb: 255 255 255;
  --color-primary-rgb: 59 130 246;
}

/* Theme variants */
.midnight-ocean { --bg-main: #060c1f; ... }
.nebula-purple  { --bg-main: #0e0618; ... }
.matrix-scholar { --bg-main: #000000; --text-main: #00ff88; ... }
.aurora-dark    { --bg-main: #0d0d14; ... }
.solar-scholar  { --bg-main: #120c00; ... }

/* Accent color variants */
.accent-blue    { --color-primary-rgb: 59 130 246; }
.accent-purple  { --color-primary-rgb: 168 85 247; }
.accent-teal    { --color-primary-rgb: 20 184 166; }
.accent-pink    { --color-primary-rgb: 236 72 153; }
.accent-amber   { --color-primary-rgb: 245 158 11; }
.accent-emerald { --color-primary-rgb: 16 185 129; }

/* Font size scaling */
.font-size-small  { --font-scale: 0.9; }
.font-size-medium { --font-scale: 1; }
.font-size-large  { --font-scale: 1.1; }
html { font-size: calc(16px * var(--font-scale)); }
```

**How Tailwind Consumes These Tokens:**

```javascript
// tailwind.config.js
colors: {
  background: 'var(--bg-main)',
  white: 'rgb(var(--color-white-rgb) / <alpha-value>)',
  primary: {
    DEFAULT: 'rgb(var(--color-primary-rgb) / <alpha-value>)',
    glow: 'rgb(var(--color-primary-glow-rgb) / <alpha-value>)',
  },
}
```

This means `bg-primary`, `text-white/50`, `border-primary-glow` all automatically adapt to the current theme and accent color.

### 7.2 Utility CSS Classes

```css
@layer utilities {
  .glass-panel { @apply bg-white/5 backdrop-blur-md shadow-xl; border: 1px solid rgba(100,120,160,0.15); }
  .glass-card  { @apply bg-white/[0.03] backdrop-blur-md; border: 1px solid rgba(255,255,255,0.05); }
  .text-gradient { @apply bg-clip-text text-transparent bg-gradient-to-r from-primary-glow via-secondary-glow to-accent-glow; }
  .bg-grid-pattern { /* 40px grid overlay */ }
  .card-radius { border-radius: var(--radius-card); }
}
```

### 7.3 ThemeContext — The Cross-Shell State Bridge

```tsx
// contexts/ThemeContext.tsx
export const ThemeProvider = ({ children }) => {
  // Reads from localStorage on mount, persists every change
  const [theme, setTheme] = useState<AppTheme>(() => localStorage.getItem('unimind-theme') || 'midnight-ocean');
  const [accentColor, setAccentColor] = useState<AccentColor>(...);
  const [fontSize, setFontSize] = useState<FontSize>(...);
  const [scrollbarStyle, setScrollbarStyle] = useState<ScrollbarStyle>(...);
  const [compactMode, setCompactMode] = useState<boolean>(...);

  useEffect(() => {
    const root = document.documentElement;
    // Remove all theme classes, add current one
    root.classList.remove(...ALL_THEMES);
    root.classList.add(theme);
    // Same for accents, fonts, scrollbars
    localStorage.setItem('unimind-theme', theme);
  }, [theme, accentColor, fontSize, scrollbarStyle, compactMode]);

  return <ThemeContext.Provider value={{...}}>{children}</ThemeContext.Provider>;
};
```

**Why this works cross-shell:** Because themes are persisted to `localStorage` and applied as CSS classes on `<html>`, when a user switches from `app.html` to `index.html`, the new shell's `ThemeProvider` reads the same localStorage keys and applies the same classes. The theme is **consistent across shells without shared runtime state**.

### 7.4 The `tursoClient` — A Supabase-Compatible Query Builder

The frontend uses a custom data layer (`utils/tursoClient.ts`) that mirrors the Supabase JS client API:

```tsx
// Usage in any component:
const { data, error } = await turso
  .from('notes')
  .select()
  .eq('author_id', userId)
  .order('created_at', { ascending: false })
  .limit(10);
```

Under the hood, this builds a `fetch()` call:
```
GET /api/dynamic/notes?eq_author_id={userId}&order=created_at&dir=desc&limit=10
Authorization: Bearer {jwt}
```

**Why this design?** It provides a familiar, chainable API that can be swapped out for an actual Supabase client later without changing component code.

---

## 8. Layer 5 — The Vite Build Pipeline

### Multi-Page Configuration

```typescript
// vite.config.ts
export default defineConfig({
  plugins: [
    react(),
    {
      name: 'rewrite-middleware',
      configureServer(server) {
        server.middlewares.use((req, res, next) => {
          // Dev-mode SPA rewrites (equivalent of _redirects in production)
          if (req.url?.startsWith('/app') && !req.url.includes('.')) {
            req.url = '/app.html'         // /app/notes → serve app.html
          }
          if (req.url === '/auth') {
            req.url = '/auth.html'        // /auth → serve auth.html
          }
          next()
        })
      }
    }
  ],
  build: {
    outDir: '../dist',                    // Build output at project root
    emptyOutDir: true,
    rollupOptions: {
      input: {
        main: './index.html',             // Shell 1 entry
        auth: './auth.html',              // Shell 2 entry
        app:  './app.html'                // Shell 3 entry
      }
    }
  },
  server: {
    host: '127.0.0.1',                    // Force IPv4 (prevents ECONNRESET on Node 17+)
    port: 5173,
    strictPort: true,
    proxy: {                              // Forward API calls to wrangler
      '/auth/': { target: 'http://127.0.0.1:8788', changeOrigin: true },
      '/api':   { target: 'http://127.0.0.1:8788', changeOrigin: true },
      '/compress': { target: 'http://127.0.0.1:8788', changeOrigin: true },
      '/status':   { target: 'http://127.0.0.1:8788', changeOrigin: true }
    }
  }
})
```

### What Vite Produces

```
dist/
├── index.html          # <script src="/assets/main-a1b2c3.js">
├── auth.html           # <script src="/assets/auth-d4e5f6.js">
├── app.html            # <script src="/assets/app-g7h8i9.js">
├── _redirects          # SPA fallback rules
└── assets/
    ├── main-a1b2c3.js  # IndexApp + LandingPage (~50KB)
    ├── auth-d4e5f6.js  # AuthApp + AuthPage (~30KB)
    ├── app-g7h8i9.js   # MainApp + ALL pages (~400KB)
    ├── vendor-j0k1l2.js# React, react-dom, react-router (shared chunk)
    └── *.css            # Per-shell CSS
```

Vite's **automatic chunk splitting** ensures that React and other shared dependencies are deduped into a vendor chunk. If the landing page imports `react` and the app imports `react`, there's only one copy in the final output.

---

## 9. Layer 6 — The Backend Worker (Cloudflare Pages Functions)

### The Catch-All Entry Point

```typescript
// functions/[[route]].ts
import worker from './_api-core/index';

export const onRequest = async (context) => {
  const url = new URL(context.request.url);

  // ── PASS-THROUGH: Let CDN serve static assets ──────────────────
  if (
    url.pathname.endsWith('.html') || url.pathname.endsWith('.js') ||
    url.pathname.endsWith('.css')  || url.pathname.endsWith('.png') ||
    url.pathname.endsWith('.svg')  || url.pathname.endsWith('.ico') ||
    url.pathname.endsWith('.woff') || url.pathname.endsWith('.woff2') ||
    url.pathname.endsWith('.ttf')  || url.pathname.endsWith('.map') ||
    url.pathname.startsWith('/@')  ||             // Vite HMR
    url.pathname.startsWith('/node_modules') ||    // Vite dev imports
    url.pathname.startsWith('/src/')               // Vite source maps
  ) {
    return context.next();   // CDN serves the file
  }

  // ── FORWARD: API and auth requests to the worker ───────────────
  if (
    url.pathname.startsWith('/api') ||
    url.pathname.startsWith('/auth/') ||
    url.pathname.startsWith('/compress') ||
    url.pathname === '/status'
  ) {
    return worker.fetch(context.request, context.env, context);
  }

  // ── FALLBACK: Everything else → CDN handles SPA rewrite ────────
  return context.next();
};
```

### The Chain-of-Responsibility Router

```typescript
// _api-core/index.ts
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext) {
    const url = new URL(request.url);

    // CORS preflight
    if (request.method === "OPTIONS") {
      return new Response(null, { headers: corsHeaders });
    }

    // Health check
    if (url.pathname === "/status") { return healthResponse(env); }

    // Create DB client (lazy — only if env vars exist)
    const db = (env.TURSO_DATABASE_URL && env.TURSO_AUTH_TOKEN)
      ? createClient({ url: env.TURSO_DATABASE_URL, authToken: env.TURSO_AUTH_TOKEN })
      : null;

    // ── HANDLER CHAIN (priority order) ─────────────────────────────
    // Each handler returns Response | null.
    // First non-null response wins.

    let response;
    response = await handleAiProxyRoutes(url, request, env);       if (response) return response;
    response = await handleImgbbProxyRoutes(url, request, env);    if (response) return response;
    response = await handleWebSearchRoutes(url, request, env);     if (response) return response;
    response = await handleAuthRoutes(url, request, db, env);      if (response) return response;
    response = await handleApiRoutes(url, request, db, env);       if (response) return response;
    response = await handleLlamaParseRoutes(url, request, env);    if (response) return response;
    response = await handleMetadataRoutes(url, request, db, env);  if (response) return response;
    response = await handleCompressRoutes(url, request, db, env);  if (response) return response;
    response = await handleDynamicRoute(url, request, db, env);    if (response) return response;  // ← Generic CRUD
    response = await handleAllPagesRoutes(url, request, db, env);  if (response) return response;  // ← Per-page handlers

    // Nothing matched
    return new Response(JSON.stringify({ error: "Not Found" }), { status: 404, ... });
  }
};
```

**Why chain-of-responsibility instead of a framework?**
- No runtime dependency (no Express, no Hono, no itty-router)
- Each handler is a pure function `(URL, Request, DB, Env) → Response | null`
- Zero overhead — no regex matching, no middleware stack
- Order defines priority (proxies before auth before API before generic CRUD)
- Trivially testable — call any handler directly with a mock Request

---

## 10. Layer 7 — The Dynamic CRUD Handler

This is one of UniMind's most powerful patterns. A **single handler** provides full CRUD for **any table** in the database:

```
GET    /api/dynamic/{table}?eq_{col}={val}&order={col}&dir=asc&limit=10
POST   /api/dynamic/{table}          body: { field1: val1, field2: val2 }
PUT    /api/dynamic/{table}          body: { id: "...", field1: newval }
DELETE /api/dynamic/{table}?eq_{col}={val}
```

### Security Layers

```
Request → Table Name Validation → JWT Verification → Row-Level Security → SQL Execution
```

**1. Table name validation (SQL injection prevention):**
```typescript
if (!/^[a-zA-Z0-9_]+$/.test(table)) {
  return new Response(JSON.stringify({ error: "Invalid table name" }), { status: 400 });
}
```

**2. Column name validation (for all dynamic filters):**
```typescript
for (const key of updateKeys) {
  if (!/^[a-zA-Z0-9_]+$/.test(key)) {
    return new Response(JSON.stringify({ error: "Invalid column name" }), { status: 400 });
  }
}
```

**3. Row-Level Security (RLS) — per-table ownership rules:**

| Table | RLS Rule |
|---|---|
| `notes` | `author_id = {userId}` OR `community_id IS NOT NULL` |
| `folders` | `user_id = {userId}` OR `community_id IS NOT NULL` |
| `tasks`, `weekly_goals`, `flashcards`, etc. | `user_id = {userId}` |
| `connections` | `user_id = {userId} OR friend_id = {userId}` |
| `conversations` | `id IN (SELECT conversation_id FROM conversation_members WHERE user_id = {userId})` |
| `posts`, `post_comments` | Insert: auto-inject `author_id`. Update/Delete: `author_id = {userId}` |
| `communities` | Update/Delete: `created_by = {userId}` |
| `users` | Update/Delete: `id = {userId}` |
| Public read tables (`post_likes`, `users`, etc.) | GET allowed without auth |

**4. Auto-injection of user identity on INSERT:**
```typescript
if (table === 'posts' || table === 'notes') {
  if (!body.author_id) body.author_id = payload.userId;    // Force ownership
} else if (table === 'communities') {
  if (!body.created_by) body.created_by = payload.userId;
} else {
  if (!body.user_id) body.user_id = payload.userId;        // Generic fallback
}
```

**5. Auto-generation of UUIDs:**
```typescript
if (!body.id && !tablesWithoutId.includes(table)) {
  body.id = crypto.randomUUID();
}
```

### Query Builder API

The GET endpoint supports a rich query syntax via URL parameters:

| Parameter | Meaning | Example |
|---|---|---|
| `eq_{col}={val}` | Exact match | `eq_status=pending` |
| `neq_{col}={val}` | Not equal | `neq_status=completed` |
| `ilike_{col}={val}` | Case-insensitive LIKE | `ilike_title=machine` |
| `eq_{col}=null` | IS NULL check | `eq_community_id=null` |
| `order={col}` | Sort column | `order=created_at` |
| `dir=asc\|desc` | Sort direction | `dir=desc` |
| `limit={n}` | Row limit | `limit=20` |

---

## 11. Layer 8 — Authentication System

### The Full Auth Flow

```
┌──────────────┐    POST /auth/register     ┌──────────────────┐
│  Auth Shell  │ ──────────────────────────→ │  auth.ts handler  │
│  (auth.html) │    { email, password,       │                  │
│              │      name, institution }    │  1. Validate     │
│              │                             │  2. Generate salt │
│              │                             │  3. PBKDF2 hash  │
│              │                             │  4. INSERT user  │
│              │ ←────────────────────────── │  5. Return user  │
│              │    { success, user }        └──────────────────┘
│              │
│              │    POST /auth/login         ┌──────────────────┐
│              │ ──────────────────────────→ │  auth.ts handler  │
│              │    { email, password }      │                  │
│              │                             │  1. Lookup user  │
│              │                             │  2. Verify hash  │
│              │                             │  3. Sign JWT     │
│              │ ←────────────────────────── │  4. Return token │
│              │    { token, user }          └──────────────────┘
│              │
│  Stores:     │
│  localStorage│ ── unimind_token (JWT)
│              │ ── unimind_user (JSON)
│              │
│  Redirects → │── window.location.href = '/app'  (full page nav to app shell)
└──────────────┘

┌──────────────┐    GET /api/dashboard/data  ┌──────────────────┐
│  App Shell   │ ──────────────────────────→ │  DashboardPage.ts│
│  (app.html)  │    Authorization:           │                  │
│              │    Bearer {JWT}             │  1. verifyToken  │
│              │                             │  2. Extract userId│
│              │                             │  3. Query Turso  │
│              │ ←────────────────────────── │  4. Return data  │
│              │    { success, data }        └──────────────────┘
└──────────────┘
```

### Password Security

```
Registration:
  salt = crypto.getRandomValues(16 bytes) → hex string
  hash = PBKDF2(password, salt, 100000 iterations, SHA-256)
  stored = "salt:hash" (combined string in password_hash column)

Login:
  storedData = user.password_hash
  [salt, storedHash] = storedData.split(':')
  computedHash = PBKDF2(inputPassword, salt, 100000 iterations, SHA-256)
  isValid = (computedHash === storedHash)
```

### JWT Structure

```
Header:  { alg: "HS256", typ: "JWT" }
Payload: { userId: "uuid", email: "user@mail.com", exp: now + 7 days }
Signature: HMAC-SHA256(header.payload, JWT_SECRET)
```

- Signed using Web Crypto API's `crypto.subtle` (works in Workers runtime)
- 7-day expiry
- Verified on every authenticated API request via `verifyToken(request, secret)`

---

## 12. Layer 9 — Environment Variable Flow

### The Three-Channel Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   ENVIRONMENT VARIABLES                      │
│                                                             │
│  CHANNEL 1: Frontend (Browser)                              │
│  ┌────────────────────────┐                                 │
│  │ frontend/.env           │                                │
│  │ VITE_GROQ_API_KEY=...  │  ← Only VITE_* vars are        │
│  │ VITE_IMGBB_API_KEY=... │    exposed to browser JS        │
│  │ VITE_TURSO_URL=...     │    via import.meta.env          │
│  └────────────────────────┘                                 │
│                                                             │
│  CHANNEL 2: Backend (Worker)                                │
│  ┌────────────────────────┐                                 │
│  │ .dev.vars               │  ← Loaded by wrangler dev      │
│  │ TURSO_DATABASE_URL=... │    Injected into context.env    │
│  │ TURSO_AUTH_TOKEN=...   │    NEVER exposed to browser     │
│  │ OPENAI_API_KEY=...    │                                  │
│  │ JWT_SECRET=...        │                                  │
│  │ GROQ_API_KEY=...      │                                  │
│  └────────────────────────┘                                 │
│                                                             │
│  CHANNEL 3: Production (CF Dashboard)                       │
│  ┌────────────────────────┐                                 │
│  │ CF Pages → Settings →  │  ← Set via Dashboard or        │
│  │ Environment Variables  │    wrangler pages secret put    │
│  │ (encrypted at rest)    │    Same keys as .dev.vars       │
│  └────────────────────────┘                                 │
└─────────────────────────────────────────────────────────────┘
```

### How It Flows in Development

```
npm run dev
  → concurrently:
    → npm run dev --workspace=frontend
      → vite dev
        → reads frontend/.env
        → exposes VITE_* to browser via import.meta.env
        → reads ../.dev.vars via dotenv.config({ path: '../.dev.vars' })

    → wrangler pages dev frontend/public --port 8788
      → reads .dev.vars automatically
      → injects into context.env in [[route]].ts
      → available as env.TURSO_DATABASE_URL, env.JWT_SECRET, etc.
```

### How It Flows in Production

```
wrangler pages deploy dist
  → Uploads dist/ to CF Pages CDN
  → CF Pages reads functions/ → compiles [[route]].ts
  → Environment Variables from CF Dashboard → injected into context.env
  → Same code, same interface, different source of secrets
```

### The Security Boundary

| Variable | Channel | Accessible From | Example |
|---|---|---|---|
| `VITE_*` | Frontend `.env` | Browser JS (`import.meta.env.VITE_*`) | `VITE_IMGBB_API_KEY` |
| Non-VITE | Backend `.dev.vars` / CF Dashboard | Worker only (`env.*`) | `JWT_SECRET`, `TURSO_AUTH_TOKEN` |

**Rule:** Secrets that must never reach the browser (DB tokens, JWT secrets, API keys for paid services) go in `.dev.vars` / CF Dashboard. Only browser-safe keys use the `VITE_` prefix.

---

## 13. Layer 10 — The Mirrored Directory Convention

### The Rule

> For every file at `frontend/src/pages/{path}/{Name}.tsx`, there exists a handler at `functions/_api-core/api/{path}/{Name}.ts`.

```
Frontend                                  Backend
═══════════════════════════              ════════════════════════════════
src/pages/                                _api-core/api/
├── dashboard/                            ├── dashboard/
│   ├── DashboardPage.tsx       ←────→   │   ├── DashboardPage.ts
│   ├── StatsGrid.tsx           ←────→   │   ├── StatsGrid.ts
│   ├── WelcomeHeader.tsx       ←────→   │   ├── WelcomeHeader.ts
│   ├── AISuggestions.tsx       ←────→   │   ├── AISuggestions.ts
│   ├── QuickActions.tsx        ←────→   │   ├── QuickActions.ts
│   └── UpcomingSchedule.tsx    ←────→   │   └── UpcomingSchedule.ts
│                                        │
├── notes/                                ├── notes/
│   ├── NotesPage.tsx           ←────→   │   ├── NotesPage.ts
│   ├── NotesList.tsx           ←────→   │   ├── NotesList.ts
│   └── workspace/              ←────→   │   └── workspace/
│       ├── ChatPane.tsx        ←────→   │       ├── ChatPane.ts
│       └── EditorPane/         ←────→   │       └── EditorPane/
│           └── index.tsx       ←────→   │           └── index.ts
│                                        │
├── ai-tutor/                   ←────→   ├── ai-tutor/
├── communities/                ←────→   ├── communities/
├── messages/                   ←────→   ├── messages/
├── planner/                    ←────→   ├── planner/
├── research/                   ←────→   ├── research/
├── leaderboard/                ←────→   ├── leaderboard/
├── profile/                    ←────→   ├── profile/
├── settings/                   ←────→   ├── settings/
└── admin/                      ←────→   └── admin/
```

### Why This Convention is Powerful

1. **Zero-lookup navigation** — Looking at `StatsGrid.tsx`? Its backend is at `api/dashboard/StatsGrid.ts`. Always.
2. **Feature ownership** — The entire vertical slice (UI + API + DB query) lives in predictable, parallel locations
3. **Code generation** — `pagesRouter.ts` is auto-generated by scanning `api/**/*.ts`
4. **Onboarding** — A new developer learns the convention once, then never needs a directory map
5. **Deletion safety** — Removing a feature means deleting the same directory path in both trees

### Backend Handler Pattern (Uniform Interface)

Every handler follows this signature:

```typescript
export const handle{Name}Route = async (
  url: URL,
  request: Request,
  db: Client | null,
  env?: any
): Promise<Response | null> => {
  // 1. Route matching — return null if not our route
  if (url.pathname !== '/api/{path}/{name}/data' || request.method !== 'GET') {
    return null;
  }

  // 2. Authentication
  const payload = await verifyToken(request, env.JWT_SECRET);
  if (!payload) {
    return new Response(JSON.stringify({ error: "Unauthorized" }), { status: 401, headers: corsHeaders });
  }

  // 3. Business logic
  try {
    const result = await db.execute({ sql: "...", args: [payload.userId] });
    return new Response(JSON.stringify({ success: true, data: result.rows }), {
      status: 200,
      headers: { ...corsHeaders, "Content-Type": "application/json" }
    });
  } catch (err) {
    return new Response(JSON.stringify({ error: err.message }), { status: 500, ... });
  }
};
```

---

## 14. Layer 11 — Database & Schema Design

### Turso/LibSQL — Edge SQLite

UniMind uses **Turso** (a global SQLite database at the edge) via the `@libsql/client/web` package:

```typescript
const db = createClient({
  url: env.TURSO_DATABASE_URL,      // libsql://unimind-xxx.turso.io
  authToken: env.TURSO_AUTH_TOKEN,
});

// Standard SQL with parameterized queries
const result = await db.execute({
  sql: "SELECT * FROM notes WHERE author_id = ? AND folder_id = ?",
  args: [userId, folderId]
});
```

### Schema Overview (20+ tables)

| Category | Tables |
|---|---|
| **Identity** | `users`, `user_preferences`, `api_keys` |
| **Social** | `connections`, `communities`, `community_members` |
| **Content** | `posts`, `post_comments`, `post_likes`, `post_shares` |
| **Knowledge** | `notes`, `folders`, `flashcards` |
| **Planning** | `tasks`, `events`, `weekly_goals`, `long_term_goals` |
| **Communication** | `conversations`, `conversation_members`, `messages` |
| **AI** | `ai_conversations`, `ai_messages`, `ai_prompts`, `ai_suggestions` |
| **Research** | `research_papers`, `research_collaborators` |
| **Admin** | `notifications`, `metadata_approved`, `metadata_requests` |

### Schema Conventions

- **IDs:** `TEXT PRIMARY KEY` (UUIDs generated in backend via `crypto.randomUUID()`)
- **Timestamps:** `DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL` (`created_at`, `updated_at`)
- **Foreign keys:** `REFERENCES {table}(id) ON DELETE CASCADE`
- **JSON in SQLite:** Stored as `TEXT` columns (parsed in application code)
- **Booleans:** `BOOLEAN DEFAULT 0` (SQLite uses integers 0/1)
- **Indexes:** Created on every foreign key and frequently queried column

---

## 15. Layer 12 — Theming & Design Token System

### How Themes Propagate

```
User selects "Nebula Purple" theme in Settings
        │
        ▼
ThemeContext.setTheme('nebula-purple')
        │
        ▼
useEffect applies to <html>:
  document.documentElement.classList.remove('dark', 'midnight-ocean', ...)
  document.documentElement.classList.add('nebula-purple')
  localStorage.setItem('unimind-theme', 'nebula-purple')
        │
        ▼
CSS custom properties activate:
  .nebula-purple {
    --bg-main: #0e0618;
    --text-main: #ede0ff;
    --color-white-rgb: 237 224 255;
    --color-slate-900-rgb: 14 6 24;
    ...
  }
        │
        ▼
ALL Tailwind utilities automatically adapt:
  bg-background → background-color: #0e0618
  text-white    → color: rgb(237 224 255)
  bg-slate-900  → background: rgb(14 6 24)
```

### The Design Token Hierarchy

```
Level 1: CSS Custom Properties (in index.css)
  --bg-main, --text-main, --color-primary-rgb, etc.
         │
         ▼
Level 2: Tailwind Config (tailwind.config.js)
  Maps CSS vars to Tailwind tokens:
  bg-background, text-white, border-primary, etc.
         │
         ▼
Level 3: Utility Classes (in index.css @layer utilities)
  Composite tokens: .glass-panel, .glass-card, .text-gradient
         │
         ▼
Level 4: Component Styles (inline Tailwind classes)
  className="glass-panel p-4 rounded-xl border border-white/5"
```

---

## 16. The Complete Request Lifecycle

### Production: User Visits `/app/notes`

```
STEP 1: DNS → Cloudflare CDN
  Browser resolves unimind.pages.dev → CF edge server

STEP 2: CDN checks _redirects
  /app/notes matches "/app/* /app.html 200"
  → Serve app.html as a 200 (rewrite, NOT redirect)

STEP 3: Browser parses app.html
  → Loads fonts (Google Fonts preconnect)
  → Loads /assets/app-g7h8i9.js (MainApp bundle)
  → Loads /assets/vendor-j0k1l2.js (React)
  → Loads /assets/app-m3n4o5.css (styles)

STEP 4: React boots
  entry-app.tsx → ReactDOM.createRoot → <MainApp />
  MainApp → <ThemeProvider> → <BrowserRouter>
  BrowserRouter reads pathname "/app/notes"
  Route matches: /app → <AppLayout> → notes → <NotesPage>

STEP 5: AppLayout renders
  <Sidebar> + <TopBar> + <Outlet />
  Outlet renders <NotesPage>

STEP 6: NotesPage fires data fetch
  turso.from('notes').select().eq('author_id', userId)
  → fetch('/api/dynamic/notes?eq_author_id=xxx',
          { headers: { Authorization: 'Bearer {jwt}' } })

STEP 7: CF Pages Function catches /api/dynamic/notes
  [[route]].ts → matches /api prefix
  → worker.fetch(request, env)
  → _api-core/index.ts
  → handleDynamicRoute(url, request, db, env)

STEP 8: Dynamic handler processes
  → Validates table name "notes"
  → Verifies JWT → extracts userId
  → Applies RLS: WHERE (author_id = ? OR community_id IS NOT NULL)
  → Adds eq_author_id filter
  → Executes SQL against Turso
  → Returns JSON response

STEP 9: NotesPage receives data
  → Updates state
  → React re-renders with note cards
  → User sees their notes
```

### Development: Same URL, Different Path

```
STEP 1: Browser → localhost:8788/app/notes

STEP 2: Wrangler dev server (port 8788)
  [[route]].ts fires
  /app/notes — not static, not /api → context.next()
  → Proxies to Vite dev server (port 5173)

STEP 3: Vite dev server (port 5173)
  rewrite-middleware: /app/notes → /app.html
  → Serves app.html with HMR script injected

STEP 4-6: Same as production (React boots, renders)

STEP 7: NotesPage fetches /api/dynamic/notes
  Vite proxy config: /api → http://127.0.0.1:8788
  → Wrangler receives it
  → [[route]].ts → /api prefix → worker.fetch()
  → Same handler chain as production

STEP 8-9: Same as production
```

---

## 17. Routing — Deep Dive

### The Three Routing Layers

```
LAYER 1: CDN (_redirects)           — Which HTML shell to serve
LAYER 2: React Router               — Which page component to render
LAYER 3: Backend Route Matching      — Which API handler to invoke
```

### Layer 1: CDN Routing (`_redirects`)

```
/app/* /app.html 200    ← Everything under /app serves the app shell
/* /index.html 200      ← Everything else serves the landing shell
```

**Order matters:** More specific rules go first. `/auth` is handled by the Pages Function, not `_redirects`.

### Layer 2: React Router (Per-Shell)

**IndexApp:**
```tsx
<Route path="/" element={<LandingPage />} />
<Route path="*" element={<LandingPage />} />   // Catch-all
```

**AuthApp:**
```tsx
<Route path="/auth.html" element={<AuthPageRoute />} />  // Dev mode
<Route path="/auth" element={<AuthPageRoute />} />        // Production
<Route path="*" element={<AuthPageRoute />} />             // Catch-all
```

**MainApp:**
```tsx
<Route path="/app" element={<AppLayout />}>
  <Route index element={<DashboardPage />} />
  <Route path="feed" element={<FeedPage />} />
  <Route path="notes" element={<NotesPage />} />
  <Route path="ai" element={<AITutorPage />} />
  <Route path="communities" element={<CommunitiesPage />} />
  <Route path="communities/:id" element={<CommunityDetailPage />} />
  <Route path="messages" element={<MessagesPage />} />
  <Route path="planner" element={<PlannerPage />} />
  <Route path="research" element={<ResearchPage />} />
  <Route path="research/:id" element={<ResearchDetailPage />} />
  <Route path="research/:id/audit" element={<ResearchAuditPage />} />
  <Route path="research/:id/write" element={<PaperWritingStudio />} />
  <Route path="leaderboard" element={<LeaderboardPage />} />
  <Route path="admin" element={<AdminPanel />} />
  <Route path="settings">
    <Route index element={<SettingsPage />} />
    <Route path="profile" element={<ProfileSettingsPage />} />
    <Route path="email" element={<EmailSettingsPage />} />
    {/* ... 15 more settings sub-pages ... */}
  </Route>
  <Route path="profile/:id" element={<ProfilePage />} />
</Route>
```

### Layer 3: Backend Route Matching

```typescript
// Static routes (explicit path matching)
if (url.pathname === '/api/dashboard/data' && request.method === 'GET') { ... }

// Dynamic routes (path pattern matching)
if (pathParts.length === 4 && pathParts[1] === 'api' && pathParts[2] === 'dynamic') {
  const table = pathParts[3];  // /api/dynamic/{table}
  ...
}
```

---

## 18. Replication Guide — Building This From Scratch

### Step 1: Define Your Shells

Ask: *"What are the fundamentally different modes a user experiences?"*

| Project Type | Recommended Shells |
|---|---|
| **SaaS** | `landing.html` · `auth.html` · `app.html` · `admin.html` |
| **E-Commerce** | `marketing.html` · `shop.html` · `checkout.html` · `seller.html` |
| **Content Platform** | `index.html` · `editor.html` · `reader.html` |
| **Internal Tool** | `auth.html` · `app.html` |

**Rules:**
- Different auth states → different shells
- Vastly different bundle sizes → different shells
- Different SEO needs → different shells
- Do NOT create a shell per page (that's called "HTML")

### Step 2: Scaffold the Project

```
my-project/
├── package.json            # Workspace root
├── wrangler.toml           # CF Pages config
├── .dev.vars               # Backend secrets
├── frontend/
│   ├── index.html          # Shell 1
│   ├── auth.html           # Shell 2
│   ├── app.html            # Shell 3
│   ├── vite.config.ts
│   ├── package.json
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── public/
│   └── src/
│       ├── entry-index.tsx
│       ├── entry-auth.tsx
│       ├── entry-app.tsx
│       ├── index.css
│       ├── apps/
│       │   ├── IndexApp.tsx
│       │   ├── AuthApp.tsx
│       │   └── MainApp.tsx
│       ├── pages/
│       ├── components/
│       ├── contexts/
│       └── utils/
├── functions/
│   ├── [[route]].ts
│   └── _api-core/
│       ├── index.ts
│       ├── utils.ts
│       ├── routes/
│       └── api/
├── database/
│   └── schema.sql
└── scripts/
```

### Step 3: Configure Vite Multi-Page

```typescript
// vite.config.ts — COPY THIS EXACTLY
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [
    react(),
    {
      name: 'shell-rewrite-middleware',
      configureServer(server) {
        server.middlewares.use((req, res, next) => {
          // Map URL prefixes to shell HTML files
          const rewrites: Record<string, string> = {
            '/app': '/app.html',
            '/auth': '/auth.html',
            '/admin': '/admin.html',    // Add more as needed
          };
          for (const [prefix, html] of Object.entries(rewrites)) {
            if (req.url?.startsWith(prefix) && !req.url.includes('.')) {
              req.url = html;
              break;
            }
          }
          next();
        });
      }
    }
  ],
  build: {
    outDir: '../dist',
    emptyOutDir: true,
    rollupOptions: {
      input: {
        main: './index.html',
        auth: './auth.html',
        app:  './app.html',
      }
    }
  },
  server: {
    host: '127.0.0.1',
    port: 5173,
    strictPort: true,
    proxy: {
      '/api':  { target: 'http://127.0.0.1:8788', changeOrigin: true },
      '/auth/': { target: 'http://127.0.0.1:8788', changeOrigin: true },
    }
  }
})
```

### Step 4: Create the `_redirects` File

```
# frontend/public/_redirects
/app/* /app.html 200
/auth/* /auth.html 200
/* /index.html 200
```

### Step 5: Implement the Catch-All Worker

```typescript
// functions/[[route]].ts — COPY THIS EXACTLY
import worker from './_api-core/index';

export const onRequest = async (context: any) => {
  const url = new URL(context.request.url);
  const staticExts = ['.html','.js','.css','.png','.svg','.ico','.woff','.woff2','.ttf','.map'];

  // Static assets → CDN
  if (staticExts.some(e => url.pathname.endsWith(e)) ||
      url.pathname.startsWith('/@') ||
      url.pathname.startsWith('/node_modules') ||
      url.pathname.startsWith('/src/')) {
    return context.next();
  }

  // API calls → Worker
  if (url.pathname.startsWith('/api') || url.pathname.startsWith('/auth/') || url.pathname === '/status') {
    return worker.fetch(context.request, context.env as any, context as any);
  }

  // Everything else → CDN (SPA fallback via _redirects)
  return context.next();
};
```

### Step 6: Implement the Backend Router

```typescript
// functions/_api-core/index.ts
import { createClient } from "@libsql/client/web";
import { corsHeaders } from "./utils";
import { handleAuthRoutes } from "./routes/auth";
import { handleDynamicRoute } from "./api/dynamicHandler";

export interface Env {
  TURSO_DATABASE_URL: string;
  TURSO_AUTH_TOKEN: string;
  JWT_SECRET?: string;
}

export default {
  async fetch(request: Request, env: Env, ctx: any): Promise<Response> {
    const url = new URL(request.url);

    if (request.method === "OPTIONS") {
      return new Response(null, { headers: corsHeaders });
    }

    const db = (env.TURSO_DATABASE_URL && env.TURSO_AUTH_TOKEN)
      ? createClient({ url: env.TURSO_DATABASE_URL, authToken: env.TURSO_AUTH_TOKEN })
      : null;

    let response;
    response = await handleAuthRoutes(url, request, db, env);
    if (response) return response;

    response = await handleDynamicRoute(url, request, db, env);
    if (response) return response;

    return new Response(JSON.stringify({ error: "Not Found" }), {
      status: 404,
      headers: { ...corsHeaders, "Content-Type": "application/json" }
    });
  }
};
```

### Step 7: Set Up Workspace Scripts

```json
// package.json (root)
{
  "workspaces": ["frontend"],
  "scripts": {
    "dev": "concurrently --raw \"npm run dev --workspace=frontend\" \"wrangler pages dev frontend/public --port 8788\"",
    "build": "npm run build --workspace=frontend",
    "deploy": "npm run build && wrangler pages deploy dist"
  }
}
```

### Step 8: Add Features Using the Mirror Convention

When adding a new feature (e.g., "Projects"):

1. Create `frontend/src/pages/projects/ProjectsPage.tsx`
2. Create `frontend/src/pages/projects/ProjectsList.tsx` (sub-components)
3. Add route in `MainApp.tsx`: `<Route path="projects" element={<ProjectsPage />} />`
4. Create `functions/_api-core/api/projects/ProjectsPage.ts`
5. Register in router chain or `pagesRouter.ts`

---

## 19. Design Commandments

### 1. Shell Boundaries Are Hard Boundaries

Navigation between shells = `window.location.href`. Always. No exceptions.

### 2. Feature Modules Own Their Vertical Slice

A feature directory contains everything specific to that feature. Sub-components, types, utilities — all co-located.

### 3. The Shared Layer Is Import-Graph Enforced

There's no build tool preventing `IndexApp` from importing `Sidebar`. It's enforced by convention. **The test:** If you delete `entry-app.tsx`, nothing in `IndexApp`'s import graph should break.

### 4. Every Handler Returns `Response | null`

The chain-of-responsibility pattern depends on this. A handler that doesn't match returns `null`. A handler that matches returns a complete `Response`. No exceptions, no middleware, no `next()`.

### 5. The Dynamic Handler Is Your Default

Don't write a custom handler for simple CRUD. Use `/api/dynamic/{table}`. Only create a dedicated handler when you need:
- Complex joins across multiple tables
- Aggregations (COUNT, SUM, GROUP BY)
- Custom business logic beyond CRUD
- Transactions

### 6. CSS Tokens Flow Top-Down

```
CSS Custom Properties → Tailwind Config → Utility Classes → Component Styles
```

Never bypass this chain. Don't hardcode `#3b82f6` in a component when `bg-primary` exists.

### 7. Environment Variables Have Clear Channels

- Browser-safe → `VITE_*` in `frontend/.env`
- Backend-only → non-VITE in `.dev.vars`
- Never mix them.

### 8. Themes Are Persistent Via localStorage

Not via API calls, not via cookies. A shell reads its theme from `localStorage` on mount and applies CSS classes to `<html>`. This works across shells without shared runtime.

---

## 20. Anti-Patterns & Gotchas

### ❌ Cross-Shell `<Link>` Components

```tsx
// BROKEN — Link only works within the same BrowserRouter
<Link to="/auth">Login</Link>  // Inside IndexApp — will NOT navigate to auth.html
```

**Fix:** `<a href="/auth">Login</a>` or `window.location.href = '/auth'`

### ❌ Importing Shell-Scoped Components in Wrong Shell

```tsx
// BROKEN — Pulls Sidebar into the landing page bundle
import { Sidebar } from '../components/app/Sidebar';  // Inside LandingPage.tsx
```

**Fix:** Never import `components/app/` from `IndexApp` or `AuthApp` code paths.

### ❌ Hardcoding Colors

```tsx
// BROKEN — Won't adapt to theme changes
className="bg-[#0b1121] text-[#f8fafc]"
```

**Fix:** Use token classes: `bg-background text-white`

### ❌ Missing `context.next()` Fallback

Without the final `return context.next()` in `[[route]].ts`, Cloudflare Pages can't apply `_redirects` or serve static files. The entire SPA breaks.

### ⚠️ IPv4/IPv6 Mismatch

Node 17+ defaults to IPv6 (`::1`). Wrangler uses IPv4 (`127.0.0.1`). If they disagree, you get `ECONNRESET`. Always set `host: '127.0.0.1'` in Vite config.

### ⚠️ Vite HMR Paths Must Pass Through

The catch-all worker must NOT intercept `/@*`, `/node_modules/*`, or `/src/*` — these are Vite's HMR and module resolution paths. If captured, hot reload breaks.

### ⚠️ `_redirects` Order Matters

```
# CORRECT — Specific before general
/app/* /app.html 200
/* /index.html 200

# BROKEN — General catches everything
/* /index.html 200
/app/* /app.html 200     ← Never reached!
```

### ⚠️ JWT Expiry Across Shells

The JWT has a 7-day expiry. When a user navigates from `app.html` to `auth.html` via full page load, `localStorage` persists. But if the token expired during the session, the user needs to re-authenticate. Handle this gracefully in the `tursoClient` by checking for 401 responses and redirecting to `/auth`.

---

## 21. Decision Matrix — When to Use This Pattern

### ✅ Use Multilithic When:

| Condition | Why |
|---|---|
| You have 2-5 distinct user modes (landing, auth, app, admin) | Natural shell boundaries |
| You want one deployment target (Cloudflare Pages, Netlify, Vercel) | Single `deploy` command |
| Your team is < 20 people | Convention over infrastructure |
| You need per-section SEO optimization | Different `<title>` and meta per shell |
| You want shared design tokens and components | Same codebase |
| Your backend is serverless/edge (Workers, Functions) | Single catch-all function |

### ❌ Don't Use Multilithic When:

| Condition | Better Alternative |
|---|---|
| Teams > 30 working on different features independently | Module Federation / Micro-Frontends |
| You need SSR/RSC for SEO-heavy pages | Next.js App Router |
| You have a single simple SPA | Standard Vite SPA |
| Different features need different frameworks (React + Vue) | Micro-Frontends |
| You need server-side rendered pages with streaming | Next.js, Remix, Astro |

### Comparison Table

| | Multilithic | Next.js | Micro-Frontends | Standard SPA |
|---|---|---|---|---|
| **Entry Points** | Multiple HTML | One (generated) | Multiple deploys | One HTML |
| **Bundle Isolation** | Per shell | Per route (RSC) | Per remote | None |
| **Deploy Unit** | Single | Single | Multiple | Single |
| **Runtime Overhead** | None | Next runtime | Module Fed runtime | None |
| **SSR** | No | Yes | Optional | No |
| **Complexity** | Low-Medium | Medium | Very High | Low |
| **Best For** | Edge-hosted products | Full-stack React | Enterprise | Simple tools |

---

## 22. Appendix — Reference Diagrams

### A. Shell Lifecycle Diagram

```
                    ┌─────────────────────────────────────────────────┐
                    │              BROWSER TAB                         │
                    │                                                 │
                    │  ┌─────────────────────────────────────────┐   │
                    │  │  index.html                              │   │
                    │  │  ├── entry-index.tsx                     │   │
                    │  │  │   └── IndexApp.tsx                    │   │
                    │  │  │       ├── ThemeProvider               │   │
                    │  │  │       └── BrowserRouter               │   │
                    │  │  │           └── Route "/" → LandingPage  │   │
                    │  │  └── index.css (shared)                  │   │
                    │  └─────────────────────────────────────────┘   │
                    │                                                 │
                    │  User clicks "Login" → window.location = /auth  │
                    │  ═══════════════════════════════════════════════ │
                    │  FULL PAGE LOAD — New HTML document loaded       │
                    │  ═══════════════════════════════════════════════ │
                    │                                                 │
                    │  ┌─────────────────────────────────────────┐   │
                    │  │  auth.html                               │   │
                    │  │  ├── entry-auth.tsx                      │   │
                    │  │  │   └── AuthApp.tsx                     │   │
                    │  │  │       ├── ThemeProvider               │   │
                    │  │  │       └── BrowserRouter               │   │
                    │  │  │           └── Route "/auth" → AuthPage │   │
                    │  │  └── index.css (shared)                  │   │
                    │  └─────────────────────────────────────────┘   │
                    │                                                 │
                    │  User logs in → window.location = /app          │
                    │  ═══════════════════════════════════════════════ │
                    │  FULL PAGE LOAD — New HTML, new React tree      │
                    │  ═══════════════════════════════════════════════ │
                    │                                                 │
                    │  ┌─────────────────────────────────────────┐   │
                    │  │  app.html                                │   │
                    │  │  ├── entry-app.tsx                       │   │
                    │  │  │   └── MainApp.tsx                     │   │
                    │  │  │       ├── ThemeProvider               │   │
                    │  │  │       └── BrowserRouter               │   │
                    │  │  │           └── Route "/app" → AppLayout │   │
                    │  │  │               ├── Sidebar             │   │
                    │  │  │               ├── TopBar              │   │
                    │  │  │               └── Outlet → DashboardPage│  │
                    │  │  └── index.css (shared)                  │   │
                    │  └─────────────────────────────────────────┘   │
                    │                                                 │
                    │  In-app navigation: React Router <Link>         │
                    │  /app/notes → /app/ai → /app/settings           │
                    │  (No page reload — SPA navigation within shell)  │
                    └─────────────────────────────────────────────────┘
```

### B. Data Flow Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                        FRONTEND (Browser)                        │
│                                                                  │
│  Component                  tursoClient.ts                       │
│  ┌──────────┐              ┌──────────────┐                     │
│  │ Dashboard │──────────→  │ .from('notes')│                     │
│  │ Page.tsx  │  uses API   │ .select()     │                     │
│  │           │  builder    │ .eq('id', x)  │                     │
│  └──────────┘              │ .order(...)   │                     │
│                            └──────┬───────┘                     │
│                                   │ builds fetch() call          │
│                                   ▼                              │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  fetch('/api/dynamic/notes?eq_id=x&order=created_at',  │    │
│  │    { headers: { Authorization: 'Bearer {jwt}' } })     │    │
│  └───────────────────────────┬─────────────────────────────┘    │
└──────────────────────────────┼───────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────┐
│                    CLOUDFLARE PAGES FUNCTION                      │
│                                                                  │
│  [[route]].ts → _api-core/index.ts → handleDynamicRoute()       │
│                                                                  │
│  ┌───────────┐  ┌──────────┐  ┌────────┐  ┌────────────────┐   │
│  │  Validate  │→ │  Verify  │→ │  Apply │→ │  Execute SQL   │   │
│  │  Table     │  │  JWT     │  │  RLS   │  │  Against Turso │   │
│  │  Name      │  │  Token   │  │  Rules │  │  Edge Database │   │
│  └───────────┘  └──────────┘  └────────┘  └────────┬───────┘   │
│                                                      │           │
│  ┌───────────────────────────────────────────────────▼────────┐  │
│  │  Return: { success: true, data: [...rows] }               │  │
│  └───────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### C. File Ownership Map

```
┌─────────────────────────────────────────────────────────────────┐
│                      WHO OWNS WHAT                               │
│                                                                  │
│  ┌──────────── SHELL 1 (Landing) ────────────┐                  │
│  │  index.html                                │                  │
│  │  entry-index.tsx                           │                  │
│  │  apps/IndexApp.tsx                         │                  │
│  │  pages/LandingPage.tsx                     │                  │
│  │  components/Navbar.tsx                     │                  │
│  │  components/Footer.tsx                     │                  │
│  │  components/HeroSection/*                  │                  │
│  │  components/FeatureCards.tsx               │                  │
│  │  components/Testimonials.tsx               │                  │
│  └────────────────────────────────────────────┘                  │
│                                                                  │
│  ┌──────────── SHELL 2 (Auth) ───────────────┐                  │
│  │  auth.html                                 │                  │
│  │  entry-auth.tsx                            │                  │
│  │  apps/AuthApp.tsx                          │                  │
│  │  pages/AuthPageRoute.tsx                   │                  │
│  │  components/AuthPage/*                     │                  │
│  └────────────────────────────────────────────┘                  │
│                                                                  │
│  ┌──────────── SHELL 3 (App) ────────────────┐                  │
│  │  app.html                                  │                  │
│  │  entry-app.tsx                             │                  │
│  │  apps/MainApp.tsx                          │                  │
│  │  components/app/* (AppLayout, Sidebar,     │                  │
│  │                    TopBar, MobileBottomBar) │                  │
│  │  pages/dashboard/*                         │                  │
│  │  pages/notes/*                             │                  │
│  │  pages/ai-tutor/*                          │                  │
│  │  pages/communities/*                       │                  │
│  │  pages/messages/*                          │                  │
│  │  pages/planner/*                           │                  │
│  │  pages/research/*                          │                  │
│  │  pages/leaderboard/*                       │                  │
│  │  pages/profile/*                           │                  │
│  │  pages/settings/*                          │                  │
│  │  pages/admin/*                             │                  │
│  │  pages/FeedPage.tsx                        │                  │
│  │  pages/SettingsPage.tsx                    │                  │
│  │  contexts/TopBarContext.tsx                │                  │
│  └────────────────────────────────────────────┘                  │
│                                                                  │
│  ┌──────────── SHARED (All Shells) ──────────┐                  │
│  │  index.css                                 │                  │
│  │  contexts/ThemeContext.tsx                  │                  │
│  │  utils/tursoClient.ts                      │                  │
│  │  utils/aiClient.ts                         │                  │
│  │  utils/cn.ts                               │                  │
│  │  utils/imgbbUpload.ts                      │                  │
│  │  utils/communityRoles.ts                   │                  │
│  │  components/ActionModal.tsx                │                  │
│  │  components/ConfirmModal.tsx               │                  │
│  │  components/CustomSelect.tsx               │                  │
│  └────────────────────────────────────────────┘                  │
│                                                                  │
│  ┌──────────── BACKEND (All Routes) ─────────┐                  │
│  │  functions/[[route]].ts                    │                  │
│  │  _api-core/index.ts                        │                  │
│  │  _api-core/utils.ts                        │                  │
│  │  _api-core/pagesRouter.ts                  │                  │
│  │  _api-core/routes/*                        │                  │
│  │  _api-core/api/* (mirrors pages/*)         │                  │
│  │  _api-core/pages/*                         │                  │
│  └────────────────────────────────────────────┘                  │
└─────────────────────────────────────────────────────────────────┘
```

---

> **This document is the single source of truth for UniMind's architecture.** Every file path, every pattern, every convention described here is derived from the actual codebase as of June 2026. When in doubt, this document wins.
>
> The multilithic pattern is not a framework. It's a set of conventions, a Vite config, a catch-all worker, and a team agreement. Its power comes from its simplicity.
