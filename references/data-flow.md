# Data Flow (Models)

Umi Max's data-flow plugin is a lightweight, hooks-based alternative to Redux. There's no store, no reducers, no actions — a Model is just a custom hook, and the plugin makes its return value available globally via `useModel(namespace)`.

## Creating a Model

Model files live in one of these locations and follow one of these suffixes: `.ts`, `.tsx`, `.js`, `.jsx`.

| Path | Namespace | Notes |
|---|---|---|
| `src/models/count.ts` | `count` | No nested directories allowed here |
| `src/pages/pageA/model.ts` | `pageA.model` | Single co-located model |
| `src/pages/pageB/models/product.ts` | `pageB.product` | |
| `src/pages/pageB/models/fruit/apple.ts` | `pageB.fruit.apple` | Nesting allowed under `pages/xxx/models` |

**Rule:** a Model file must have a default-exported function. Anything else is filtered out and not registered — if `useModel('foo')` isn't finding your model, check the export is `export default function ...` (not a named export, not a class, not a plain object).

A Model is allowed to use any other hooks internally — `useState`, `useEffect`, `useCallback`, ahooks' `useRequest`, etc. There's no special API to learn for the Model body itself.

```ts
// src/models/counterModel.ts
import { useState, useCallback } from 'react';

export default function useCounterModel() {
  const [counter, setCounter] = useState(0);
  const increment = useCallback(() => setCounter((c) => c + 1), []);
  const decrement = useCallback(() => setCounter((c) => c - 1), []);
  return { counter, increment, decrement };
}
```

Fetching server data inside a Model — prefer ahooks' `useRequest` if it's already in the project (cleaner than manual `useState`/`useEffect`):

```ts
// src/models/userModel.ts
import { useRequest } from 'ahooks';
import { getUser } from '@/services/user';

export default function useUserModel() {
  const { data: user, loading } = useRequest(async () => (await getUser()) ?? {});
  return { user, loading };
}
```

## Consuming a Model

```tsx
import { useModel } from '@umijs/max';

export default function Username() {
  const { user, loading } = useModel('userModel');
  return loading ? null : <div>{user.username}</div>;
}
```

`useModel(namespace)` is the only API surface most components need. Don't reimplement this with Context.

## Performance: the selector argument

`useModel` takes an optional second argument — a selector function — so a component only re-renders when the slice it actually reads changes. Use this whenever a component needs only some of a Model's fields, especially if other fields update frequently:

```tsx
const { add, minus } = useModel('counterModel', (model) => ({
  add: model.increment,
  minus: model.decrement,
}));
```

This component ignores `counter` itself and won't re-render when it changes — only `increment`/`decrement` identity changes (which, if memoized with `useCallback`, is rare) trigger a re-render. **Always reach for this when reviewing or writing a component that destructures a large Model but only uses a couple of fields.**

## Global initial state — a special Model

`@@initialState` is a reserved namespace populated from `getInitialState()`, exported from `src/app.ts`. This typically holds the logged-in user, app-level settings fetched once at startup, etc. It's the conventional place to put "who is the current user" data that `src/access.ts` and the layout plugin both read from.

```ts
// src/app.ts
import { fetchInitialData } from '@/services/initial';

export async function getInitialState() {
  return fetchInitialData(); // e.g. { currentUser, settings }
}
```

```tsx
const { initialState, loading, error, refresh, setInitialState } = useModel('@@initialState');
```

| Field | Type | Meaning |
|---|---|---|
| `initialState` | `any` | Return value of `getInitialState()` |
| `loading` | `boolean` | True while `getInitialState`/`refresh` is running. **Blocks rendering of the rest of the page on first load** — don't add a redundant loading spinner around top-level layout for this. |
| `error` | `Error` | Set if `getInitialState()` throws |
| `refresh` | `() => void` | Re-runs `getInitialState()` |
| `setInitialState` | `(state) => void` | Manually overwrite the state (e.g. after login, without a full refetch); sets `loading` to `false` |

**Common pattern:** after a successful login API call, call `setInitialState` with the new user object rather than calling `refresh()` (which re-triggers the full fetch) when you already have the data from the login response.

## Qiankun (micro-frontend) state

If the micro-frontend plugin is enabled, a sub-application can read state passed down from the parent shell via `useModel('@@qiankunStateFromMaster')`. Only relevant if the project is using Qiankun micro-frontends — check `config/config.ts` for a `qiankun` key before assuming this applies.

## Common mistakes to avoid

- Defining a Model as a named export instead of default export — it silently won't register.
- Putting business logic that's only used on one page into `src/models/` instead of co-locating it under `src/pages/xxx/models/` — namespace pollution makes large projects harder to navigate.
- Forgetting the selector argument on `useModel` for components in hot render paths (e.g. inside a list), causing unnecessary re-renders.
- Re-implementing what `@@initialState` already gives you (current user, permissions seed data) as a separate ad-hoc Model.
