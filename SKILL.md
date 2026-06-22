---
name: umi-max
description: Conventions and patterns for building enterprise apps with Umi Max (@umijs/max), Ant Design Pro, RBAC, ProTable, GraphQL, and the built-in request layer. Use this whenever the user is working in an Umi Max project — mentions "umi", "@umijs/max", "umi max", "Ant Design Pro", ProTable, ProForm, ProLayout, or files like config/config.ts, src/app.tsx, src/access.ts, src/models, or src/services in a project using the `max` CLI. Covers convention-based routing, the Model data-flow system (useModel), the built-in request layer (axios + ahooks useRequest), the access/permissions plugin (useAccess, <Access>), RBAC with dynamic server-driven menus, ProTable for data-heavy list pages, GraphQL integration via Apollo Client or urql, and the ProLayout-based layout & menu system.
license: MIT
metadata:
  author: community
  version: "2.0"
---

# Umi Max — Enterprise Patterns

Umi Max (`@umijs/max`) is a curated bundle of plugins on top of UmiJS: convention-based routing, a hooks-based global data store ("Model"), a unified request layer, role-based access control, and a ProLayout-based shell — all wired together so an enterprise admin app needs almost no boilerplate. The defaults are opinionated. The biggest mistake an agent can make here is reaching for generic React patterns (Redux, raw `fetch`, manual route guards, custom layout shells) when Umi Max already has a convention-based answer.

**Before writing code in an Umi Max project, identify which system the task touches, and read the matching reference file:**

| Task involves... | Read |
|---|---|
| Global state, shared data between components, `useModel`, fetching/caching data for multiple pages | `references/data-flow.md` |
| Calling a REST backend, `useRequest`, error handling, interceptors, request config | `references/request.md` |
| Permissions, roles, "can this user see/do X", route guards, `<Access>` | `references/access.md` |
| Page shell, sidebar menu, route config, page title/icon, hiding nav items | `references/layout-routing.md` |
| Data tables, search forms, CRUD list pages, column actions, toolbar | `references/pro-table.md` |
| GraphQL queries, mutations, subscriptions, Apollo/urql setup | `references/graphql.md` |
| Dynamic server-driven menus, multi-tenant roles, fine-grained permissions | `references/rbac.md` |

If a task touches more than one (e.g. "add an admin page that only managers can see, with a GraphQL-backed ProTable"), read all the relevant files — they're short and meant to be combined.

## Mental model

Umi Max replaces several things developers normally reach for:

- **Redux / Zustand / Context** → use a **Model** (`src/models/*.ts`) + `useModel()`. A Model is just a custom hook whose return value becomes global state, keyed by a namespace derived from its file path.
- **axios/fetch wrapper you'd hand-roll** → use the built-in `request` / `useRequest` from `umi` (or `@umijs/max`), configured once in `src/app.ts`.
- **react-router + manual `<PrivateRoute>` guards** → declare routes in `config/config.ts` (or `config/routes.ts`) with an `access:` key, backed by `src/access.ts`.
- **A hand-built admin shell** → the `layout` plugin renders Ant Design's ProLayout automatically from your route config; you mostly configure, not build.
- **Custom table + search form boilerplate** → use `ProTable` from `@ant-design/pro-components`. It handles pagination, filtering, toolbar, and inline forms in one component.
- **Custom GraphQL wiring** → integrate Apollo Client or urql via `rootContainer` in `src/app.tsx`; use the client alongside (or instead of) the built-in `request` plugin — they're not mutually exclusive.

## Project conventions an agent must respect

1. **Use the `max` CLI, not `umi`.** Scaffolding commands are `npx max g ...`, not `npx umi g ...`.
2. **Respect the directory conventions** — don't invent new folders for things that already have a home:
   - Models: `src/models/*.ts`, or co-located per-page in `src/pages/xxx/models/` or `src/pages/xxx/model.ts`.
   - Services (API calls): conventionally `src/services/*.ts`, imported into Models or components.
   - Access rules: `src/access.ts` (single file, default export function).
   - Route config: `config/config.ts` (`routes:` key) or `config/routes.ts` depending on project setup — check which one already exists before adding a new one.
   - Runtime app config (interceptors, layout, initial state): `src/app.ts` or `src/app.tsx`.
   - GraphQL: `src/graphql/client.ts` (client setup), `src/graphql/queries/` (query documents), `src/graphql/generated/` (codegen output).
3. **Don't import from `react-redux`, `axios` directly, or `react-router-dom` for things Umi Max already provides** (`useModel`, `request`/`useRequest`, `useAccess`/`<Access>`, the `history`/`Link` exports from `umi`) unless the project has clearly opted out of the relevant plugin.
4. **Import from `umi` or `@umijs/max`**, not from the underlying libraries directly — e.g. `import { useModel, useRequest, useAccess, Access, request } from '@umijs/max'`. Older code in a project may import from `'umi'`; match whichever the project already uses, don't mix both in new code.
5. **ProComponents** (`ProTable`, `ProForm`, `ProLayout`, `ProDescriptions`) come from `@ant-design/pro-components`. **Import them from there**, not from `antd`.
6. **TypeScript types**: `RequestConfig` and `RunTimeLayoutConfig` are exported types from `@umijs/max` — use them when writing `src/app.ts` config so the shape is checked.
7. **Backend is the source of truth for permissions.** Client-side RBAC is UX polish only — never trust the UI alone to enforce access control. Every sensitive API call must be validated on the server.

## Quick examples (see reference files for full detail)

**Model** (`src/models/userModel.ts` → namespace `userModel`):
```ts
import { useState, useCallback } from 'react';
import { getUser } from '@/services/user';

export default function useUserModel() {
  const [user, setUser] = useState<any>(null);
  const fetchUser = useCallback(async () => setUser(await getUser()), []);
  return { user, fetchUser };
}
```
```tsx
const { user, fetchUser } = useModel('userModel');
```

**Request** (in a Model or component):
```ts
const { data, loading, error } = useRequest(() => getUser());
```

**Access** (`src/access.ts` + route config):
```ts
export default function access(initialState: any) {
  const { currentUser } = initialState ?? {};
  return {
    canAdmin: currentUser?.role === 'admin',
    canEdit: (record: any) => record.ownerId === currentUser?.id,
  };
}
```
```ts
{ path: '/admin', component: 'Admin', access: 'canAdmin' }
```

**RBAC with server-driven dynamic menus** (`src/app.tsx`):
```tsx
export const layout: RunTimeLayoutConfig = ({ initialState }) => ({
  title: 'My App',
  menu: {
    // Fetch menus from server — filtered by role/permissions on the backend
    request: async () => initialState?.menuData ?? [],
  },
});
```

**ProTable** (a complete list page with search, pagination, and row actions):
```tsx
import { ProTable } from '@ant-design/pro-components';

export default function UserListPage() {
  return (
    <ProTable
      rowKey="id"
      request={async (params) => {
        const res = await getUserList(params);
        return { data: res.data, success: true, total: res.total };
      }}
      columns={[
        { title: 'Name', dataIndex: 'name', key: 'name' },
        { title: 'Role', dataIndex: 'role', key: 'role', valueEnum: { admin: 'Admin', user: 'User' } },
        { title: 'Actions', valueType: 'option', render: (_, record) => [
          <a key="edit">Edit</a>,
          <a key="delete">Delete</a>,
        ]},
      ]}
    />
  );
}
```

**GraphQL** (Apollo Client setup in `src/app.tsx`):
```tsx
import { ApolloProvider } from '@apollo/client';
import { client } from './graphql/client';

export function rootContainer(container: React.ReactNode) {
  return <ApolloProvider client={client}>{container}</ApolloProvider>;
}
```

**Route + layout entry** (`config/config.ts`):
```ts
export default {
  layout: { title: 'My App' },
  routes: [
    { path: '/welcome', component: 'Welcome', name: 'Welcome', icon: 'home' },
    { path: '/admin', component: 'Admin', name: 'Admin', icon: 'setting', access: 'canAdmin' },
  ],
};
```

Read the relevant reference file before writing real code — each one covers configuration options, gotchas, and patterns that aren't safe to guess.
