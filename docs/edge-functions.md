# Edge Functions Reference

Pronghorn uses ~58 Deno edge functions hosted on Supabase for server-side operations. All functions are in `supabase/functions/`.

## Common Pattern

Every edge function follows this structure:

```typescript
import "https://deno.land/x/xhr@0.1.0/mod.ts";
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2.81.1';

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
};

serve(async (req) => {
  // CORS preflight
  if (req.method === 'OPTIONS') {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { projectId, shareToken, ...params } = await req.json();

    // Create Supabase client with caller's auth
    const authHeader = req.headers.get('Authorization');
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL')!,
      Deno.env.get('SUPABASE_ANON_KEY')!,
      { global: { headers: authHeader ? { Authorization: authHeader } : {} } }
    );

    // Validate access
    const { data: role, error: authError } = await supabase.rpc(
      'authorize_project_access',
      { p_project_id: projectId, p_token: shareToken || null }
    );
    if (authError || !role) {
      return new Response(JSON.stringify({ error: 'Access denied' }), {
        status: 403,
        headers: { ...corsHeaders, 'Content-Type': 'application/json' }
      });
    }

    // ... perform operation ...

    return new Response(JSON.stringify({ success: true }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' }
    });
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 500,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' }
    });
  }
});
```

### Key Implementation Notes

- All functions have `verify_jwt = false` in `supabase/config.toml` (authorization is done via RPC instead)
- The Supabase client is created per-request using the caller's `Authorization` header
- Access is validated by calling `authorize_project_access` RPC, which checks both authenticated ownership and token-based access
- All responses include CORS headers

## Streaming Functions (SSE)

Chat and agent functions use Server-Sent Events for streaming:

```typescript
// Return a ReadableStream for SSE
return new Response(
  new ReadableStream({
    async start(controller) {
      const encoder = new TextEncoder();
      // Stream chunks
      controller.enqueue(encoder.encode(`data: ${JSON.stringify(chunk)}\n\n`));
      // Signal completion
      controller.enqueue(encoder.encode(`data: [DONE]\n\n`));
      controller.close();
    },
  }),
  {
    headers: {
      ...corsHeaders,
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  }
);
```

## Function Categories

### Project Management

| Function | Purpose | Role Required |
|----------|---------|---------------|
| `create-project` | Create project with initial token generation | None (creates new) |
| `delete-project` | Cascade delete project and all related data | owner |
| `clone-project` | Deep clone project with all children | viewer (source) |
| `project-activity` | Activity analytics by time period | viewer |
| `log-activity` | Log activity events | editor |

### AI Agent Orchestration

| Function | Purpose | Streaming |
|----------|---------|-----------|
| `orchestrate-agents` | Multi-agent canvas design with blackboard | Yes (SSE) |
| `ai-architect` | Generate architecture for canvas | Yes (SSE) |
| `ai-architect-critic` | Review and critique architecture | Yes (SSE) |
| `coding-agent-orchestrator` | Autonomous coding with file operations | Yes (SSE) |
| `presentation-agent` | Blackboard-based slide generation | Yes (SSE) |
| `collaboration-agent-orchestrator` | Collaborative document editing | Yes (SSE) |
| `database-agent-orchestrator` | AI-powered database operations | Yes (SSE) |

### Audit Pipeline

| Function | Purpose |
|----------|---------|
| `audit-orchestrator` | Coordinate multi-agent audit pipeline |
| `audit-extract-concepts` | Extract concepts from dataset elements |
| `audit-merge-concepts` | Merge concepts across two datasets |
| `audit-merge-concepts-v2` | Enhanced merging with knowledge graph linking |
| `audit-generate-venn` | Synthesize Venn diagram from knowledge graph |
| `audit-build-tesseract` | Build evidence grid (X: elements, Y: iterations, Z: polarity) |
| `audit-enhanced-sort` | Smart sorting for audit data |

### Chat Streaming

| Function | LLM Provider | Models |
|----------|-------------|--------|
| `chat-stream-gemini` | Google | gemini-2.5-flash, gemini-2.5-pro |
| `chat-stream-anthropic` | Anthropic | claude-opus-4-5 |
| `chat-stream-xai` | xAI | grok-4-1-fast-reasoning, grok-4-1-fast-non-reasoning |
| `summarize-chat` | Gemini | Chat session summarization |
| `summarize-artifact` | Gemini | Artifact content summarization |

### Requirements & Standards

| Function | Purpose |
|----------|---------|
| `decompose-requirements` | AI decomposition into Epics → Features → Stories → Criteria |
| `expand-requirement` | Expand single requirement into sub-items |
| `expand-standards` | Generate standards from descriptions |
| `ai-create-standards` | Bulk AI standards generation |
| `generate-specification` | Full specification document generation |

### Image & Media

| Function | Purpose |
|----------|---------|
| `generate-image` | AI image generation (Gemini) |
| `enhance-image` | Image editing/creation with Gemini image models |
| `upload-artifact-image` | Upload images to Supabase storage |
| `visual-recognition` | OCR and document text extraction |
| `ingest-artifacts` | Bulk artifact ingestion from files |

### Repository & Git

| Function | Purpose |
|----------|---------|
| `sync-repo-push` | Push commits to GitHub |
| `sync-repo-pull` | Pull changes from GitHub |
| `create-empty-repo` | Create empty GitHub repository |
| `create-repo-from-template` | Clone from GitHub template |
| `clone-public-repo` | Clone any public repository |
| `link-existing-repo` | Link existing GitHub repo |
| `staging-operations` | Stage/unstage/commit workflow |
| `sync-large-file` | Handle large file transfers |

### Database Management

| Function | Purpose |
|----------|---------|
| `manage-database` | Schema browsing, SQL execution, data export |
| `render-database` | Render.com PostgreSQL provisioning |
| `database-agent-import` | AI-powered schema inference for data imports |
| `database-agent-orchestrator` | AI-powered database operations |
| `database-connection-secrets` | Secure connection string encryption |

### Deployment

| Function | Purpose |
|----------|---------|
| `render-service` | Render.com web service management |
| `deployment-secrets` | Environment variable storage for deployments |
| `generate-local-package` | Generate downloadable development package |
| `report-local-issue` | Capture and report local testing logs |

### Presentation

| Function | Purpose |
|----------|---------|
| `presentation-agent` | Generate slides using blackboard memory pattern |
| `recast-slide-layout` | Restructure slide layout with AI |

### Admin & Auth

| Function | Purpose |
|----------|---------|
| `admin-management` | Admin role management |
| `send-auth-email` | Custom branded auth emails via Resend |
| `update-signup-validated` | Update signup validation status |
| `validate-signup-code` | Validate signup access codes |
| `superadmin-github-management` | GitHub organization management |
| `superadmin-render-management` | Render.com organization management |

### Public Access

| Function | Purpose |
|----------|---------|
| `serve-artifact` | Serve artifacts publicly (no auth required) |

## Secrets Required

| Secret | Purpose |
|--------|---------|
| `GEMINI_API_KEY` | Google Gemini API |
| `ANTHROPIC_API_KEY` | Anthropic Claude API |
| `GROK_API_KEY` | xAI Grok API |
| `GITHUB_PAT` | GitHub repository operations |
| `RENDER_API_KEY` | Render.com deployments & databases |
| `RENDER_OWNER_ID` | Render.com account ID |
| `RESEND_API_KEY` | Branded email delivery |
