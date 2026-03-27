# Compute Monitoring Tab (Instance Dropdown)

## Detailed Documentation
- Architecture: `docs/compute-monitoring-tab-architecture.md`
- Runtime flows: `docs/compute-monitoring-tab-flows.md`

## Summary
This change adds a dedicated **Monitoring** entry under the **Compute** navigation. Users can select an instance by **instance name** via a dropdown and view the same monitoring charts previously available inside **Instance Detail -> Monitoring**.

Additionally, the new page’s scroll behavior was fixed to work correctly with the app layout (the layout uses a global `overflow: hidden` container).

## What changed
- **Compute -> Monitoring** added to the sidebar navigation (user + admin).
- **New route** under the Compute module:
  - `/compute/monitoring`
  - `/compute/monitoring-admin`
- **New page component** with:
  - an instance dropdown (label: `instance_name (instance_id)`)
  - chart rendering by reusing `Instance/Detail/Monitor`
  - scroll enabled by using a scrollable wrapper
- **Build portability fix** for local image builds on macOS:
  - replaced `grep -P` with `grep -E` in `skyline-apiserver/Makefile` (macOS default `grep` doesn’t support `-P`).

## Files
- `skyline-console/src/layouts/menu.jsx`
- `skyline-console/src/layouts/admin-menu.jsx`
- `skyline-console/src/pages/compute/routes/index.js`
- `skyline-console/src/pages/compute/containers/Monitoring/index.jsx` (new)
- `skyline-apiserver/Makefile` (grep portability fix)

## How to test
1. Open the console UI.
2. Navigate to **Compute -> Monitoring**.
3. Select an instance from the dropdown.
4. Confirm:
   - monitoring charts load
   - the page can scroll

