# Build Tracker Overlay

The build tracker overlay is an optional in-game HUD powered by EDMCModernOverlay.

It shows a table of project needs and your available cargo.

![RavenColonial overlay controls](images/ravencolonial-plugin-overlay-controls.png)

![RavenColonial build overlay preview](images/ravencolonial-build-overlay-preview.png)

## Requirements

1. EDMC running with RavenColonial EDMC enabled.
2. EDMCModernOverlay installed and enabled.
3. Elite Dangerous in borderless or windowed mode.

Linux note: test EDMCModernOverlay by itself first. Some Linux desktop environments need compositor or window-manager tuning before any overlay can draw.

## Enable the Overlay

On the RavenColonial EDMC tab:

1. Check **Enable Overlay**.
2. Optionally check **Always On**.
3. Press the overlay refresh button, or plan-location refresh, to load build rows.
4. Choose a build project or **Track All**.
5. Optionally enable **Enable Carrier Tracking**.

Uncheck **Enable Overlay** to disable the overlay controls and clear the HUD.

## Overlay Columns

| Column | Source | Meaning |
|---|---|---|
| Commodity | RavenColonial project need, grouped by Elite market category. |
| Need | Remaining need from RavenColonial, or live depot journal data when docked at the matching build. |
| Ship | Local EDMC ship cargo state from journal/CAPI tracking. |
| FC | Optional Fleet Carrier surplus or deficit from the local FC manifest cache. |

The Ship column is local-only. It does not come from RavenColonial.

## Assignment Column

The optional assignment column appears when project commodities have assignments.

It marks:

- commodities assigned to you
- commodities assigned to another commander

If no assignments apply, the column is hidden.

## Footer Lines

The footer shows:

- total remaining units
- estimated trips in the current ship
- optional Fleet Carrier deficit and trips
- optional selected-carrier capacity line when local free-space data exists

Trip estimates use the current ship cargo capacity known to EDMC.

If a tracked Fleet Carrier has an active jump request, the overlay footer can also show jump countdown lines such as departure timing, pad lockdown, jump initiation, and post-jump cooldown.

## Fleet Carrier Column

When carrier tracking is enabled:

- **All** combines linked carriers for the selected project or Track All set.
- A callsign shows only that carrier.
- Positive values mean the carrier has surplus over the project need.
- Negative values mean the carrier does not have enough to cover that commodity.
- `sync` means the selected carrier manifest is not available locally and should be refreshed.

The overlay does not poll RavenColonial during normal redraws.

## Carrier Manifest Refresh Button

The refresh button beside the carrier dropdown is a manual fallback.

When one carrier is selected:

- it reloads that carrier with `GET /api/fc/{marketId}`
- it replaces the local overlay manifest cache for that carrier

When **All** is selected:

- it reloads each linked carrier in the dropdown

After clicking, the button becomes disabled and shows a live 60-second countdown. The refresh symbol returns when the cooldown ends.

## Fonts and Themes

The plugin bundles Oxanium and installs it into EDMCModernOverlay when available. Restart EDMC after first install so the overlay client reloads the font.

Overlay themes are selected in **File -> Settings -> RavenColonial_EDMC**.

The HUD uses:

- colored headers and values
- transparent overlay messages
- a semi-transparent panel
- alternating row bands
- vertical rules between numeric columns

## Troubleshooting

| Symptom | Check |
|---|---|
| No overlay appears | Confirm EDMCModernOverlay is installed, enabled, and can draw its own test overlay. |
| Dropdown says Please Refresh | Press overlay refresh after the commander and system context are loaded. If Search fails, the popup still appears but the dropdown stays on this label. |
| No Build Projects | The refreshed system has no active build rows, or a known-system refresh failed and fell back to this stable state. |
| FC column says sync | Use the carrier refresh button or wait for a context-allowed manifest seed. |
| Capacity footer missing | The selected carrier has no matching local `freeSpace` cache entry. |
