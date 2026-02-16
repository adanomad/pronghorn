# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Is Pronghorn

Pronghorn is an AI-powered software development platform (MIT license, Government of Alberta). It transforms unstructured requirements into production-ready code with traceability. Live at https://pronghorn.red.

## Development Commands

```bash
npm install          # Install dependencies
npm run dev          # Start Vite dev server on port 8080
npm run build        # Production build
npm run build:dev    # Development build
npm run lint         # ESLint
npm run preview      # Preview production build
```

No `.env` file is needed for the frontend — Supabase config is embedded in `src/integrations/supabase/client.ts`.

Edge functions are Deno TypeScript in `supabase/functions/` and deploy automatically on push. They require Supabase secrets (GEMINI_API_KEY, ANTHROPIC_API_KEY, GROK_API_KEY, GITHUB_PAT, RENDER_API_KEY, RESEND_API_KEY).

## Architecture Overview

**Frontend-only React SPA** backed by Supabase (PostgreSQL + Edge Functions + Realtime + Storage).

### Provider Hierarchy (src/main.tsx)

```
ThemeProvider → QueryClientProvider → AuthProvider → AdminProvider → BrowserRouter → App
```

### Key Architectural Patterns

1. **Token-Based RBAC**: All data access goes through `SECURITY DEFINER` RPC functions (e.g., `get_canvas_nodes_with_token`) that validate access via `authorize_project_access(p_project_id, p_token)`. Never query tables directly — always use `*_with_token` RPCs.

2. **Share Token Flow**: Tokens appear in URL as `/project/:projectId/:page/t/:token`, get cached in memory + sessionStorage (`src/lib/tokenCache.ts`), then masked to `/t/masked` for security. The `useShareToken` hook (`src/hooks/useShareToken.ts`) manages this lifecycle and calls `set_share_token` RPC to configure the Postgres session.

3. **Realtime Subscriptions**: Two-layer model:
   - `postgres_changes`: RLS-protected database events (secure, filtered server-side)
   - `broadcast`: Public refresh signals with empty payloads (data still requires valid token via RPC)
   - Pattern: `useRef` for channel storage, cleanup on unmount. See `src/hooks/useRealtimeCanvas.ts` as reference.

4. **Lazy Loading**: Heavy pages (Canvas, Build, Repository, etc.) use `React.lazy()` with `Suspense` + `PageLoader`. Lightweight pages (Landing, Auth, Terms) are eagerly loaded.

5. **Agent Configuration as JSON**: All AI agent behaviors are defined in `public/data/*.json` files — not hardcoded. Key files:
   - `agents.json` — 13 specification agents
   - `buildAgents.json` — 10 canvas design agents
   - `auditAgentInstructions.json` — audit orchestrator spec
   - `codingAgentInstructions.json` — coding agent tools & patterns
   - `presentAgentInstructions.json` — presentation blackboard spec
   - `connectionLogic.json` — canvas edge validation rules
   - `presentationLayouts.json` — 15 slide layouts + themes

6. **Edge Function Pattern**: All edge functions follow the same structure — CORS headers, parse JSON body with `projectId` + `shareToken`, create Supabase client with auth header, validate access via `authorize_project_access` RPC, then perform operation. Streaming functions use SSE.

### Role Hierarchy

`owner` > `editor` > `viewer`. Owners can manage tokens and delete projects. Editors can create/update. Viewers are read-only. Role checked via `require_role(p_project_id, p_token, p_min_role)` in RPC functions.

### Admin Roles

Separate from project roles: `superadmin` > `admin` > `user`. Stored in `user_roles` table, exposed via `AdminContext`.

## Tech Stack

- **React 18** + TypeScript 5.8 + Vite 5.4 (SWC)
- **Tailwind CSS 3.4** + shadcn/ui (Radix primitives) — use `cn()` from `src/lib/utils.ts`
- **React Router DOM 6** — routes in `src/App.tsx`
- **TanStack React Query 5** — server state caching
- **React Flow 11** — interactive canvas diagrams
- **Monaco Editor** — code/SQL editing
- **Supabase JS v2** — client singleton at `src/integrations/supabase/client.ts`
- **LLM Providers**: Google Gemini, Anthropic Claude, xAI Grok

## Project Structure

```
src/
  components/     # React components organized by feature domain
    ui/           # shadcn/ui base components (do not edit manually — use shadcn CLI)
    canvas/       # React Flow canvas editor
    build/        # Coding agent interface
    deploy/       # Database & deployment management
    present/      # AI presentation generator
    audit/        # Multi-agent audit system
    collaboration/# Collaborative document editing
    buildbook/    # Build Book management
    gallery/      # Project gallery
    artifacts/    # File/document management
    repository/   # File tree, code editor, Git integration
    requirements/ # Requirement tree management
    specifications/# Spec generation
    standards/    # Standards library UI
    dashboard/    # Project cards & creation
    layout/       # Navigation, sidebar, header
    project/      # Project settings, token management
  contexts/       # AuthContext (auth state), AdminContext (admin roles)
  hooks/          # Custom hooks — realtime subscriptions, token management, data fetching
  pages/          # Route pages (project/ subdirectory for project-scoped pages)
  integrations/   # Supabase client & auto-generated types
  lib/            # Utilities (tokenCache, connectionLogic, sqlParser, etc.)
  styles/         # Global CSS

supabase/
  functions/      # ~58 Deno edge functions
  config.toml     # Supabase project config (verify_jwt settings)

public/data/      # JSON configuration files for AI agents and UI behavior
```

## Conventions

- Path alias: `@/*` maps to `./src/*`
- TypeScript strict mode is OFF (`noImplicitAny: false`, `strictNullChecks: false`)
- ESLint: `@typescript-eslint/no-unused-vars` is disabled
- All edge functions set `verify_jwt = false` in `supabase/config.toml` (access validated via RPC instead)
- Dark mode: class-based (`tailwind.config.ts`)
- Colors use HSL CSS variables (e.g., `hsl(var(--primary))`)
- Vite splits vendor chunks: react, monaco, pdf, reactflow, charts, office, radix
- PWA support via `vite-plugin-pwa` with workbox caching strategies

## URL Routing Pattern

```
/project/:projectId/:page           # Authenticated users
/project/:projectId/:page/t/:token  # Token-based shared access
/viewer/:artifactId                  # Public artifact viewer (no auth)
```

All project routes are duplicated for both patterns in `src/App.tsx`.
