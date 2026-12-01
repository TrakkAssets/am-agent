# What `lifecycle_report` returns

Four top-level blocks. Read this before quoting any figure — the names of two of them are misleading, and one field is a string where you would expect a boolean.

## `meta` — provenance

| Field | |
|---|---|
| `engineVersion` | The engine that computed this result, e.g. `tl_2026.001`. Quote it alongside your numbers |
| `requestedVersion` | What was asked for. Differs from `engineVersion` only if you passed `engineVersion` and it was unavailable — in which case there is also a warning |
| `exportOrgId` | Organisation id carried in the export, or `null` |
| `exportDate` | When the export was taken, or `null`. The figures describe the model **as at this date**, not today |
| `assetCount` | Assets parsed from the export |
| `engineReady` | **If `false`, the figures are not usable.** The export parsed but the engine could not run — almost always a missing cost index |
| `computedAt` | When this run happened |

## `summary` — four aggregates, two of them misnamed

| Field | What it actually is |
|---|---|
| `totalRenewalCost` | The sum of `replacement_cost` across **included** assets. **One replacement per asset**, not a 30-year cashflow total. No window is applied: an asset renewing in 2071 is in here. Overdue assets are in here too |
| `assetCount` | Same as `meta.assetCount` |
| `byAssetType` | **A count of assets per type. Not a cost.** The tool's own description calls it "costs by asset type" and that is wrong — it is `{ "Pump": 42, ... }`. Cost by type is yours to compute from `schedules`, or ask for `include: ['groups']` where the server offers it. On servers that have the `groups` block this field is named `countByAssetType`; treat either name as a count |
| `renewalsByYear` | `{ "2031": 184210.55, ... }` — `replacement_cost` summed by `replacement_year`, for included assets only. **Contains past years** (overdue renewals) and years beyond thirty. Assets with no `replacement_year` appear in no year at all |

So `totalRenewalCost` and the sum of `renewalsByYear` do not match, and neither matches a thirty-year window. See *Reconciling the totals* below.

## `schedules` — one row per asset

| Field | |
|---|---|
| `assetID` | The app's id |
| `label` | What to call it in a report |
| `type` | Asset type label |
| `parent` | Parent `assetID`, or `""` |
| `status` | `red` / `yellow` / `green` / `rollup`. **The worst status in the asset's whole subtree**, not the asset's own — see below |
| `cost_method` | `UNIT`, `MANUAL` or `RESIDUAL` |
| `renewal_class` | Resolved renewal class name |
| `exp_life` | Expected life in years, or `""` |
| `replacement_year` | Year of the renewal, or `""` |
| `replacement_cost` | Replacement cost, **index-adjusted**, undiscounted |
| `confidence` | Cost confidence, e.g. `good` |
| `included` | **The string `"true"` or `"false"`, not a boolean.** `"false"` means the asset's spend is counted at a parent, so it is excluded from its own events |
| `excluded_reason` | Why it was excluded, e.g. `parent-default`. Empty when included |

### How `status` is decided

For the asset itself:

| | Condition |
|---|---|
| `rollup` | Not included — its cost sits with a parent |
| `red` | No expected life, **or** no replacement cost. It is in the forecast contributing **zero** |
| `yellow` | Costed by `RESIDUAL`, or by `UNIT`/`MANUAL` with confidence other than `good` |
| `green` | Costed by `UNIT`/`MANUAL` with good confidence, and has a life |

Then the asset takes the **worst** status across itself and all descendants, in the order `red` → `yellow` → `green` → `rollup`. This is deliberate and it matches what the app shows, so your counts will agree with the client's screen. It also means a perfectly costed parent reads `red` because one child is uncosted — and the report does **not** say which child. Look at that parent's children in `schedules` to find it.

## `warnings` — structural, not a validation suite

At most three kinds:

- `Missing member tables: <names>` — part of the model never arrived in the ZIP.
- `Engine not ready: missing cost index or no assets` — **stop**; the figures are not trustworthy.
- `Requested engine <x> not available; computed with <y>` — you asked for a version that is not deployed.

That is the whole list. There is no check-by-check audit here and no finding ids — do not promise either.

## Derivations you have to do yourself

### Coverage

```
costed     = schedules where included == "true" and replacement_cost >  0
rolled up  = schedules where included == "false"
in at zero = schedules where included == "true" and replacement_cost == 0
```

**Costed + rolled up is the headline coverage figure.** "In at zero" is the reason `totalRenewalCost` is an understatement rather than an estimate — report it next to the total, with a count.

### Overdue backlog

```
overdue = schedules where replacement_year != "" and replacement_year < <current year>
backlog = sum of replacement_cost over overdue
```

Real spend the organisation is carrying today. Nothing in `summary` surfaces it, and it is often the most important figure in the report.

### Cost by asset type

```
for each row in schedules where included == "true":
    cost_by_type[row.type] += row.replacement_cost
```

Not the same thing as `summary.byAssetType`, which counts.

### Reconciling the totals

`totalRenewalCost` minus the sum of `renewalsByYear` over your chosen window differs by exactly three populations. Work out which one dominates before presenting either number:

1. Assets with no `replacement_year` — in the total, in no year.
2. Assets renewing outside the window.
3. Overdue assets, sitting in years before the current one.

An annual average over a window and an annual average from a class rollup will differ too, additionally because events cluster. Explain the gap; do not average it away.

---

# Blocks added by `include`

Everything below arrives only when asked for, and only on a server that offers it — **check `tools/list` first**. A server without these returns `meta`, `summary`, `schedules` and `warnings` and nothing else, which is a complete answer to a forecast question.

## `findings` — the validation suite (`include: ['validation']`)

One entry per triggered check, each with a **finding id** (`S07`, `R06`, `X07` …), a severity, a message and the assets affected. The ids are stable and worth quoting: they are how a client's question gets matched to a known cause.

Severity is the signal for whether the model is *wrong* versus *coarse*. An error means the model will not behave as intended — a duplicate key silently discards rows, a dangling parent breaks rollup, an unrecognised cost method silently reverts to residual. A warning usually means a judgement call the client made deliberately.

**Count before you lead with it.** Three errors affecting one asset each is a smaller story than half the register sitting uncosted, and reporting the error count first is how a report ends up emphasising the wrong thing.

## `groups` — cost aggregation (`include: ['groups']`)

Replacement cost summed by asset type, by renewal class and by root asset. This is the engine's own aggregation, so it reconciles with `totalRenewalCost` by construction — unlike anything you add up yourself from `schedules`.

Use it for "what is our biggest renewal exposure by type", and prefer it over hand-summing.

## `bins` and `annual` — the cashflow shape

`bins` is the windowed forecast in period buckets (five years by default, or whatever `binSize` you asked for), each with its replacement total, planned-maintenance total and combined total. `annual` is the same series year by year.

**These respect the window; `summary.renewalsByYear` does not.** When you are talking about a horizon, quote `bins` or `annual` and say what the horizon is. Keep `renewalsByYear` for spotting what falls outside it.

## `schedules` projections — `detail` and `assets`

`detail: 'summary'` (the default) returns aggregates without the rows. `detail: 'full'` returns every row and is genuinely large — roughly 1.5 MB of JSON on a ten-thousand-asset register, which will crowd out the conversation it was meant to inform. `assets: [ids]` returns just those rows and is the right way to answer a question about a specific asset.

Where a row carries **`worst_from`**, that is the descendant whose status the asset inherited — the answer to "why is this parent red" is that id, not the parent's colour.

## `charts` — SVG (`include: ['charts']`)

The app's own chart renderers, returned as SVG text: the binned cashflow, the annual series, the status breakdown, a cost treemap, and the scenario comparisons. Same renderers as the app, so a client comparing the two sees the same picture.

Pass them through to the user as SVG rather than describing them, and do not redraw them yourself — a chart you draw will not match the app, and matching is the point.

---

# `lifecycle_scenario`

Returns the baseline run, an outcome per scenario, and the comparison between them.

Each outcome carries the scenario's name, its own forecast totals and the delta against the baseline. The comparison carries the series for all of them together, which is what the scenario charts render.

**Report the delta, not the absolute.** A client asking "what if pipework lasted 120 years" wants the change — "about $1.4M less over thirty years, and the 2041–2045 peak flattens" — not two unrelated grand totals they have to subtract. State the baseline once for context.

**Scenarios override values on existing assets.** They cannot add or remove assets, so "what if we built a second reservoir" is not a scenario — it is a model change, made in the app.

The engine's ceiling is **three scenarios per call**. A batch shares one baseline; across batches, say so, because a client will otherwise assume all of them were compared together.
