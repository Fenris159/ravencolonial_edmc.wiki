# Installation and Updates

## Recommended Install

Use the latest stable [GitHub release](https://github.com/Fenris159/ravencolonial_edmc/releases).

Download the plugin ZIP asset, not the GitHub source archive. The ZIP should contain a top-level `RavenColonial_EDMC` folder.

## Windows Manual Install

1. Close EDMarketConnector.
2. Download the latest `RavenColonial_EDMC-vX.Y.Z.zip`.
3. Open:

   ```text
   %LOCALAPPDATA%\EDMarketConnector\plugins\
   ```

4. Delete or move the old `RavenColonial_EDMC` folder.
5. Extract the ZIP.
6. Place the extracted `RavenColonial_EDMC` folder into the plugins folder.
7. Start EDMC.

## Linux Manual Install

1. Close EDMarketConnector.
2. Download the latest release ZIP.
3. Replace the plugin folder:

   ```bash
   rm -rf ~/.local/share/EDMarketConnector/plugins/RavenColonial_EDMC
   cd ~/.local/share/EDMarketConnector/plugins/
   unzip /path/to/RavenColonial_EDMC-vX.Y.Z.zip
   ```

4. Start EDMC.

## macOS Manual Install

1. Close EDMarketConnector.
2. Download the latest release ZIP.
3. Open:

   ```text
   ~/Library/Application Support/EDMarketConnector/plugins/
   ```

4. Replace the `RavenColonial_EDMC` folder with the one from the ZIP.
5. Start EDMC.

## Auto-Update

The plugin can check GitHub releases on startup.

Settings:

| Setting | Default | Behavior |
|---|---:|---|
| Check for updates on startup | On | Checks GitHub for a newer release after startup. |
| Automatically install updates | Off | Downloads and stages a newer release without opening the browser, then installs it during EDMC shutdown/restart. |
| Include pre-release versions | Off | Allows beta or release-candidate builds when checking. |

When auto-update is off and a newer release exists, the plugin shows an update banner with:

- **Go to Download** - opens the GitHub release page.
- **Auto-Update** - downloads and stages the update from inside EDMC; installation completes during shutdown/restart.
- **Dismiss** - hides the banner for the current session.

## Auto-Update Safety

The updater:

- downloads the release ZIP in the background
- verifies GitHub's SHA-256 release asset digest when GitHub provides one
- extracts it to a temporary folder
- validates the extracted plugin tree
- copies the new version to a disabled staging folder named like `RavenColonial_EDMC-vX.Y.Z.staged.disabled`
- leaves the live plugin folder untouched if download, validation, or staging fails
- promotes the staged folder during EDMC shutdown after plugin resources are released
- moves the previous live plugin to a `.backup.disabled` folder only during shutdown promotion
- restores the backup if promotion fails after the live folder was moved
- deletes the backup after the promoted tree is validated

Restart EDMC after an update prompt so Python unloads the old plugin and the staged update can be promoted.

The `.disabled` suffix prevents EDMC from loading staged or backup folders as duplicate plugins.

## Correct Release ZIP Layout

The release ZIP must look like this:

```text
RavenColonial_EDMC/
  load.py
  __init__.py
  api/
  handlers/
  overlay/
  ui/
  L10n/
  ...
```

If the files are nested one folder too deep, EDMC will not load the plugin.

## Confirm the Installed Version

Open **File -> Settings -> RavenColonial_EDMC** and check the version line. It should match the GitHub release you installed.
