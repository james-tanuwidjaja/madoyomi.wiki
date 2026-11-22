# Troubleshooting

## Madoyomi doesn't start, or keeps restarting

Madoyomi runs a backend in the background. If it can't start, Madoyomi shows why, with **Retry**, **Export logs** and **Open logs folder**. If it crashes repeatedly, a dialog offers the same. Try Retry first. If it keeps failing, export the logs and [open an issue](https://github.com/james-tanuwidjaja/madoyomi/issues/new/choose).

## An extension or source fails

- Check **Extensions → Updates**: the extension may have a fix.
- Open the source's site in your browser. Sites change, go down or add Cloudflare checks, and an extension can only work while its site does.
- The error message usually names the source and the HTTP status.

## A video doesn't play

If mpv can't open a video, Madoyomi fetches the videos again once. If it still fails, the picker reopens with the error and the next video selected: try another server or quality. Settings → Player shows which mpv is used, with a **Check** button.

## Downloads wait and don't start

If your downloads folder is on a drive that's unplugged, downloads wait for it instead of going elsewhere. Plug the drive back in, or choose another folder in **Settings → Downloads**.

## Reporting a bug

1. **Settings → Backend → Export logs** saves a zip of the logs. It contains your versions, repos, installed extensions and settings, but not your Windows user name or the app's tokens. Titles you opened can appear in log lines; your library list is only included if you tick the box.
2. [Open a bug report](https://github.com/james-tanuwidjaja/madoyomi/issues/new/choose), fill in the form and attach the zip.

Please don't include links to extension repos or copyrighted content. For questions, use [Discussions → Q&A](https://github.com/james-tanuwidjaja/madoyomi/discussions/categories/q-a).

Found a security problem? Don't open an issue: report it privately as described in [SECURITY.md](https://github.com/james-tanuwidjaja/madoyomi/blob/main/SECURITY.md).