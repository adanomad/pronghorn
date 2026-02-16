# Custom Hooks Reference

All hooks are in `src/hooks/`. They manage realtime subscriptions, data fetching, token management, and shared state.

## Token & Access

### `useShareToken(projectId?: string)`

**File**: `src/hooks/useShareToken.ts`

Manages the share token lifecycle: extraction from URL, caching, Postgres session setup, and URL masking.

```typescript
const { token, isTokenSet, tokenMissing } = useShareToken(projectId);
```

| Return | Type | Description |
|--------|------|-------------|
| `token` | `string \| null` | Current share token (from URL or cache) |
| `isTokenSet` | `boolean` | Whether token has been set in Postgres session (safe to make RPC calls) |
| `tokenMissing` | `boolean` | URL has `/t/masked` but no cached token (show recovery message) |

**Always wait for `isTokenSet` before making RPC calls.**

### `useProjectUrl()`

**File**: `src/hooks/useProjectUrl.ts`

Utility for constructing project URLs that preserve the current share token.

## Realtime Subscriptions

All realtime hooks follow the pattern described in [realtime.md](./realtime.md).

### `useRealtimeCanvas(projectId, shareToken, isTokenSet, initialNodes, initialEdges, canvasId?)`

**File**: `src/hooks/useRealtimeCanvas.ts`

Most complex realtime hook. Manages React Flow nodes and edges with:
- Granular INSERT/UPDATE/DELETE handling
- Optimistic update deduplication
- Drag conflict avoidance (skips remote updates for actively-dragged nodes)
- Dynamic zone z-index calculation based on nesting depth
- Throttled save (200ms during drag)
- Broadcast refresh signals

```typescript
const { nodes, edges, setNodes, setEdges, onNodesChange, onEdgesChange, saveNode, saveEdge, loadCanvasData } =
  useRealtimeCanvas(projectId, shareToken, isTokenSet, [], [], canvasId);
```

### `useRealtimeRequirements(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeRequirements.ts`

Subscribes to the requirements table for live requirement tree updates.

### `useRealtimeArtifacts(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeArtifacts.ts`

Subscribes to artifact changes (file uploads, deletions, renames).

### `useRealtimeLayers(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeLayers.ts`

Canvas layer management with realtime sync.

### `useRealtimeCollaboration(sessionId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeCollaboration.ts`

Collaborative document editing realtime sync.

### `useRealtimeBuildBooks()`

**File**: `src/hooks/useRealtimeBuildBooks.ts`

Build Book catalog changes.

### `useRealtimeProject(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeProject.ts`

Project metadata changes (name, description, settings).

### `useRealtimeRepos(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeRepos.ts`

Repository status and sync state changes.

### `useRealtimeDatabases(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeDatabases.ts`

Render.com database status changes.

### `useRealtimeExternalDatabases(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeExternalDatabases.ts`

External database connection changes.

### `useRealtimeSpecifications(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeSpecifications.ts`

Specification generation progress and results.

### `useRealtimeProjectStandards(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeProjectStandards.ts`

Project-level standards linking changes.

### `useRealtimeDeployments(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeDeployments.ts`

Deployment status changes.

### `useRealtimeAudit(sessionId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeAudit.ts`

Audit session and results changes.

### `useRealtimeChatSessions(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useRealtimeChatSessions.ts`

Chat session list changes.

## Data Fetching

### `useInfiniteAgentMessages(agentId, projectId, shareToken)`

**File**: `src/hooks/useInfiniteAgentMessages.ts`

Paginated fetching of coding agent messages with infinite scroll support.

### `useInfiniteAgentOperations(agentId, projectId, shareToken)`

**File**: `src/hooks/useInfiniteAgentOperations.ts`

Paginated fetching of coding agent file operations.

### `useProjectAgent(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useProjectAgent.ts`

Manages the active coding agent session for a project.

### `useProjectCanvases(projectId, shareToken, isTokenSet)`

**File**: `src/hooks/useProjectCanvases.ts`

Fetches and manages multiple canvases per project.

### `useNodeTypes()`

**File**: `src/hooks/useNodeTypes.ts`

Fetches data-driven canvas node types from the database.

### `useRequirementFiles(requirementId, projectId, shareToken)`

**File**: `src/hooks/useRequirementFiles.ts`

Fetches files attached to a specific requirement.

## State Management

### `useAuditPipeline()`

**File**: `src/hooks/useAuditPipeline.ts`

Orchestrates the full audit pipeline locally (no DB writes until save). Manages pipeline phases:
1. `creating_nodes` → `extracting_d1` → `extracting_d2` → `merging_concepts` → `enhanced_sort` → `building_tesseract` → `generating_venn` → `completed`

Returns pipeline progress, step statuses, local graph data, and control functions.

### `useFileBuffer()`

**File**: `src/hooks/useFileBuffer.ts`

Manages an in-memory buffer of file content for the coding agent's file operations.

### `useAnonymousProjects()`

**File**: `src/hooks/useAnonymousProjects.ts`

Manages projects created by anonymous (non-authenticated) users with session persistence.

## UI Utilities

### `use-toast`

**File**: `src/hooks/use-toast.ts`

Toast notification state management (used with shadcn toast, though Sonner is the primary toast).
