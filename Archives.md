# Archives

**Enter** on zip, jar, tar, tgz, tar.gz, tbz, xz, zst, 7z, rar, iso, cpio or xar opens it like a folder, read only. Cyrillic names come out right. A path inside an archive works in the path field too: `~/Downloads/site.zip/css`.

Inside an archive:

- **F3** / **Space** previews a file, **Enter** opens it (both unpack just that file to a temporary folder);
- **F5** takes the selected files out into the other panel.

On the archive itself:

- **F5** unpacks it whole. Tick **Unpack into the folder “name”** to get a folder named after the archive (off by default).
- **F6** does the same and then puts the archive in the Trash.
- **⇧Enter** opens it in Archive Utility.

Name conflicts while unpacking are handled the same way as when copying.

## Pack and unpack

- **⇧F1** packs the selection (also in the File and context menus): zip, 7z, tar.gz, tar.xz or tar; compression level 0–9 (0 — no compression); a password for zip (AES-256 or ZipCrypto). Ticks: put the archive in the other panel's folder, leave out `.DS_Store`, move the sources to the Trash.
- **⇧F2** unpacks the selected archives into the other panel's folder, each into a folder of its own name by default. An archive with a password asks for it.
