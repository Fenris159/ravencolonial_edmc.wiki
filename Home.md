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
- [Build Tracker Overlay](Build-Tracker-Overlay) - the on-screen Need, Ship, and FC table.
- [Track All Overlay Mode](Track-All-Overlay-Mode) - aggregate every refreshed active build project.
- [Fleet Carrier Cargo Tracking](Fleet-Carrier-Cargo-Tracking) - linked carriers, active-project carriers, local caches, and manual manifest refresh.

## Reference

- [Data Sources and API Behavior](Data-Sources-and-API-Behavior) - which data comes from journals, EDMC state, CAPI, local cache, or RavenColonial.
- [API Reference Summary](API-Reference-Summary) - practical endpoint summary for this plugin.

## Current Release

Current plugin version: **1.7.8**

Main v1.7.8 focus:

- Empty build-project search failures still show the popup, but the dropdown stays on `Please Refresh` instead of switching to `Build projects error`.
- Normal overlay refresh failures can fall back to `No Build Projects` when the current system is known, keeping the status line non-modal.
- The overlay failure path no longer interrupts the main UI status flow during a bad search or refresh.
- The main plugin panel can be collapsed with the chevron at the right edge of the plugin header when you want more room on screen.
- Fleet Carrier jump countdown lines can appear in the overlay footer during a scheduled jump, showing departure timing and the pad-lockdown / jump-initiation / cooldown stages.

For full release history, see the repository [CHANGELOG.md](https://github.com/Fenris159/ravencolonial_edmc/blob/main/CHANGELOG.md).
