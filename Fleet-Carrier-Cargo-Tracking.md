# Fleet Carrier Cargo Tracking

Fleet Carrier tracking has two related jobs:

1. Keep RavenColonial FC cargo data updated when eligible cargo moves in or out.
2. Show carrier stock against build-project need in the overlay.

## Which Carriers Are Eligible for Cargo PATCH Updates

The plugin builds an eligible carrier market ID set from:

- carriers linked in your RavenColonial commander profile
- carriers listed as `linkedFC` on your active RavenColonial projects

The active project data comes from:

```text
GET /api/cmdr/{cmdr}/active
```

If the same market ID appears in both places, it is tracked once. This avoids double PATCH updates for your own carrier when it is also linked to a project.

## How Cargo Changes Are Sent

When eligible cargo moves in or out of a tracked carrier, the plugin sends signed deltas to:

```text
PATCH /api/fc/{marketId}/cargo
```

Examples:

```json
{ "steel": 120 }
{ "steel": -64 }
```

Positive values add cargo to the carrier. Negative values remove cargo from the carrier.

## How the Plugin Knows the Carrier

Cargo updates are based on journal/CAPI context and eligible market IDs, not overlay selections.

Overlay selections control what you see. They do not grant update eligibility by themselves.

## Overlay Display Carriers

A build project can include linked FC display data. The overlay can show those carriers in the carrier dropdown.

Display is not the same as cargo update eligibility.

A project-linked display carrier becomes cargo PATCH eligible only when its market ID is included in the commander active-project linked FC data described above.

## Local Manifest Cache

The overlay uses a local per-market cargo manifest map.

Sources include:

- RavenColonial server snapshots
- supported EDMC CAPI snapshots (`capi_fleetcarrier`) when freshness checks allow them
- journal cargo deltas
- manual carrier manifest refreshes

Full RavenColonial server snapshots replace the local manifest. Journal deltas then update the matching local manifest live.

## Missing Manifest Behavior

If a selected carrier does not have a local manifest:

1. The overlay makes one guarded seed request for the selected carrier when allowed.
2. If the manifest still cannot be loaded, the FC column shows `sync`.
3. It does not treat missing cargo as zero stock.

This avoids false negative deficits such as `-761` when the real problem is an unknown manifest.

## Manual Manifest Refresh

The carrier dropdown has a refresh button.

With one callsign selected:

```text
GET /api/fc/{marketId}
```

With **All** selected:

```text
GET /api/fc/{marketId}
```

is called once for each linked carrier in the picker.

After clicking, the button is disabled for 60 seconds and shows a live countdown.

## Fleet Carrier Jump Countdown

When the plugin sees a carrier jump request, the overlay can show a countdown block in its footer for that carrier.

The lines are localized and can include:

- departure timing
- landing pad lockdown timing
- jump initiation timing
- post-jump cooldown timing

These lines are informational only. They do not change cargo tracking or manifest refresh behavior.

## Owner Capacity Cache

The selected-carrier capacity footer uses local owner-visible free-space data.

The cache file is:

```text
fc_owner_capacity_cache.json
```

It is stored in the plugin folder.

The capacity footer appears only when:

- a single carrier is selected
- the selected market ID has a cached `freeSpace` value
- the overlay is not in Track All aggregate mode

If no matching capacity cache exists, the row is hidden.

## Stealth Mode

If **Stealth: Fleet Carrier data** is enabled, the plugin does not send Fleet Carrier commodity or CAPI cargo sync to RavenColonial.

## Squadron Carriers

Squadron Fleet Carrier tracking is journal-driven. The plugin does not call the unsupported Companion `/squadron` endpoint.

The squadron path uses the same linked `marketId` eligibility as other carriers and detects squadron carrier context from journal services such as `squadronBank`. Market trades, cargo transfers, and the guarded squadron cargo resync path can still update eligible carrier cargo when stealth mode is off.
