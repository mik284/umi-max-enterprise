# umi-max-enterprise (Agent Skill)

An [Agent Skill](https://agentskills.io/specification) that teaches AI coding agents (Claude, and any agent compatible with the open `SKILL.md` format) the full enterprise conventions of [**Umi Max**](https://umijs.org/docs/max/introduce) (`@umijs/max`) — covering not just the core plugin system but also Ant Design Pro's ProComponent suite, GraphQL integration, and advanced RBAC patterns.

Without this skill, agents tend to fall back on generic React patterns — Redux, raw `axios`/`fetch`, hand-rolled route guards, custom admin shells, plain `antd` Tables — instead of Umi Max's built-in equivalents. This skill steers agents toward the actual conventions, with the gotchas that aren't obvious from a quick skim of the docs.

## What it covers

- **Data flow** — Models, `useModel`, the `@@initialState` global state, performance via the `useModel` selector argument
- **Request** — the axios + ahooks `useRequest` layer, build vs. runtime config, error handling, interceptors, request cancellation, umi@3 → umi@4 migration notes
- **Access** — `src/access.ts`, route-level `access:`, `useAccess`/`<Access>`
- **Layout & routing** — ProLayout configuration, route-level menu/visibility options, common "why isn't my page showing up" issues
- **ProTable** — `@ant-design/pro-components` ProTable for data-heavy list pages: the `request` prop, `valueType`/`valueEnum`, `actionRef`, search form integration, editable tables, toolbar, and permission-gating rows and columns
- **RBAC** — Enterprise role-based access control: permission arrays as `Set`, dynamic server-driven menus via `menu.request`, multi-tenant roles, `setInitialState` for tenant switching, column/button gating, global unauthenticated redirect
- **GraphQL** — Apollo Client and urql setup end-to-end: `rootContainer` integration, auth/error links, `useQuery`/`useMutation`, GraphQL + ProTable wiring, GraphQL Code Generator config, `UMI_APP_` env vars

## Install

Via the `npx skills` CLI:

```bash
npx skills add mik284/umi-max-enterprise
```

Or copy the folder directly into your agent's skills directory (e.g. `.claude/skills/umi-max-enterprise/` for Claude Code).

## Structure

```
umi-max-enterprise/
├── SKILL.md                  # entry point: mental model + dispatch table to reference files
└── references/
    ├── data-flow.md          # Models, useModel, @@initialState
    ├── request.md            # axios + useRequest, interceptors, error handling
    ├── access.md             # src/access.ts, useAccess, <Access>
    ├── layout-routing.md     # ProLayout config, route options, menu visibility
    ├── pro-table.md          # ProTable: request, columns, search, editable, permissions
    ├── rbac.md               # Advanced RBAC: dynamic menus, multi-tenant, button gating
    └── graphql.md            # Apollo Client / urql setup, codegen, GraphQL + ProTable
```

`SKILL.md` stays short on purpose — it's always loaded once the skill triggers. The `references/` files are loaded by the agent only when a task actually touches that part of the stack.

## Why the separate reference files?

Agents have limited context windows. Loading everything upfront for a task that only touches routing would waste tokens and dilute focus. The dispatch table in `SKILL.md` lets the agent pull in exactly the sections it needs.

## Scope / accuracy note

This skill reflects the documented conventions of `@umijs/max` and `@ant-design/pro-components` as of mid-2026 (Umi 4.x). Umi Max evolves; if you hit a mismatch with current docs, please open a PR — corrections to `references/*.md` are the easiest way to contribute.

## License

MIT — see [LICENSE](./LICENSE).
