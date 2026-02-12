# Authentication & Authorization

## Authentication Methods

| Method | Description |
|--------|-------------|
| Email/Password | Traditional signup via `send-auth-email` edge function |
| Google SSO | OAuth 2.0 redirect to Google, then back to `/dashboard` |
| Microsoft Azure SSO | OAuth 2.0 with Azure AD, scopes: `openid profile email` |
| Anonymous (Token) | No login — access via share token in URL |

### Auth Flow

1. `AuthProvider` (`src/contexts/AuthContext.tsx`) wraps the entire app
2. On mount, it subscribes to `supabase.auth.onAuthStateChange` and checks `getSession()`
3. Auth state (`user`, `session`, `loading`) is available via `useAuth()` hook
4. Signup goes through the `send-auth-email` edge function (not direct Supabase signup) for branded emails
5. Sign-out includes fallback to `scope: 'local'` if server signout fails

### Signup Validation

After signup, users may need to validate a signup code. The `RequireSignupValidation` component checks `user.user_metadata.signup_validated` and blocks access until validated via `validate-signup-code` edge function.

## Multi-Token RBAC System

### Role Hierarchy

```
owner (level 3) > editor (level 2) > viewer (level 1)
```

| Role | Permissions |
|------|-------------|
| **owner** | Full access: manage tokens, delete project, all CRUD |
| **editor** | Create, read, update (no token management or deletion) |
| **viewer** | Read-only access |

### Token Storage

```sql
project_tokens (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  token UUID NOT NULL UNIQUE,
  role project_token_role NOT NULL DEFAULT 'viewer',
  label TEXT,
  created_at TIMESTAMPTZ,
  created_by UUID REFERENCES auth.users(id),
  expires_at TIMESTAMPTZ,
  last_used_at TIMESTAMPTZ
)
```

### URL Pattern

```
/project/{projectId}/{page}/t/{token}
```

When a user visits a URL with a token:
1. `useShareToken` hook extracts the token from URL params
2. Token is cached in memory (`Map`) and sessionStorage
3. `set_share_token` RPC is called to set the token in the Postgres session context
4. URL is rewritten to `/t/masked` to hide the real token
5. Subsequent navigations retrieve the token from cache

### Authorization Functions (PostgreSQL)

**`authorize_project_access(p_project_id, p_token)`**
- First checks if the authenticated user owns the project → returns `'owner'`
- Then checks if the token exists in `project_tokens`, is not expired → returns the token's role
- Otherwise raises "Access denied"

**`require_role(p_project_id, p_token, p_min_role)`**
- Calls `authorize_project_access` to get the current role
- Compares `role_to_level(current)` against `role_to_level(min_required)`
- Raises "Insufficient permissions" if below threshold

### RPC Function Pattern

Every data operation uses this pattern:

```typescript
// Client side
const { data, error } = await supabase.rpc('get_requirements_with_token', {
  p_project_id: projectId,
  p_token: shareToken || null  // null for authenticated owners
});
```

```sql
-- Server side
CREATE FUNCTION get_requirements_with_token(
  p_project_id UUID,
  p_token UUID DEFAULT NULL
) RETURNS SETOF requirements
LANGUAGE plpgsql SECURITY DEFINER
SET search_path TO 'public'
AS $$
BEGIN
  PERFORM require_role(p_project_id, p_token, 'viewer');
  RETURN QUERY SELECT * FROM requirements WHERE project_id = p_project_id;
END;
$$;
```

### Token Caching (src/lib/tokenCache.ts)

Two-layer cache for synchronous access:
1. **Memory** (`Map<string, string>`) — fastest, lost on page reload
2. **sessionStorage** — survives refresh within same tab, keyed as `pronghorn_token_{projectId}`

```typescript
import { getProjectToken, setProjectToken, clearProjectToken } from "@/lib/tokenCache";
```

## Admin Roles

Separate from project token roles. Stored in `user_roles` table:

| Role | Access |
|------|--------|
| superadmin | Full platform management (GitHub org, Render org) |
| admin | Build Book publishing, standards management |
| user | Default role |

Exposed via `AdminContext` (`src/contexts/AdminContext.tsx`) and `useAdmin()` hook:

```typescript
const { isAdmin, isSuperAdmin, role, loading } = useAdmin();
```
