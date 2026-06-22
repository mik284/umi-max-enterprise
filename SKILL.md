---
name: umi-max
description: Conventions and patterns for building apps with Umi Max (@umijs/max), the Ant Group enterprise React framework built on UmiJS. Use this whenever the user is working in an Umi Max project — mentions "umi", "@umijs/max", "umi max", or files like config/config.ts, src/app.tsx, src/access.ts, src/models, or src/services in a project using the `max` CLI. Covers convention-based routing, the Model data-flow system (useModel), the built-in request layer (axios + ahooks useRequest), the access/permissions plugin (useAccess, <Access>), and the ProLayout-based layout & menu system. Use this to write or review models, services, access rules, route config, and layout config so the code matches Umi Max's conventions instead of generic React/Redux patterns.
license: MIT
metadata:
  author: community
  version: "1.0"
---

# Umi Max

Umi Max (`@umijs/max`) is a curated bundle of plugins on top of UmiJS: convention-based routing, a hooks-based global data store ("Model"), a unified request layer, role-based access control, and a ProLayout-based shell — all wired together so an enterprise admin app needs almost no boilerplate. The defaults are opinionated. The biggest mistake an agent can make here is reaching for generic React patterns (Redux, raw `fetch`, manual route guards, custom layout shells) when Umi Max already has a convention-based answer.

**Before writing code in an Umi Max project, identify which of these four systems the task touches, and read the matching reference file:**

| Task involves... | Read |
|---|---|
| Global state, shared data between components, `useModel`, fetching/caching data for multiple pages | `references/data-flow.md` |
| Calling a backend API, `useRequest`, error handling, interceptors, request config | `references/request.md` |
| Permissions, roles, "can this user see/do X", route guards, `<Access>` | `references/access.md` |
| Page shell, sidebar menu, route config, page title/icon, hiding nav items | `references/layout-routing.md` |

If a task touches more than one (e.g. "add a new admin page that only managers can see"), read all the relevant files — they're short and meant to be combined.

## Mental model

Umi Max replaces several things developers normally reach for:

- **Redux / Zustand / Context** → use a **Model** (`src/models/*.ts`) + `useModel()`. A Model is just a custom hook whose return value becomes global state, keyed by a namespace derived from its file path.
- **axios/fetch wrapper you'd hand-roll** → use the built-in `request` / `useRequest` from `umi` (or `@umijs/max`), configured once in `src/app.ts`.
- **react-router + manual `<PrivateRoute>` guards** → declare routes in `config/config.ts` (or `config/routes.ts`) with an `access:` key, backed by `src/access.ts`.
- **A hand-built admin shell** → the `layout` plugin renders Ant Design's ProLayout automatically from your route config; you mostly configure, not build.

## Project conventions an agent must respect

1. **Use the `max` CLI, not `umi`.** Scaffolding commands are `npx max g ...`, not `npx umi g ...`.
2. **Respect the directory conventions** — don't invent new folders for things that already have a home:
   - Models: `src/models/*.ts`, or co-located per-page in `src/pages/xxx/models/` or `src/pages/xxx/model.ts`.
   - Services (API calls): conventionally `src/services/*.ts`, imported into Models or components.
   - Access rules: `src/access.ts` (single file, default export function).
   - Route config: `config/config.ts` (`routes:` key) or `config/routes.ts` depending on project setup — check which one already exists before adding a new one.
   - Runtime app config (interceptors, layout, initial state): `src/app.ts` or `src/app.tsx`.
3. **Don't import from `react-redux`, `axios` directly, or `react-router-dom` for things Umi Max already provides** (`useModel`, `request`/`useRequest`, `useAccess`/`<Access>`, the `history`/`Link` exports from `umi`) unless the project has clearly opted out of the relevant plugin.
4. **Import from `umi` or `@umijs/max`**, not from the underlying libraries directly — e.g. `import { useModel, useRequest, useAccess, Access, request } from '@umijs/max'`. Older code in a project may import from `'umi'`; match whichever the project already uses, don't mix both in new code.
5. **TypeScript types**: `RequestConfig` and `RunTimeLayoutConfig` are exported types from `@umijs/max` — use them when writing `src/app.ts` config so the shape is checked.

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
  return { canAdmin: initialState?.currentUser?.role === 'admin' };
}
```
```ts
{ path: '/admin', component: 'Admin', access: 'canAdmin' }
```

**Route + layout entry** (`config/config.ts`):
```ts
export default {
  layout: { title: 'My App' },
  routes: [
    { path: '/welcome', component: 'Welcome', name: 'Welcome', icon: 'home' },
  ],
};
```

Read the relevant reference file before writing real code — each one covers configuration options, gotchas (e.g. axios's array query-param serialization differing from umi@3, performance optimization for `useModel`, the difference between build-time and runtime config) that aren't safe to guess.
