# Maintainer Guide

This page summarizes maintainer-facing workflows. Player-facing pages should avoid internal implementation detail unless it affects visible behavior.

## Release Checklist

Before publishing a release:

1. Update version values in plugin source and config metadata.
2. Update `CHANGELOG.md`.
3. Update `CurrentReleaseNotes.md`.
4. Update `README.md` highlights when the release changes user-facing behavior.
5. Run focused tests for changed areas.
6. Run Bandit.
7. Build the release ZIP with the expected top-level `RavenColonial_EDMC` folder.
8. Publish a GitHub release with asset name:

   ```text
   RavenColonial_EDMC-vX.Y.Z.zip
   ```

## Auto-Update Requirements

The updater expects:

- semver-style plugin version, such as `1.7.7`
- GitHub release tag such as `v1.7.7`
- release asset named `RavenColonial_EDMC-v1.7.7.zip`
- ZIP root folder named `RavenColonial_EDMC`

The updater creates a `.backup.disabled` folder before replacing the live plugin.

## Documentation Sources

Repository docs:

- `README.md` - public overview and latest highlights
- `CHANGELOG.md` - detailed release history
- `CurrentReleaseNotes.md` - current release notes
- `docs/OVERLAY.md` - overlay guide
- `docs/ACTION_MAP_API_FLOWS.md` - journal/UI action to API route map
- `docs/RavenColonial_API_Reference.md` - large inferred API reference
- `docs/MANUAL_UPDATE_INSTRUCTIONS.md` - install fallback
- `docs/AUTO_UPDATE_FEATURE.md` - updater behavior
- `docs/THEME_UI.md` - Tk/EDMC theme implementation notes

Wiki pages should be structured for browsing by task rather than copied directly from the repository docs.

## Localization

User-visible strings should be passed through the plugin localization helper.

Overlay text belongs in:

```text
L10n/en.overlay.template
```

General plugin UI text belongs in:

```text
L10n/en.template
```

When adding a new user-visible key:

1. Add the English key to the correct template.
2. Keep lookup keys stable when changing display wording.
3. Update shipped `L10n/*.strings` files for key parity.
4. Run locale-key checks if available.

## Bandit

The workflow scans first-party source and scripts while excluding test and virtualenv paths.

Intentional best-effort exception guards can be marked with targeted `# nosec B110`. Use this only where swallowing failure is deliberate, such as:

- EDMC teardown
- optional overlay refresh nudges
- Tk widget cleanup
- config persistence fallback

Script-only false positives should be handled by code changes when practical. If suppression is needed, keep it targeted to the specific rule.

## Overlay Testing Areas

When touching overlay behavior, verify:

- build-project dropdown population
- Track All aggregation
- specific carrier and All carrier modes
- missing manifest shows localized `sync`
- carrier refresh button cooldown
- column alignment for Need, Ship, and FC
- capacity footer appears only with matching free-space cache

Useful tests:

```bash
python tests/test_overlay_fc_cargo_fetch.py
python tests/test_overlay_column_dividers.py
python tests/test_fleet_carrier_capacity.py
```

## GitHub Wiki Updates

The wiki repository is:

```text
https://github.com/Fenris159/ravencolonial_edmc.wiki.git
```

GitHub wiki pages are Markdown files. `Home.md` is the landing page and `_Sidebar.md` controls navigation.
