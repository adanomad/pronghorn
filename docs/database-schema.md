# Database Schema & Patterns

Pronghorn uses PostgreSQL via Supabase with Row Level Security (RLS) and SECURITY DEFINER RPC functions.

## Key Tables

### Core Project Tables

| Table | Purpose |
|-------|---------|
| `projects` | Root project entity (name, description, created_by, is_public, etc.) |
| `project_tokens` | Share tokens with role-based access (owner/editor/viewer) |
| `user_roles` | Platform-level admin roles (superadmin/admin/user) |

### Requirements

| Table | Purpose |
|-------|---------|
| `requirements` | Hierarchical requirements tree (Epic → Feature → Story → Criteria) |

Type enum: `requirement_type` — `epic`, `feature`, `user_story`, `acceptance_criteria`

### Canvas

| Table | Purpose |
|-------|---------|
| `canvas_nodes` | React Flow nodes (position, data, type, canvas_id) |
| `canvas_edges` | React Flow edges (source_id, target_id, label, edge_type, style) |
| `canvas_layers` | Layer management for multi-layer canvases |
| `canvas_node_types` | Data-driven node type definitions (system_name, display_label, category, icon, color_class) |

### Standards & Tech Stacks

| Table | Purpose |
|-------|---------|
| `standards` | Global standards library (hierarchical) |
| `project_standards` | Standards linked to specific projects |
| `tech_stacks` | Technology stack definitions |

### Build Books

| Table | Purpose |
|-------|---------|
| `build_books` | Curated organizational templates |

### Specifications

| Table | Purpose |
|-------|---------|
| `specifications` | AI-generated specification documents |

### Repository & Artifacts

| Table | Purpose |
|-------|---------|
| `repositories` | GitHub repository links |
| `artifacts` | Uploaded files and documents |

### Chat

| Table | Purpose |
|-------|---------|
| `chat_sessions` | Chat session metadata |

### Database Management

| Table | Purpose |
|-------|---------|
| `project_databases` | Render.com hosted PostgreSQL instances |
| `project_database_connections` | External database connections |
| `project_database_sql` | Saved SQL queries per database |
| `project_migrations` | DDL migration history tracking |

### Deployments

| Table | Purpose |
|-------|---------|
| `deployments` | Render.com deployment tracking |

### Audit

| Table | Purpose |
|-------|---------|
| `audit_sessions` | Audit session metadata |
| `audit_knowledge_graph_nodes` | Knowledge graph concept nodes |
| `audit_knowledge_graph_edges` | Knowledge graph relationships |

### Collaboration

| Table | Purpose |
|-------|---------|
| `collaboration_sessions` | Document collaboration sessions |

## Access Patterns

### Never Query Tables Directly

All data access goes through RPC functions:

```typescript
// WRONG — bypasses security
const { data } = await supabase.from('requirements').select('*').eq('project_id', id);

// CORRECT — validates token and role
const { data } = await supabase.rpc('get_requirements_with_token', {
  p_project_id: id,
  p_token: shareToken,
});
```

### RPC Naming Convention

| Pattern | Purpose | Min Role |
|---------|---------|----------|
| `get_*_with_token` | Read operations | viewer |
| `insert_*_with_token` | Create operations | editor |
| `update_*_with_token` | Update operations | editor |
| `upsert_*_with_token` | Create or update | editor |
| `delete_*_with_token` | Delete operations | editor/owner |

### Authorization Functions

```sql
-- Check access and return role
authorize_project_access(p_project_id UUID, p_token UUID) → project_token_role

-- Enforce minimum role
require_role(p_project_id UUID, p_token UUID, p_min_role project_token_role) → project_token_role

-- Set token in session context (for RLS)
set_share_token(token UUID) → void

-- Convert role to numeric level
role_to_level(role project_token_role) → integer
  -- owner=3, editor=2, viewer=1
```

### Standard RPC Structure

```sql
CREATE FUNCTION get_entity_with_token(
  p_project_id UUID,
  p_token UUID DEFAULT NULL
) RETURNS SETOF entity_table
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path TO 'public'
AS $$
BEGIN
  PERFORM require_role(p_project_id, p_token, 'viewer');
  RETURN QUERY
    SELECT * FROM entity_table
    WHERE project_id = p_project_id
    ORDER BY created_at;
END;
$$;
```

### Write RPC Structure

```sql
CREATE FUNCTION insert_entity_with_token(
  p_project_id UUID,
  p_token UUID,
  p_title TEXT,
  -- ... other fields
) RETURNS entity_table
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path TO 'public'
AS $$
DECLARE
  result entity_table;
BEGIN
  PERFORM require_role(p_project_id, p_token, 'editor');
  INSERT INTO entity_table (project_id, title)
  VALUES (p_project_id, p_title)
  RETURNING * INTO result;
  RETURN result;
END;
$$;
```

## Custom Types

| Type | Values |
|------|--------|
| `project_token_role` | `owner`, `editor`, `viewer` |
| `requirement_type` | `epic`, `feature`, `user_story`, `acceptance_criteria` |

## Node Types (Data-Driven)

Canvas node types are stored in the `canvas_node_types` table with fields:
- `system_name` — machine identifier (e.g., `WEB_COMPONENT`, `API_ROUTER`, `DATABASE`)
- `display_label` — human-readable name
- `description` — tooltip/help text
- `category` — grouping for palette display
- `icon` — Lucide icon name
- `color_class` — Tailwind color class
- `order_score` — flow hierarchy position (100-1100, converted to levels 1-11)
- `is_active` — whether the type is available in the palette
- `is_legacy` — whether the type is deprecated

New node types can be added via database without code changes.
