# Ant Design Components (antd) — Enterprise Patterns

This file covers key `antd` components most commonly needed in enterprise Umi Max apps. For form-heavy pages, prefer `ProForm` (see `pro-components.md`); use raw `antd` Form only when ProForm's abstractions are insufficient. For data tables, use `ProTable` (see `pro-table.md`).

## App wrapper — required for imperative APIs

Always wrap your app in `<App>` and consume `App.useApp()` to call `message`, `modal`, and `notification` imperatively:

```tsx
// src/app.tsx
import { App } from 'antd';
export function rootContainer(container: React.ReactNode) {
  return <App>{container}</App>;
}
```

```tsx
// Inside any component:
const { message, modal, notification } = App.useApp();

const handleDelete = () => {
  modal.confirm({
    title: 'Delete this record?',
    content: 'This action cannot be undone.',
    onOk: async () => {
      await deleteRecord(id);
      message.success('Record deleted');
    },
  });
};
```

**Never** call `message.success(...)` as a static module import — it bypasses the App context and loses theme/dark mode.

---

## ConfigProvider — theming and locale

```tsx
// src/app.tsx
import { ConfigProvider, App } from 'antd';
import enUS from 'antd/locale/en_US';

export function rootContainer(container: React.ReactNode) {
  return (
    <ConfigProvider
      locale={enUS}
      theme={{
        token: {
          colorPrimary: '#1677ff',
          borderRadius: 6,
          fontFamily: 'Inter, -apple-system, sans-serif',
        },
        components: {
          Button: { borderRadius: 4 },
        },
      }}
    >
      <App>{container}</App>
    </ConfigProvider>
  );
}
```

Do **not** override antd styles with raw CSS class selectors (e.g. `.ant-btn`) — they break on version upgrades and miss dark mode. Use design tokens in `ConfigProvider`.

---

## Form — when to use antd Form directly

Use raw `antd` Form only when ProForm's abstractions are insufficient. For standard CRUD forms, use `ProForm` from `@ant-design/pro-components`.

```tsx
const [form] = Form.useForm();

form.resetFields();
form.setFieldsValue({ name: 'Alice', role: 'admin' });
await form.validateFields(); // throws if invalid
```

### Dynamic field lists — Form.List

```tsx
<Form.List name="contacts">
  {(fields, { add, remove }) => (
    <>
      {fields.map((field) => (
        <Space key={field.key}>
          <Form.Item {...field} name={[field.name, 'name']} rules={[{ required: true }]}>
            <Input placeholder="Name" />
          </Form.Item>
          <MinusCircleOutlined onClick={() => remove(field.name)} />
        </Space>
      ))}
      <Button type="dashed" onClick={() => add()}>+ Add</Button>
    </>
  )}
</Form.List>
```

### Conditional fields — Form.Item shouldUpdate

```tsx
<Form.Item shouldUpdate={(prev, cur) => prev.type !== cur.type}>
  {({ getFieldValue }) =>
    getFieldValue('type') === 'corporate' ? (
      <Form.Item name="taxId" label="Tax ID" rules={[{ required: true }]}>
        <Input />
      </Form.Item>
    ) : null
  }
</Form.Item>
```

---

## Upload — file handling

### Standard upload with auth header

```tsx
<Upload
  action="/api/upload"
  headers={{ Authorization: `Bearer ${getToken()}` }}
  accept=".pdf,.doc,.docx"
  maxCount={5}
  onChange={({ fileList }) => setFiles(fileList)}
>
  <Button icon={<UploadOutlined />}>Select Files</Button>
</Upload>
```

### Custom request (presigned URL / S3)

```tsx
<Upload
  customRequest={async ({ file, onSuccess, onError, onProgress }) => {
    try {
      const { uploadUrl } = await getPresignedUrl((file as File).name);
      await axios.put(uploadUrl, file, {
        onUploadProgress: (e) => onProgress?.({ percent: (e.loaded / e.total!) * 100 }),
      });
      onSuccess?.({});
    } catch (err) { onError?.(err as Error); }
  }}
>
  <Button icon={<UploadOutlined />}>Upload</Button>
</Upload>
```

### Drag-and-drop dragger

```tsx
<Upload.Dragger multiple action="/api/upload" headers={{ Authorization: `Bearer ${getToken()}` }}>
  <p className="ant-upload-drag-icon"><InboxOutlined /></p>
  <p>Click or drag files here to upload</p>
</Upload.Dragger>
```

---

## Modal and Drawer

### Modal with form

Prefer `ModalForm` from `@ant-design/pro-components` for simple cases. Use raw Modal when you need custom footer logic:

```tsx
<Modal
  title="Edit Record"
  open={open}
  onOk={() => form.submit()}
  onCancel={() => { setOpen(false); form.resetFields(); }}
  confirmLoading={loading}
  destroyOnClose
>
  <Form form={form} layout="vertical" onFinish={handleSubmit}>
    <Form.Item name="name" label="Name" rules={[{ required: true }]}><Input /></Form.Item>
  </Form>
</Modal>
```

Always set `destroyOnClose` to reset form state between opens. (antd 5.25+ also accepts `destroyOnHidden` as the newer name for the same behavior — `destroyOnClose` is deprecated in antd v6 but still works throughout v5; use whichever convention the rest of the project already uses.)

### Drawer for detail / edit panels

```tsx
<Drawer
  title="User Details"
  width={640}
  open={open}
  onClose={() => setOpen(false)}
  extra={<Button type="primary" onClick={() => form.submit()}>Save</Button>}
  destroyOnClose
>
  {/* form or descriptions */}
</Drawer>
```

---

## Notification and Message

Both via `App.useApp()`:

```tsx
const { message, notification } = App.useApp();

// Lightweight, auto-dismissing:
message.success('Saved successfully');
message.error('Failed to save');
message.loading('Saving...', 0); // 0 = stays until closed

// Rich, closeable, top-right:
notification.success({ message: 'Import complete', description: '1,234 records imported.', duration: 5 });
notification.error({ message: 'API Error', description: error.message, duration: 0 });
```

Convention: `message` for transient confirmations; `notification` for events with a description.

---

## Table — when to use over ProTable

Use raw `antd` Table for read-only comparison tables, embedded sub-tables, or when you need full control of `rowSelection`:

```tsx
<Table
  rowKey="id"
  dataSource={data}
  loading={loading}
  pagination={{ total, pageSize: 20, onChange: fetchPage }}
  rowSelection={{ selectedRowKeys, onChange: setSelectedRowKeys }}
  columns={[
    { title: 'Name', dataIndex: 'name', sorter: true },
    { title: 'Status', dataIndex: 'status', render: (v) => <Tag>{v}</Tag> },
  ]}
  onChange={(pagination, filters, sorter) => {
    fetchData({ page: pagination.current, sort: (sorter as any).field });
  }}
/>
```

For search + pagination + CRUD actions, always use `ProTable`.

---

## Statistic and Card — KPI dashboard cards

```tsx
import { Card, Row, Col, Statistic } from 'antd';
import { ArrowUpOutlined } from '@ant-design/icons';

<Row gutter={[16, 16]}>
  <Col xs={24} sm={12} md={6}>
    <Card>
      <Statistic
        title="Total Revenue"
        value={93500}
        precision={2}
        prefix="$"
        valueStyle={{ color: '#3f8600' }}
        suffix={<ArrowUpOutlined />}
      />
    </Card>
  </Col>
</Row>
```

Pair with `@ant-design/charts` Tiny charts as sparklines inside KPI cards — see `charts.md`.

---

## Typography — consistent text

```tsx
import { Typography } from 'antd';
const { Title, Text, Paragraph, Link } = Typography;

<Title level={2}>Page Heading</Title>
<Text type="secondary">Helper text</Text>
<Text type="danger">Error message</Text>
<Text strong copyable>Copyable API Key: abc123</Text>
<Paragraph ellipsis={{ rows: 2, expandable: true }}>Long text...</Paragraph>
```

Use `<Text type="secondary">` instead of raw grey CSS — it respects theme and dark mode.

---

## Space, Divider, Row/Col — layout helpers

```tsx
// Inline action groups:
<Space>
  <Button>Edit</Button>
  <Button danger>Delete</Button>
</Space>

// Vertical stacking:
<Space direction="vertical" size={16} style={{ width: '100%' }}>
  <ProCard>Section A</ProCard>
  <ProCard>Section B</ProCard>
</Space>

// Responsive grid:
<Row gutter={[16, 16]}>
  <Col xs={24} md={12} lg={8}>...</Col>
</Row>
```

---

## Result — success/error/empty pages

```tsx
<Result
  status="success"
  title="Onboarding Complete!"
  subTitle="The user has been configured and notified."
  extra={[<Button type="primary" key="go" onClick={() => history.push('/dashboard')}>Go to Dashboard</Button>]}
/>

// 403 / 404 (also handled by Umi Max layout plugin automatically):
<Result status="403" title="403" subTitle="You don't have access to this page." />
```

---

## Empty — empty state

```tsx
{data.length === 0 && (
  <Empty description="No records found" image={Empty.PRESENTED_IMAGE_SIMPLE}>
    <Button type="primary" onClick={handleCreate}>Create First Record</Button>
  </Empty>
)}
```

---

## Common mistakes to avoid

- Calling `message.success()` as a static import — loses theme and dark mode; use `App.useApp()`.
- Overriding antd styles with `.ant-*` CSS selectors — use `ConfigProvider` design tokens.
- Not setting `destroyOnClose` (or `destroyOnHidden` in antd 5.25+) on `Modal`/`Drawer` with forms — state leaks between opens.
- Using `antd` Form when `ProForm` is available — duplicates layout/submission boilerplate.
- Using `antd` Table for CRUD list pages when `ProTable` handles search/pagination automatically.
