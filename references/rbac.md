# RBAC (Role-Based Access Control)

This file covers advanced RBAC patterns that go beyond the basics in `access.md`. Read `access.md` first if you're unfamiliar with `src/access.ts`, `useAccess`, and `<Access>`.

## The enterprise RBAC stack in Umi Max

```
Backend API (source of truth)
    ↓  getInitialState()
@@initialState  (currentUser + permissions/roles)
    ↓  src/access.ts
Access object  (derived boolean flags + per-record functions)
    ↓  route config / <Access> / useAccess()
UI enforcement  (menu visibility, page guards, button gating)
```

**The UI enforces access for user experience only.** The backend must independently validate every sensitive request. Never skip backend checks because the UI hides a button.

## Fetching roles and permissions at startup

```ts
// src/app.ts
import { fetchCurrentUser } from '@/services/auth';

export async function getInitialState() {
  try {
    const currentUser = await fetchCurrentUser(); // { id, name, role, permissions: string[] }
    return { currentUser };
  } catch {
    // Unauthenticated — return empty, let the login redirect handle it
    return {};
  }
}
```

If the backend returns a flat array of permission strings (e.g. `["user:read", "user:write", "report:read"]`), convert them into a `Set` in `access.ts` for O(1) checks:

```ts
// src/access.ts
export default function access(initialState: { currentUser?: any }) {
  const { currentUser } = initialState ?? {};
  const perms = new Set<string>(currentUser?.permissions ?? []);
  const role  = currentUser?.role;

  return {
    // Role-based (coarse-grained)
    isAdmin:    role === 'admin',
    isManager:  ['admin', 'manager'].includes(role),

    // Permission-based (fine-grained)
    canReadUsers:   perms.has('user:read'),
    canWriteUsers:  perms.has('user:write'),
    canDeleteUsers: perms.has('user:delete'),
    canReadReports: perms.has('report:read'),

    // Per-record (attribute-level)
    canEditRecord: (record: { ownerId: string }) =>
      role === 'admin' || record.ownerId === currentUser?.id,
  };
}
```

## Dynamic server-driven menus

Hard-coding menus in `config/config.ts` is insufficient for enterprise apps where menus differ per role or tenant. Use `menu.request` in `src/app.tsx` to fetch the authorized menu from the server:

```tsx
// src/app.tsx
import type { RunTimeLayoutConfig } from '@umijs/max';
import { fetchMenuByRole } from '@/services/menu';

export const layout: RunTimeLayoutConfig = ({ initialState }) => ({
  title: 'Enterprise App',
  menu: {
    locale: false,
    // Called after initialState resolves; re-called on initialState change
    request: async (_params, defaultMenuData) => {
      if (!initialState?.currentUser) return defaultMenuData;
      // Backend returns MenuDataItem[] filtered for this user's role
      return fetchMenuByRole(initialState.currentUser.role);
    },
  },
});
```

**MenuDataItem shape** (what the backend should return):
```ts
interface MenuDataItem {
  path: string;
  name: string;           // i18n key or display name
  icon?: string;
  children?: MenuDataItem[];
  hideInMenu?: boolean;
  access?: string;        // still enforced client-side if present
  component?: string;
}
```

When using `menu.request`, route-level `access:` checks in `config.ts` still apply client-side. The server menu controls *which items are shown*; the `access` plugin controls *whether the page loads* if navigated to directly.

## Multi-tenant RBAC

In multi-tenant systems, a user's role may vary per tenant. Store the current tenant + role context in `@@initialState`:

```ts
// src/app.ts
export async function getInitialState() {
  const { user, tenantId, tenantRole } = await fetchCurrentContext();
  return { currentUser: user, tenantId, tenantRole };
}
```

```ts
// src/access.ts
export default function access({ currentUser, tenantRole }: any) {
  const tenantPerms = new Set<string>(tenantRole?.permissions ?? []);
  return {
    isTenantAdmin: tenantRole?.role === 'tenant_admin',
    canManageTenant: tenantPerms.has('tenant:manage'),
    // Global super-admin overrides tenant restrictions
    isSuperAdmin: currentUser?.isSuperAdmin === true,
  };
}
```

When switching tenants (without full page reload), call `setInitialState` rather than `refresh()` to avoid re-triggering `getInitialState`:

```tsx
const { setInitialState } = useModel('@@initialState');

async function switchTenant(tenantId: string) {
  const context = await fetchTenantContext(tenantId);
  setInitialState((prev) => ({ ...prev, tenantId: context.tenantId, tenantRole: context.role }));
}
```

## Button/field-level gating patterns

### Pattern 1 — `<Access>` with `fallback`

```tsx
import { useAccess, Access } from '@umijs/max';

function UserActions({ record }) {
  const access = useAccess();
  return (
    <>
      <Access accessible={access.canWriteUsers} fallback={<span>—</span>}>
        <Button onClick={() => handleEdit(record)}>Edit</Button>
      </Access>
      <Access accessible={access.canEditRecord(record)}>
        {/* No fallback = renders nothing when inaccessible */}
        <Button danger onClick={() => handleDelete(record)}>Delete</Button>
      </Access>
    </>
  );
}
```

### Pattern 2 — imperative `if` for non-render logic

```ts
const access = useAccess();

async function handleExport() {
  if (!access.canReadReports) {
    message.error('You do not have permission to export reports.');
    return;
  }
  await exportReport();
}
```

### Pattern 3 — hide entire ProTable columns

```tsx
const access = useAccess();

const columns = useMemo(() => {
  const base: ProColumns<User>[] = [
    { title: 'Name', dataIndex: 'name' },
    { title: 'Email', dataIndex: 'email' },
  ];
  if (access.isSuperAdmin) {
    base.push({ title: 'Internal ID', dataIndex: 'internalId', hideInSearch: true });
  }
  return base;
}, [access]);
```

## Blocking unauthenticated access globally

Use `onPageChange` in `layout` config to redirect unauthenticated users to login without hand-rolling every page guard:

```tsx
// src/app.tsx
import { history } from '@umijs/max';
import type { RunTimeLayoutConfig } from '@umijs/max';

const PUBLIC_PATHS = ['/login', '/register', '/forgot-password'];

export const layout: RunTimeLayoutConfig = ({ initialState }) => ({
  onPageChange: () => {
    if (!initialState?.currentUser && !PUBLIC_PATHS.includes(history.location.pathname)) {
      history.push('/login');
    }
  },
});
```

## Common mistakes to avoid

- Trusting the client-side `access` object as the only permission check — backends must re-validate every sensitive operation.
- Fetching permissions inside `src/access.ts` — this file is synchronous derivation only. All async fetching belongs in `getInitialState()` (in `src/app.ts`).
- Using `refresh()` after a tenant switch when you already have the new context — prefer `setInitialState` to avoid a full re-fetch.
- Defining a unique `access.ts` key per UI element instead of grouping by intent (e.g. separate `canReadUsersPage`, `canReadUsersList`, `canReadUserRow` when `canReadUsers` covers all three) — leads to access rule explosion that's hard to audit.
- Relying on `hideInMenu` as a security boundary — it only hides the nav item, not the page itself. `access:` on the route is the actual gate.
- Forgetting to handle the case where `initialState` is `undefined` (e.g. during first load before `getInitialState` resolves) — always use optional chaining (`initialState?.currentUser`).
