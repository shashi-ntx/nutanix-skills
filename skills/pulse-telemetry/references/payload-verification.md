# Payload Verification

Verify that each implemented requirement emits the correct telemetry payload. Use the automated flow when the app can be run locally; fall back to manual review when it cannot.

## Smoke-Test Verification (Step 3 of Workflow)

This section applies to the initial single-event verification after scaffolding. The goal is to confirm the base telemetry setup works before implementing the full requirement list.

### What to verify

1. The `TelemetryProvider` (or `TelemetryManager`) is initializing without errors
2. The `telemetryConfig` is being passed correctly
3. One config-driven click event fires and logs the expected payload

### How to verify

1. Ensure `debugLog: true` and `verboseClicks: true` are set in the provider options
2. Start or confirm the dev server is running
3. Use browser automation to navigate to the page with the tracked element
4. Click the element — look for two console log entries:
   - **verbose click log:** `Telemetry: click → data-test="<key>", data-telemetry="<config-key>"`
   - **debug payload log:** `Activity Event: { featName: "...", actionType: "click", actionName: "...", ... }`
5. Confirm all payload fields match the values defined in the `eventMap` and `defaults`

### Pass criteria

The smoke test passes when:
- Both console log entries appear
- `featName`, `actionName`, `pageSection`, and `subPageSection` all match the config
- No errors or warnings appear in the console related to telemetry

### Fail criteria — common issues

| Symptom | Likely cause | Fix |
|---|---|---|
| No log output at all | Provider not wrapping the component tree | Check that `TelemetryProvider` is a parent of the page component |
| "No telemetry config" warning | `data-telemetry` value not in the aggregated config | Ensure the key in `data/index.ts` matches the `data-telemetry` attribute |
| Click logged but no payload | `data-test` value not in `eventMap` | Add the matching entry to `eventMap` |
| Wrong field values | `defaults` misconfigured | Check `defaults.featName` and `defaults.pageSection` in the config file |

After the smoke test passes, record the verified payload in the handoff doc (`TELEMETRY_STATUS.md`). Set the smoke-test requirement's status to `Done` and paste the payload into the `Verified Payload` column. Then proceed to step 3c (create handoff doc) and step 4 (checkpoint).

---

## Full Verification (Steps 6–7 of Workflow)

Use this section after implementing all requirements (once the user has approved continuing past the checkpoint).

## Automated Verification (Preferred)

### Step 1: Enable Debug Flags

Set both flags in the provider or config args:

```tsx
<TelemetryProvider
  product={PRODUCT_TYPE.PC}
  softwareVersion={packageJson.version}
  telemetryConfig={telemetryConfig}
  options={{
    debugLog: true,
    verboseClicks: true,
  }}
>
```

Or in `TelemetryManager`:

```typescript
export const telemetryConfigArgs: ClickstreamArgs = {
  // ...
  options: {
    debugLog: true,
    verboseClicks: true,
  },
}
```

### Step 2: Run the App

Start the development server and navigate to the page containing the tracked elements.

### Step 3: Trigger Each Interaction

For each requirement, perform the user action and check the browser console:

| Interaction type | What to do |
|---|---|
| Static click | Click the button/link |
| Dynamic click | Click an entity name link |
| Checkbox | Toggle a row checkbox or select-all |
| Filter | Click the filter button or dropdown |
| Hover / tooltip | Hover over the tooltip trigger element |
| Search input | Type in the search field |
| Tutorial step | Navigate through the tutorial |

### Step 4: Check Console Output

**`verboseClicks: true`** logs for every click:

```
Telemetry: click → data-test="delete", data-telemetry="vm_recovery_point_ebr"
```

This confirms the library sees the click and matches the DOM attributes.

**`debugLog: true`** logs the full payload for each event:

```
Activity Event: {
  featName: "recovery_points_vm",
  actionType: "click",
  actionName: "Delete",
  pageSection: "vm_recovery_points_list",
  subPageSection: "header_actions"
}
```

### Step 5: Verify the Payload

For each requirement, check that the logged payload matches what was implemented. The log should show exactly the expected field values:

```
Activity Event: {
  featName: "recovery_points_vm",
  actionType: "click",
  actionName: "Delete",
  pageSection: "vm_recovery_points_list",
  subPageSection: "header_actions"
}
```

If all fields look correct, the requirement is verified. Move on to the next one.

### Common Issues During Verification

| Symptom | Cause | Fix |
|---|---|---|
| No console output on click | `data-test` missing on element | Add `data-test` attribute |
| "No telemetry config" warning | `data-telemetry` ID not in config | Add key to `TelemetryConfigObj` |
| "No match in eventMap" warning | `data-test` value not in `eventMap` | Add entry to `eventMap` or add regex to `regexList` |
| Wrong `featName` or `pageSection` | Defaults not set correctly | Check `defaults` in config file |
| Event fires but wrong `actionName` | `eventMap` key doesn't match `data-test` | Align `data-test` value with `eventMap` key |
| Hover event not firing | `onPopupVisibleChange` not wired | Add callback to tooltip/popover component |
| Debounced event fires too often | Using `createEvent` instead of `createEventDebounced` | Switch to debounced variant |
| Event fires twice | Element inside nested telemetry containers | Check DOM hierarchy for duplicate `data-telemetry` |

## Manual Verification (Fallback)

When the app cannot be run locally (CI-only, complex backend dependencies, etc.), use this code review checklist.

### Per-Requirement Checklist

For each requirement row, verify all of the following:

#### Config-Driven Events

- [ ] `constants.ts` contains the `FEAT_NAME`, `PAGE_SECTION`, `SUB_PAGE_SECTION` values used by this requirement
- [ ] A config file exists in `data/` with a `TelemetryConfigData` object
- [ ] `defaults.featName` matches the expected `featName`
- [ ] `defaults.pageSection` matches the expected `pageSection`
- [ ] `eventMap` contains a key matching the element's `data-test` value
- [ ] `eventMap` entry has the correct `actionName` and `subPageSection`
- [ ] The `data/index.ts` aggregation file imports this config and maps it to the correct `data-telemetry` key
- [ ] The container element has `data-telemetry="<matching-key>"` in the JSX
- [ ] The interactive element has `data-test="<eventMap-key>"` in the JSX
- [ ] If dynamic IDs: `regexList` contains a matching regex, and `eventMap` has the static prefix as key

#### Programmatic Events

- [ ] The component imports `useTelemetry` (React) or `telemetryManager` (non-React)
- [ ] `getInstanceSafe()` is used (not `getInstance()`) in non-React code
- [ ] Optional chaining (`?.`) is used after `getInstanceSafe()`
- [ ] `baseTelemetryOptions` is wrapped in `useMemo` (React)
- [ ] `ACTION_TYPE` constant is used (not raw string)
- [ ] `actionName` is descriptive and does not contain user input
- [ ] For hover: fires only when `visible === true`
- [ ] For debounced: uses `createEventDebounced`, not `createEvent`
- [ ] For tutorial: each step sends a unique `subPageSection` (e.g., `step_1`, `step_2`)

### Structural Checks (Once Per Feature)

- [ ] Provider or `TelemetryManager.initialize()` is called before any events fire
- [ ] `product` and `softwareVersion` are set correctly
- [ ] `telemetryConfig` is passed to the provider
- [ ] Constants use `as const` for type safety
- [ ] No raw strings used for `featName`, `pageSection`, `subPageSection` in config files

## Reporting Verification Results

After verification, update each requirement row in **both** places:

### 1. Handoff Doc (`TELEMETRY_STATUS.md`)

Update the Requirements Tracker table immediately after verifying each event. This ensures the handoff doc stays current in case the session is interrupted.

```
| # | Requirement | Status | Type | Files | Verified Payload |
|---|-------------|--------|------|-------|------------------|
| 1 | Delete button click | Done | config-driven | `data/featureA.ts` | `{ featName: "feature_a", actionName: "Delete", pageSection: "feature_a_list", subPageSection: "header_actions" }` |
| 2 | VM Name click | Done | config-driven + regex | `data/featureA.ts` | `{ featName: "feature_a", actionName: "VM Name", ... }` |
| 3 | Tooltip hover | Done | programmatic | `MyWidget.tsx` | Code review passed (manual) |
| 4 | Cursor tracking | Not feasible | — | — | Library does not support cursor tracking |
```

### 2. Final Completion Report (Step 7)

After all requirements are done, produce the summary table for the user. The handoff doc's tracker should already be fully populated — use it as the source of truth for the final report.

```
| # | Requirement | Status | Verification |
|---|-------------|--------|-------------|
| 1 | Delete button click | Done | Payload matches (automated) |
| 2 | VM Name click | Done | Payload matches (automated) |
| 3 | Tooltip hover | Done | Code review passed (manual) |
| 4 | Cursor tracking | Not feasible | Library does not support cursor tracking |
```
