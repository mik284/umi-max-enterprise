# Ant Design Charts — Dashboard Visualization

Ant Design Charts (`@ant-design/charts`) is the official React charting library for Umi Max / Ant Design Pro projects, built on AntV's G2 engine. Use it for all dashboard visualizations — **do not reach for Chart.js, Recharts, or ECharts** when this library is already in scope.

Docs: https://ant-design-charts.antgroup.com/en
Examples gallery: https://ant-design-charts.antgroup.com/en/examples

## Install

```bash
npm install @ant-design/charts
```

## Critical rule: container must have explicit dimensions

Every chart component needs a parent with an explicit width **and** height. Without this, the chart renders as 0×0.

```tsx
// Correct:
<div style={{ height: 300 }}>
  <Line {...config} />
</div>

// In a ProCard:
<ProCard style={{ height: 300 }}>
  <Column {...config} />
</ProCard>
```

---

## Statistical Charts — quick reference

### Line — time series / trend

```tsx
import { Line } from '@ant-design/charts';

const config = {
  data: [
    { month: 'Jan', revenue: 4200 },
    { month: 'Feb', revenue: 5800 },
    { month: 'Mar', revenue: 3900 },
  ],
  xField: 'month',
  yField: 'revenue',
  smooth: true,          // curved line
  point: { size: 4 },   // show data points
  tooltip: { field: 'revenue', valueFormatter: (v: number) => `$${v.toLocaleString()}` },
};

<div style={{ height: 280 }}><Line {...config} /></div>
```

For multiple series (e.g. revenue vs. expenses), add a `colorField` and pass data with a category column:

```tsx
const config = {
  data: multiSeriesData,  // [{ month, value, type }]
  xField: 'month',
  yField: 'value',
  colorField: 'type',    // groups lines by category
};
```

---

### Column — vertical bar chart (comparison)

```tsx
import { Column } from '@ant-design/charts';

const config = {
  data: [
    { category: 'Q1', sales: 38000 },
    { category: 'Q2', sales: 52000 },
    { category: 'Q3', sales: 61000 },
    { category: 'Q4', sales: 45000 },
  ],
  xField: 'category',
  yField: 'sales',
  label: { position: 'top' },
  style: { radius: [4, 4, 0, 0] }, // rounded top corners
};
```

**Column** = vertical bars (categories on X axis). **Bar** = horizontal bars (categories on Y axis). Use Column for time-based data; Bar for ranked lists.

---

### Bar — horizontal bar chart (ranked comparison)

```tsx
import { Bar } from '@ant-design/charts';

const config = {
  data: [
    { region: 'Nairobi', revenue: 92000 },
    { region: 'Mombasa', revenue: 67000 },
    { region: 'Kisumu',  revenue: 43000 },
  ],
  xField: 'revenue',
  yField: 'region',
  // Note: xField/yField are swapped vs. Column
};
```

---

### Area — filled line chart (volume / cumulative)

```tsx
import { Area } from '@ant-design/charts';

const config = {
  data,
  xField: 'date',
  yField: 'count',
  style: { fill: 'linear-gradient(-90deg, white 0%, #1677ff 100%)' },
};
```

Stacked area (multiple series):

```tsx
const config = {
  data: stackedData, // [{ date, value, category }]
  xField: 'date',
  yField: 'value',
  colorField: 'category',
  stack: true,
};
```

---

### Pie / Donut — part-to-whole

```tsx
import { Pie } from '@ant-design/charts';

const config = {
  data: [
    { type: 'Admin',   value: 12 },
    { type: 'Manager', value: 34 },
    { type: 'User',    value: 89 },
  ],
  angleField: 'value',
  colorField: 'type',
  // Donut variant:
  innerRadius: 0.6,
  label: {
    text: (d: any) => `${d.type}: ${d.value}`,
    style: { fontWeight: 'bold' },
  },
  legend: { color: { position: 'bottom', layout: { justifyContent: 'center' } } },
};
```

---

### DualAxes — column + line on two Y axes

Use for KPI dashboards showing volume (column) and rate (line) together:

```tsx
import { DualAxes } from '@ant-design/charts';

const config = {
  data: [
    { month: 'Jan', orders: 320, rate: 0.82 },
    { month: 'Feb', orders: 540, rate: 0.78 },
    { month: 'Mar', orders: 410, rate: 0.91 },
  ],
  xField: 'month',
  children: [
    { type: 'interval', yField: 'orders' },           // column
    { type: 'line',     yField: 'rate', style: { lineWidth: 2 }, axis: { y: { position: 'right' } } }, // line on right Y
  ],
};
```

---

### Gauge — single KPI performance indicator

```tsx
import { Gauge } from '@ant-design/charts';

const config = {
  data: { target: 75, total: 100, name: 'Completion', thresholds: [50, 75, 100] },
  scale: { color: { range: ['#F4664A', '#FAAD14', '#30BF78'] } },
  legend: false,
};
```

---

### Radar — multi-dimensional comparison

```tsx
import { Radar } from '@ant-design/charts';

const config = {
  data: [
    { dimension: 'Speed',      score: 80 },
    { dimension: 'Accuracy',   score: 95 },
    { dimension: 'Efficiency', score: 70 },
    { dimension: 'Quality',    score: 88 },
    { dimension: 'Support',    score: 60 },
  ],
  xField: 'dimension',
  yField: 'score',
  area: {},
};
```

---

### Funnel — conversion pipeline

```tsx
import { Funnel } from '@ant-design/charts';

const config = {
  data: [
    { stage: 'Leads',    count: 5000 },
    { stage: 'Qualified',count: 2200 },
    { stage: 'Proposals',count: 900  },
    { stage: 'Closed',   count: 320  },
  ],
  xField: 'stage',
  yField: 'count',
  label: { text: (d: any) => `${d.stage}: ${d.count}` },
};
```

---

### Heatmap — activity calendar / correlation matrix

```tsx
import { Heatmap } from '@ant-design/charts';

const config = {
  data: heatmapData, // [{ week: 'Mon', hour: '08:00', value: 12 }]
  xField: 'hour',
  yField: 'week',
  colorField: 'value',
  style: { inset: 1, radius: 2 },
};
```

---

### Scatter — distribution / correlation

```tsx
import { Scatter } from '@ant-design/charts';

const config = {
  data,
  xField: 'age',
  yField: 'salary',
  colorField: 'department',
  sizeField: 'experience',  // bubble chart variant
};
```

---

### Waterfall — cumulative change breakdown

```tsx
import { Waterfall } from '@ant-design/charts';

const config = {
  data: [
    { category: 'Starting Balance', value: 10000 },
    { category: 'Revenue',          value: 4500 },
    { category: 'Operating Costs',  value: -2200 },
    { category: 'Tax',              value: -800 },
    { category: 'Net Balance',      value: 11500 },
  ],
  xField: 'category',
  yField: 'value',
  total: { label: 'Net Balance' },
};
```

---

### Treemap — hierarchical proportion

```tsx
import { Treemap } from '@ant-design/charts';

const config = {
  data: {
    name: 'root',
    children: [
      { name: 'Sales',   value: 55000 },
      { name: 'Support', value: 23000 },
      { name: 'R&D',     value: 41000 },
      { name: 'Ops',     value: 18000 },
    ],
  },
  colorField: 'name',
};
```

---

## Tiny charts — sparklines for KPI cards

Tiny charts are miniature versions for embedding inside stat cards:

```tsx
import { TinyLine, TinyArea, TinyColumn } from '@ant-design/charts';
import { Card, Statistic } from 'antd';

<Card>
  <Statistic title="Monthly Revenue" value={93500} prefix="$" />
  <div style={{ height: 60, marginTop: 8 }}>
    <TinyArea
      data={[40, 55, 38, 71, 60, 82, 93]}
      smooth
      style={{ fill: 'rgba(22, 119, 255, 0.15)', stroke: '#1677ff', lineWidth: 2 }}
    />
  </div>
</Card>
```

| Component | Use for |
|---|---|
| `TinyLine` | Trend sparkline |
| `TinyArea` | Filled trend sparkline |
| `TinyColumn` | Miniature bar chart |

---

## Relationship / Graph charts

For org charts, mind maps, flowcharts, and network graphs:

```tsx
import { OrganizationChart } from '@ant-design/charts';

const config = {
  data: {
    id: '1',
    label: 'CEO',
    children: [
      { id: '2', label: 'CTO', children: [{ id: '4', label: 'Dev Lead' }] },
      { id: '3', label: 'CFO' },
    ],
  },
};
```

Available: `OrganizationChart`, `MindMap`, `Flowchart`, `NetworkGraph`, `IndentedTree`, `Dendrogram`.

---

## Wiring charts to ProCard — dashboard layout pattern

```tsx
import { ProCard } from '@ant-design/pro-components';
import { Line, Column } from '@ant-design/charts';

export default function DashboardPage() {
  return (
    <ProCard ghost gutter={[16, 16]}>
      {/* Top row: KPI stats */}
      <ProCard ghost gutter={16}>
        <ProCard colSpan={6}><Statistic title="Users" value={1234} /></ProCard>
        <ProCard colSpan={6}><Statistic title="Revenue" value={93500} prefix="$" /></ProCard>
      </ProCard>

      {/* Bottom row: charts */}
      <ProCard gutter={16}>
        <ProCard colSpan={16} title="Revenue Trend" style={{ height: 350 }}>
          <Line data={revenueData} xField="month" yField="value" smooth />
        </ProCard>
        <ProCard colSpan={8} title="By Category" style={{ height: 350 }}>
          <Pie data={categoryData} angleField="value" colorField="type" innerRadius={0.6} />
        </ProCard>
      </ProCard>
    </ProCard>
  );
}
```

---

## Dynamic data updates

To update chart data without remounting, use state — the chart re-renders when `data` changes:

```tsx
const [chartData, setChartData] = useState(initialData);

useEffect(() => {
  const timer = setInterval(async () => {
    const fresh = await fetchChartData();
    setChartData(fresh);
  }, 5000);
  return () => clearInterval(timer);
}, []);

<Line data={chartData} xField="time" yField="value" />
```

---

## Theming — match antd ConfigProvider

Use the `theme` prop to align charts with your antd theme colors:

```tsx
<Line
  data={data}
  xField="month"
  yField="value"
  style={{ stroke: '#1677ff' }}  // match colorPrimary
  axis={{
    x: { style: { labelFontFamily: 'Inter, sans-serif' } },
    y: { style: { labelFontFamily: 'Inter, sans-serif' } },
  }}
/>
```

---

## Common chart type selection guide

| Use case | Chart |
|---|---|
| Trend over time (single metric) | Line or Area |
| Trend over time (multiple metrics) | Multi-series Line |
| Category comparison (vertical) | Column |
| Category comparison (ranked, horizontal) | Bar |
| Volume + rate on same chart | DualAxes |
| Part-to-whole proportion | Pie (≤5 categories) or Treemap (many) |
| Single KPI vs. target | Gauge |
| Multi-dimension profile comparison | Radar |
| Conversion funnel | Funnel |
| Activity/density matrix | Heatmap |
| Distribution / correlation | Scatter |
| Cumulative change breakdown | Waterfall |
| Sparkline inside a KPI card | TinyLine / TinyArea / TinyColumn |
| Org structure / hierarchy | OrganizationChart / MindMap |

---

## Common mistakes to avoid

- Not giving the chart container an explicit height — chart renders invisibly.
- Reaching for Chart.js or Recharts when `@ant-design/charts` is available — inconsistent with antd design system.
- Passing raw API response directly as `data` without transforming field names — the chart silently shows empty when `xField`/`yField` don't match property names.
- Using `Column` when you want horizontal bars (use `Bar`) or vice versa.
- Rendering charts with empty `data: []` without a loading guard — shows a broken empty state instead of a skeleton.
- Forgetting that `colorField` is what creates multi-series grouping; without it, all data is treated as one series.
