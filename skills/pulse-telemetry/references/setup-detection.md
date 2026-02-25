# Setup Detection & Scaffold Rules

## Pre-Check: Handoff Doc

**Before running the full detection checklist**, search for an existing `TELEMETRY_STATUS.md` file:

```
Look for:
├── utils/telemetry/TELEMETRY_STATUS.md
├── shared/telemetry/TELEMETRY_STATUS.md
└── any TELEMETRY_STATUS.md near telemetry config files
```

**If found:** read it and follow the resume procedure below. Skip the detection checklist and scaffold steps, but keep the skill's reference files available for lookup.

### Resume Procedure

1. Read the entire `TELEMETRY_STATUS.md` file.
2. **Re-validate file map:** confirm that every file listed in the "Telemetry File Map" section still exists at the stated path. If any file was moved or deleted, update the doc before continuing.
3. **Find the resume point:** scan the Requirements Tracker table for the first row with status `Pending`. That is the next item to implement.
4. **Review established patterns:** read the "Established Patterns" and "Pattern Reference" sections so you can match the existing implementation style.
5. **Skip to step 5** of the main workflow (Implement Remaining Requirements). Do not re-scaffold, re-run the smoke test, or re-checkpoint.
6. **Consult skill references as needed:** the handoff doc captures what was discovered so far, but it may not cover every requirement type. If you encounter a pattern not in the handoff doc (e.g., hover tracking, debounced input, tutorial steps, non-React events), read the relevant skill reference files — [requirement-type-map.md](requirement-type-map.md), [templates.md](templates.md), and [codebase-adapters.md](codebase-adapters.md) — for implementation guidance.

**If not found:** proceed with the full detection checklist below.

---

## Detection Checklist

Search the codebase for each indicator. Mark present or absent.

| # | Indicator | Search pattern | What it means |
|---|-----------|---------------|---------------|
| 1 | Package installed | `@nutanix-ui/pulse-telemetry` in `package.json` | Library is available |
| 2 | Provider exists | `TelemetryProvider` import in any `.tsx`/`.jsx` | React integration wired |
| 3 | Manager exists | `TelemetryManager` import in any `.ts`/`.tsx` | Non-React integration wired |
| 4 | Constants file | File with `FEAT_NAME` and `PAGE_SECTION` exports | Naming constants defined |
| 5 | Config data dir | Directory matching `telemetry/data/` or `pulse_telemetry/data/` | Config-driven tracking set up |
| 6 | Config aggregation | File exporting `TelemetryConfigObj` | Feature configs composed |
| 7 | `data-telemetry` attrs | `data-telemetry=` in JSX/HTML | DOM wired for config lookup |
| 8 | `data-test` attrs | `data-test=` on interactive elements | Elements identifiable for tracking |
| 9 | EBR `telemetryName` | `telemetryName` in EB config objects | Entity Browser auto-generates `data-telemetry` |

## Decision Matrix

| Indicators present | Action |
|---|---|
| `TELEMETRY_STATUS.md` exists | Resume from handoff doc — skip to step 5 |
| None (1–8 all absent) | Full scaffold — install package, create all files, wire provider |
| 1 only | Scaffold all telemetry files, wire provider |
| 1–4 present | Extend constants, add feature config files, wire `data-telemetry`/`data-test` |
| 1–6 present | Add new feature configs and DOM attributes only |
| All present | Add new entries to existing `eventMap` / constants |

## Scaffold Steps (when starting from scratch)

### Step 1: Install package

```bash
npm install @nutanix-ui/pulse-telemetry
```

### Step 2: Create constants file

```
src/utils/telemetry/constants.ts
```

Start with only the constants needed for the smoke-test event (one `FEAT_NAME`, one `PAGE_SECTION`, one `SUB_PAGE_SECTION`). The remaining constants from the full requirement list will be added after the checkpoint (step 4 of the main workflow). Each constant object uses `as const` for type safety. See [templates.md](templates.md) for the file template.

### Step 3: Create per-feature config files

```
src/utils/telemetry/data/<feature>.ts
```

One file per logical feature or page section. Each exports a `TelemetryConfigData` object with `defaults` and `eventMap`. Group by feature area:

```
data/
├── index.ts              # Aggregation
├── recoveryPoints/       # Feature group
│   ├── vmEbr.ts
│   ├── vmDetails.ts
│   ├── vgEbr.ts
│   └── vgDetails.ts
└── availabilityZones/
    └── index.ts
```

### Step 4: Create config aggregation file

```
src/utils/telemetry/data/index.ts
```

Imports all feature configs and exports a single `TelemetryConfigObj`. Keys must match the `data-telemetry` attribute values in the HTML.

### Step 5: Create telemetry index file

```
src/utils/telemetry/index.ts
```

Exports `telemetryConfigArgs` (the arguments for `TelemetryProvider` or `TelemetryManager.initialize()`).

If non-React code needs telemetry access, also create and export a `TelemetryManager` singleton here.

### Step 6: Wire provider

**React apps:** Wrap the **app/page root** component with `TelemetryProvider`, passing `telemetryConfigArgs`.

**Non-React apps:** Call `telemetryManager.initialize(telemetryConfigArgs)` and `.start()` at module level.

**Hybrid apps (both React + non-React):** Do both — the shared singleton layer ensures only one click listener.

### Step 7: Add DOM attributes

For each tracked container, add `data-telemetry="<config-key>"` to the nearest parent element.

**Entity Browser (EBR) exception:** If the container is an EBR component, do NOT add `data-telemetry` manually. Instead, set `telemetryName` in the EB config object — the framework renders it as `data-telemetry` on the root element automatically. See [codebase-adapters.md](codebase-adapters.md) for full details.

For each tracked interactive element, ensure `data-test="<eventMap-key>"` is present. Many elements already have `data-test` for testing — reuse those values as `eventMap` keys.

## Extending an Existing Setup

When telemetry already exists and you're adding tracking for a new feature:

1. Add new constants to `constants.ts` (new `FEAT_NAME`, `PAGE_SECTION`, `SUB_PAGE_SECTION` entries)
2. Create a new config file in `data/` for the feature
3. Import and add it to `data/index.ts`
4. Add `data-telemetry` to the feature's container component
5. Ensure interactive elements have `data-test` attributes
6. For programmatic events, use `useTelemetry()` or `telemetryManager.getInstanceSafe()`
