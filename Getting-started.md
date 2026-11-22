# Getting started

The switch at the top of the sidebar chooses **Anime** or **Manga**. Most pages (Library, Updates, History, Browse, Extensions, Downloads) follow it.

## 1. Add a repo

Madoyomi has no extensions until you add a repo. Open **Extensions → Repos**, paste the repo's index URL (it ends in `index.min.json` or `index.pb`) and click **Add**. Madoyomi works out whether it's an anime (Aniyomi) or a manga (Mihon) repo.

Adding a repo trusts its signing key, so its extensions can be installed without another prompt. Only add repos you trust: an extension runs on your PC with your rights.

## 2. Install extensions

**Extensions** lists what your repos offer, with search, a language filter and a **Show 18+** switch. Click **Install**. The **Installed** and **Updates** tabs show what you have and what can be updated.

## 3. Browse a source

**Browse** lists your sources by language; pin the ones you use most. A source shows its **Popular** and **Latest** titles, **Search**, and **Filters** in a side panel. Some sources have their own settings (quality, language, mirror) under the source's settings button.

## 4. Library and categories

On a title's page, **Add to library** saves it. The **Library** shows your titles with how many episodes or chapters are left. **Categories** makes tabs, and **Select** puts many titles into categories at once. **Update library** checks your library for new episodes and chapters; Settings → Updates can do that on a schedule. New ones show on the **Updates** page.

## 5. Read manga

Click a chapter (or **Start reading**). The reader has three modes, chosen in its toolbar:

- **Single**: one page.
- **Double**: two pages side by side.
- **Webtoon**: one long strip.

Use the arrow keys, the mouse wheel or clicks on the page's sides. Your page is saved, and the next chapter follows on. Each manga remembers its own mode and direction; the reader's **Settings** sets the defaults, the page fit and the background.

## 6. Watch anime

**Play** on an episode opens the video picker (server and quality). The episode plays in **mpv's own window**, with subtitles and audio tracks. Your position is saved, and when an episode ends the next one starts after a 10-second countdown (Settings → Player can turn that off). **Settings → Player** sets the preferred quality and server, the subtitle and audio language, and when an episode counts as watched.

## 7. Downloads

**Download** on a chapter or episode (or **Download…** for the next few) saves it to read or watch offline. The **Downloads** page shows the queue. Chapters are saved as CBZ files, episodes as video files with their subtitles.

## 8. Backups

**Settings → Backup → Back up now** saves your library, progress, history, categories, repos, extensions and settings into a `.madoyomi-backup` file, or does it on a schedule. **Restore** brings it back, after asking you to trust its repos and extensions again. It can also read the manga part of a Mihon or Aniyomi `.tachibk` backup.