# Compute Monitoring Tab Architecture

## Scope
This document describes the architecture of the **Compute -> Monitoring** tab (`/compute/monitoring` and `/compute/monitoring-admin`), including frontend layering, backend APIs, and permission boundaries.

## High-Level Components
- **Navigation and routing**
  - Menu entries are declared in:
    - `skyline-console/src/layouts/menu.jsx`
    - `skyline-console/src/layouts/admin-menu.jsx`
  - Routes are declared in:
    - `skyline-console/src/pages/compute/routes/index.js`
  - Page container:
    - `skyline-console/src/pages/compute/containers/Monitoring/index.jsx`

- **Monitoring chart UI**
  - The compute monitoring page reuses the instance detail monitor component:
    - `skyline-console/src/pages/compute/containers/Instance/Detail/Monitor/index.jsx`
  - It renders 8 metric cards:
    - `cpu`, `memory`, `network_rx`, `network_tx`, `disk_read`, `disk_write`, `disk_read_iops`, `disk_write_iops`

- **State and data access**
  - Main store:
    - `skyline-console/src/stores/prometheus/instance-monitor.js`
  - Shared monitoring base behavior:
    - `skyline-console/src/stores/prometheus/monitor-base.js`
  - API client resource mapping:
    - `skyline-console/src/client/skyline/index.js`

- **Backend API layer**
  - Endpoints and query composition:
    - `skyline-apiserver/skyline_apiserver/api/v1/prometheus.py`
  - Response schemas:
    - `skyline-apiserver/skyline_apiserver/schemas/prometheus.py`

## Frontend Architecture

### 1) Page Container (`ComputeMonitoring`)
`ComputeMonitoring` is responsible for instance selection UX and delegates chart rendering.

Responsibilities:
- create `InstanceMonitorStore`
- fetch instance list on mount
- keep `selectedInstanceId` in local component state
- pass selected instance into `Monitor` via `detail={{ id: selectedInstanceId }}`
- clear store data on unmount (`clearData` from base store chain)

Key behavior:
- `isAdminPage` controls whether `project_id` is sent for instance list requests
- shows an error alert if instance list loading fails
- shows `Empty` state until an instance is selected

### 2) Reused Monitor Tab Component (`MonitorTab`)
`MonitorTab` owns time range / step controls and chart rendering.

Responsibilities:
- initialize selected instance IDs in store
- trigger metrics fetch on mount and when instance ID changes
- expose quick ranges (`1h`, `6h`, `24h`, `7d`, `custom`)
- support custom range via `RangePicker`
- support interval(step) selector based on computed interval options
- convert backend time-series to BizCharts line-series data
- apply human-readable byte units for throughput metrics

### 3) Store Layer (`InstanceMonitorStore`)
`InstanceMonitorStore` extends `MonitorBase` and encapsulates monitoring domain data.

Core state:
- `instances`: available monitored instances
- `selectedInstanceIds`
- `metrics`: object keyed by metric names
- loading flags: `loadingInstances`, `loadingMetrics`
- `lastQueryMeta`: normalized backend query window (`start`, `end`, `step`)

Core methods:
- `getInstances(projectId?)` -> calls `monitoring.listInstances`
- `getMetricsForInstances({ instanceIds, projectId? })` -> calls `monitoring.listMetrics`
- `getChartData()` -> convenience wrapper using `selectedInstanceIds`

### 4) Shared Monitoring Base (`MonitorBase`)
`MonitorBase` provides reusable behavior for all monitoring stores:
- `currentRange` default (last one hour)
- `interval`
- computed `intervals` from current range
- handlers:
  - `handleRangePickerChange`
  - `handleIntervalChange`
- both handlers trigger `getChartData()` to refresh charts

## Backend Architecture

### Endpoints used by Monitoring Tab
- `GET /api/openstack/monitoring/instances`
  - returns `MonitoringInstancesResponse`
- `GET /api/openstack/monitoring/instances/metrics`
  - accepts:
    - `instance_ids` (comma-separated)
    - `start`, `end`, `step`
    - optional `project_id`
  - returns `MonitoringMetricsResponse`

### Query execution strategy
In `prometheus.py`, backend:
1. validates and normalizes query window (`_normalize_window`)
2. resolves effective project scope (`_get_effective_project_id`)
3. builds Prometheus label matchers from project + instance IDs
4. composes metric-specific PromQL expressions (`_instance_metric_queries`)
5. executes one Prometheus `query_range` request per metric
6. converts each metric response into `MonitoringMetricSeries`
7. assembles final typed `MonitoringMetricsResponse`

### Security and tenancy boundaries
- Non-admin users are locked to their own project.
- Admin/system-reader can query another project by providing `project_id`.
- Invalid cross-project access returns `403`.

## Layered Dependency View
```mermaid
flowchart TD
  A[Menu + Route] --> B[ComputeMonitoring page]
  B --> C[MonitorTab reused component]
  B --> D[InstanceMonitorStore]
  C --> D
  D --> E[SkylineClient.monitoring resource]
  E --> F[FastAPI prometheus monitoring endpoints]
  F --> G[Prometheus query/query_range APIs]
```

## Design Notes
- The architecture intentionally reuses existing monitor rendering to reduce duplication.
- API is server-side normalized for time window and step to protect Prometheus and ensure stable query sizes.
- Store-centric state keeps UI components relatively thin and focused on view concerns.
