# Architecture Overview

Pronghorn is a **frontend-only React SPA** backed entirely by **Supabase** (PostgreSQL, Edge Functions, Realtime WebSockets, and Storage). There is no custom backend server.

## System Architecture

```
┌──────────────────────────────────────────────────────┐
│                    Browser (SPA)                      │
│  React 18 + TypeScript + Vite + Tailwind + shadcn/ui │
├──────────────────────────────────────────────────────┤
│                                                       │
│  ┌─────────────┐  ┌────────────┐  ┌───────────────┐ │
│  │  React Query │  │  Realtime  │  │  Edge Func    │ │
│  │  (cache)     │  │  WebSocket │  │  Invocations  │ │
│  └──────┬──────┘  └─────┬──────┘  └───────┬───────┘ │
│         │               │                  │          │
└─────────┼───────────────┼──────────────────┼──────────┘
          │               │                  │
          ▼               ▼                  ▼
┌──────────────────────────────────────────────────────┐
│                    Supabase                           │
│                                                       │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐ │
│  │ PostgreSQL  │  │  Realtime  │  │ Edge Functions │ │
│  │   + RLS     │  │  (WS)     │  │   (Deno)       │ │
│  │   + RPCs    │  │           │  │   ~58 funcs    │ │
│  └────────────┘  └────────────┘  └───────┬────────┘ │
│                                           │          │
│  ┌────────────┐                  ┌────────┴───────┐ │
│  │  Storage    │                  │ External APIs  │ │
│  │  (files)    │                  │ Gemini/Claude/ │ │
│  └────────────┘                  │ Grok/GitHub/   │ │
│                                  │ Render/Resend  │ │
│                                  └────────────────┘ │
└──────────────────────────────────────────────────────┘
```

## Provider Hierarchy

The app wraps the component tree with providers in this exact order (see `src/main.tsx`):

```
StrictMode
  └─ ThemeProvider          (dark/light mode via next-themes)
      └─ QueryClientProvider (TanStack React Query)
          └─ AuthProvider    (Supabase auth state)
              └─ AdminProvider (admin role checking)
                  └─ BrowserRouter
                      └─ App (routes + Suspense)
```

## Data Flow

All data flows through three channels:

### 1. RPC Functions (Primary Data Access)
Client calls Supabase RPC functions (e.g., `get_canvas_nodes_with_token`) which are `SECURITY DEFINER` PostgreSQL functions. These validate the share token, check role permissions, and return data. The client **never queries tables directly**.

### 2. Edge Functions (AI & External Services)
For operations that need external API calls (LLM providers, GitHub, Render.com), the client invokes Deno edge functions via `supabase.functions.invoke()`. These functions validate access using the same `authorize_project_access` RPC, then call external APIs.

### 3. Realtime Subscriptions (Live Updates)
Supabase Realtime channels push database changes to connected clients via WebSockets. Two mechanisms:
- `postgres_changes` — RLS-protected, server-filtered events
- `broadcast` — lightweight refresh signals (empty payloads)

## State Management

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Server State | TanStack React Query | Caching, deduplication, background refresh |
| Auth State | AuthContext | User session, sign-in/sign-out methods |
| Admin State | AdminContext | Admin role (superadmin/admin/user) |
| Token State | tokenCache.ts + useShareToken | In-memory + sessionStorage token caching |
| Realtime State | Custom useRealtime* hooks | Live collaboration via Supabase channels |
| UI State | Local component state | Form inputs, toggles, selections |

## Routing Architecture

Routes are defined in `src/App.tsx`. Every project page exists in two forms:

```
/project/:projectId/:page           # Authenticated users
/project/:projectId/:page/t/:token  # Token-based shared access
```

Pages are split into:
- **Eagerly loaded**: Landing, Auth, Terms, Privacy, License, NotFound
- **Lazy loaded**: All Dashboard/Gallery/Standards/BuildBooks/Settings and all project pages

All protected routes are wrapped with `RequireSignupValidation`.

## Code Splitting Strategy

Vite produces manually-split vendor chunks to optimize loading:

| Chunk | Contents |
|-------|----------|
| vendor-react | react, react-dom, react-router-dom, @tanstack/react-query |
| vendor-monaco | @monaco-editor/react |
| vendor-pdf | pdfjs-dist |
| vendor-reactflow | reactflow |
| vendor-charts | recharts |
| vendor-office | exceljs, mammoth, docx, jszip |
| vendor-radix | All @radix-ui/* components |

PWA service worker uses `CacheFirst` for vendor chunks (30-day TTL) and `StaleWhileRevalidate` for page chunks (7-day TTL).

## Security Architecture

See [authentication.md](./authentication.md) for the full auth and RBAC system.

Key security principles:
1. **No direct table access** — all data goes through `SECURITY DEFINER` RPCs
2. **Token validation at every layer** — RPCs, edge functions, and realtime all validate tokens
3. **URL masking** — share tokens are replaced with "masked" in the URL after caching
4. **Defense in depth** — broadcast channels carry no data; actual data requires RPC with valid token
5. **Edge function secrets** — API keys stored as Supabase secrets, never in client code
