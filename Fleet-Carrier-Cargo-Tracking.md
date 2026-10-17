# Fleet Carrier Cargo Tracking

Fleet Carrier tracking has two related jobs:

1. Keep RavenColonial FC cargo data updated when eligible cargo moves in or out.
2. Show carrier stock against build-project need in the HUD or popout: carrier deltas in **Breakdown**, or stock subtracted from **Purchase** in **Simplified**.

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
2. If the manifest still cannot be loaded, the carrier column in **Breakdown** shows `sync`. In **Simplified**, Purchase shows `sync` when carrier stock is needed to calculate it; ship cargo covering the need can still produce zero.
3. It does not treat missing cargo as zero stock.

This avoids false negative deficits such as `-761` when the real problem is an unknown manifest.

With **All** selected, Simplified waits for every linked manifest unless ship cargo already covers the commodity. Breakdown can display a partial combined stock using only loaded manifests; use carrier refresh to load all of them before trusting that deficit. The same carrier selection drives category visibility: covered categories are hidden in both formats unless **Show Completed Commodities** is checked. Unknown purchase amounts keep categories visible.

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

This refresh updates cargo only. For active builds in a remote system, check **Search**, enter the build system's name, and refresh beside **Select Build Project**. **Select Plan Site** refresh remains tied to your current in-game system. See [remote tracker lookup](Build-Tracker-Overlay#view-builds-remotely-while-traveling).

## Edit Carrier Manifest

Use **Edit Carrier Manifest** on the main plugin tab when RavenColonial's recorded cargo totals need a manual correction:

1. Open the editor and choose a linked carrier by callsign.
2. Edit its commodity quantities as non-negative whole-number totals. You can add commodities or remove rows.
3. Click **Save** when the values are valid and changed.

Saving uses `POST /api/fc/{marketId}/cargo` to replace the full manifest with the entered totals, rather than applying journal-style deltas. A successful save replaces the local manifest and refreshes tracked cargo. The refresh button beside the tracker carrier picker only reloads data; it does not save editor changes.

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

- **Breakdown** format is selected
- a single carrier is selected
- the selected market ID has a cached `freeSpace` value
- the overlay is not in Track All aggregate mode

If no matching capacity cache exists, the row is hidden.

## Stealth Mode

**Stealth: Fleet Carrier data** stops automatic journal/CAPI carrier cargo sync to RavenColonial. Manually saving **Edit Carrier Manifest** still sends the entered totals to RavenColonial.

## Squadron Carriers

Squadron Fleet Carrier tracking is journal-driven. The plugin does not call the unsupported Companion `/squadron` endpoint.

The squadron path uses the same linked `marketId` eligibility and signed `MarketBuy`, `MarketSell`, and `CargoTransfer` delta handling as other carriers. Journal services such as `squadronBank` identify squadron carrier context. A `Cargo` event updates commander ship cargo; the old inferred Squadron Carrier resync from ship-cargo differences has been removed.
