# FAQ

**Is Madoyomi free?**
Yes. It's open source under the MPL-2.0 license.

**Does Madoyomi come with any content or extensions?**
No. You add the extension repos you choose. Madoyomi doesn't provide, host or endorse extensions or content, and the project can't help you find them.

**Which extensions work?**
Existing Aniyomi (anime) and Mihon (manga) extensions, unchanged. Most popular ones work. Sources behind a Cloudflare check, or ones that need a real in-app browser, may not work yet.

**Is there a Linux, macOS, Android or iOS version?**
Windows only for now. Linux is planned: Tauri, the Java backend and mpv all run there, and it needs Linux builds of the bundled tools, packaging and CI. iOS is an open question, because iOS can't run the Java backend or the extensions, so it would need another setup (for example the backend on a home server). See [Platforms and plans](https://github.com/james-tanuwidjaja/madoyomi#platforms-and-plans) and discuss in [Discussions → Ideas](https://github.com/james-tanuwidjaja/madoyomi/discussions/categories/ideas). On Android, use Mihon or Aniyomi.

**Do I need Java, mpv or ffmpeg?**
No. Madoyomi brings its own.

**Will updating or uninstalling delete my library?**
Updating never does. Uninstalling keeps your data unless you tick "Delete my library, settings and downloads too" (setup.exe installs only). See [Installing](Installing).

**Can I move my library from Mihon or Aniyomi?**
Madoyomi can restore the manga part of a Mihon or Aniyomi `.tachibk` backup (Settings → Backup → Restore from a file). Importing anime from an Aniyomi backup isn't supported yet.

**Why does Windows warn when I install it?**
The installers aren't code-signed yet. See [Installing](Installing).

**Where are my files?**
In `%APPDATA%\Madoyomi`, unless you moved the downloads in Settings → Downloads. **Settings → Backend** shows the folders, with Open logs.

**How can I help?**
Report bugs, suggest ideas in Discussions, or send a pull request: [CONTRIBUTING.md](https://github.com/james-tanuwidjaja/madoyomi/blob/main/CONTRIBUTING.md) explains how to build and test. Madoyomi also needs a logo: if you design, say hello in [Discussions → Ideas](https://github.com/james-tanuwidjaja/madoyomi/discussions/categories/ideas).