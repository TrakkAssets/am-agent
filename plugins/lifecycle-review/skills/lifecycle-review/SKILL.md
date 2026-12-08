---
name: lifecycle-review
description: Review a Trakk Lifecycle model export by running the hosted Trakk engine over it — validate the model against the full check suite, recompute the renewal forecast over any horizon, run what-if scenarios, chart the cashflow, and drill into a single asset — with no software to install. Use whenever the user supplies a Trakk Lifecycle export ZIP, asks whether a lifecycle or renewal model is sound or complete, asks what renewal spend looks like over 10/30/50 years, asks what happens if an expected life or a cost changes, asks why an asset's replacement cost or status looks wrong, or asks what the overdue renewal backlog is. Requires the Trakk MCP server to be connected.
---

# Trakk Lifecycle model review

A Trakk Lifecycle export describes one organisation's lifecycle costing model: its assets, their renewal plans, the unit-rate library, the class defaults and the cost index. This skill runs **Trakk's own forecast engine** over that export and helps you read the result.

The engine runs **on Trakk's servers**. There is nothing to install: you need a connected MCP server and the export file.

## What you need

| | |
|---|---|
| **An MCP connection** to the Trakk server, with an api-key that carries the `lifecycle:run` scope | Supplied by Trakk. Keys carry an expiry date |
| **A Trakk Lifecycle export** — the `lifecycle-model-*.zip` the app produces under *Export model* | Must include the three reference tables; see [`reference/zip-format.md`](reference/zip-format.md) |

The server URL is `https://api.trakkassets.com/mcp/` (or `https://trakkapi.web.app/mcp/`, the same service). **Keep the trailing slash** — it is part of the route, and without it the request does not reach this service. A `GET` on that URL answers with the service name and protocol version and needs **no credential** — use it to confirm the URL is right before you start suspecting the key.

## The tools

**Call `tools/list` before your first request and work from what it returns.** The server is versioned and gains capability over time; this document describes the full surface, and an older server will offer a subset. If a tool or an argument below is not in `tools/list`, it is not deployed yet — say so plainly and work with what is there, rather than calling it and reporting the error as a problem with the model.

### `lifecycle_report`

| Argument | | |
|---|---|---|
| `fileData` | **required** | The export ZIP, base64-encoded |
| `include[]` | optional | What to compute. Default `['forecast']`. Also `validation` (the full check suite, by finding id), `schedules` (per-asset rows), `groups` (cost by type, class and root), `charts` |
| `years`, `startYear`, `binSize` | optional | The forecast window. Defaults are thirty years from the current year in five-year bins. **Ask for the horizon the client asked about** rather than reporting thirty and hoping |
| `detail` | optional | `summary` (default) or `full`. `full` returns every schedule row and can be very large — only on a register small enough to justify it |
| `assets[]` | optional | Specific asset ids. This is how you answer a question about one asset; do not pull the whole register to find it |
| `charts[]` | optional | Which charts to render, when `include` has `charts` |
| `engineVersion` | optional | Only to reproduce an older run deliberately. Omit it and you get the current engine, stamped in the response |

### `lifecycle_scenario`

| Argument | | |
|---|---|---|
| `fileData` | **required** | The export ZIP, base64-encoded |
| `scenarios[]` | **required** | One to three what-ifs. Each names the assets it targets and the values it overrides — an expected life, a cost, a cost method |
| `years`, `startYear`, `binSize` | optional | Same window arguments, applied to the baseline and every scenario alike |

**Three scenarios is the engine's limit**, not a convention. A fourth is rejected. If the client wants more, run them in batches and say that each batch shares a baseline.

Both tools are synchronous and take a couple of seconds. The request limit is about 9 MB of ZIP (base64 inflates by a third); a council-scale export is well under 1 MB.

**Encode the file, do not describe it.** If you cannot read the user's file as bytes, say so and ask them to attach it — do not guess at numbers or carry figures over from an earlier conversation. Each call is independent and the server keeps nothing: a follow-up question means sending the file again, so prefer one well-chosen call with the right `include` to four narrow ones.

## What comes back

`meta`, `summary` and `warnings` always; `findings`, `schedules`, `groups`, `bins`, `annual` and `charts` according to `include`. `lifecycle_scenario` returns a baseline, an outcome per scenario, and the comparison between them. Every field is documented in [`reference/report-shape.md`](reference/report-shape.md) — **read it before you quote a number**, because some of the field names do not mean what they sound like.

The two that bite:

- **`summary.byAssetType` is a count of assets, not a cost.** It answers "how many pumps", never "how much will pumps cost". Cost by type is yours to compute from `schedules`.
- **`summary.portfolioRenewalCost` is one replacement per asset, no window applied.** It includes assets whose replacement year falls outside any window you are discussing, and it excludes nothing for being overdue. For the period-bound total, use `meta.window` to understand what window was used and derive the figure from `renewalsByYear`.

`meta.engineVersion` and `meta.exportDate` are the provenance of every figure you report. Quote them once, near the numbers — someone reading your report in three years needs to know which engine produced it and against which export.

## Say what "plan" means, because it means three things

The word is overloaded in this domain, and conflating the three is the single most common way a lifecycle conversation goes wrong:

1. **A renewal plan row** — the organisation has entered an intended renewal for that asset in the app. *This is not visible in the hosted report.* Do not claim it either way.
2. **A resolved life and cost** — the engine found an expected life and a replacement cost for the asset, so it produces a dated, costed event. Visible: `exp_life` and `replacement_cost` are both populated.
3. **The status colour** — `status`, a red / yellow / green / rollup judgement about the *quality* of (2), rolled up across the asset's descendants.

When you use the word, say which one you mean.

## Coverage — define it once, and do not call it "percent built"

**The mistake to avoid:** taking the number of assets that have their own costed renewal, dividing by the register size, and presenting that as how much of the model is built. A large rolled-up count is often *deliberate* — an organisation models a pipe network as one parent with 300 children on purpose. Reporting that as "11% built" tells the client their model is broken when it is working as designed.

Three sets, all computable from `schedules`:

| Set | How to identify it | What it means |
|---|---|---|
| **Costed** | `included == "true"` and `replacement_cost > 0` | Has its own dated, costed renewal. Contributes real money to the forecast |
| **Rolled up** | `included == "false"` (`status == "rollup"`; `excluded_reason` says why) | Its spend is counted under a parent. **Covered, not missing** |
| **In at zero** | `included == "true"` and `replacement_cost == 0` | In the forecast contributing **nothing**. Usually `status == "red"` — no expected life or no cost |

**Costed + rolled up is the headline coverage figure.** Lead with it.

**"In at zero" is the caveat that matters most**, and it belongs next to the total, not several lines below it: every asset in that set makes `portfolioRenewalCost` an **understatement** rather than an estimate. Say how many, and say it plainly.

## How to read the result

1. **Warnings, then findings.** `warnings` is short and structural: `Engine not ready` means the figures are not trustworthy at all — stop and say so rather than analysing them, and missing member tables means part of the model never arrived. Then `findings`, if you asked for `validation`: quote the finding id and say which assets are affected. **An error means the model is wrong or will not re-import cleanly** — a duplicate key silently discards rows, a dangling parent breaks rollup, a bad cost method silently reverts to residual. Count carefully before you lead with it, though: three errors affecting one asset each is not the headline when half the register is uncosted.
2. **Then coverage**, as above: costed + rolled up as the headline, "in at zero" as the caveat on the total.
3. **Then the overdue backlog.** `replacement_year` earlier than the current year is a renewal that was already due. Sum `replacement_cost` across those rows. This is real spend the organisation is carrying today, and it is frequently the most important number in the report — but it is **yours to derive**; nothing in `summary` surfaces it.
4. **Then the cashflow.** `summary.renewalsByYear`, read as a window: state which years you are summing and acknowledge the years outside it.
5. **Then the detail** — specific assets, types, classes — from `schedules`, in answer to actual questions rather than as a dump.

### Reconcile your totals before you present them

`portfolioRenewalCost` and the sum of `renewalsByYear` over a window will differ, and a client who notices before you do will stop trusting the whole report. The gap has three sources: assets with no `replacement_year` at all (in the portfolio total, in no year), assets renewing outside your window, and overdue assets sitting in past years. Name the gap and which of the three explains it.

An annual average computed from a 30-year window and an annual average computed from a class rollup will also differ, for the same reasons plus uneven event timing. **The gap is the message, not an error to hide.**

## Speak asset management, not code

Findings are for an asset manager. Never surface internal names — not function names, not field names from the engine, not status enum values dressed up as jargon. Say the consequence and the fix:

- ✗ "`resolveParentMode()` returned exclude for 96 assets"
- ✓ "96 assets have their renewal counted at their parent instead of individually. That is normal for a network modelled as one item — worth confirming it is deliberate for these."

Quote an asset by its `label`, with the `assetID` in brackets only if the user needs to find it in the app.

## What this does not do

- **No write-back.** Nothing here changes the model. To change it, the user edits in the app, or edits the CSVs and uses the app's **Import model (.zip)**. There is no hosted editor.
- **No discounting.** Costs are in today's dollars, index-adjusted, undiscounted — exactly as the app forecasts them. There is no NPV here.
- **No access to the live organisation.** Everything is computed from the export the user supplies, so the answer describes the model **as at the export date** in `meta`. If that date is months old, say so before anyone acts on the numbers.
- **No memory between calls.** The server keeps nothing. Two questions about the same model mean two uploads.
- **No more than three scenarios per call**, and no scenario that changes the register's shape — scenarios override values on existing assets, they do not add or remove assets.
- **No reconstruction of the engine's arithmetic.** The cost formulas, resolution orders and matching algorithm are not published. You can explain what a number means; you cannot derive why it came out at that exact figure. If a client disputes a specific cost, the question goes to Trakk.

## Status is tree-aware — do not report a per-asset reading as the headline

`status` in `schedules` is the **worst of the asset and all its descendants**, in the order red → yellow → green → rollup. This matches what the app itself shows, so your status counts will agree with the client's screen. Two consequences:

- A green asset with one uncosted child reads **red**. That is correct and it is the point — the parent's number is not trustworthy while a child is uncosted.
- Counting statuses gives you a count of *subtrees in trouble*, not of broken assets. Say "assets whose renewal picture includes a gap", not "broken assets".
- **Name the culprit when the server tells you.** Where a schedule row carries `worst_from`, that is the descendant whose status the parent inherited — the useful answer to "why is this pump station red?" is that id and its own reason, not the parent's colour. If the field is absent, look at the asset's children in `schedules`.

## Before you explain anything about the model

Read [`reference/model.md`](reference/model.md) — expected life, install year, the three cost methods and how UNIT matching behaves, cost indexing, planned maintenance, rollup, and what the status colours mean. Most "why is this number wrong?" questions are answered there, and answering from first principles instead will get it wrong.

For what must be in the ZIP and the two namespace quirks to expect, read [`reference/zip-format.md`](reference/zip-format.md).

## When it fails

| What you see | What it is |
|---|---|
| `401` / `-32001 Authorization header required` | No credential sent. The connection is not configured |
| `-32001 principal has expired` | The api-key's expiry has passed. Trakk reissues it; nothing is wrong with the file |
| `-32001 principal lacks lifecycle:run scope` | The key is valid but not entitled to this tool. Ask Trakk to add the scope |
| `404`, or HTML instead of JSON | Wrong URL. `GET` the endpoint — it should answer with a service name |
| `-32603 lifecycle_report failed: …` | The ZIP could not be read. Usually not an export, or an export missing its member tables |
| A result with `engineReady: false` | The file parsed but the engine could not run — almost always a missing cost index. The numbers are not usable |

Report a failure as what it is. A credential problem is not a data problem, and saying "the model could not be analysed" when the key expired sends the user looking in the wrong place.
