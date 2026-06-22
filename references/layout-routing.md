# Layout & Routing

The layout plugin wraps the app in Ant Design's ProLayout, auto-generating the sidebar/top nav from route config. This is the standard answer to "build an admin shell" in Umi Max — don't hand-build a sidebar/header from scratch when this plugin is available.

## Enabling

```ts
// config/config.ts
import { defineConfig } from 'umi';

export default defineConfig({
  layout: {
    title: 'My App',
    locale: false, // set true only if i18n plugin is also configured for menu names
  },
});
```

`title` defaults to the `name` field in `package.json` if omitted.

## Runtime layout config: `src/app.tsx`

```tsx
import type { RunTimeLayoutConfig } from '@umijs/max';

export const layout: RunTimeLayoutConfig = (initialState) => ({
  title: 'My App',
  logo: 'https://example.com/logo.svg',
  rightContentRender: () => <RightContent />,
  footerRender: () => <Footer />,
  logout: () => { /* clear session, redirect to login */ },
});
```

This receives the resolved `initialState` (from `getInitialState()` — see `data-flow.md`) as its argument, so user info, avatar, and logout behavior should be derived from it here rather than refetched. Anything accepted by `@ant-design/pro-layout`'s `ProLayout` props is valid here, not just the few documented above — if a specific ProLayout prop is needed and not explicitly listed in Umi's docs, it's still safe to pass through.

The default 403/404 pages and the error boundary on render errors are handled by this plugin out of the box (see `access.md` for customizing 403/404 specifically).

## Route config (`config/config.ts` → `routes`, or a separate `config/routes.ts`)

Check which file the project already uses for routes before adding a new one — some setups split route config into its own file and import it into `config.ts`.

```ts
export const routes = [
  {
    path: '/welcome',
    component: 'IndexPage', // resolves to src/pages/IndexPage
    name: 'Welcome',        // menu label — omit this and the route won't show in the sidebar
    icon: 'home',           // see icon naming below
    access: 'canReadWelcome', // see access.md
  },
];
```

### Route options that control menu/layout rendering

| Key | Type | Effect |
|---|---|---|
| `name` | `string` | Menu label. **No `name` → no sidebar entry**, even though the route still works by direct URL. This is the most common reason a "missing" page in the sidebar is actually just missing a `name`. |
| `icon` | `string` | Maps to an Ant Design icon. `'home'` → `<HomeOutlined />` (outline is the default, shorthand drops the `Outlined` suffix); `'HomeFilled'` → solid; `'HomeTwoTone'` → two-tone. Use the exact Ant Design icon names, not arbitrary strings. |
| `access` | `string` | Key from `src/access.ts` — see `access.md`. |
| `target` | `string` | e.g. `'_blank'` to open in a new tab |
| `headerRender` / `footerRender` / `menuRender` / `menuHeaderRender` | `boolean` | Set to `false` to hide that specific layout chrome for this route only |
| `hideInMenu` | `boolean` | Hides this route (and children) from the sidebar entirely, while still being reachable by URL |
| `hideChildrenInMenu` | `boolean` | Hides only the children in the menu, keeps the parent visible |
| `hideInBreadcrumb` | `boolean` | Excludes from the breadcrumb trail |
| `flatMenu` | `boolean` | Promotes child routes up a level visually without changing the route nesting itself — useful when a route exists for organizational/code reasons but shouldn't show as a nested menu group |
| `locale` | `string` | Overrides the i18n key used for this menu item; default key pattern is `menu.${name}` (or `menu.${parent}.${name}` when nested) |

## Common mistakes to avoid

- Adding a new page and wondering why it's not in the sidebar — check for a missing `name` first.
- Building custom permission-gated nav logic instead of using `access:` on the route (see `access.md`) combined with the layout plugin, which already renders 403 automatically.
- Hard-coding the app title/logo in a component instead of `layout.title`/`layout.logo` — breaks if those are ever driven by `initialState` or build-time config.
- Forgetting that `hideInMenu` still leaves the route reachable by direct navigation — it's not an access control mechanism, just a menu-visibility one. Use `access:` for actual permission enforcement.
