# Plan Locations and Linking

Plan locations are RavenColonial site rows that exist before an active construction project is linked to an in-game construction dock.

## What the Dropdown Shows

The **Select Plan Location** dropdown is filled by the plan-location refresh button.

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

This behavior is separate from overlay build tracking. Overlay project rows are managed by the overlay refresh workflow.

## Linking Safety Checks

Before **Link Build Location** writes anything, the plugin checks live data again:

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
| No Plans Avail | No available plan rows were returned for this context. |
| Build projects error | Legacy error text used by older builds; current overlay search failures should leave the dropdown on `Please Refresh` and show the popup instead. |
