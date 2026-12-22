# Find Files

## Quick search

**⌃F** / **⌘F** searches by name: the current folder right away, the whole disk through Spotlight. Cloud folders show through their link in your home folder (`~/… - Google Drive`).

## Find Files

**⇧F7** opens Find Files, modelled on Double Commander:

- name masks and exclusions,
- where to start and how deep,
- text inside files, with case and regular expressions,
- **Spotlight** to find text in PDF, Word and Excel documents too.

Results are sorted by name, as in the panels; a click on a column header sorts by folder, size or date.

Found files can be opened, revealed, or shown in the panel.

## Find Duplicates

**⌥F7** (Go → Find Duplicates…) finds files with the same contents in the panel's folder, and in the other panel's folder if you tick it.

- File mask, folders to leave out (`node_modules;.git` by default) and the smallest file to compare (1 KB by default).
- Files are compared by size, then by the first 64 KB, then by the SHA-256 of the whole file.
- Hard links (one file under two names) are not copies; cloud files that are not downloaded are skipped; app bundles and libraries are not entered.
- Results come in groups, the most space to free first. In each group every copy is ticked except the oldest.
- **Space** / **Insert** tick a file, **Enter** shows it in the panel.
- **Move to Trash…** asks first and moves the ticked files to the Trash only. A group where every file is ticked is refused: one copy always stays.
