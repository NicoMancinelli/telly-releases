# Telly

[Download the latest release](https://github.com/NicoMancinelli/telly-releases/releases/latest)

| Platform | Download | Installation |
| --- | --- | --- |
| Apple silicon, macOS 13 or later | `.dmg` | Copy Telly into Applications before opening it. The app is ad hoc signed and has not been notarized by Apple. |
| Linux x64 | `.AppImage` | Save the file in a writable folder and make it executable. |

## Updates

Turn on **Settings → Software updates → Automatically download and install updates** to check at launch and every six hours. Restart when convenient to use the new version. Leave the option off to check and install manually.

The app verifies signed updates before installing them. The `.app.tar.gz` archive and `latest.json` are for the updater. Files ending in `.sig` contain base64-encoded Minisign signatures.

This repository distributes builds only. GitHub’s automatically generated source archives contain the contents of this download repository.
