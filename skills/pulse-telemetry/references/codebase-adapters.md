# Codebase Adapters

Three codebase archetypes exist. Identify which one matches the target codebase, then follow its adapter rules.

## Archetype Detection

| Signal | React-Only | Hybrid (React + Non-React) | Single-Page |
|---|---|---|---|
| React only? | Yes | No — React + non-React | Yes |
| Provider pattern | Wrapper component per feature | App-root provider + `TelemetryManager` | Page-level export wrapper |
| Non-React telemetry? | No | Yes (render functions, middleware) | No |
| Multiple feature groups? | Yes (e.g., orders, users) | Yes (e.g., list views, tours) | Single group |
| Shared event maps? | Yes (similar entities share actions) | Yes (similar views share actions) | No |
| `TelemetryManager` used? | No | Yes | No |

## Adapter 1: React-Only (Multi-feature, shared events)

**Characteristics:**
- Pure React, no non-React code needs telemetry
- Multiple feature areas with separate entity browsers / modals
- Features share UI patterns (e.g., two entity types with identical actions)
- Wrapper component pattern for providers

**File structure:**

```
src/utils/telemetry/
├── constants.ts
├── utils.ts                     # mapDataToEventMap helper (if not using library export)
├── AppTelemetryProvider.tsx      # Reusable wrapper
└── data/
    ├── featureA/
    │   ├── config.ts             # Aggregates sub-configs
    │   ├── listView.ts           # Exports commonListEvents
    │   ├── detailView.ts         # Exports commonDetailEvents
    │   ├── altListView.ts        # Spreads shared events, different defaults
    │   └── altDetailView.ts
    └── featureB/
        ├── config.ts
        └── mainView.ts
```

**Provider wiring:**

```tsx
// Reusable wrapper component
const AppTelemetryProvider = ({ telemetryConfig, children }) => (
  <TelemetryProvider
    product={PRODUCT_TYPE.MY_APP}
    softwareVersion={packageJson.version}
    telemetryConfig={telemetryConfig}
  >
    {children}
  </TelemetryProvider>
)

// Each feature wraps its root
export default (props) => (
  <AppTelemetryProvider telemetryConfig={featureATelemetryConfig}>
    <FeatureAList {...props} />
  </AppTelemetryProvider>
)
```

**Key patterns:**
- Each feature group has its own `config.ts` that maps `data-telemetry` keys to feature configs
- Shared events are exported from the "primary" variant (e.g., `listView.ts`) and spread into the "secondary" variant (e.g., `altListView.ts`)
- Dynamic entity links use `regexList` with the entity type prefix
- `data-telemetry` is set on entity browser wrappers and modal components

**Adaptation rules:**
- If the codebase has multiple entity browsers or CRUD pages with similar actions → use shared event export pattern
- If features load independently (micro-frontends, lazy routes) → use wrapper component pattern so each feature provides its own config subset
- If an Entity Browser (EBR) framework exists → use `telemetryName` in the EB config instead of manually adding `data-telemetry`. See [templates.md](templates.md) Template 9 for full step-by-step instructions

## Adapter 2: Hybrid (React + Non-React)

**Characteristics:**
- Both React components and non-React code (render functions, Redux middleware) need telemetry
- `TelemetryManager` singleton created at module level
- Provider wraps app root AND manager initializes at import time
- Tutorial/onboarding tracked from middleware via the manager
- Tooltip hovers tracked from table render functions

**File structure:**

```
src/utils/telemetry/
├── index.ts              # telemetryConfigArgs + telemetryManager + re-exports
├── constants.ts          # FEAT_NAME, PAGE_SECTION, SUB_PAGE_SECTION
└── data/
    ├── index.ts          # Aggregates configs
    └── views/
        ├── primaryView.ts    # COMMON_DATA + COMMON_REGEX_LIST exports
        └── secondaryView.ts  # Spreads COMMON_DATA, different pageSection
```

**Dual initialization:**

```typescript
// utils/telemetry/index.ts
export const telemetryConfigArgs: ClickstreamArgs = {
  product: PRODUCT_TYPE.MY_APP,
  softwareVersion: packageJson.version,
  telemetryConfig,
  options: { debugLog: process.env.NODE_ENV === 'development' },
}

export const telemetryManager = new TelemetryManager()
const telemetryInstance = telemetryManager.initialize(telemetryConfigArgs)
telemetryInstance.start()

export { ACTION_TYPE }
export * from './constants'
```

```tsx
// App root
<TelemetryProvider {...telemetryConfigArgs}>
  <Main />
</TelemetryProvider>
```

**Key patterns:**
- `telemetryManager.getInstanceSafe()` used in render functions and middleware
- `data-test` attributes disambiguated with suffixes (`-side-panel`) when the same action appears in multiple locations
- Tutorial tracking uses a factory function in Redux middleware
- Shared `COMMON_DATA` and `COMMON_REGEX_LIST` exported for reuse across views
- `data-telemetry` can be computed dynamically: `` data-telemetry={`${viewType}_inventory_browser`} ``

**Adaptation rules:**
- If any non-React code needs to send events → use `TelemetryManager` pattern
- If the same action button appears in both a header and a side panel → disambiguate `data-test` with a location suffix
- If the app has a tutorial/wizard managed by a state machine or middleware → use the `createTourTelemetry` factory pattern
- If an entity browser view can switch between different "types" → use computed `data-telemetry` and share event maps

## Adapter 3: Single-Page (Simple React app, one feature group)

**Characteristics:**
- Small React app or a single page/route that needs telemetry
- One feature group — no need for shared event maps across features
- Page-level provider wrapper (exported as default)
- May use programmatic tracking for hovers, debounced inputs, or tutorial steps
- Telemetry functions can be passed as props to keep child components agnostic

**File structure:**

```
src/shared/telemetry/
├── constants.ts          # FEAT_NAME, PAGE_SECTION, SUB_PAGE_SECTION
└── data/
    ├── index.ts          # Aggregates configs (may be just one)
    └── mainPage.ts       # Single config for the page
```

**Provider wiring:**

```tsx
function MainPage(props) {
  // ... uses useTelemetry() internally
}

export default function MainPageWithTelemetry(props) {
  return (
    <TelemetryProvider
      product={PRODUCT_TYPE.MY_APP}
      softwareVersion={packageJson.version}
      telemetryConfig={telemetryConfig}
    >
      <MainPage {...props} />
    </TelemetryProvider>
  )
}
```

**Key patterns:**
- `baseTelemetryOptions` with `useMemo` for each component section
- `sendDebouncedTelemetryEvent` passed as a prop to child components that should stay telemetry-agnostic
- `prepareTelemetryOptions` for tutorial step tracking
- `createEventDebounced` for hover tracking on tooltips and interactive elements
- `createEvent` for discrete actions (click, navigate)
- If the page has distinct sections, use `subPageSection` to differentiate them

**Adaptation rules:**
- If child components should remain telemetry-agnostic → pass bound telemetry functions as props
- If the app has a tutorial overlay → use `prepareTelemetryOptions` with `sendTelemetryEvent` callbacks
- If interactive elements (charts, tooltips) need tracking → use `createEventDebounced` with dynamic `actionName`
- If the page has distinct visual sections → use `subPageSection` constants to group events by area

## Choosing the Right Adapter

```
Does non-React code need to send telemetry events?
├── YES → Adapter 2 (Hybrid)
└── NO
    ├── Multiple feature groups with shared UI patterns?
    │   ├── YES → Adapter 1 (React-Only)
    │   └── NO → Adapter 3 (Single-Page)
```

Most codebases will be a blend. Use the adapter that matches the dominant pattern, and borrow specific techniques from others as needed.
