# am-agent

Asset-management skills for Claude, from [Trakk Assets](https://trakkassets.com).

## Install

Open the plugin marketplace interactively and add this repo as a source:

```
/plugin
```

Choose **Add marketplace** and enter:

```
TrakkAssets/am-agent
```

Then install the skill you want from the list. The one-line form works too, if your client
supports it:

```
/plugin marketplace add TrakkAssets/am-agent
/plugin install lifecycle-review@am-agent
```

If `/plugin marketplace add` reports that it cannot find the source, use the interactive
route above — it is the same operation and it is what we have verified.

## Skills

### `lifecycle-review`

Turns a **Trakk Lifecycle model export** into something you can interrogate in
conversation — "is this model complete?", "what does the next 30 years cost?", "what is the
overdue renewal backlog?", "why is this asset's replacement cost wrong?" — without opening
the app.

It runs **Trakk's own engine**, server-side, over the export you supply: the model validated
against the full check suite, the renewal schedule asset by asset, replacement costs
index-adjusted, the cashflow over whatever horizon you ask for, what-if scenarios, the app's
charts, coverage, and the data gaps that make a total an understatement. The numbers are
stamped with the engine version and the export's date, so a report is auditable years later.

Input is a `lifecycle-model-*.zip` as the app exports it.

### `asset-register`

Builds a Trakk-shaped asset register from your own spreadsheets or a legacy export —
profiles the columns, maps them to Trakk fields, infers a parent hierarchy, validates, and
emits a register ready for `lifecycle-review` and the Trakk app importer.

## `lifecycle-review` needs a Trakk connection

**There is nothing to install and no engine to deploy.** The costing engine runs on Trakk's
servers and the skill reaches it over MCP. What you need from Trakk is one URL and one
api-key:

```
https://api.trakkassets.com/mcp/
Authorization: Key <your-api-key>
```

Add that as an MCP server in your client. A `GET` on the URL answers with the service name
and protocol version and needs no credential, so you can confirm the URL is reachable
before troubleshooting the key.

Keys carry an **expiry date**. An expired key returns `principal has expired` and Trakk
reissues it — the file is fine, the credential is not.

## What it will not do

It does not write back to the Trakk platform. To change a model you edit it in the app, or
edit the CSVs and use the app's **Import model (.zip)**.

It does not reach your live Trakk organisation. Everything is computed from the export you
supply, so the answer describes the model as at the export date.

Costs are in today's dollars, index-adjusted and undiscounted — exactly as the app
forecasts them. There is no NPV here.

The server is versioned and gains capability over time — validation, scenarios, charts and
longer horizons arrive as the hosted engine is expanded. The skill asks the server what it
offers and works from that, so it stays correct against whichever version you are connected
to.

## Support

Issues and questions: <https://github.com/TrakkAssets/am-agent/issues>
