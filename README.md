# Openscreen (alpha)

Installers and updates for the Openscreen alpha. Download from the newest
release on the [Releases page](https://github.com/conman777/myanyscreendesk-releases/releases/latest).

## Install

**Mac (Apple silicon):** download `Openscreen-<version>-arm64.dmg`, open it and
drag Openscreen to Applications. The alpha isn't notarized by Apple yet, so
the first time macOS will refuse to open it: open **System Settings →
Privacy & Security**, scroll down and click **Open Anyway**. Then follow the
setup window to allow Screen Recording and Accessibility.

**Windows:** download `Openscreen-Setup-<version>.exe` and run it. The alpha
isn't signed yet, so Windows may show "Windows protected your PC": click
**More info → Run anyway**.

**Linux (x64):** download `Openscreen-<version>.AppImage`, make it executable
(`chmod +x Openscreen-*.AppImage`, or Properties → Allow executing) and run it.

## Updates

Openscreen checks for updates by itself and downloads them in the background.
When one is ready you get a notification: click it to restart, or it installs
on its own once nobody is connected. It never restarts while someone is
connected to the computer.

## Problems

Use **Report a bug** in the viewer, or
[open an issue](https://github.com/conman777/myanyscreendesk-releases/issues/new).
