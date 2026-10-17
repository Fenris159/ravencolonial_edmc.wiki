# Getting Started

This guide is for commanders installing RavenColonial EDMC for the first time.

## What You Need

1. EDMarketConnector installed and working. RavenColonial EDMC is tested against EDMC **6.1.2** and newer.
2. A RavenColonial account and API key.
3. The latest RavenColonial EDMC release ZIP from GitHub.
4. Optional for the in-game HUD: EDMCModernOverlay. The Popout Tracker works without it.

Links:

- [EDMC](https://github.com/EDCD/EDMarketConnector)
- [RavenColonial EDMC releases](https://github.com/Fenris159/ravencolonial_edmc/releases)
- [EDMCModernOverlay](https://github.com/SweetJonnySauce/EDMCModernOverlay)

## Install the Plugin

Download the release asset named like:

```text
RavenColonial_EDMC-v1.8.3.zip
```

Extract the folder named `RavenColonial_EDMC` into EDMC's plugins folder, then restart EDMC.

Typical plugin folders:

| Platform | Plugin folder |
|---|---|
| Windows | `%LOCALAPPDATA%\EDMarketConnector\plugins\` |
| Linux | `~/.local/share/EDMarketConnector/plugins/` |
| macOS | `~/Library/Application Support/EDMarketConnector/plugins/` |

After restart, the EDMC plugin tab should show `RavenColonialWeb` and the settings page should report the current plugin version.

## Add Your RavenColonial API Key

1. Open EDMC.
2. Open **File -> Settings**.
3. Select the **RavenColonial_EDMC** plugin tab.
4. Paste your RavenColonial API key.
5. Save settings.

The API key is required for authenticated writes such as creating or linking projects, reporting contributions, updating Fleet Carrier cargo, and repairing completed-site MarketID data.

## First Launch Checklist

1. Start Elite Dangerous and load into the commander you want to use.
2. Start EDMC or press EDMC update after the game is loaded.
3. Confirm the plugin status line says `Ravencolonial: Ready`.
4. Dock at a colonization construction ship or completed site when you want to create, link, or update a project.
5. If using the in-game overlay, confirm EDMCModernOverlay is installed and enabled. If using **Popout Tracker**, no overlay dependency is required.

## Basic Terms

| Term | Meaning |
|---|---|
| Build project | An active RavenColonial construction project for a site. |
| Plan location | A planned site row from RavenColonial before it is linked to an in-game construction dock. |
| Link Build Site | Connects a planned RavenColonial site to the construction dock where you are docked. |
| Create Build Project | Creates a new project from the docked construction depot snapshot. |
| Track All | Tracker mode that aggregates all active build projects from the refreshed list. |
| Popout Tracker | EDMC-dark secondary window that shows the same build tracker table without EDMCModernOverlay. |
| FC cargo tracking | Optional overlay and cargo-sync behavior for linked Fleet Carriers. |

## Normal Daily Use

For construction work:

1. Dock at the construction ship.
2. Let the plugin read the `ColonisationConstructionDepot` journal data.
3. Use **Open Build Page**, **Create Build Project**, or **Link Build Site** depending on the current project state.
4. Deliver cargo normally.
5. The plugin reports construction contribution history and updates remaining project need from journal depot data.

For tracker work:

1. Check **Enable Overlay** for the in-game HUD, or **Popout Tracker** for the EDMC window.
2. For your current system, leave **Search** off and click refresh beside **Select Build Project**. While traveling elsewhere, enable **Search**, enter the system containing your builds in the textbox above the picker, then click that refresh button.
3. Select one project or **Track All**.
4. Optionally enable carrier tracking and select **All** or a callsign.
5. In the popout, use the copy button when you want Discord-friendly fixed-width text for squad coordination.

Select the project or **Track All** again after each manual build-list refresh. For the in-game HUD, enable **Always On** if you want it visible while undocked; the popout does not need that option.

**Select Plan Site** refresh always looks up your current in-game system, even when Search is enabled. Search loads active build projects; use the RavenColonial website to view unlinked plans remotely. See [Plan Locations and Linking](Plan-Locations-and-Linking) and [remote tracker lookup](Build-Tracker-Overlay#view-builds-remotely-while-traveling).

In settings, **Overlay Format** chooses **Breakdown** or **Simplified**. Simplified shows the quantity still to purchase after available ship and selected carrier cargo. On the main tab, **Show Completed Commodities** restores stocked categories and cached zero-need rows that are hidden by default.
