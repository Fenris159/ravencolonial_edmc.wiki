# RavenColonial EDMC Wiki

RavenColonial EDMC connects EDMarketConnector to RavenColonial so commanders can track colonization build projects, sync construction progress, show a cockpit overlay, and keep selected Fleet Carrier cargo data aligned with active projects.

This wiki is organized by what you are trying to do in-game.

**Looking up your builds while traveling?** Enable **Search**, type the system containing your projects, then click refresh beside **Select Build Project** and select a project or **Track All**. Without Search, refresh uses your current in-game system. **Select Plan Site** refresh is always for the current system; Search lists active builds, while unlinked plans can be viewed remotely on the RavenColonial website. See [remote lookup steps](Build-Tracker-Overlay#view-builds-remotely-while-traveling).

## Start Here

- [Getting Started](Getting-Started) - install requirements, API key, first launch, and basic setup.
- [Installation and Updates](Installation-and-Updates) - manual install, auto-update, and release ZIP layout.
- [Settings Reference](Settings-Reference) - every visible setting and what it changes.
- [Troubleshooting and Logs](Troubleshooting-and-Logs) - common failures, log locations, and what to attach to an issue.

## Player Guides

- [Build Project Workflow](Build-Project-Workflow) - create, link, open, and update construction projects from EDMC.
- [Plan Locations and Linking](Plan-Locations-and-Linking) - current-system plan linking and how it differs from remote build lookup.
- [Build Tracker Overlay and Popout](Build-Tracker-Overlay) - remote Search, Breakdown and Simplified formats, and commodity visibility.
- [Track All Tracker Mode](Track-All-Overlay-Mode) - aggregate every refreshed active build project in the HUD or popout.
- [Fleet Carrier Cargo Tracking](Fleet-Carrier-Cargo-Tracking) - linked carriers, active-project carriers, local caches, and manual manifest refresh.

## Reference

- [Data Sources and API Behavior](Data-Sources-and-API-Behavior) - which data comes from journals, EDMC state, CAPI, local cache, or RavenColonial.
- [API Reference Summary](API-Reference-Summary) - practical endpoint summary for this plugin.

## Current Release

Current stable plugin version: **[1.8.3](https://github.com/Fenris159/ravencolonial_edmc/releases/tag/v1.8.3)** (September 28, 2026).

Current behavior through v1.8.3:

- **Overlay Format** selects **Breakdown** (Need, Ship, and optional carrier columns) or **Simplified** (Purchase after ship and selected carrier stock) for both the HUD and popout.
- **Show Completed Commodities** restores stocked categories and cached zero-need commodities; **Row Highlight Opacity** adjusts alternating row shading.
- **Project selection and Track All** use the matching project caches, including Track All in popout mode without EDMCModernOverlay.
- **Popout recovery** checks saved positions against connected displays and provides **Reset and show Popout Tracker** in settings.
- **Portable controls and layout** improve Linux window dragging, search-row placement, table spacing, and localized footer wrapping.
- **Create Build Project** includes **Tier 3: Dodec Starport** and its Dodec, Quint truss, and Dec truss models.

For full release history, see the repository [CHANGELOG.md](https://github.com/Fenris159/ravencolonial_edmc/blob/main/CHANGELOG.md).
