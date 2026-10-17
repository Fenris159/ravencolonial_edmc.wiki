# Track All Tracker Mode

Track All aggregates every active build project from the refreshed tracker build list.

Use it when you want one combined shopping or hauling view for a system instead of switching between projects one at a time.

## How to Use Track All

1. Check **Enable Overlay** or **Popout Tracker**.
2. For your current system, leave **Search** off and refresh beside **Select Build Project**. While traveling elsewhere, check **Search**, type the system containing your builds, then use that same build-project refresh button.
3. Open **Select Build Project**.
4. Choose **Track All**.

Track All appears as the first selectable row after the placeholder when active build projects exist.

Track All works in both output modes. **Enable Overlay** draws the table through EDMCModernOverlay; **Popout Tracker** builds and draws the same aggregate without requiring EDMCModernOverlay. For a HUD visible while undocked, enable **Always On**.

Search returns active builds, not unlinked `plan` sites. **Select Plan Site** refresh always uses your current in-game system and can replace the tracker list with that system's build rows. For remote tracking, follow the [Search workflow](Build-Tracker-Overlay#view-builds-remotely-while-traveling).

## What It Aggregates

Track All:

- fetches full details for each active project in the refreshed list
- sums remaining commodity needs
- excludes completed projects
- combines linked Fleet Carriers from all tracked projects
- deduplicates carriers by `marketId`

Assignment markers are available in single-project mode; the Track All aggregate does not merge per-project commander assignments.

Both tracker formats work with Track All. **Breakdown** shows combined Need, your Ship, and optional carrier deltas. **Simplified** calculates Purchase from the combined need, subtracting your ship cargo once and the selected carrier stock. **Show Completed Commodities** restores covered categories and cached zero-need rows in either format.

## Carrier Tracking in Track All

Carrier behavior is the same as single-project mode:

- **All** combines all linked carriers from the tracked projects.
- A callsign shows one selected carrier.
- The carrier refresh button can reload all linked manifests when **All** is selected.

Track All and single-project mode share the same local FC cargo manifest cache. That means journal deltas for a tracked carrier can update both views without forcing a RavenColonial API refresh.

## Refresh Behavior

Track All does not continuously poll RavenColonial.

It refreshes when:

- you select Track All, including after a manual build-list refresh
- the plan-site refresh replaces the build list while Track All remains selected
- a qualifying construction-depot or Fleet Carrier undock event triggers a full Track All detail refresh

Manual refresh beside **Select Build Project** reloads the current or searched system's build list and clears the current selection. Select **Track All** again to fetch its project details and redraw the totals.

While docked at a construction depot, local `ColonisationConstructionDepot` updates write to that build's cache entry and rebuild the aggregate from cache. Completion removes the matching project from the totals. Switching between a single project and Track All uses the latest selection even if an earlier fetch is still finishing.

## Why There Is No Background Polling

Continuous polling can replace fresh local journal truth with older server data during active hauling. Track All is designed to combine explicit refreshes with local journal events instead.

If another commander changes a project while you are elsewhere, refresh the build list and select **Track All** again for an immediate network update. For a remote system, keep **Search** enabled with that system's name entered.

## Good Use Cases

- Building a single system with multiple active construction projects.
- Checking total shopping requirements across every active project in the refreshed list.
- Seeing whether a linked Fleet Carrier set can cover several projects at once.

## Limits

Track All only knows about projects from the refreshed list. It does not search the whole galaxy and it does not poll continuously.

## Discord Copy in Popout Mode

When Track All is shown in the popout, the title-bar copy button exports the aggregate tracker as a Discord-friendly fixed-width code block. The copied text omits the Ship column, the "trips in this ship" footer, and Fleet Carrier jump-timer rows. **Breakdown** keeps the FC deficit line when carrier data is available; **Simplified** keeps Purchase, which already includes your local ship cargo in its calculation.
