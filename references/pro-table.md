# ProTable

`ProTable` (from `@ant-design/pro-components`) is the standard component for data-heavy list pages in Ant Design Pro / Umi Max projects. It wraps `antd` Table and adds a built-in search form, toolbar, pagination sync, loading states, and column-level value formatting — eliminating most CRUD list boilerplate.

## Installation & import

```bash
npm install @ant-design/pro-components
```

```tsx
import { ProTable } from '@ant-design/pro-components';
import type { ProColumns, ActionType } from '@ant-design/pro-components';
```

**Never** import ProTable from `antd` — it only exists in `@ant-design/pro-components`.

## Minimal working example

```tsx
import { ProTable } from '@ant-design/pro-components';
import { getUserList } from '@/services/user';

type User = { id: string; name: string; role: string; status: string };

export default function UserListPage() {
  return (
    <ProTable<User>
      rowKey="id"
      request={async (params) => {
        const res = await getUserList(params); // params includes pagination + search fields
        return { data: res.data, success: true, total: res.total };
      }}
      columns={[
        { title: 'Name', dataIndex: 'name', key: 'name' },
        {
          title: 'Status',
          dataIndex: 'status',
          key: 'status',
          valueType: 'select',
          valueEnum: {
            active:   { text: 'Active',   status: 'Success' },
            inactive: { text: 'Inactive', status: 'Default' },
            banned:   { text: 'Banned',   status: 'Error' },
          },
        },
        {
          title: 'Actions',
          valueType: 'option',
          render: (_, record, __, action) => [
            <a key="edit" onClick={() => handleEdit(record)}>Edit</a>,
            <a key="delete" onClick={() => handleDelete(record, action)}>Delete</a>,
          ],
        },
      ]}
    />
  );
}
```

## The `request` prop — the most important API

`request` is called automatically on mount and whenever search params or pagination change. It receives:

```ts
(params: {
  current?: number;    // current page (1-indexed)
  pageSize?: number;   // rows per page
  [key: string]: any;  // all search form fields, merged in automatically
}, sort, filter) => Promise<{ data: T[]; success: boolean; total: number }>
```

**Rules:**
- Always return `{ data, success, total }` — ProTable relies on this shape.
- Transform the API response inside `request`. Never use a separate `useEffect` to drive the table data.
- Use the `actionRef` to imperatively reload after mutations:

```tsx
const actionRef = useRef<ActionType>();

<ProTable actionRef={actionRef} ... />

// After create/update/delete:
actionRef.current?.reload();
```

## Column definitions — key `valueType` options

| `valueType` | Renders as |
|---|---|
| `'text'` | Plain text (default) |
| `'select'` | Dropdown filter/display, paired with `valueEnum` |
| `'date'` | `dayjs`-formatted date |
| `'dateRange'` | Date range picker in search form |
| `'digit'` | Number with locale formatting |
| `'money'` | Currency formatted number |
| `'textarea'` | Multi-line text |
| `'option'` | **Action column** — render array of React nodes; disables search for this column |
| `'index'` | Row index (1-based) |

`valueEnum` maps raw values to display labels and optional `status` badges:

```ts
valueEnum: {
  open:   { text: 'Open',   status: 'Processing' },
  closed: { text: 'Closed', status: 'Default' },
  error:  { text: 'Error',  status: 'Error' },
}
```

Status badge values: `'Success'` | `'Processing'` | `'Default'` | `'Error'` | `'Warning'`.

## Search form integration

ProTable's built-in search form is driven entirely by `columns`. Any column with `hideInSearch: true` is excluded from the search form; any column with `hideInTable: true` shows only in the search form.

```ts
// Only shows in search form, not in the table columns:
{ title: 'Date Range', dataIndex: 'createdAt', valueType: 'dateRange', hideInTable: true }

// Only shows in table, no search filter:
{ title: 'Internal ID', dataIndex: 'internalId', hideInSearch: true }
```

Control search form visibility:

```tsx
<ProTable search={{ labelWidth: 'auto' }} />    // show (default)
<ProTable search={false} />                      // hide entirely
```

## Toolbar and toolBarRender

```tsx
<ProTable
  toolBarRender={() => [
    <Button key="create" type="primary" onClick={handleCreate}>
      + New User
    </Button>,
  ]}
  headerTitle="User Management"
/>
```

`toolBarRender` returns an array of React nodes — place create buttons, export actions, and bulk operations here.

## Editable tables (inline editing)

For tables that support inline editing without a separate modal:

```tsx
<ProTable
  editable={{
    type: 'multiple',
    onSave: async (rowKey, data) => {
      await updateUser(rowKey, data);
      actionRef.current?.reload();
    },
    onDelete: async (rowKey) => {
      await deleteUser(rowKey);
    },
  }}
/>
```

Add `{ valueType: 'option', render: (_, __, ___, action) => [<a onClick={() => action?.startEditable(record.id)}>Edit</a>] }` to the actions column to trigger inline editing.

## Memoize column definitions

Column objects are expensive to recalculate. Define them outside the component or memoize them, especially in high-frequency-render contexts:

```tsx
const columns = useMemo<ProColumns<User>[]>(() => [
  { title: 'Name', dataIndex: 'name' },
  // ...
], []); // include dependencies if columns are data-driven
```

## Permissions in ProTable

Gate action buttons per-row using `useAccess`:

```tsx
import { useAccess, Access } from '@umijs/max';

const access = useAccess();

{
  title: 'Actions',
  valueType: 'option',
  render: (_, record) => [
    <Access key="edit" accessible={access.canEdit(record)}>
      <a onClick={() => handleEdit(record)}>Edit</a>
    </Access>,
    <Access key="delete" accessible={access.canDelete}>
      <a onClick={() => handleDelete(record)}>Delete</a>
    </Access>,
  ],
}
```

Hide entire columns based on role:

```tsx
const columns = useMemo(() => {
  const base = [{ title: 'Name', dataIndex: 'name' }];
  if (access.canViewSensitive) {
    base.push({ title: 'SSN', dataIndex: 'ssn' });
  }
  return base;
}, [access]);
```

## Common mistakes to avoid

- Driving table data with a separate `useRequest`/`useState` instead of the `request` prop — you lose pagination sync, loading state, and search form integration.
- Returning the raw API response from `request` instead of transforming it to `{ data, success, total }` — the table silently shows empty.
- Mutating data and forgetting to call `actionRef.current?.reload()` — the table stays stale.
- Defining columns inline in JSX without memoization — causes unnecessary re-renders on every parent render.
- Using `antd` `Table` for list pages when `ProTable` is available — duplicates boilerplate the project already has a convention for.
- Forgetting `valueType: 'option'` for the actions column — it will render a search input for that column in the search form.
