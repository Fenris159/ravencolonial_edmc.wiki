# Plan Locations and Linking

Plan locations are RavenColonial site rows that exist before an active construction project is linked to an in-game construction dock.

## Looking Up a System While Traveling

**Plan-site refresh always uses your current in-game system. To look up active builds in another system, enable Search, type that system's name, and refresh beside Select Build Project.** Refresh does not automatically follow your home system, architect account, or previously selected project.

For remote build tracking:

1. Enable **Enable Overlay** or **Popout Tracker** on the main plugin tab.
2. Check **Search**.
3. Enter the system containing your builds in the system-name textbox above **Select Build Project**. Replace the placeholder with the actual system name; an empty Search cannot run.
4. Click the refresh button beside **Select Build Project**.
5. Choose a project or **Track All**. Manual build-list refresh clears the selection, so choose it again after refreshing.

For the in-game HUD while traveling, enable **Always On** to keep it visible while undocked. The popout stays available as a normal window.

Search lists active build projects, not unlinked sites still in `plan` status. To view those unlinked plans remotely, open the system on the [RavenColonial website](https://ravencolonial.com). Return to the matching construction dock to link a plan in EDMC.

## Which Refresh Button to Use

| Button beside | Lookup target | Result |
|---|---|---|
| **Select Plan Site** | Your current journal system, regardless of Search. | Available plan rows for linking, plus the current system's active build rows for the tracker. |
| **Select Build Project** | Current journal system with Search off; the typed system name with Search on. | Active build projects for the tracker. |
| **Fleet Carrier dropdown** | The selected carrier, or every linked carrier for **All**. | Cargo manifests only; does not look up plan sites or build systems. |

## What the Dropdown Shows

The **Select Plan Site** dropdown is filled by its own refresh button.

The plugin reads the current system context and asks RavenColonial for:

- the system architect
- the system site list

Then it decides which plan rows should be available.

## Architect Behavior

If your commander is the system architect, the dropdown can show all `plan` rows for that system.

The dropdown may also offer **Create New**, which opens the create flow for a new build project.

## Non-Architect Behavior

If your commander is not the system architect, the dropdown is narrower.

The plugin shows only `plan` rows whose build type is allowed as an orbital plan location. This is intended to support a docked pilot linking a pre-planned orbital site that the architect prepared on RavenColonial.

Surface-only plan rows are hidden for non-architects so they are not accidentally linked from an orbital construction megaship.

## System-Scoped Refresh

Plan-location refresh is intentionally scoped to the current system.

If you refresh plan locations in one system, then change systems, the dropdown clears and requires another refresh. This prevents accidentally linking a project from a previous system into the current system.

Tracker selection is separate and can remain on a remote project while you travel. A successful plan-site refresh also replaces the tracker's build list with rows from your current system. Use Search and the build-project refresh again when you want the remote system's list.

## Linking Safety Checks

Before **Link Build Site** writes anything, the plugin checks live data again:

1. The selected plan row still exists.
2. The selected plan row is still in `plan` status.
3. The current dock does not already have an active project.
4. The current dock does not have a completed project record that should block duplicate create/link.
5. The docked construction depot snapshot is available.

If any check fails, the link is cancelled.

## Why the Build Name Comes From the Dock

When linking a plan location, the project name used for the active build is based on the docked station name, not the plan codename.

That keeps the RavenColonial active project aligned with the in-game construction location.

## Common Dropdown Messages

| Message | Meaning |
|---|---|
| Please Refresh | No plan-location data has been loaded for the current system yet. |
| No Orbitals | You are not the architect and there are no eligible orbital plan rows. |
| — choose site — / Create New | Architect refresh succeeded; choose a plan or create a new project. Create New remains available even if no plan rows exist. |
| Plan sites error | Plan refresh could not run or the API request failed. Read the popup and use Copy Error Msg when reporting it. |

If a refresh fails while you are out of the build system, check which button you used first. **Select Plan Site** is looking up the transit system you are currently in. For remote active builds, follow the Search steps above. For plan-site errors in the correct system, check commander context and the API error details in [Troubleshooting and Logs](Troubleshooting-and-Logs).
