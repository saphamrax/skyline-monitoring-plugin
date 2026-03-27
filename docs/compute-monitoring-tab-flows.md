# Compute Monitoring Tab Flows

## Scope
This document describes runtime flows for the **Compute -> Monitoring** tab, from page entry to chart updates and error handling.

## Flow 1: Page Entry and Instance Loading
1. User navigates to `/compute/monitoring` or `/compute/monitoring-admin`.
2. `ComputeMonitoring` mounts and creates `InstanceMonitorStore`.
3. `fetchInstances()` calls `store.getInstances(projectId?)`.
4. Store sends `GET monitoring/instances` via `skylineClient.monitoring.listInstances`.
5. Backend resolves effective project scope and queries Prometheus `libvirt_domain_openstack_info`.
6. Instance list is returned and mapped to dropdown options (`instance_name (instance_id)`).
7. UI shows dropdown ready state (or warning alert if request fails).

```mermaid
sequenceDiagram
  participant U as User
  participant P as ComputeMonitoring
  participant S as InstanceMonitorStore
  participant API as FastAPI
  participant PR as Prometheus

  U->>P: Open Monitoring page
  P->>S: getInstances(projectId?)
  S->>API: GET /monitoring/instances
  API->>PR: query(libvirt_domain_openstack_info{...})
  PR-->>API: instance label series
  API-->>S: MonitoringInstancesResponse
  S-->>P: instances[]
  P-->>U: Dropdown populated
```

## Flow 2: Selecting an Instance and Initial Metrics Fetch
1. User selects one instance in dropdown.
2. `ComputeMonitoring` updates `selectedInstanceId`.
3. It renders `Monitor` (`MonitorTab`) with `detail.id = selectedInstanceId`.
4. `MonitorTab.initAndFetch()` sets store selected IDs and calls `getChartData()`.
5. Store computes request params:
   - `instance_ids`
   - `start` and `end` from `currentRange`
   - `step` from `interval`
6. Store sends `GET /monitoring/instances/metrics`.
7. Backend:
   - normalizes range and step
   - builds PromQL for all 8 metrics
   - executes Prometheus `query_range` for each metric
8. Store writes returned series into `metrics` object.
9. UI converts series to chart points and renders 8 metric cards.

## Flow 3: Changing Time Range
### Quick range selection (`1h`, `6h`, `24h`, `7d`)
1. User picks quick range in the first selector.
2. `MonitorTab.onRangeTypeChange()` maps selection to hours and updates range.
3. Calls `store.handleRangePickerChange([start, end])`.
4. `MonitorBase` updates:
   - `currentRange`
   - `interval` reset to best interval for new range
5. `getChartData()` is triggered.
6. Metrics are re-fetched and charts re-rendered.

### Custom range selection
1. User picks a custom start/end in `RangePicker`.
2. `MonitorTab.onRangeChange()` sets range mode to `custom`.
3. Calls `store.handleRangePickerChange(dates)`.
4. Same refresh path as quick ranges.

## Flow 4: Changing Step (Interval)
1. User changes step selector (e.g. 10s, 60s, 300s options depending on range).
2. `MonitorTab.onStepChange()` calls `store.handleIntervalChange(value)`.
3. `MonitorBase` updates `interval` and triggers `getChartData()`.
4. Backend query uses the new `step`.
5. Charts refresh with new sampling density.

## Flow 5: Data Transformation and Rendering
1. Store keeps raw series per metric (`[{ metric, values }]`).
2. `seriesToChartData()` flattens Prometheus values into `{ x, y, name }` points.
3. For per-device metrics (network and IOPS), series names include target device.
4. For byte-rate metrics, UI computes best display unit (`B/s`, `KB/s`, `MB/s`, ...).
5. `MetricCard` renders BizCharts `Line` chart for each metric card.

## Flow 6: Access Control and Tenancy
- User scope:
  - Backend enforces `project_id == profile.project.id`.
  - Cross-project requests are rejected with `403`.
- Admin/system-reader scope:
  - Can query specific `project_id`.
  - If `project_id` omitted, backend uses current profile project.

## Flow 7: Error Handling
- Instance list errors:
  - Caught in `ComputeMonitoring.fetchInstances()`
  - shown via warning `Alert` ("Failed to load instances")
- Metrics errors:
  - caught in `MonitorTab` fetch/range/step handlers
  - shown via warning `Alert` ("Failed to load monitoring data")
- Backend validation errors:
  - invalid range (`start >= end`) -> `400`
  - window > 7 days -> `400`
  - empty `instance_ids` -> `400`

## Key API Contracts
- `GET /monitoring/instances` -> `{ instances: MonitoringInstance[] }`
- `GET /monitoring/instances/metrics` -> `{ data: MonitoringMetricsData }`
- `MonitoringMetricsData` contains:
  - `start`, `end`, `step`
  - metric arrays for CPU, memory, network rx/tx, disk read/write, read/write IOPS

## Operational Notes
- The current implementation executes 8 Prometheus range queries per refresh.
- UI does not auto-refresh on timer in this tab; refresh is user-driven by interaction.
- The page wrapper uses internal scroll (`overflowY: auto`) to work with global layout overflow constraints.
