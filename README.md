# umi-max-enterprise (Agent Skill)

An [Agent Skill](https://agentskills.io/specification) that teaches AI coding agents (Claude, and any agent compatible with the open `SKILL.md` format) the full enterprise conventions of [**Umi Max**](https://umijs.org/docs/max/introduce) (`@umijs/max`) and its ecosystem — including all ProComponents, Ant Design component patterns, Ant Design Charts for dashboards, GraphQL integration, and advanced RBAC.

Without this skill, agents fall back on generic React patterns — Redux, raw `axios`/`fetch`, plain `antd` Table, hand-rolled route guards, Chart.js — instead of Umi Max's built-in equivalents. This skill steers agents toward the actual conventions, including the gotchas that aren't obvious from a quick doc skim.

## What it covers

### Core Umi Max
- **Data flow** — Models, `useModel`, `@@initialState`, performance via the selector argument
- **Request (REST)** — axios + ahooks `useRequest`, build vs. runtime config, error handling, interceptors, cancellation, umi@3→4 migration
- **Access** — `src/access.ts`, route-level `access:`, `useAccess`/`<Access>`
- **Layout & routing** — ProLayout config, route menu/visibility options, "why isn't my page showing up"

### ProComponents (`@ant-design/pro-components`)
- **ProTable** — `request` prop, `valueType`/`valueEnum`, `actionRef`, search form, editable tables, toolbar, permission-gating rows and columns
- **ProForm** — ProFormText/Select/DatePicker/Upload and all field variants, `request` for async options, `ProFormDependency`, `ProFormList`
- **ModalForm / DrawerForm** — trigger-managed overlays, `destroyOnClose`, `return true` to close
- **StepsForm** — multi-step wizards, cross-step state, modal wizard variant
- **QueryFilter / LightFilter** — compact search bars
- **ProCard** — split/grid layouts, `colSpan`, tabs, dashboard sections
- **ProDescriptions** — data display with `valueType`/`valueEnum`, inline edit mode
- **ProList** — card/list hybrid display with `metas` and actions
- **ProSkeleton** — page-level loading states

### Ant Design (`antd`)
- **App wrapper + `App.useApp()`** — correct usage of `message`, `modal`, `notification`
- **ConfigProvider** — design tokens, theming, locale, dark mode
- **Form** — `Form.useForm()`, `Form.List`, `shouldUpdate`, conditional fields
- **Upload** — auth headers, `customRequest` for presigned URLs, dragger
- **Modal / Drawer** — with forms, `destroyOnClose`, custom footers
- **Table** — when to use over ProTable, `rowSelection`, server-side sort/filter
- **Statistic, Card, Row/Col** — KPI dashboard layout
- **Typography, Space, Divider** — consistent layout and text
- **Result, Empty** — success/error/empty states

### Dashboard
- **Ant Design Charts** (`@ant-design/charts`) — Line, Area, Column, Bar, Pie/Donut, DualAxes, Gauge, Radar, Funnel, Heatmap, Scatter, Waterfall, Treemap, Tiny sparklines, OrganizationChart, Flowchart
- **ProCard + charts** — dashboard layout pattern combining stat cards with charts

### Advanced Patterns
- **RBAC** — permission arrays as `Set`, dynamic server-driven menus via `menu.request`, multi-tenant roles, `setInitialState` for tenant switching, button/column/field gating, global unauthenticated redirect
- **GraphQL** — Apollo Client + urql setup, `rootContainer` integration, auth/error links, `useQuery`/`useMutation`, GraphQL + ProTable wiring, GraphQL Code Generator, `UMI_APP_` env vars

## Install

```bash
npx skills add mik284/umi-max-enterprise
```

Or copy the folder into your agent's skills directory (e.g. `.claude/skills/umi-max-enterprise/`).

## Structure

```
umi-max-enterprise/
├── SKILL.md                      # entry point: mental model + dispatch table
└── references/
    ├── data-flow.md              # Models, useModel, @@initialState
    ├── request.md                # REST: axios + useRequest, interceptors, error handling
    ├── access.md                 # src/access.ts, useAccess, <Access>
    ├── layout-routing.md         # ProLayout config, route options, menu visibility
    ├── pro-table.md              # ProTable: request, columns, search, editable, permissions
    ├── pro-components.md         # ProForm, ModalForm, DrawerForm, StepsForm, ProCard,
    │                             #   ProDescriptions, ProList, ProSkeleton
    ├── antd-components.md        # antd: App, ConfigProvider, Form, Upload, Modal,
    │                             #   Drawer, Notification, Table, Statistic, Typography
    ├── rbac.md                   # Advanced RBAC: dynamic menus, multi-tenant, button gating
    ├── graphql.md                # Apollo Client / urql, codegen, GraphQL + ProTable
    └── charts.md                 # @ant-design/charts: all chart types + dashboard patterns
```

`SKILL.md` stays concise on purpose — it's always loaded when the skill triggers. The `references/` files are loaded by the agent only when a task actually touches that part of the stack, keeping context usage efficient.

## Why the separate reference files?

Agents have limited context windows. Loading everything upfront for a task that only touches routing wastes tokens and dilutes focus. The dispatch table in `SKILL.md` lets the agent pull in exactly the sections it needs.

## Scope / accuracy note

This skill reflects the conventions of `@umijs/max`, `@ant-design/pro-components`, `antd`, and `@ant-design/charts` as of mid-2026 (Umi 4.x, antd 5.x, charts 2.x). If you hit a mismatch with current docs, please open a PR — corrections to `references/*.md` are the easiest way to contribute.

## License

MIT — see [LICENSE](./LICENSE).
