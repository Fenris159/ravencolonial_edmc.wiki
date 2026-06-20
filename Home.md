# RavenColonial EDMC Wiki

RavenColonial EDMC connects EDMarketConnector to RavenColonial so commanders can track colonization build projects, sync construction progress, show a cockpit overlay, and keep selected Fleet Carrier cargo data aligned with active projects.

This wiki is organized by what you are trying to do in-game.

## Start Here

- [Getting Started](Getting-Started) - install requirements, API key, first launch, and basic setup.
- [Installation and Updates](Installation-and-Updates) - manual install, auto-update, and release ZIP layout.
- [Settings Reference](Settings-Reference) - every visible setting and what it changes.
- [Troubleshooting and Logs](Troubleshooting-and-Logs) - common failures, log locations, and what to attach to an issue.

## Player Guides

- [Build Project Workflow](Build-Project-Workflow) - create, link, open, and update construction projects from EDMC.
- [Plan Locations and Linking](Plan-Locations-and-Linking) - how the plan-location dropdown works and why it is system-scoped.
- [Build Tracker Overlay and Popout](Build-Tracker-Overlay) - the Need, Ship, and FC table in-game or in an EDMC popout window.
- [Track All Overlay Mode](Track-All-Overlay-Mode) - aggregate every refreshed active build project.
- [Fleet Carrier Cargo Tracking](Fleet-Carrier-Cargo-Tracking) - linked carriers, active-project carriers, local caches, and manual manifest refresh.

## Reference

- [Data Sources and API Behavior](Data-Sources-and-API-Behavior) - which data comes from journals, EDMC state, CAPI, local cache, or RavenColonial.
- [API Reference Summary](API-Reference-Summary) - practical endpoint summary for this plugin.

## Current Release

Current plugin version: **1.8.0**

Main v1.8.0 focus:

- **Popout Tracker** opens the build tracker in an EDMC-dark secondary window without requiring EDMCModernOverlay.
- **Enable Overlay** and **Popout Tracker** are mutually exclusive; the active mode keeps the same refresh, search, Track All, and carrier controls available.
- The popout uses the bundled Oxanium font where supported, remembers its window position, resizes when tracker contents change, and can appear on the taskbar.
- The popout title bar includes a copy button for Discord-friendly fixed-width tracker text.
- The copied Discord table omits the Ship column, the "trips in this ship" row, and Fleet Carrier jump-timer rows, while keeping FC deficit text when available.

For full release history, see the repository [CHANGELOG.md](https://github.com/Fenris159/ravencolonial_edmc/blob/main/CHANGELOG.md).
