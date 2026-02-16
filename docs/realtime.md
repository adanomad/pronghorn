# Real-Time Subscriptions

Pronghorn uses Supabase Realtime WebSockets for live collaboration across all project features.

## Two-Layer Security Model

### Layer 1: postgres_changes (RLS-Protected)

Database change events are secured by Row Level Security. The server only sends events the client is authorized to see.

```typescript
// Before subscribing, set the token in the Postgres session
await supabase.rpc('set_share_token', { token: shareToken });

// Subscribe to changes — server enforces RLS
supabase
  .channel(`canvas-nodes-${projectId}`)
  .on('postgres_changes', {
    event: '*',          // INSERT, UPDATE, DELETE
    schema: 'public',
    table: 'canvas_nodes',
    filter: `project_id=eq.${projectId}`
  }, handleChange)
  .subscribe();
```

A client with only the `projectId` but no valid `share_token` cannot receive these events.

### Layer 2: Broadcast (Public Refresh Signals)

Broadcast channels are intentionally public but carry **no sensitive data**:

```typescript
// Send refresh signal (empty payload)
channelRef.current?.send({
  type: 'broadcast',
  event: 'canvas_refresh',
  payload: {}  // No data exposed
});

// Receive signal and refetch via RPC (which validates token)
.on('broadcast', { event: 'canvas_refresh' }, () => {
  loadCanvasData();  // This calls RPC with token validation
})
```

## Hook Pattern

All realtime hooks follow this pattern (reference: `src/hooks/useRealtimeCanvas.ts`):

```typescript
import { useEffect, useRef, useCallback } from "react";
import { supabase } from "@/integrations/supabase/client";

export function useRealtimeEntity(projectId: string, shareToken: string | null, isTokenSet: boolean) {
  const channelRef = useRef<any>(null);

  const loadData = useCallback(async () => {
    const { data, error } = await supabase.rpc('get_entity_with_token', {
      p_project_id: projectId,
      p_token: shareToken,
    });
    // ... update state
  }, [projectId, shareToken]);

  useEffect(() => {
    if (!projectId || !isTokenSet) return;

    // Initial data load
    loadData();

    // Tab visibility refresh
    const handleVisibility = () => {
      if (!document.hidden) loadData();
    };
    document.addEventListener('visibilitychange', handleVisibility);

    // Realtime subscription
    const channel = supabase
      .channel(`entity-${projectId}`)
      .on('postgres_changes', {
        event: '*',
        schema: 'public',
        table: 'entity_table',
        filter: `project_id=eq.${projectId}`,
      }, (payload) => {
        // Handle INSERT, UPDATE, DELETE granularly
        if (payload.eventType === 'INSERT') { /* ... */ }
        if (payload.eventType === 'UPDATE') { /* ... */ }
        if (payload.eventType === 'DELETE') { /* ... */ }
      })
      .on('broadcast', { event: 'entity_refresh' }, () => {
        loadData();
      })
      .subscribe((status) => {
        if (status === 'CHANNEL_ERROR' || status === 'TIMED_OUT') {
          loadData(); // Fallback: refresh on connection failure
        }
      });

    channelRef.current = channel;

    return () => {
      document.removeEventListener('visibilitychange', handleVisibility);
      supabase.removeChannel(channel);
      channelRef.current = null;
    };
  }, [projectId, isTokenSet, shareToken, loadData]);

  // Broadcast refresh to other clients
  const broadcastRefresh = useCallback(() => {
    channelRef.current?.send({
      type: 'broadcast',
      event: 'entity_refresh',
      payload: {},
    });
  }, []);

  return { /* state, broadcastRefresh */ };
}
```

## Key Implementation Rules

1. **Use `useRef` for channel storage** — prevents stale closures in event handlers
2. **Store channel reference during subscription** — needed for `send()` broadcasts
3. **Use `channelRef.current.send()`** — not `supabase.channel().send()` (which creates a new channel)
4. **Wait for `isTokenSet`** — never subscribe or fetch before token is ready
5. **Clean up on unmount** — call `supabase.removeChannel()` and null the ref
6. **Handle connection failures** — refresh data on `CHANNEL_ERROR` or `TIMED_OUT`
7. **Tab visibility refresh** — reload data when user returns to the tab
8. **Optimistic dedup** — skip INSERT events if entity already exists locally (from optimistic updates)
9. **Drag conflict avoidance** — canvas uses `draggedNodeRef` to skip UPDATE events for nodes currently being dragged

## Available Realtime Hooks

| Hook | Table(s) | File |
|------|----------|------|
| `useRealtimeCanvas` | canvas_nodes, canvas_edges | src/hooks/useRealtimeCanvas.ts |
| `useRealtimeRequirements` | requirements | src/hooks/useRealtimeRequirements.ts |
| `useRealtimeArtifacts` | artifacts | src/hooks/useRealtimeArtifacts.ts |
| `useRealtimeLayers` | canvas_layers | src/hooks/useRealtimeLayers.ts |
| `useRealtimeCollaboration` | collaboration_* | src/hooks/useRealtimeCollaboration.ts |
| `useRealtimeBuildBooks` | build_books | src/hooks/useRealtimeBuildBooks.ts |
| `useRealtimeProject` | projects | src/hooks/useRealtimeProject.ts |
| `useRealtimeRepos` | repositories | src/hooks/useRealtimeRepos.ts |
| `useRealtimeDatabases` | project_databases | src/hooks/useRealtimeDatabases.ts |
| `useRealtimeExternalDatabases` | project_database_connections | src/hooks/useRealtimeExternalDatabases.ts |
| `useRealtimeSpecifications` | specifications | src/hooks/useRealtimeSpecifications.ts |
| `useRealtimeProjectStandards` | project_standards | src/hooks/useRealtimeProjectStandards.ts |
| `useRealtimeDeployments` | deployments | src/hooks/useRealtimeDeployments.ts |
| `useRealtimeAudit` | audit_* | src/hooks/useRealtimeAudit.ts |
| `useRealtimeChatSessions` | chat_sessions | src/hooks/useRealtimeChatSessions.ts |
