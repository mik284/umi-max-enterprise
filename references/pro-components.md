# ProComponents (Beyond ProTable)

All ProComponents come from `@ant-design/pro-components`. Import from there, never from `antd`. For ProTable specifically, see `pro-table.md`. This file covers ProForm and its variants, ProCard, ProDescriptions, ProList, and ProSkeleton.

```bash
npm install @ant-design/pro-components
```

---

## ProForm — the enterprise form wrapper

`ProForm` extends `antd` Form with automatic submit/reset buttons, built-in loading state, and layout switching.

### Basic ProForm

```tsx
import { ProForm, ProFormText, ProFormSelect, ProFormDatePicker } from '@ant-design/pro-components';

export default function CreateUserForm() {
  return (
    <ProForm
      onFinish={async (values) => {
        await createUser(values);
        message.success('User created');
      }}
      initialValues={{ role: 'user' }}
    >
      <ProFormText
        name="name"
        label="Full Name"
        rules={[{ required: true }]}
        placeholder="Enter full name"
      />
      <ProFormSelect
        name="role"
        label="Role"
        valueEnum={{ admin: 'Admin', manager: 'Manager', user: 'User' }}
      />
      <ProFormDatePicker name="joinDate" label="Join Date" />
    </ProForm>
  );
}
```

`onFinish` receives validated values. Return a resolved promise to auto-reset the form; throw to keep values for correction.

### ProForm field components

| Component | Use for |
|---|---|
| `ProFormText` | Text input |
| `ProFormTextArea` | Multi-line text |
| `ProFormPassword` | Password input (masked) |
| `ProFormDigit` | Number input with validation |
| `ProFormSelect` | Dropdown (supports `valueEnum`, `options`, or `request`) |
| `ProFormCheckbox` | Single checkbox or checkbox group |
| `ProFormRadio` | Radio group |
| `ProFormSwitch` | Toggle switch |
| `ProFormDatePicker` | Date picker |
| `ProFormDateRangePicker` | Date range picker |
| `ProFormDateTimePicker` | Date + time picker |
| `ProFormTimePicker` | Time-only picker |
| `ProFormUploadButton` / `ProFormUploadDragger` | File upload |
| `ProFormSlider` | Slider input |
| `ProFormRate` | Star rating |
| `ProFormTreeSelect` | Tree-structured dropdown |
| `ProFormCascader` | Cascading dropdown |
| `ProFormSegmented` | Segmented control |
| `ProFormMoney` | Currency input with locale-aware formatting |
| `ProFormDependency` | Conditionally renders fields based on other field values |
| `ProFormList` | Repeating field groups (add/remove rows) |

### Server-loaded select options

```tsx
<ProFormSelect
  name="department"
  label="Department"
  request={async () => {
    const { data } = await getDepartments();
    return data.map((d) => ({ label: d.name, value: d.id }));
  }}
/>
```

### Conditional fields with ProFormDependency

```tsx
<ProFormDependency name={['type']}>
  {({ type }) =>
    type === 'corporate' ? (
      <ProFormText name="taxId" label="Tax ID" rules={[{ required: true }]} />
    ) : null
  }
</ProFormDependency>
```

### Dynamic repeating fields with ProFormList

```tsx
<ProFormList
  name="contacts"
  label="Contacts"
  creatorButtonProps={{ position: 'bottom', creatorButtonText: 'Add Contact' }}
>
  <ProFormGroup>
    <ProFormText name="name" label="Name" width="md" />
    <ProFormText name="phone" label="Phone" width="md" />
  </ProFormGroup>
</ProFormList>
```

---

## ModalForm — form inside a modal

`ModalForm` manages its own open/close state and trigger button — no external `useState` for visibility required.

```tsx
import { ModalForm, ProFormText, ProFormSelect } from '@ant-design/pro-components';

export default function CreateUserButton({ onSuccess }: { onSuccess: () => void }) {
  return (
    <ModalForm
      title="Create User"
      trigger={<Button type="primary">+ New User</Button>}
      modalProps={{ destroyOnClose: true }}
      onFinish={async (values) => {
        await createUser(values);
        message.success('User created');
        onSuccess();
        return true; // return true to close the modal
      }}
    >
      <ProFormText name="name" label="Name" rules={[{ required: true }]} />
      <ProFormSelect name="role" label="Role" valueEnum={{ admin: 'Admin', user: 'User' }} />
    </ModalForm>
  );
}
```

Key props:
- `trigger` — the element that opens the modal (replaces manual `onClick` + `useState`)
- `modalProps.destroyOnClose: true` — resets form state when closed (almost always what you want)
- Return `true` from `onFinish` to close the modal on success; return `false` or throw to keep it open

---

## DrawerForm — form inside a drawer (side panel)

Identical API to `ModalForm`, rendered as a right-side drawer:

```tsx
import { DrawerForm, ProFormText } from '@ant-design/pro-components';

<DrawerForm
  title="Edit User"
  trigger={<Button>Edit</Button>}
  drawerProps={{ destroyOnClose: true }}
  initialValues={record}
  onFinish={async (values) => {
    await updateUser(record.id, values);
    return true;
  }}
>
  <ProFormText name="name" label="Name" rules={[{ required: true }]} />
</DrawerForm>
```

Use `DrawerForm` (not `ModalForm`) when the form has many fields and you want a larger surface that doesn't interrupt the page layout.

---

## StepsForm — multi-step wizard form

`StepsForm` splits a complex form into sequential steps, managing state across them via a central provider.

```tsx
import { StepsForm, ProFormText, ProFormSelect } from '@ant-design/pro-components';

export default function OnboardingWizard() {
  return (
    <StepsForm
      onFinish={async (allValues) => {
        // allValues contains merged data from all steps
        await submitOnboarding(allValues);
        message.success('Onboarding complete!');
      }}
    >
      <StepsForm.StepForm name="basic" title="Basic Info">
        <ProFormText name="name" label="Full Name" rules={[{ required: true }]} />
        <ProFormText name="email" label="Email" rules={[{ required: true, type: 'email' }]} />
      </StepsForm.StepForm>

      <StepsForm.StepForm name="role" title="Role & Permissions">
        <ProFormSelect name="role" label="Role" valueEnum={{ admin: 'Admin', user: 'User' }} />
      </StepsForm.StepForm>

      <StepsForm.StepForm name="confirm" title="Confirm">
        <p>Review and submit your information.</p>
      </StepsForm.StepForm>
    </StepsForm>
  );
}
```

Each `StepForm` validates independently on "Next" — invalid fields block progression. `allValues` on the final `onFinish` is the deep-merged result of all steps.

For a modal wizard, wrap in `StepsForm` with `stepsFormRender`:
```tsx
<StepsForm
  stepsFormRender={(dom, submitter) => (
    <Modal title="Setup Wizard" open={open} footer={submitter}>
      {dom}
    </Modal>
  )}
>
  {/* StepForms */}
</StepsForm>
```

---

## QueryFilter / LightFilter — search form layouts

`ProForm` layouts for compact search bars (same field components, different wrapper):

```tsx
import { QueryFilter, ProFormText, ProFormSelect, ProFormDateRangePicker } from '@ant-design/pro-components';

<QueryFilter
  onFinish={async (values) => {
    setSearchParams(values);
  }}
>
  <ProFormText name="keyword" label="Keyword" />
  <ProFormSelect name="status" label="Status" valueEnum={{ active: 'Active', inactive: 'Inactive' }} />
  <ProFormDateRangePicker name="dateRange" label="Date Range" />
</QueryFilter>
```

`QueryFilter` is collapsible; `LightFilter` shows all filters inline without a dedicated row. Both are commonly used above a `ProTable` with manual `request` control.

---

## ProCard — flexible card layout

`ProCard` extends `antd` Card with built-in split/grid layouts, tabs, and collapsible panels. Use it for dashboard sections, detail page layouts, and card-based grids.

```tsx
import { ProCard } from '@ant-design/pro-components';

// Split layout — left/right panels
<ProCard split="vertical">
  <ProCard title="User Info" colSpan="40%">
    <p>Name: John Doe</p>
  </ProCard>
  <ProCard title="Activity">
    <p>Last login: today</p>
  </ProCard>
</ProCard>
```

### Grid of stat cards

```tsx
<ProCard ghost gutter={16}>
  <ProCard colSpan={6}><Statistic title="Total Users" value={1234} /></ProCard>
  <ProCard colSpan={6}><Statistic title="Active Sessions" value={89} /></ProCard>
  <ProCard colSpan={6}><Statistic title="Revenue" value={45000} prefix="$" /></ProCard>
  <ProCard colSpan={6}><Statistic title="Open Tickets" value={12} /></ProCard>
</ProCard>
```

### Card with tabs

```tsx
<ProCard
  tabs={{
    type: 'card',
    items: [
      { key: 'overview', label: 'Overview', children: <OverviewTab /> },
      { key: 'settings', label: 'Settings', children: <SettingsTab /> },
    ],
  }}
/>
```

`colSpan` follows antd's 24-column grid system (e.g. `6` = 25%, `8` = 33%, `12` = 50%, `24` = 100%).

---

## ProDescriptions — data display grid

`ProDescriptions` is `antd` Descriptions with `valueType`/`valueEnum` support and an optional inline edit mode.

```tsx
import { ProDescriptions } from '@ant-design/pro-components';

<ProDescriptions
  title="User Details"
  dataSource={user}
  columns={[
    { title: 'Name',   dataIndex: 'name' },
    { title: 'Email',  dataIndex: 'email' },
    { title: 'Status', dataIndex: 'status', valueEnum: { active: { text: 'Active', status: 'Success' }, inactive: { text: 'Inactive', status: 'Default' } } },
    { title: 'Role',   dataIndex: 'role',   valueEnum: { admin: 'Admin', user: 'User' } },
    { title: 'Joined', dataIndex: 'createdAt', valueType: 'date' },
  ]}
/>
```

### Editable ProDescriptions

```tsx
<ProDescriptions
  editable={{
    onSave: async (key, record) => {
      await updateUser(user.id, { [key]: record[key] });
    },
  }}
  columns={[
    { title: 'Name', dataIndex: 'name', editable: true },
    { title: 'Email', dataIndex: 'email', editable: false }, // non-editable
  ]}
/>
```

---

## ProList — card-style list with actions

Use `ProList` for card/list hybrid displays where `ProTable` feels too tabular:

```tsx
import { ProList } from '@ant-design/pro-components';

<ProList
  rowKey="id"
  request={async () => {
    const { data } = await getAnnouncements();
    return { data, success: true };
  }}
  metas={{
    title:     { dataIndex: 'title' },
    subTitle:  { dataIndex: 'category', valueEnum: { system: <Tag color="red">System</Tag> } },
    description: { dataIndex: 'summary' },
    avatar:    { dataIndex: 'icon' },
    content:   { render: (_, item) => <span>{item.body}</span> },
    actions:   { render: (_, item) => [<a key="read">Mark Read</a>] },
  }}
/>
```

---

## ProSkeleton — page-level loading placeholders

Use `ProSkeleton` for full-page loading states, not individual spinner components:

```tsx
import { ProSkeleton } from '@ant-design/pro-components';

// While initial data is loading:
if (loading) return <ProSkeleton type="descriptions" />;
if (listLoading) return <ProSkeleton type="list" />;
if (resultLoading) return <ProSkeleton type="result" />;
```

Types: `'list'` | `'descriptions'` | `'result'`.

---

## Common mistakes to avoid

- Importing ProComponents from `antd` — they only exist in `@ant-design/pro-components`.
- Using `antd` `Form` with `antd` inputs when ProForm is available — duplicates boilerplate the project already avoids.
- Forgetting `modalProps={{ destroyOnClose: true }}` on `ModalForm`/`DrawerForm` — form state persists across opens and confuses users.
- Not returning `true` from `ModalForm`/`DrawerForm` `onFinish` — the modal won't close on success.
- Using `antd` `Steps` + `Form` manually for wizards instead of `StepsForm` — you lose cross-step state management.
- Defining `ProFormSelect` options as static `options` array when the list comes from an API — use the `request` prop instead to get loading/error handling for free.
- Using `antd` `Descriptions` for record detail pages — `ProDescriptions` gives `valueType`/`valueEnum` and optional inline editing at zero extra cost.
