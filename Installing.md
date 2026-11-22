# Installing

Madoyomi runs on **Windows 11, 64-bit**. Windows 10 64-bit with the WebView2 Runtime may work, but isn't tested. Nothing else is needed: Madoyomi brings its own Java runtime, mpv, ffmpeg and yt-dlp.

## Download

Get the latest version from the [Releases page](https://github.com/james-tanuwidjaja/madoyomi/releases/latest). There are two installers:

| File | Installs for | Where | Admin rights | Updates itself |
|---|---|---|---|---|
| `Madoyomi_X.Y.Z_x64-setup.exe` | your user only | `%LOCALAPPDATA%\Madoyomi` | no | yes |
| `Madoyomi_X.Y.Z_x64_en-US.msi` | all users of the PC | `C:\Program Files\Madoyomi` | yes | no (the app tells you when a new version is out) |

Most people should use the **setup.exe**. Use one installer per PC: the MSI won't install while the per-user copy is installed.

`SHA256SUMS.txt` on the release page has each file's SHA-256, if you want to check your download (`Get-FileHash <file>` in PowerShell).

## "Windows protected your PC"

The installers aren't code-signed yet, so Windows SmartScreen may warn when you open one. Choose **More info**, check that the app is `Madoyomi_X.Y.Z_x64-setup.exe`, then **Run anyway**.

## Updating

- **setup.exe installs:** turn on **Settings → General → Check for app updates** (off by default). Madoyomi then checks each time it starts, and **Check now** checks at once. When a new version is out, a dialog shows its notes with **Install now**, **Later** or **Skip this version**. Installing stops playback and downloads first, updates the app and opens it again. Your library, settings and downloads are kept, and running downloads carry on.
- **MSI installs:** the app tells you a new version is out and opens the release page. Download the new MSI and run it; it upgrades in place and keeps your data.
- You can also install a newer setup.exe over the old one at any time.

## Where your data is

Your library, settings, extensions, logs and downloads are in `%APPDATA%\Madoyomi`. Settings → Downloads can move the downloads to a folder of your choice. Updating never touches your data.

## Uninstalling

Use **Settings → Apps → Installed apps → Madoyomi → Uninstall**.

- **setup.exe installs:** your data is kept unless you tick **"Delete my library, settings and downloads too"**.
- **MSI installs:** your data is always kept.

To remove the data by hand afterwards, delete `%APPDATA%\Madoyomi` (and your downloads folder, if you moved it).