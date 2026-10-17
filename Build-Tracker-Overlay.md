# Build Tracker Overlay and Popout

The build tracker is an optional project table that can render either as an in-game HUD powered by EDMCModernOverlay or as an EDMC-dark **Popout Tracker** window.

It shows a table of project needs and your available cargo.

**Away from the build system?** Check **Search**, enter the system containing your projects, and refresh beside **Select Build Project**. Without Search, that button looks up your current in-game system. See the [remote lookup steps](#view-builds-remotely-while-traveling) below.

The screenshots below show an earlier layout. Version 1.8.3 puts the Search system-name textbox on its own row above the build picker and supports both **Breakdown** and **Simplified** formats.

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
3. For your current system, leave **Search** off and press refresh beside **Select Build Project**. For another system, follow the Search steps below.
4. Choose a build project or **Track All**.
5. Optionally enable **Enable Carrier Tracking**.

**Enable Overlay** and **Popout Tracker** are mutually exclusive. When one mode is active, the other checkbox is hidden. In popout mode, **Always On** is hidden because the tracker is a normal window.

Uncheck **Enable Overlay** to clear the HUD. Uncheck **Popout Tracker** or close the popout window to close the window and return the row to its normal state.

## View Builds Remotely While Traveling

1. Enable **Enable Overlay** or **Popout Tracker**.
2. Check **Search** on the main plugin tab.
3. Type the system containing your builds in the system-name textbox above **Select Build Project**. The placeholder is not a query; enter the actual system name.
4. Click the refresh button beside **Select Build Project**.
5. Select one project or **Track All** from the refreshed list. Repeat this selection after each manual build-list refresh, which clears the previous selection.

You can use this lookup while outside that system. For the in-game HUD, check **Always On** to see the tracker while undocked; the popout is a normal window and does not need that option. To return to a lookup of your current system, uncheck Search and refresh the build list again.

**Select Plan Site** has a separate refresh button that always uses your current journal system, even with Search checked. Its successful refresh also replaces the tracker list with the current system's build rows. Use the build-project refresh for remote tracking.

Search returns active build projects. Unlinked sites still in `plan` status are viewed remotely on the [RavenColonial website](https://ravencolonial.com); they do not appear in **Select Build Project**. Creating or linking a site still requires the matching construction dock. See [Plan Locations and Linking](Plan-Locations-and-Linking).

## Tracker Formats

Choose **Overlay Format** in **File -> Settings -> RavenColonial_EDMC**. The choice applies to both the HUD and popout; **Breakdown** is the default.

### Breakdown

| Column | Source | Meaning |
|---|---|---|
| Commodity | RavenColonial project data. | Commodity name grouped by Elite market category. |
| Need | Selected project's cached remaining need. | Network project data, updated by depot journal data for that matching build. |
| Ship | Local EDMC ship cargo state. | Units in your current hold; zero is shown blank. |
| FC's / callsign | Local Fleet Carrier manifest cache. | Optional carrier stock minus remaining project need. |

The Ship column is local-only. It does not come from RavenColonial.

Docking at a different construction project updates that project's cache without replacing the needs of the project you selected. Rapid project changes use the latest selection rather than an older in-flight response.

### Simplified

Simplified replaces the Need, Ship, and carrier columns with one **Purchase** column:

```text
Purchase = max(0, remaining need - ship cargo - selected carrier cargo)
```

With carrier tracking off, only ship cargo is subtracted. With it on, a callsign uses that carrier and **All** uses the combined linked carriers. For example, 1,000 needed minus 200 in your ship and 500 in the selected carrier leaves **300** to purchase.

An unknown selected carrier manifest shows **sync** when its stock is needed to calculate Purchase. If your ship already covers the need, Purchase is zero even before that manifest is known. The footer's total remaining need and ship trips still describe construction need, rather than the sum of the Purchase column.

## Show Completed Commodities

By default, both formats hide a whole commodity category when ship and selected carrier cargo cover every row in it. A covered commodity can still appear within a category that has other outstanding needs. Categories with unknown cargo amounts stay visible.

Check **Show Completed Commodities**, below carrier tracking on the main tab, to restore covered categories and zero-need commodities retained in the project cache. The choice is saved between sessions. Footer summaries can remain visible when every category is hidden.

## Assignment Column

The optional assignment column appears when a single project's commodities have assignments.

It marks:

- `*` for commodities assigned to you
- `x` for commodities assigned to another commander

If no assignments apply, the column is hidden. Track All does not merge per-project commander assignments.

## Footer Lines

Both formats can show:

- total remaining units
- estimated trips in the current ship

**Breakdown** can also show Fleet Carrier deficit and trips, plus a selected-carrier capacity line when local free-space data exists. **Simplified** uses Purchase in the table and does not show those carrier footer lines.

Trip estimates use the current ship cargo capacity known to EDMC.

If a tracked Fleet Carrier has an active jump request, the overlay footer can also show jump countdown lines such as departure timing, pad lockdown, jump initiation, and post-jump cooldown.

## Fleet Carrier Stock

When carrier tracking is enabled in **Breakdown**:

- **All** combines linked carriers for the selected project or Track All set.
- A callsign shows only that carrier.
- Positive values mean the carrier has surplus over the project need.
- Negative values mean the carrier does not have enough to cover that commodity.
- `sync` means the selected carrier manifest is not available locally and should be refreshed.

In **Simplified**, the same carrier choice changes Purchase instead of adding a carrier column.

With **All**, missing manifests leave Simplified Purchase unknown unless ship cargo covers the commodity. Breakdown can show a partial combined stock from the manifests already loaded; refresh all linked carriers before trusting the combined deficit.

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

**Row Highlight Opacity** in settings adjusts alternating row bands in both formats, from **0%** (hidden) to **100%** (opaque); the default is **8%**. Save settings to apply it.

The popout uses the same rows, colors, row bands, and footer text as the HUD. It dynamically resizes when tracker content changes and remembers its last reachable position across toggles and EDMC restarts. If a saved position is off-screen after a display change, it centers on EDMC's display. Use **Reset and show Popout Tracker** in settings to recover a hidden or minimized window and bring it to the foreground. Linux/XWayland uses the custom title bar and drag behavior without a duplicate native title bar where supported.

## Popout Copy Button

The popout title bar includes a copy button next to **Popout Tracker**.

Click it to copy the current tracker as a Discord-friendly fixed-width code block wrapped in triple backticks. Paste directly into Discord to keep commodity columns aligned.

<img src="images/ravencolonial-discord-copy-example.png" alt="Discord-friendly pasted Popout Tracker text" width="520">

The copied output intentionally omits:

- the **Ship** column
- the "trips in this ship" footer row
- Fleet Carrier jump-timer rows

In **Breakdown**, the copy keeps the FC deficit line when carrier data is usable. In **Simplified**, the copy keeps the Purchase column; that quantity already reflects your ship cargo and selected carrier stock.

## Troubleshooting

| Symptom | Check |
|---|---|
| No overlay appears | Confirm EDMCModernOverlay is installed, enabled, and can draw its own test overlay. |
| Popout window closed | The Popout Tracker checkbox turns off and the main-tab tracker controls return to their normal inactive state. |
| Popout is off-screen, hidden, or minimized | Use Reset and show Popout Tracker in settings. |
| Discord copy omits Ship or jump timer rows | This is intentional. The copy format is for shared project need and FC deficit text. |
| Dropdown says Please Refresh | Load commander/system context, or enable Search and enter the build system's name, then refresh beside Select Build Project. |
| Refresh while traveling shows the wrong system or no builds | Use Search and the destination system's name. Plan-site refresh remains tied to your current system. |
| No Build Projects | The requested system may have no active builds, or a failed request left no rows. Check the spelling and issue log; this label alone does not prove the system has no builds. |
| FC's or Purchase says sync | Use the carrier refresh button or wait for a context-allowed manifest seed. |
| Commodity categories disappeared | Ship and selected carrier stock cover them. Enable Show Completed Commodities to restore them. |
| Capacity footer missing | Use Breakdown, select one carrier outside Track All, and confirm matching local freeSpace data exists. |
