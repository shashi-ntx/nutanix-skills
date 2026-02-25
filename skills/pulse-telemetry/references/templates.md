# Templates

Copy-paste templates for all telemetry files. Replace placeholder values with your project's actual names.

## General Principles

Adapt templates to fit the code — don't copy them blindly. These templates show the full pattern for cases where every piece is needed. Before using one, check whether each part is actually required:

- **Don't add wrapper functions or components unless they serve a real purpose.** For example, Template 6a splits a page into two functions so the inner one can call `useTelemetry()`. If you don't need `useTelemetry()`, skip the wrapper and inline the JSX directly inside `<TelemetryProvider>`.
- **Don't add imports, files, or abstractions that aren't needed** for the specific case you're implementing.
- **Match the style and complexity of the existing codebase.** If the file you're editing is simple, keep your addition simple.

The goal is working, minimal code — not maximum template fidelity.

## 1. Constants File

```typescript
// src/utils/telemetry/constants.ts

export const FEAT_NAME = {
  // Add one entry per feature area
  FEATURE_A: 'feature_a',
  FEATURE_B: 'feature_b',
} as const

export const PAGE_SECTION = {
  // Add one entry per page or major section
  FEATURE_A_LIST: 'feature_a_list',
  FEATURE_A_DETAILS: 'feature_a_details',
  FEATURE_B_DASHBOARD: 'feature_b_dashboard',
} as const

export const SUB_PAGE_SECTION = {
  // Add one entry per region within a page
  LIST_VIEW: 'list_view',
  HEADER_ACTIONS: 'header_actions',
  FILTER_PANEL: 'filter_panel',
  SIDE_PANEL: 'side_panel',
  MODAL_HEADER: 'modal_header',
  MODAL_FOOTER: 'modal_footer',
  // Nested sections (for pages with distinct sub-areas)
  // SECTION: {
  //   SUMMARY: 'summary_section',
  //   SETTINGS: 'settings_section',
  // },
} as const
```

## 2. Per-Feature Config File (Config-Driven)

```typescript
// src/utils/telemetry/data/<feature>.ts

import { mapDataToEventMap } from '@nutanix-ui/pulse-telemetry'
import type { TelemetryConfigData, TelemetryEventMap } from '@nutanix-ui/pulse-telemetry'
import { FEAT_NAME, PAGE_SECTION, SUB_PAGE_SECTION } from '../constants'

// Group buttons that share a subPageSection
const headerActionsData = {
  'action-a': 'Action A',
  'action-b': 'Action B',
  delete: 'Delete',
}

// Export shared events if another feature reuses them
export const commonFeatureEvents: TelemetryEventMap = {
  ...mapDataToEventMap(headerActionsData, { subPageSection: SUB_PAGE_SECTION.HEADER_ACTIONS }),
  filters_button: {
    actionName: 'Filters',
    subPageSection: SUB_PAGE_SECTION.LIST_VIEW,
  },
}

const telemetryData: TelemetryConfigData = {
  defaults: {
    featName: FEAT_NAME.FEATURE_A,
    pageSection: PAGE_SECTION.FEATURE_A_LIST,
    // Add regexList if dynamic data-test values exist
    // regexList: [/entity_name_/],
  },
  eventMap: {
    ...commonFeatureEvents,
    // Add feature-specific entries
    // entity_name_: {
    //   actionName: 'Entity Name',
    //   subPageSection: SUB_PAGE_SECTION.LIST_VIEW,
    // },
  },
}

export default telemetryData
```

## 3. Config Aggregation File

```typescript
// src/utils/telemetry/data/index.ts

import { TelemetryConfigObj } from '@nutanix-ui/pulse-telemetry'
import featureAList from './featureA/list'
import featureADetails from './featureA/details'
import featureB from './featureB'

// Keys MUST match data-telemetry attribute values in JSX
export const telemetryConfig: TelemetryConfigObj = {
  feature_a_list_view: featureAList,
  feature_a_details_modal: featureADetails,
  feature_b_page: featureB,
}
```

## 4. Telemetry Index File (React-Only)

```typescript
// src/utils/telemetry/index.ts

export { telemetryConfig } from './data'
export * from './constants'
```

## 5. Telemetry Index File (Hybrid React + Non-React)

```typescript
// src/utils/telemetry/index.ts

import {
  ACTION_TYPE,
  ClickstreamArgs,
  PRODUCT_TYPE,
  TelemetryManager,
} from '@nutanix-ui/pulse-telemetry'
import packageJson from '../../../package.json'
import { telemetryConfig } from './data'

export const telemetryConfigArgs: ClickstreamArgs = {
  product: PRODUCT_TYPE.PC,          // Change to your product
  softwareVersion: packageJson.version,
  telemetryConfig,
  options: {
    debugLog: process.env.NODE_ENV === 'development',
  },
}

export const telemetryManager = new TelemetryManager()
const telemetryInstance = telemetryManager.initialize(telemetryConfigArgs)
telemetryInstance.start()

export { ACTION_TYPE }
export * from './constants'
```

## 6. Provider Wiring (React)

### 6a: Page-Level Wrapper (Simplest)

```tsx
import { TelemetryProvider, PRODUCT_TYPE } from '@nutanix-ui/pulse-telemetry'
import packageJson from '../../package.json'
import { telemetryConfig } from './utils/telemetry/data'

function MyPage(props) {
  // ... page implementation, can use useTelemetry()
}

export default function MyPageWithTelemetry(props) {
  return (
    <TelemetryProvider
      product={PRODUCT_TYPE.PC}
      softwareVersion={packageJson.version}
      telemetryConfig={telemetryConfig}
      options={{
        debugLog: process.env.NODE_ENV === 'development',
      }}
    >
      <MyPage {...props} />
    </TelemetryProvider>
  )
}
```

### 6b: Reusable Wrapper Component (Multi-Feature)

```tsx
import { TelemetryProvider, PRODUCT_TYPE, TelemetryConfigObj } from '@nutanix-ui/pulse-telemetry'
import packageJson from '../../package.json'

type Props = {
  telemetryConfig: TelemetryConfigObj
  children: React.ReactNode
}

const ProductTelemetryProvider = ({ telemetryConfig, children }: Props) => (
  <TelemetryProvider
    product={PRODUCT_TYPE.PC}
    softwareVersion={packageJson.version}
    telemetryConfig={telemetryConfig}
  >
    {children}
  </TelemetryProvider>
)

export default ProductTelemetryProvider
```

### 6c: App Root + TelemetryManager (Hybrid)

```tsx
import { TelemetryProvider } from '@nutanix-ui/pulse-telemetry'
import { telemetryConfigArgs } from './utils/telemetry'

function App() {
  return (
    <TelemetryProvider {...telemetryConfigArgs}>
      <Main />
    </TelemetryProvider>
  )
}
```

## 7. DOM Attribute Patterns

### Container with data-telemetry

```tsx
// Static
<div data-telemetry="feature_a_list_view">
  {/* tracked elements inside */}
</div>

// Dynamic (computed from variable)
<div data-telemetry={`${viewType.toLowerCase()}_list_view`}>
  {/* tracked elements inside */}
</div>

// On a modal
<FullPageModal data-telemetry="feature_a_details_modal">
  {/* tracked elements inside */}
</FullPageModal>
```

### Entity Browser (EBR) — telemetryName

When working with the EBR framework, do NOT add `data-telemetry` manually to the EBR root. Instead, set `telemetryName` in the EB config — the framework renders it as `data-telemetry` automatically. See Template 9 below for full details.

```jsx
// In the EB config object
const ebProps = {
  ebId: entityType,
  entityTypes: [entityType],
  telemetryName: `feature_a_ebr`,  // becomes data-telemetry on the root element
}
```

For modals/detail views opened from within EBR, add `data-telemetry` directly since those are separate components:

```jsx
<FullPageModal data-telemetry={`${entityType}_details_modal`}>
  {/* detail view content */}
</FullPageModal>
```

### Interactive elements with data-test

```tsx
// Static button
<button data-test="delete">Delete</button>

// Dynamic entity link (works with regexList)
<a data-test={`entity_name_${entityId}`}>{entityName}</a>

// Checkbox with dynamic ID (works with regexList)
<Checkbox data-test={`row_select_${row.id}`} />

// Disambiguated action (same action in different locations)
<MenuItem data-test="run-inventory-side-panel">Run Inventory</MenuItem>
<MenuItem data-test="run-inventory">Run Inventory</MenuItem>
```

## 8. Programmatic Event Templates

### Hover Tracking (React)

```tsx
import { ACTION_TYPE, useTelemetry } from '@nutanix-ui/pulse-telemetry'
import { FEAT_NAME, PAGE_SECTION, SUB_PAGE_SECTION } from '../utils/telemetry/constants'

function MyWidget() {
  const { createEventDebounced } = useTelemetry()
  const baseTelemetryOptions = useMemo(() => ({
    featName: FEAT_NAME.FEATURE_A,
    pageSection: PAGE_SECTION.FEATURE_A_LIST,
    subPageSection: SUB_PAGE_SECTION.LIST_VIEW,
  }), [])

  return (
    <Tooltip
      onPopupVisibleChange={(visible) => {
        if (visible) {
          createEventDebounced({
            ...baseTelemetryOptions,
            actionType: ACTION_TYPE.HOVER,
            actionName: 'tooltip: Help Text',
          })
        }
      }}
    >
      <InfoIcon />
    </Tooltip>
  )
}
```

### Hover Tracking (Non-React)

```tsx
import { telemetryManager, ACTION_TYPE, PAGE_SECTION } from '../utils/telemetry'

export function renderColumn(data) {
  const telemetry = telemetryManager.getInstanceSafe()

  return (
    <Tooltip
      onPopupVisibleChange={(visible) => {
        if (visible) {
          telemetry?.createEvent({
            actionName: 'tooltip: Column Help',
            pageSection: PAGE_SECTION.FEATURE_A_LIST,
            actionType: ACTION_TYPE.HOVER,
          })
        }
      }}
    >
      {data.value}
    </Tooltip>
  )
}
```

### Debounced Search

```tsx
const { createEventDebounced } = useTelemetry()
const baseTelemetryOptions = useMemo(() => ({
  featName: FEAT_NAME.FEATURE_A,
  pageSection: PAGE_SECTION.FEATURE_A_LIST,
  subPageSection: SUB_PAGE_SECTION.FILTER_PANEL,
}), [])

const onSearch = (value: string) => {
  createEventDebounced({
    ...baseTelemetryOptions,
    actionType: ACTION_TYPE.CHANGE,
    actionName: 'Filter change',
  })
  // actual search logic — value is NOT sent to telemetry
}
```

### Passing Telemetry as Props

```tsx
// Parent
const telemetry = useTelemetry()
const baseTelemetryOptions = useMemo(() => ({
  featName: FEAT_NAME.FEATURE_A,
  pageSection: PAGE_SECTION.FEATURE_A_LIST,
  subPageSection: SUB_PAGE_SECTION.LIST_VIEW,
}), [])

const sendDebouncedTelemetryEvent = useCallback(
  (opts) => telemetry.createEventDebounced({ ...baseTelemetryOptions, ...opts }),
  [telemetry, baseTelemetryOptions]
)

<ChildComponent sendDebouncedTelemetryEvent={sendDebouncedTelemetryEvent} />

// Child — no telemetry imports needed
function ChildComponent({ sendDebouncedTelemetryEvent }) {
  const handleHover = (label) => {
    sendDebouncedTelemetryEvent({
      actionType: ACTION_TYPE.HOVER,
      actionName: `segment: ${label}`,
    })
  }
}
```

## 9. Entity Browser (EBR) Telemetry

The Entity Browser (EB/EBR) is a generic, metadata-driven framework used across Nutanix UIs for listing, filtering, and managing entities. It powers pages like Recovery Points, Availability Zones, Alerts, Tasks, and more. Each entity type exposed through EB is configured with JSON metadata — EB treats all entities as generic objects and renders them uniformly.

**How `data-telemetry` works with EBR:**

You do NOT manually add `data-telemetry` to the EBR root element. Instead, the EBR framework reads a `telemetryName` property from its config object and automatically places it as `data-telemetry` on the root component element. Your only job is to set `telemetryName` in the EB config.

### 9a: Add `telemetryName` to the EB config

Find the file where the EB config (sometimes called `defaultEbProps` or a config factory) is defined. Add the `telemetryName` property:

```jsx
// Example: RecoveryPointsEBR.jsx — dynamic telemetryName based on entity type
return ({
  ebId: entityType,
  entityTypes: [entityType],
  telemetryName: `${entityType}_ebr`,    // ← this becomes data-telemetry on the root element
  entityTypeDisplayNames: { ... },
  // ...rest of EB config
})
```

```jsx
// Example: AZEBRView.jsx — static telemetryName for single-entity-type views
const defaultEbProps = {
  ebId: 'availability_zones_ebr',
  telemetryName: 'availability_zones_ebr',  // ← static value
  entityTypes: [AVAILABILITY_ZONE],
  // ...
}
```

The value you give `telemetryName` must match a key in your `TelemetryConfigObj` (the config aggregation file).

### 9b: Create the telemetry config file

Create a config file where the keys match the `telemetryName` values:

```typescript
// data/recovery_points/config.ts
import { TelemetryConfigObj } from '@nutanix-ui/pulse-telemetry'
import recoveryPointsVmEbr from './vmEbr'
import recoveryPointsVgEbr from './vgEbr'

const telemetryConfig: TelemetryConfigObj = {
  vm_recovery_point_ebr: recoveryPointsVmEbr,         // matches telemetryName
  volume_group_recovery_point_ebr: recoveryPointsVgEbr, // matches telemetryName
}

export default telemetryConfig
```

### 9c: Wrap the app/page root with the TelemetryProvider

Place the `TelemetryProvider` at the **app/page root** — the top-level component for the entire page. If the page has multiple tabs or child routes that each contain their own EBR, the provider should wrap all of them.

```jsx
// RecoverableEntities/index.js (entry point)
import DRTelemetryProvider from '@common16/utils/pulse_telemetry/DRTelemetryProvider'
import recoveryPointsTelemetryConfig from '@common16/utils/pulse_telemetry/data/recovery_points/config'

export default (props) => (
  <ReduxSubApp reducer={rootReducer} saga={rootSaga}>
    <DRTelemetryProvider telemetryConfig={recoveryPointsTelemetryConfig}>
      <RecoveryPointsEBR {...props} />
    </DRTelemetryProvider>
  </ReduxSubApp>
)
```

### 9d: Handle modals and detail views separately

Modals or detail views that open from within the EBR list are separate components. They need their own `data-telemetry` attribute — add it directly on the modal component:

```jsx
// RecoverableEntitiesDetailsView.jsx
<FullPageModal
  data-telemetry={`${entityType}_details_modal`}
  visible={true}
  title={this.getEntitySelector()}
  headerActions={[...]}
>
  {/* modal content */}
</FullPageModal>
```

And add the matching key in your config aggregation:

```typescript
const telemetryConfig: TelemetryConfigObj = {
  vm_recovery_point_ebr: recoveryPointsVmEbr,
  volume_group_recovery_point_ebr: recoveryPointsVgEbr,
  vm_recovery_point_details_modal: vmDetails,          // ← for the detail modal
  volume_group_recovery_point_details_modal: vgDetails, // ← for the detail modal
}
```

### Common EBR `data-test` patterns

EBR generates specific `data-test` attributes on internal elements. These are the most common ones to map in your `eventMap`:

| EBR element | `data-test` pattern | Notes |
|---|---|---|
| Select-all checkbox | `ebr-grid-select-all` | Static |
| Row checkbox | `ebr-grid-select-<id>` | Dynamic — needs `regexList: [/ebr-grid-select-/]` |
| Entity name link | `<entityType>_name_<entityId>` | Dynamic — needs `regexList: [/<entityType>_name_/]` |
| Filters button | `ebperspectivesview_a_filters` | Static |
| Actions dropdown | `ebactionsview_button_actionsdropdown` | Static |

### Key rules for EBR telemetry

- Never manually add `data-telemetry` to the EBR root — always use `telemetryName` in the EB config
- The `telemetryName` value must exactly match a key in your `TelemetryConfigObj`
- EBR internal elements already have `data-test` attributes — map them in your `eventMap`
- For dynamic `data-test` values (row checkboxes, entity name links), use `regexList` in `defaults`

## 10. Completion Report Template

After implementing all requirements, produce this summary:

```markdown
# Telemetry Implementation Report

## Summary
- **Total requirements:** X
- **Implemented:** Y
- **Not feasible:** Z
- **Remaining:** W

## Per-Requirement Status

| # | Requirement | Status | Type | Files Changed | Expected Payload |
|---|-------------|--------|------|---------------|-----------------|
| 1 | Delete button click | Done | config-driven | `data/featureA.ts`, `constants.ts` | `{ featName: "feature_a", actionName: "Delete", pageSection: "feature_a_list", subPageSection: "header_actions" }` |
| 2 | Entity name click | Done | config-driven + regex | `data/featureA.ts` | `{ featName: "feature_a", actionName: "Entity Name", pageSection: "feature_a_list", subPageSection: "list_view" }` |
| 3 | Tooltip hover | Done | programmatic | `MyWidget.tsx` | `{ featName: "feature_a", actionType: "hover", actionName: "tooltip: Help", pageSection: "feature_a_list" }` |
| 4 | Search input | Done | programmatic (debounced) | `FilterPanel.tsx` | `{ featName: "feature_a", actionType: "change", actionName: "Filter change", pageSection: "feature_a_list", subPageSection: "filter_panel" }` |
| 5 | Cursor tracking | Not feasible | — | — | Library does not support cursor tracking |

## Files Created/Modified
- `src/utils/telemetry/constants.ts` — added FEAT_NAME.FEATURE_A, PAGE_SECTION entries
- `src/utils/telemetry/data/featureA.ts` — new config file
- `src/utils/telemetry/data/index.ts` — added featureA to aggregation
- `src/components/MyWidget.tsx` — added hover tracking
- `src/components/FilterPanel.tsx` — added debounced search tracking

## Verification
- [ ] debugLog + verboseClicks enabled and tested
- [ ] All payloads match expected telemetry data
- [ ] No raw strings used for constants
- [ ] No sensitive data in actionName values
```

## 11. Handoff Doc (`TELEMETRY_STATUS.md`)

Create this file in the telemetry utils directory after the smoke test passes (step 3c). It captures the minimum context a fresh agent thread needs to continue implementing requirements without re-exploring the codebase.

**Keep the doc under 200 lines.** Use tables, not paragraphs. Include only telemetry-relevant paths and snippets.

````markdown
# Telemetry Implementation Status

> Last updated: YYYY-MM-DD HH:MM — auto-maintained by agent, do not edit manually

## Quick Start

- **Dev server:** `http://localhost:PORT/path/to/page`
- **Next pending:** Requirement #N — [short description]
- **Debug flags:** `debugLog: true`, `verboseClicks: true` (already enabled)
- **Known quirks:** [e.g., dismiss "Take a Tour" modal before testing; EBR needs page reload after config change]

## Telemetry File Map

| File | Role |
|------|------|
| `path/to/utils/telemetry/constants.ts` | `FEAT_NAME`, `PAGE_SECTION`, `SUB_PAGE_SECTION` |
| `path/to/utils/telemetry/data/featureName.ts` | Config for [feature] EBR/page |
| `path/to/utils/telemetry/data/index.ts` | Aggregates configs into `TelemetryConfigObj` |
| `path/to/utils/telemetry/index.ts` | Barrel export |
| `path/to/PageComponent.jsx` | `TelemetryProvider` wired here |
| `path/to/EBRConfig.jsx` | `telemetryName` added to EBR config |

## Established Patterns

- **Codebase adapter:** [React-Only / Hybrid / Single-Page] — [Adapter N from codebase-adapters.md]
- **EBR telemetry:** uses `telemetryName` in EB config (NOT manual `data-telemetry` on root)
- **Provider location:** `TelemetryProvider` wraps [component name] in [file path]
- **Import conventions:** [e.g., relative imports, alias like `@common16/...`]
- **Other notes:** [any project-specific discovery worth preserving]

## Requirements Tracker

| # | Requirement | Status | Type | Files | Verified Payload |
|---|-------------|--------|------|-------|------------------|
| 1 | [description] | Done | config-driven | `data/feature.ts` | `{ featName: "x", actionName: "Y", ... }` |
| 2 | [description] | Pending | config-driven | — | — |
| 3 | [description] | Pending | programmatic | — | — |

Status values: `Done`, `Pending`, `In Progress`, `Not feasible`

## Pattern Reference

One concrete example of the established pattern (from the smoke-test event):

```typescript
// In data/featureName.ts — eventMap entry
eventMap: {
  data_test_key: {
    actionName: 'Human-Readable Action',
    subPageSection: SUB_PAGE_SECTION.SECTION_NAME,
  },
}
```

```jsx
// In EBR config (or JSX container)
telemetryName: 'config_key_in_aggregation'   // for EBR
// or
<div data-telemetry="config_key_in_aggregation">  // for plain JSX
```
````

### Handoff Doc Rules

1. **Create** in step 3c, immediately after the smoke test passes.
2. **Update** after each requirement is implemented in step 5 — set status to `Done`, fill in files and verified payload.
3. **Re-validate on resume** — when a new thread reads this doc (step 1 detection), verify that listed files still exist before implementing. If files were renamed or moved, update the doc first.
4. **Do not commit** — add the file path to `.gitignore` if not already ignored.
5. **Cap at 200 lines** — if it grows beyond that, trim the "Pattern Reference" section (the agent already has the skill templates) and shorten verified payloads to key fields only (`featName`, `actionName`, `pageSection`).

### Acceptance Checks

Before considering the handoff doc complete (at step 3c) or before resuming from it (at step 1), verify:

- [ ] **Quick Start is actionable** — a fresh agent can read only this section and know: which URL to open, what the next task is, and any quirks to handle.
- [ ] **File map is accurate** — every listed file path exists on disk. Run a quick glob/check.
- [ ] **Requirements tracker has all rows** — every requirement from the original CSV/list appears in the table, each with a clear status.
- [ ] **Done rows have verified payloads** — every row marked `Done` includes the verified payload (or "code review passed" for manual verification).
- [ ] **Pattern reference is concrete** — shows a real snippet from this project (not the generic template), so a fresh agent can replicate the pattern without reading skill reference files.
- [ ] **Under 200 lines** — the doc is concise enough to fit comfortably in context without crowding out implementation space.
