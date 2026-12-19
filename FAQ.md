# FAQ

**Is ExoCommander a Total Commander or Far Manager for Mac?**
Yes — it's a dual-pane file manager for macOS built on the same ideas as Total Commander, Far Manager, Midnight Commander and Double Commander: two panels, F-keys, Insert to select, a command line. It's a native Mac app written in Swift, not a port or an emulator.

**Can it replace Finder?**
For everyday file work, yes: copy, move, rename, delete to the Trash, Quick Look, Get Info, drag and drop and the clipboard all work with Finder and other apps.

**Is there an SFTP client built in? What about FTP?**
SFTP is built in: ⌘K or `user@host:/path`. It uses the system ssh, so SSH keys and `~/.ssh/config` work. FTP is planned.

**Can I open zip, rar and 7z archives?**
Yes. Zip, rar, 7z, tar, tgz, iso and more open like folders: look inside, preview files and extract only what you need with F5.

**Why does macOS say the app can't be checked?**
Only versions before 0.11.1 did that: they weren't notarized. Update to the latest release, which is signed with Developer ID and notarized by Apple. For an old version: right click → Open, or System Settings → Privacy & Security → Open Anyway.

**Why doesn't ⌃PageUp / ⌃PageDown work on my MacBook?**
On the built-in keyboard they are fn+⌃+↑/↓, which macOS uses for window tiling. Use ⌥↑ / ⌥↓.

**Why isn't there an F11 key?**
macOS takes F11 for Show Desktop.

**Which Macs and languages are supported?**
macOS 13 Ventura and newer, Apple silicon and Intel. English, Ukrainian and Russian. The Intel version passes the same automatic tests, but has not been tried on a real Intel Mac yet: if you have one, please tell me how it works.
