# Troubleshooting and Logs

Use this page when the plugin does not behave as expected.

## First Checks

1. Confirm EDMC is running and logged into the correct commander.
2. Confirm the RavenColonial plugin tab shows `Ravencolonial: Ready`.
3. Confirm your RavenColonial API key is saved in plugin settings.
4. Restart EDMC after installing or updating the plugin.
5. If using the in-game overlay, confirm EDMCModernOverlay can draw its own test overlay. Popout Tracker does not require EDMCModernOverlay.

## Log Locations

Typical Windows paths:

```text
%LOCALAPPDATA%\EDMarketConnector\logs\EDMarketConnector.log
%LOCALAPPDATA%\EDMarketConnector\logs\EDMarketConnector-debug.log
%LOCALAPPDATA%\EDMarketConnector\plugins\RavenColonial_EDMC\logs\RavenColonial_EDMC.log
```

Typical Linux paths:

```text
~/.local/share/EDMarketConnector/logs/EDMarketConnector.log
~/.local/share/EDMarketConnector/plugins/RavenColonial_EDMC/logs/RavenColonial_EDMC.log
```

When reporting an issue, attach the RavenColonial issue log if it exists.

If `RavenColonial_EDMC.log` is missing because the plugin folder is read-only or issue-log initialization failed, use the EDMC main log instead. Startup will log a fallback hint there.

## EDMC Version Warning

RavenColonial EDMC is tested against EDMC **6.1.2** and newer.

If the plugin warns that EDMC is below the tested minimum, update EDMC first, then restart EDMC and check the plugin again. The warning is advisory unless the release notes identify a specific EDMC version as known-incompatible.

## Overlay Does Not Appear

Check:

- EDMCModernOverlay is installed and enabled.
- EDMCModernOverlay can display a test overlay.
- Elite is in borderless or windowed mode.
- The overlay dependency section in RavenColonial settings does not report a missing package.
- The overlay row is enabled in the main plugin tab.

On Linux, compositor/window-manager behavior can prevent overlay drawing. Test EDMCModernOverlay independently before debugging RavenColonial overlay payloads.

If an older RavenColonial font-weight compatibility patch causes Modern Overlay renderer crashes, update RavenColonial to **1.8.3** and restart EDMC. **Install overlay fonts** in plugin settings can retry the font and compatibility setup; unsupported renderer layouts are left unchanged and logged.

If you only need the tracker table, use **Popout Tracker**. It opens an EDMC-dark window, can appear on the taskbar where supported, and avoids the external overlay stack.

## Popout Tracker Issues

If the popout does not appear:

1. Confirm **Enable Overlay** is not active. The two tracker modes are mutually exclusive.
2. Open **File -> Settings -> RavenColonial_EDMC** and click **Reset and show Popout Tracker**. This activates popout mode, centers it on EDMC's display, restores a hidden or minimized window, and brings it to the front.
3. Restart EDMC after updating plugin files; Python modules are loaded at startup.

The plugin remembers reachable positions across toggles and EDMC restarts and checks saved positions against connected displays. If a display change strands the window, it should recenter automatically; use the reset button if you still cannot reach it.

If copied Discord text is missing the Ship column, "trips in this ship", or jump-timer lines, that is expected. The copy format is intended for shared project need and carrier deficit information, not local hold state or live timer rows.

## Refresh Errors or Missing Builds While Traveling

Check which refresh button you are using:

- **Select Plan Site** refresh always looks up your current in-game system. If you are traveling, this can be a transit system with no relevant plans, and its API lookup can fail. Search does not change this button's target.
- Refresh beside **Select Build Project** uses the current system unless **Search** is enabled with a system name entered.

To track active builds remotely:

1. Enable **Enable Overlay** or **Popout Tracker**.
2. Check **Search**.
3. Enter the system containing your builds in the textbox above **Select Build Project**. The placeholder or an empty textbox is not a valid query.
4. Click refresh beside **Select Build Project**, then select a project or **Track All**. Manual build-list refresh clears the previous selection.
5. For the in-game HUD while undocked, enable **Always On**. The popout does not need it.

Search returns active builds. Sites still in unlinked `plan` status must be viewed remotely on the RavenColonial website. To link them, return to the matching construction dock and use plan-site refresh. See [Plan Locations and Linking](Plan-Locations-and-Linking).

## Build Dropdown Says Please Refresh or No Build Projects

`Please Refresh` means the tracker has no loaded build list or lookup target yet. For a current-system lookup, wait for commander and journal system context after `LoadGame`, then refresh beside **Select Build Project**. For a remote lookup, use the Search steps above.

An empty Search shows **Enter a system name.** in a popup and does not run a lookup. Without Search or journal system context, the popup says **No system context**.

`No Build Projects` can mean the requested system has no active builds. An HTTP failure can also leave that label when there are no cached rows; previous rows may remain if they were already loaded. API request failures are logged, so the dropdown label alone is not proof that a system has no builds. Check system spelling and the RavenColonial issue log before reporting a missing project.

## Plan-Site Refresh Errors

`Plan sites error` is accompanied by a popup for missing system context, missing commander context, or an API failure. Read the popup and use **Copy Error Msg** for a report. If you have changed systems while a refresh is in flight, results from the old system are ignored; refresh again after arrival if you need that system's plans.

## Plan Dropdown Clears After System Change

This is intentional.

Plan-location rows loaded by the in-system refresh belong only to the current system. When you change systems, the list clears so a stale plan row cannot be linked to the wrong system.

This clearing does not mean remote tracker lookup is unavailable. Use **Search**, enter the build system's name, and refresh beside **Select Build Project**.

## Commodity Categories Disappeared or No Purchases Needed

Version 1.8.3 hides a category in either format when your ship and selected carrier stock cover all its commodities. **No purchases needed** means the visible shopping requirements are covered; cargo can still need delivering to finish construction.

Check **Show Completed Commodities**, below carrier tracking, to restore covered categories and cached zero-need rows. A covered row can remain visible within a category that has other outstanding commodities. Unknown manifest amounts keep a category visible.

## FC's or Purchase Shows sync

`sync` means carrier stock needed for the calculation is not known locally. In **Breakdown** it appears for a selected callsign with no manifest; in **Simplified** it appears in Purchase. A commodity already covered by ship cargo can show zero Purchase even if carrier stock is unknown.

With **All**, Simplified waits for every linked manifest unless ship cargo already covers the commodity. Breakdown can show combined stock from only the manifests loaded so far, so refresh all carriers before trusting the combined deficit.

Use the carrier refresh button beside the carrier dropdown. With one carrier selected it reloads that carrier; with **All** selected it reloads every linked carrier.

If refresh fails, check the RavenColonial issue log for the `GET /api/fc/{marketId}` result.

## Purchase and Footer Totals Differ

**Simplified** Purchase subtracts ship and selected carrier stock from remaining construction need. The total-need and ship-trip footer still describes the construction need before those subtractions. Goods already staged in your ship or carrier still need delivering. Switch to **Breakdown** to see Need, Ship, and carrier deltas separately; carrier deficit/capacity footers are available only in Breakdown.

## Carrier Refresh Button Is Missing

The button should appear beside the Fleet Carrier dropdown after the plugin version with that UI is loaded.

If it does not:

1. Confirm the installed plugin files match the version you expect.
2. Restart EDMC after updating.
3. Check the RavenColonial issue log for startup errors.

Python modules are loaded at EDMC startup. Copying files into the plugin folder while EDMC is running will not update the live UI until restart.

## Fleet Carrier Cargo Does Not PATCH

Check:

- Your RavenColonial API key is present.
- Stealth Fleet Carrier data is not enabled.
- The carrier market ID is eligible through your commander profile or active project linked FC data.
- The journal event actually describes cargo moving in or out of that carrier.

Overlay selection alone does not make a carrier PATCH eligible.

## Create or Link Is Blocked

Common reasons:

- no current commander name yet
- no system address or market ID yet
- no depot snapshot yet
- the selected plan row is no longer `plan`
- a project already exists at the dock
- a completed project record blocks duplicate create/link
- the selected plan row is missing required fields

Refresh, re-dock, or wait a few seconds after docking so the journal can emit the needed depot data.

## What to Include in a Bug Report

Include:

- plugin version
- EDMC version
- operating system
- whether EDMCModernOverlay is installed
- whether the problem happened docked or undocked
- current system and station if relevant
- for refresh issues, which refresh button you used, whether Search was checked, and the exact system name entered
- screenshot if the issue is visual
- RavenColonial issue log
- EDMC debug log if there was a crash or load failure
