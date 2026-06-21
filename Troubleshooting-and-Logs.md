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

If you only need the tracker table, use **Popout Tracker**. It opens an EDMC-dark window, can appear on the taskbar where supported, and avoids the external overlay stack.

## Popout Tracker Issues

If the popout does not appear:

1. Confirm **Enable Overlay** is not active. The two tracker modes are mutually exclusive.
2. Check **Popout Tracker** again after EDMC has a commander and system context.
3. Restart EDMC after updating plugin files; Python modules are loaded at startup.

If the popout opens in an inconvenient location, move it once. The plugin remembers the last position across toggles and EDMC restarts.

If copied Discord text is missing the Ship column, "trips in this ship", or jump-timer lines, that is expected. The copy format is intended for shared project need and carrier deficit information, not local hold state or live timer rows.

## Build Dropdown Says Please Refresh

This means no build rows are currently loaded yet.

Try:

1. Wait for commander and system context after `LoadGame`.
2. Press the overlay refresh button.
3. If Search is enabled, confirm the typed system name is correct.
4. If the system changed, refresh again.

If Search fails with an empty query, the popup still appears, but the dropdown should stay on `Please Refresh` instead of switching to `Build projects error`.

If a normal refresh fails while the current system is known, the dropdown may fall back to `No Build Projects` instead of interrupting the UI.

## Plan Dropdown Clears After System Change

This is intentional.

Plan-location rows loaded by the in-system refresh belong only to the current system. When you change systems, the list clears so a stale plan row cannot be linked to the wrong system.

## FC Column Shows sync

`sync` means the selected carrier manifest is not available locally.

Use the carrier refresh button beside the carrier dropdown. With one carrier selected it reloads that carrier; with **All** selected it reloads every linked carrier.

If refresh fails, check the RavenColonial issue log for the `GET /api/fc/{marketId}` result.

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
- screenshot if the issue is visual
- RavenColonial issue log
- EDMC debug log if there was a crash or load failure
