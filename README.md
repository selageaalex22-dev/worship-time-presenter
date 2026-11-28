# Worship Time Presenter

Installers for the **Worship Time Presenter** desktop app, the companion to [Worship Time](https://worshiptime.app) that presents your services on the projector and stage screens, even with no internet.

## Download

Get the latest installer from the [Releases page](../../releases/latest):

| System | File |
| --- | --- |
| Windows | `…-setup.exe` |
| Mac | `….dmg` |
| Linux | `.AppImage` or `.deb` |

The app checks this page for new versions each time it starts and offers to install them.

## Verify a download

Every release lists a checksum for each file in `SHA256SUMS.txt`, and each file carries a signed build attestation that proves it was built by this repository's workflow.

```powershell
# Windows: compare with the line for your file in SHA256SUMS.txt
Get-FileHash .\<downloaded file> -Algorithm SHA256

# Any system with the GitHub CLI
gh attestation verify <downloaded file> --repo selageaalex22-dev/worship-time-presenter
```

The installers are not code-signed yet, so Windows SmartScreen or macOS Gatekeeper may warn on first run. Checking the checksum above is the way to be sure the file is genuine.

## About this repository

This repository only builds and publishes the installers. The source code is private, and the license in [LICENSE.txt](LICENSE.txt) applies to the app and its installers. For help, use the contact options on [worshiptime.app](https://worshiptime.app). To report a security problem, see [SECURITY.md](SECURITY.md).
