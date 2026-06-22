# Access (Permissions)

Umi Max's access plugin gives role/permission-based access control without hand-rolled `<PrivateRoute>` wrappers. It depends on the `initialState` plugin (the `@@initialState` Model — see `data-flow.md`), so both must be enabled together.

> **Advanced RBAC patterns** — dynamic server-driven menus, multi-tenant roles, permission arrays as Sets, and global unauthenticated redirect — are in `rbac.md`. This file covers the core API; read `rbac.md` for enterprise-scale patterns.

## Enabling

```ts
// config/config.ts
export default {
  access: {},
  initialState: {}, // access depends on this — enable both
};
```

## Defining permissions: `src/access.ts`

Single file, default-exported function, receives the current `initialState` and returns an object where each key is a named permission:

```ts
// src/access.ts
export default function access(initialState: any) {
  const { userId, role } = initialState ?? {};
  return {
    canReadFoo: true,
    canUpdateFoo: role === 'admin',
    canDeleteFoo: (foo: any) => foo.ownerId === userId, // permissions can be functions too
  };
}
```

This runs once when the app initializes (after `getInitialState()` resolves). Permission values can be plain booleans for static role checks, or functions for per-record checks (e.g. "can this user delete *this* item").

**Don't put data-fetching here.** `src/access.ts` should be pure derivation from `initialState` — if you need fresh data to compute a permission, fetch it in `getInitialState()` (in `src/app.ts`) instead, and derive the permission from the result.

## Route-level access control

Add an `access` key to a route — this only works combined with the **layout** plugin (see `layout-routing.md`):

```ts
// config/config.ts (or config/routes.ts)
export const routes = [
  { path: '/pageA', component: 'PageA', access: 'canReadPageA' },
];
```

If the user lacks that permission, the layout plugin's built-in 403 page renders automatically — no manual redirect logic needed. To customize that page:

```tsx
// src/app.tsx
import type { RunTimeLayoutConfig } from '@umijs/max';

export const layout: RunTimeLayoutConfig = () => ({
  unAccessible: <div>You don't have access to this page.</div>,
  noFound: <div>Page not found.</div>,
});
```

## Using permissions in components: `useAccess` + `<Access>`

```tsx
import { useAccess, Access } from '@umijs/max';

function PageA({ foo }: { foo: any }) {
  const access = useAccess(); // shape matches src/access.ts's return value

  if (access.canReadFoo) {
    // imperative check, e.g. to gate a side effect
  }

  return (
    <div>
      <Access accessible={access.canReadFoo} fallback={<div>Can't read foo.</div>}>
        Foo content.
      </Access>
      <Access accessible={access.canDeleteFoo(foo)} fallback={<div>Can't delete foo.</div>}>
        Delete foo.
      </Access>
    </div>
  );
}
```

`<Access>` props:

| Prop | Type | Behavior |
|---|---|---|
| `accessible` | `boolean` | Usually `access.someKey` from `useAccess()`, possibly invoked as a function for per-record checks |
| `fallback` | `React.ReactNode` | Rendered when `accessible` is false. Defaults to nothing — **don't assume a default error message renders**, set this explicitly if the user needs to know why content is missing |
| `children` | `React.ReactNode` | Rendered when `accessible` is true |

## Common mistakes to avoid

- Checking permissions with plain `if`/`else` JSX branching everywhere instead of `<Access>` — both work, but `<Access>` is the convention and reads more consistently across a large codebase. Prefer it for declarative "show/hide this chunk of UI" cases; reserve the imperative `if (access.x)` form for branching non-render logic (e.g. skipping an API call).
- Defining permissions as components instead of in `src/access.ts` — permission *logic* belongs in one place so it's auditable.
- Forgetting that route-level `access:` strings must exactly match a key returned from `src/access.ts` — a typo silently fails to a 403 with no compile-time warning, since the route config and the access file aren't type-linked.
- Putting authentication (is this user logged in at all) and authorization (what can this user do) in the same `access.ts` key — usually login state belongs in `@@initialState`/route guards, and `access.ts` should assume a resolved `initialState` and focus on role/permission logic.
