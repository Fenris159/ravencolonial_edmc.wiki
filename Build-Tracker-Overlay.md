# Build Tracker Overlay and Popout

The build tracker is an optional project table that can render either as an in-game HUD powered by EDMCModernOverlay or as an EDMC-dark **Popout Tracker** window.

It shows a table of project needs and your available cargo.

<img src="images/ravencolonial-plugin-overlay-controls.png" alt="RavenColonial overlay controls" width="291">

<img src="images/ravencolonial-build-overlay-preview.png" alt="RavenColonial build overlay preview" width="338">

## Requirements

1. EDMC running with RavenColonial EDMC enabled.
2. For the in-game HUD only: EDMCModernOverlay installed and enabled.
3. For the in-game HUD only: Elite Dangerous in borderless or windowed mode.

Linux note: test EDMCModernOverlay by itself first. Some Linux desktop environments need compositor or window-manager tuning before any overlay can draw.

The **Popout Tracker** does not require EDMCModernOverlay. It opens a separate EDMC-dark window with the same tracker layout and can be easier to find because it appears on the taskbar where the platform supports separate tool windows.

<img src="images/ravencolonial-popout-tracker-window.png" alt="Popout Tracker window beside EDMC" width="520">

## Enable the Tracker

On the RavenColonial EDMC tab:

1. Check **Enable Overlay** for the in-game HUD, or **Popout Tracker** for the secondary window.
2. In overlay mode, optionally check **Always On**.
3. Press the overlay refresh button, or plan-location refresh, to load build rows.
4. Choose a build project or **Track All**.
5. Optionally enable **Enable Carrier Tracking**.

**Enable Overlay** and **Popout Tracker** are mutually exclusive. When one mode is active, the other checkbox is hidden. In popout mode, **Always On** is hidden because the tracker is a normal window.

Uncheck **Enable Overlay** to clear the HUD. Uncheck **Popout Tracker** or close the popout window to close the window and return the row to its normal state.

## Overlay Columns

| Column | Source | Meaning |
|---|---|---|
| Commodity | RavenColonial project need, grouped by Elite market category. |
| Need | Remaining need from RavenColonial, or live depot journal data when docked at the matching build. |
| Ship | Local EDMC ship cargo state from journal/CAPI tracking. |
| FC | Optional Fleet Carrier surplus or deficit from the local FC manifest cache. |

The Ship column is local-only. It does not come from RavenColonial.

In the popout, the numeric header is spaced as `Need/Ship/FC` so the columns stay readable in the narrower window.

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

The popout also tries to use the bundled Oxanium font through Tk. If the platform cannot register it, the popout falls back to EDMC's default font.

Overlay themes are selected in **File -> Settings -> RavenColonial_EDMC**. The selected tracker text colors apply to the HUD and popout, but the popout window chrome and body always use an EDMC-dark style.

The HUD uses:

- colored headers and values
- transparent overlay messages
- a semi-transparent panel
- alternating row bands
- vertical rules between numeric columns

The popout uses the same rows, colors, row bands, and footer text as the HUD. It dynamically resizes when the selected project, Track All totals, carrier column, or footer lines change, and it remembers its last position across toggles and EDMC restarts.

## Popout Copy Button

The popout title bar includes a copy button next to **Popout Tracker**.

Click it to copy the current tracker as a Discord-friendly fixed-width code block wrapped in triple backticks. Paste directly into Discord to keep commodity columns aligned.

<img src="images/ravencolonial-discord-copy-example.png" alt="Discord-friendly pasted Popout Tracker text" width="520">

The copied output intentionally omits:

- the **Ship** column
- the "trips in this ship" footer row
- Fleet Carrier jump-timer rows

If carrier tracking has usable data, the copy keeps the FC deficit line so other commanders can see what still needs to be staged or moved from carriers.

## Troubleshooting

| Symptom | Check |
|---|---|
| No overlay appears | Confirm EDMCModernOverlay is installed, enabled, and can draw its own test overlay. |
| Popout window closed | The Popout Tracker checkbox turns off and the main-tab tracker controls return to their normal inactive state. |
| Popout opens in an old position | Move it to the preferred spot; the last position is remembered. |
| Discord copy omits Ship or jump timer rows | This is intentional. The copy format is for shared project need and FC deficit text. |
| Dropdown says Please Refresh | Press overlay refresh after the commander and system context are loaded. If Search fails, the popup still appears but the dropdown stays on this label. |
| No Build Projects | The refreshed system has no active build rows, or a known-system refresh failed and fell back to this stable state. |
| FC column says sync | Use the carrier refresh button or wait for a context-allowed manifest seed. |
| Capacity footer missing | The selected carrier has no matching local `freeSpace` cache entry. |
