# Data Sources and API Behavior

This page explains where each visible value comes from and which actions write to RavenColonial.

## Overlay Column Sources

| Overlay value | Source |
|---|---|
| Build name/system/type | RavenColonial project data. |
| Need (Breakdown) | Selected project's cached commodities, fetched from RavenColonial and updated by depot journal data for that matching build. |
| Ship | Local EDMC commander ship cargo state from journal/CAPI tracking. |
| FC's / callsign (Breakdown) | Local Fleet Carrier manifest cache, seeded from RavenColonial and updated by journal deltas; displayed as stock minus need. |
| Purchase (Simplified) | Remaining need minus local ship cargo and selected carrier stock, stopping at zero. Unknown required carrier manifests show sync. |
| Capacity footer (Breakdown) | Local owner capacity cache from CAPI or CarrierStats style data; one selected carrier outside Track All. |

Project demand is isolated by build ID. Docking at project A updates A's entry without replacing the needs of selected project B. Track All sums active entries from the tracked project cache, including when only the popout is enabled; it does not require a Modern Overlay renderer.

**Show Completed Commodities** controls visibility, not server completion: by default fully stocked categories and zero-need rows are hidden. Restoring them uses rows retained in the cache. Simplified's footer still totals remaining construction need, which can exceed Purchase because available cargo still needs delivering.

## What Comes From the Journal

The plugin reads Elite Dangerous journal events through EDMC.

Important events:

| Event | Use |
|---|---|
| `LoadGame` | Commander and ship context. |
| `Docked` / `Location` | Dock context, station, market ID, repair eligibility. |
| `Cargo` | Commander ship cargo state; it does not infer Squadron Carrier manifest changes. |
| `MarketBuy` / `MarketSell` | Ship cargo and Fleet Carrier cargo delta handling. |
| `CargoTransfer` | Transfers between ship and Fleet Carrier. |
| `ColonisationConstructionDepot` | Authoritative remaining construction need. |
| `ColonisationContribution` | Commander contribution history. |
| `CarrierStats` style data | Owner free-space cache when available. |

## What Comes From Supported EDMC CAPI Hooks

The plugin uses only supported EDMC Companion hook payloads:

| Hook | Use |
|---|---|
| `cmdr_data` | Commander identity hints and optional profile/cache data. |
| `cmdr_data_legacy` | Legacy-galaxy profile/cache data. |
| `capi_fleetcarrier` | Owner-visible Fleet Carrier capacity and cargo snapshots when available. |

The plugin does not use the unsupported Companion `/squadron` endpoint. Squadron Fleet Carrier behavior remains journal-driven through linked `marketId` values and `StationServices` / `squadronBank` signals.

## Construction Need vs Contribution History

The plugin keeps remaining need and commander history separate.

Remaining need:

```text
PATCH /api/project/{buildId}
```

with depot-derived `commodities`, `maxNeed`, and `colonisationConstructionDepot`.

Commander history:

```text
POST /api/project/{buildId}/contribute/{cmdr}
```

This records what the commander delivered but does not subtract remaining need.

The plugin avoids the web-style supply endpoint for journal-driven depot sync because it would risk double-applying delivery amounts.

## Fleet Carrier Cargo Writes

Eligible Fleet Carrier cargo moves use:

```text
PATCH /api/fc/{marketId}/cargo
```

The body is a commodity delta map. Positive values add to the carrier; negative values remove from it.

Eligibility is built from profile-linked carriers plus active-project linked carriers.

The deliberate **Edit Carrier Manifest** action uses `POST /api/fc/{marketId}/cargo` with absolute totals to replace the full manifest. A successful save also replaces the local carrier cache. This is separate from the signed deltas sent by journal-driven PATCH updates.

## Fleet Carrier Cargo Reads

Initial linked carrier data can come from:

```text
GET /api/cmdr/{cmdr}/fc/all
```

Active project carrier eligibility can come from:

```text
GET /api/cmdr/{cmdr}/active
```

Manual overlay manifest refresh uses:

```text
GET /api/fc/{marketId}
```

## Project and Location Reads

Current dock project lookup:

```text
GET /api/system/{id64}/{marketId}
```

Project details:

```text
GET /api/project/{buildId}
```

Plan-site refresh always uses your current journal system, irrespective of Search:

```text
GET /api/v2/system/{id64}/architect
GET /api/v2/system/{id64}/sites
```

The separate build-project refresh uses the sites route with either the current system's id64 (**Search** off) or the typed, URL-encoded system name (**Search** on):

```text
GET /api/v2/system/{nameOrNum}/sites
```

It keeps active build rows, not unlinked `plan` rows. For a remote system, enable Search, enter its name, refresh beside **Select Build Project**, then select a project or Track All to fetch project details. A successful plan-site refresh also replaces the build list with the current system's rows. See [remote lookup](Build-Tracker-Overlay#view-builds-remotely-while-traveling).

Link worker safety checks use fresh live reads before `PUT /api/project`.

## Site Repair Writes

Completed-site MarketID or name repair uses targeted site PATCH behavior:

```text
PATCH /api/v2/system/{nameOrNum}/sites/{siteId}
```

The plugin sends only the field it is repairing, such as `marketId` or `name`.

## What Does Not Happen

The plugin does not continuously poll RavenColonial for overlay redraws.

The plugin does not use overlay carrier selection alone to decide whether to PATCH cargo.

The plugin does not use `POST /api/project/{buildId}/supply/{cmdr}` for journal-driven construction deliveries.

The plugin does not call the unsupported Companion `/squadron` endpoint.

The plugin does not currently write Fleet Carrier metadata or location routes during normal cargo sync.
