# Request

Umi Max's request plugin is a unified network layer built on **axios** for the transport and ahooks' `useRequest` for the React-facing hook. Import both from `umi` or `@umijs/max` — never import `axios` directly in a project that has this plugin enabled.

```ts
import { request, useRequest } from '@umijs/max';
```

## Build-time config (`config/config.ts`)

```ts
export default {
  request: {
    dataField: 'data', // default
  },
};
```

If the backend wraps responses like `{ success, data, code }`, `dataField: 'data'` (the default) means `useRequest` hands you the *unwrapped* `data` value directly, not the envelope. Set `dataField: ''` if you want the raw envelope instead — common when the project's error-handling scheme (see below) needs `success`/`code` itself, not just `data`.

## Runtime config (`src/app.ts`)

This is where most of the real configuration lives, and it applies to **every** `request`/`useRequest` call project-wide:

```ts
import type { RequestConfig } from '@umijs/max';

export const request: RequestConfig = {
  timeout: 1000,
  // any other axios request config is passed straight through
  errorConfig: {
    errorThrower(res) { /* ... */ },
    errorHandler(error, opts) { /* ... */ },
  },
  requestInterceptors: [],
  responseInterceptors: [],
};
```

Anything outside `errorConfig`/`requestInterceptors`/`responseInterceptors` is forwarded directly to axios's request config (https://axios-http.com/docs/req_config) — don't invent project-specific equivalents for things axios already supports (e.g. `baseURL`, `headers`).

### Error handling: `errorThrower` + `errorHandler`

These two work as a pair and should be set together, not independently:

- `errorThrower(responseData)` — inspect the backend's response body and `throw` a custom `Error` if the business call failed (even though the HTTP status was 200). This runs as a response interceptor under the hood, triggered whenever `data.success` is falsy.
- `errorHandler(error, opts)` — catches whatever `errorThrower` threw (or any other request error) and decides what to do — show a message, redirect, stay silent, etc. `opts` is the per-call request options, so check `opts.skipErrorHandler` first and rethrow if set.

```ts
interface ResponseStructure {
  success: boolean;
  data: any;
  errorCode?: number;
  errorMessage?: string;
}

const request: RequestConfig = {
  errorConfig: {
    errorThrower: (res: ResponseStructure) => {
      if (!res.success) {
        const error: any = new Error(res.errorMessage);
        error.name = 'BizError';
        error.info = res;
        throw error;
      }
    },
    errorHandler: (error: any, opts: any) => {
      if (opts?.skipErrorHandler) throw error;
      if (error.name === 'BizError') {
        message.error(error.info.errorMessage);
      } else if (error.response) {
        message.error(`Response status: ${error.response.status}`);
      } else if (error.request) {
        message.error('No response received, please retry.');
      } else {
        message.error('Request error, please retry.');
      }
    },
  },
};
```

If this feels like too much ceremony for a project's needs, it's fine to skip `errorConfig` entirely and do all error handling directly inside `responseInterceptors` — `errorConfig` is a convenience layer, not a requirement.

**Caveat:** once `errorHandler` is set and throws, any `responseInterceptors` registered for that same call become ineffective (the throw short-circuits them). Don't expect both to run for the same failure.

### Interceptors

Written in axios interceptor style — a function taking `(url, options)` for request interceptors or `(response)` for response interceptors, returning the (possibly modified) value:

```ts
requestInterceptors: [
  (url, options) => ({ url, options: { ...options, headers: { ...options.headers, 'X-Trace': '1' } } }),
],
responseInterceptors: [
  (response) => {
    if (!response.data.success) { /* handle */ }
    return response;
  },
],
```

Tuples `[interceptor, errorHandler]` are also accepted, matching axios's own interceptor registration signature.

**Execution order gotcha:** interceptors registered later in the array execute *first* for requests but *last* for responses — this matches axios's own convention, it's not an Umi quirk. Don't assume top-to-bottom execution for both.

## Using `useRequest` in components

```tsx
function Page() {
  const { data, error, loading } = useRequest(() => services.getUserList('/api/test'));
  if (loading) return <div>loading...</div>;
  if (error) return <div>{error.message}</div>;
  return <div>{data.name}</div>;
}
```

Remember: `data` here is already unwrapped according to `dataField` (default `'data'`) — it is *not* the raw backend envelope unless `dataField` was set to `''`.

## Using `request` directly (outside a component, or one-off calls)

```ts
const result = await request('/api/user', {
  params: { name: 1 },
  timeout: 2000,
  skipErrorHandler: true, // bypass the global errorHandler for this call
  getResponse: false,      // true => get the full axios response, not just backend data
});
```

`requestInterceptors`/`responseInterceptors` can also be passed per-call here; they run *after* the ones registered in runtime config, and are one-off (not persisted to future calls).

## Cancelling a request

Use the standard `AbortController` / fetch-style cancellation — Umi Max's request layer supports `signal` directly:

```ts
const controller = new AbortController();
await request('/api/getData', { method: 'GET', signal: controller.signal });
// later:
controller.abort();
```

## Migrating from umi@3 (umi-request) — only relevant in older projects being upgraded

- umi@4+ uses **axios**, not `umi-request`. Config option names differ — check axios docs, not umi-request docs, when configuring.
- `middlewares` was removed. Code before `next()` in an old middleware → put in `requestInterceptors`; code after `next()` → put in `responseInterceptors`.
- **Array query param serialization changed.** umi@3 serialized `{ a: [1,2,3] }` as `a=1&a=2&a=3`. Umi@4 (axios-based) serializes it as `a[]=1&a[]=2&a[]=3` by default. If a backend expects the old format, set a custom `paramsSerializer` in `src/app.ts` using a library like `query-string`. **This is a frequent silent bug source when porting umi@3 services to umi@4 — flag it if reviewing a migration.**

## Common mistakes to avoid

- Importing `axios` directly and bypassing the configured instance — breaks the global interceptors, error handling, and `dataField` unwrapping.
- Assuming `useRequest`'s `data` is the raw backend response when `dataField` is at its default (`'data'`).
- Forgetting `skipErrorHandler: true` for a request whose failure should be handled locally (e.g. inline form validation) instead of via the global error toast.
- Writing a new query-param serialization workaround instead of checking whether the project already configures `paramsSerializer`.
