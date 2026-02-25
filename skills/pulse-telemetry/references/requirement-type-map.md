# Requirement Type Map

Classify each requirement row, then apply the matching implementation pattern.

## Classification Table

| Type | Signals in requirement | Approach | Example requirement |
|---|---|---|---|
| **Static click** | "clicks on button", "CTA", action button | Config-driven | "Which is the most frequently used action?" → clicks on Delete/Revert/Clone |
| **Dynamic click (regex)** | "clicks on entity name", entity link, row-specific element | Config-driven + `regexList` | "Are customers confused between pages?" → clicks on VM name link |
| **Checkbox / selection** | "select checkbox", "select all", row selection | Config-driven + `regexList` | "Do users execute inventory one at a time or multiple?" → checkbox toggles |
| **Filter click** | "apply filters", "filter button", filter dropdown | Config-driven | "Do they try to apply filters?" → clicks on Filters button |
| **Hover / tooltip** | "hover", "tooltip", "mouse over" | Programmatic (`createEvent` or `createEventDebounced`) | "Do users need more help understanding STIG?" → hover on tooltip |
| **Debounced input** | "search", "type in field", "filter text" | Programmatic (`createEventDebounced`) | "Do users filter Controls?" → search input in dialog |
| **Tutorial / wizard step** | "onboarding", "tour", "step", "wizard" | Programmatic (factory or `prepareTelemetryOptions`) | "At which step do customers drop off?" → tutorial step navigation |
| **Page visit** | "how often do users visit", "visits" | Auto-tracked by provider or `trackPageVisit()` | "How often do users visit this page?" |
| **Non-React event** | render function, middleware, utility module | Programmatic via `TelemetryManager.getInstanceSafe()` | "Do users click error icons?" → tooltip in table render function |
| **Not feasible** | "cursor movement", "search text content", "sort" (no data-test) | Skip — document as not feasible | "Can we track cursor movement?" |

## Implementation Patterns

### Pattern 1: Static Click (Config-Driven)

**When:** Button, link, tab, or icon with a fixed `data-test` attribute.

**Steps:**
1. Add constant entries to `constants.ts`
2. Add entry to the feature's `eventMap` in the config file
3. Ensure `data-test` attribute exists on the element
4. Ensure `data-telemetry` attribute exists on a parent container

```typescript
// In config file
const telemetryData: TelemetryConfigData = {
  defaults: {
    featName: FEAT_NAME.RECOVERY_POINTS_VM,
    pageSection: PAGE_SECTION.VM_RECOVERY_POINTS_LIST,
  },
  eventMap: {
    delete: {
      actionName: 'Delete',
      subPageSection: SUB_PAGE_SECTION.HEADER_ACTIONS,
    },
  },
}
```

**Use `mapDataToEventMap`** when 3+ entries share the same `subPageSection`:

```typescript
const headerActionsData = {
  revert: 'Revert',
  replicate: 'Replicate',
  clone: 'Clone',
  delete: 'Delete',
}

const eventMap = {
  ...mapDataToEventMap(headerActionsData, { subPageSection: SUB_PAGE_SECTION.HEADER_ACTIONS }),
}
```

### Pattern 2: Dynamic Click with Regex

**When:** Element has a `data-test` with a dynamic suffix (entity ID, row index).

**Steps:**
1. Add a regex to `defaults.regexList` matching the dynamic pattern
2. Add an `eventMap` entry using the static prefix as the key
3. Ensure the element's `data-test` follows the pattern `<prefix><dynamicId>`

```typescript
const telemetryData: TelemetryConfigData = {
  defaults: {
    featName: FEAT_NAME.RECOVERY_POINTS_VM,
    pageSection: PAGE_SECTION.VM_RECOVERY_POINTS_LIST,
    regexList: [/vm_recovery_point_name_/],
  },
  eventMap: {
    vm_recovery_point_name_: {
      actionName: 'VM Name',
      subPageSection: SUB_PAGE_SECTION.LIST_VIEW,
    },
  },
}
```

```tsx
// In the component — data-test has dynamic suffix
<a data-test={`vm_recovery_point_name_${entityId}`}>{entityName}</a>
```

### Pattern 3: Hover / Tooltip Tracking

**When:** Requirement mentions hover, tooltip, or mouse-over interaction.

**Steps:**
1. Get telemetry instance (`useTelemetry()` in React, `telemetryManager.getInstanceSafe()` outside React)
2. Attach to the component's `onPopupVisibleChange` or equivalent callback
3. Only fire on `visible === true`
4. Use `createEventDebounced` for rapid hover events, `createEvent` for single-fire

```tsx
// React component
const { createEventDebounced } = useTelemetry()
const baseTelemetryOptions = useMemo(() => ({
  featName: FEAT_NAME.DASHBOARD,
  pageSection: PAGE_SECTION.DASHBOARD,
  subPageSection: SUB_PAGE_SECTION.WIDGET.STIG,
}), [])

<InfoIcon
  onPopupVisibleChange={(visible) => {
    if (visible) {
      createEventDebounced({
        ...baseTelemetryOptions,
        actionType: ACTION_TYPE.HOVER,
        actionName: 'tooltip: Status by Unique Controls',
      })
    }
  }}
/>
```

```tsx
// Non-React render function
const telemetry = telemetryManager.getInstanceSafe()

<Tooltip
  onPopupVisibleChange={(visible) => {
    if (visible) {
      telemetry?.createEvent({
        actionName: 'tooltip: Recommended Entity',
        pageSection: PAGE_SECTION.UPGRADE_PLAN_MODAL,
        actionType: ACTION_TYPE.HOVER,
      })
    }
  }}
/>
```

### Pattern 4: Debounced Input / Search

**When:** Requirement tracks search usage, filter text input, or high-frequency input events.

**Steps:**
1. Use `createEventDebounced` — fires once after the user stops typing
2. Track the action occurrence, never the input value (privacy)

```tsx
const { createEventDebounced } = useTelemetry()
const baseTelemetryOptions = useMemo(() => ({
  featName: FEAT_NAME.DASHBOARD,
  pageSection: PAGE_SECTION.DASHBOARD,
  subPageSection: SUB_PAGE_SECTION.STIG_MODAL,
}), [])

const onChangeSearch = (value: string) => {
  createEventDebounced({
    ...baseTelemetryOptions,
    actionType: ACTION_TYPE.CHANGE,
    actionName: 'Filter change',
  })
  // ... actual search/filter logic (value is NOT sent to telemetry)
}
```

### Pattern 5: Tutorial / Wizard Steps

**When:** Multi-step onboarding flow, guided tour, or wizard with next/back/skip/complete actions.

Two proven patterns exist:

#### 5a: `prepareTelemetryOptions` (React-driven)

```tsx
const { prepareTelemetryOptions } = useTelemetry()
const tutorialTelemetry = prepareTelemetryOptions({
  featName: FEAT_NAME.WELCOME_TUTORIAL,
  pageSection: PAGE_SECTION.DASHBOARD,
})

// Each step callback
onClickNext: () => {
  tutorialTelemetry.sendTelemetryEvent('Next', (data) => ({
    ...data,
    subPageSection: SUB_PAGE_SECTION.WIDGET.SUMMARY,
  }))
  TutorialManager.continue()
},
```

#### 5b: `createTourTelemetry` factory (non-React middleware)

```typescript
function trackTourEvent(actionName: string, subPageSection?: string) {
  const telemetry = telemetryManager.getInstanceSafe()
  telemetry?.createEvent({
    featName: FEAT_NAME.MLC,
    actionName,
    actionType: ACTION_TYPE.CLICK,
    pageSection: PAGE_SECTION.ONBOARDING_TOUR,
    subPageSection,
  })
}

function createTourTelemetry(totalSteps: number) {
  let currentStep = 1
  return {
    trackStartTour: (isFullTour: boolean) => {
      trackTourEvent(
        isFullTour ? 'Start Full Tour' : "Start What's New Tour",
        SUB_PAGE_SECTION.MODAL_FOOTER
      )
    },
    trackCloseTour: () => {
      const isComplete = currentStep === totalSteps
      trackTourEvent(isComplete ? 'Tour Complete' : 'Skip Tour', `step_${currentStep}`)
    },
    wrapStepsWithTelemetry: (tourSteps) => {
      return tourSteps.map((step, index) => ({
        ...step,
        onClickNext: () => {
          currentStep = index + 2
          trackTourEvent('Tour Next', `step_${index + 1}`)
          step.onClickNext?.()
        },
      }))
    },
  }
}
```

### Pattern 6: Passing Telemetry as Props

**When:** A child component needs telemetry but shouldn't import it directly (keeps child reusable).

```tsx
// Parent — creates bound telemetry functions
const telemetry = useTelemetry()
const baseTelemetryOptions = useMemo(() => ({
  featName: FEAT_NAME.DASHBOARD,
  pageSection: PAGE_SECTION.DASHBOARD,
  subPageSection: SUB_PAGE_SECTION.WIDGET.SUMMARY,
}), [])

const sendDebouncedTelemetryEvent = useCallback(
  (opts: TelemetryOptions) => {
    telemetry.createEventDebounced({ ...baseTelemetryOptions, ...opts })
  },
  [telemetry, baseTelemetryOptions]
)

<ChildChart sendDebouncedTelemetryEvent={sendDebouncedTelemetryEvent} />
```

### Pattern 7: Shared Events Across Features

**When:** Two or more features share the same UI actions (e.g., VM and VG recovery points).

```typescript
// vmEbr.ts — define and export shared events
export const commonRecoveryPointsListEvents: TelemetryEventMap = {
  ...mapDataToEventMap(headerActionsData, { subPageSection: SUB_PAGE_SECTION.HEADER_ACTIONS }),
  ebperspectivesview_a_filters: {
    actionName: 'Filters',
    subPageSection: SUB_PAGE_SECTION.LIST_VIEW,
  },
}

// vgEbr.ts — reuse with different defaults
const telemetryData: TelemetryConfigData = {
  defaults: {
    featName: FEAT_NAME.RECOVERY_POINTS_VG,
    pageSection: PAGE_SECTION.VG_RECOVERY_POINTS_LIST,
  },
  eventMap: { ...commonRecoveryPointsListEvents },
}
```
