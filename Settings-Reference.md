# Settings Reference

Open **EDMC -> File -> Settings -> RavenColonial_EDMC** to configure the plugin.

## API Key

| Setting | Meaning |
|---|---|
| RavenColonial API Key | Authenticates writes to RavenColonial. Required for project create/link, depot sync, contribution reporting, Fleet Carrier cargo updates, and site repair. |
| Show API Key | Temporarily shows the saved key for review. |

## Stealth Settings

Stealth settings reduce what the plugin sends to RavenColonial.

| Setting | Effect |
|---|---|
| Stealth: Fleet Carrier data | Stops automatic journal/CAPI Fleet Carrier cargo sync to RavenColonial. Manually saving Edit Carrier Manifest still writes the entered totals. |
| Stealth: commander ship cargo | Stops sending the current ship cargo hold and loadout snapshot. |
| Stealth: all construction delivery reporting | Stops construction depot progress, contribution totals, and CargoDepot delivery reporting. |

Use stealth settings when you want local plugin behavior but do not want that data written to RavenColonial.

## Update Settings

| Setting | Effect |
|---|---|
| Check for updates on startup | Checks GitHub releases after EDMC starts. |
| Automatically install updates | Downloads and stages a newer release, then promotes it during EDMC shutdown/restart after plugin resources are released. |
| Include pre-release versions | Allows prerelease builds in update checks. |

The plugin warns in the status/error path if the running EDMC version is below the tested minimum, **6.1.2**, or is later marked as known-incompatible.

## Overlay Settings

| Setting | Effect |
|---|---|
| Overlay Theme | Chooses tracker text colors for the in-game HUD and popout. The popout window chrome stays EDMC-dark. |
| Overlay Format | **Breakdown** (default) shows Need, Ship, and optional carrier columns. **Simplified** shows Purchase after subtracting ship and selected carrier cargo from remaining need, stopping at zero. Applies to both HUD and popout. |
| Row Highlight Opacity | Alternating commodity row shading from **0%** (hidden) to **100%** (opaque), default **8%**. Applies to both formats and output modes when settings are saved. |
| Reset and show Popout Tracker | Activates popout mode, centers it on EDMC's display, restores it from hidden/minimized state, and brings it to the front. |
| Overlay dependency | Shows whether EDMCModernOverlay is installed for the in-game HUD path. Popout Tracker does not require it. |
| Install overlay fonts | Installs the bundled Oxanium font into EDMCModernOverlay and applies the compatibility setup. |

The main EDMC tab also has overlay controls:

| Control | Effect |
|---|---|
| Enable Overlay | Enables the build tracker row and HUD output. |
| Popout Tracker | Opens the same tracker layout in an EDMC-dark secondary window. Hidden while Enable Overlay is active. |
| Always On | Keeps the HUD visible while undocked. Hidden in popout mode. |
| Search | For remote builds, check this, enter the build system's name in the textbox above Select Build Project, then click the build-project refresh button. With Search off, refresh uses your current in-game system. |
| Build-project refresh button | Reloads active builds for the current or searched system and clears the selection; select a project or Track All afterward. |
| Select Build Project | Chooses one active build project or Track All. |
| Enable Carrier Tracking | Adds carrier deltas/footer information in Breakdown; subtracts selected carrier cargo from Purchase in Simplified. |
| Fleet Carrier dropdown | Chooses All linked carriers or one callsign. |
| Carrier refresh button | Reloads selected carrier cargo, or every linked carrier when All is selected. |
| Show Completed Commodities | Saved checkbox below carrier tracking. Restores covered categories and cached zero-need rows in either format; otherwise fully stocked categories are hidden. |
| Select Plan Site / plan-site refresh | Loads plans for linking in your current journal system, regardless of Search. A successful refresh also replaces the tracker build list with that system's active builds. |
| Edit Carrier Manifest | Opens the linked-carrier cargo editor. Saving replaces the carrier's commodity totals on RavenColonial. |

Search loads active build projects; it does not populate unlinked `plan` sites for remote linking. View unlinked plans remotely on the RavenColonial website. See the [remote lookup steps](Build-Tracker-Overlay#view-builds-remotely-while-traveling).

The popout remembers reachable window positions, recenters off-screen positions after display changes, resizes when content changes, and includes a title-bar copy button. Discord copy omits the Ship column, ship-trip and jump-timer rows. **Breakdown** keeps FC deficit text when available. **Simplified** keeps Purchase, which already accounts for your local ship cargo, and has no FC deficit/capacity footer.

## Where Settings Are Saved

Normal EDMC plugin settings are stored through EDMC's config system. Some plugin-specific caches are stored in the plugin folder, including:

- `fc_owner_capacity_cache.json`
- `site_market_id_repair_visits.json`
- `capi_cache/`

These cache files are local runtime data. They are not release files.
