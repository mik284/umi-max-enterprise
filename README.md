# umi-max (Agent Skill)

An [Agent Skill](https://agentskills.io/specification) that teaches AI coding agents (Claude, and any agent compatible with the open `SKILL.md` format) the conventions of [**Umi Max**](https://umijs.org/docs/max/introduce) (`@umijs/max`) — Ant Group's enterprise-level front-end framework built on UmiJS.

Without this skill, agents tend to fall back on generic React patterns — Redux, raw `axios`/`fetch`, hand-rolled route guards, custom admin shells — instead of Umi Max's built-in equivalents (Models, `request`/`useRequest`, the `access` plugin, the layout/ProLayout system). This skill steers agents toward the actual conventions, with the gotchas that aren't obvious from a quick skim of the docs (default export requirements for Models, axios's array query-param serialization, the `errorThrower`/`errorHandler` pairing, why a page might be invisible in the sidebar, etc).

## What it covers

- **Data flow** — Models, `useModel`, the `@@initialState` global state, performance via the `useModel` selector argument
- **Request** — the axios + ahooks `useRequest` layer, build vs. runtime config, error handling, interceptors, request cancellation, umi@3 → umi@4 migration notes
- **Access** — `src/access.ts`, route-level `access:`, `useAccess`/`<Access>`
- **Layout & routing** — ProLayout configuration, route-level menu/visibility options, common "why isn't my page showing up" issues

## Install

Via [skills.sh](https://skills.sh) / the `npx skills` CLI:

```bash
npx skills add <your-org>/umi-max
```

Or copy the `umi-max/` folder directly into your agent's skills directory (e.g. `.claude/skills/umi-max/` for Claude Code).

## Structure

```
umi-max/
├── SKILL.md                  # entry point: mental model + routing to reference files
└── references/
    ├── data-flow.md
    ├── request.md
    ├── access.md
    └── layout-routing.md
```

`SKILL.md` stays short on purpose — it's always loaded once the skill triggers. The `references/` files are loaded by the agent only when a task actually touches that part of the stack.

## Scope / accuracy note

This skill reflects the documented conventions of `@umijs/max` as of mid-2026 (Umi 4.x). Umi Max evolves; if you hit a mismatch with current docs, please open a PR — corrections to `references/*.md` are the easiest way to contribute.

## License

MIT — see [LICENSE](./LICENSE).
