# Track All Tracker Mode

Track All aggregates every active build project from the refreshed tracker build list.

Use it when you want one combined shopping or hauling view for a system instead of switching between projects one at a time.

## How to Use Track All

1. Check **Enable Overlay** or **Popout Tracker**.
2. Refresh build projects for the current system or searched system.
3. Open **Select Build Project**.
4. Choose **Track All**.

Track All appears as the first selectable row after the placeholder when active build projects exist.

Track All works in both output modes. **Enable Overlay** draws the table through EDMCModernOverlay; **Popout Tracker** draws the same aggregate table in the EDMC-dark popout window.

## What It Aggregates

Track All:

- fetches full details for each active project in the refreshed list
- sums remaining commodity needs
- excludes completed projects
- merges assignment information where available
- combines linked Fleet Carriers from all tracked projects
- deduplicates carriers by `marketId`

## Carrier Tracking in Track All

Carrier behavior is the same as single-project mode:

- **All** combines all linked carriers from the tracked projects.
- A callsign shows one selected carrier.
- The carrier refresh button can reload all linked manifests when **All** is selected.

Track All and single-project mode share the same local FC cargo manifest cache. That means journal deltas for a tracked carrier can update both views without forcing a RavenColonial API refresh.

## Refresh Behavior

Track All does not continuously poll RavenColonial.

It refreshes when:

- you press the overlay refresh button
- you select Track All after a project-list refresh
- the plan-location refresh also returns build rows
- a qualifying construction-depot or Fleet Carrier undock event triggers a full Track All detail refresh

While docked at a construction depot, local `ColonisationConstructionDepot` updates keep the current docked project fresh and rebuild the aggregate from cache.

## Why There Is No Background Polling

Continuous polling can replace fresh local journal truth with older server data during active hauling. Track All is designed to combine explicit refreshes with local journal events instead.

If another commander changes a project while you are elsewhere, press refresh when you want an immediate network update.

## Good Use Cases

- Building a single system with multiple active construction projects.
- Checking total shopping requirements across every active project in the refreshed list.
- Seeing whether a linked Fleet Carrier set can cover several projects at once.

## Limits

Track All only knows about projects from the refreshed list. It does not search the whole galaxy and it does not poll continuously.

## Discord Copy in Popout Mode

When Track All is shown in the popout, the title-bar copy button exports the aggregate tracker as a Discord-friendly fixed-width code block. The copied text omits the Ship column, the "trips in this ship" footer, and Fleet Carrier jump-timer rows, but keeps the FC deficit line when carrier data is available.
