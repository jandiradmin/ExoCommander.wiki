# File Operations

## Copy, move, delete

| Keys | What it does |
|---|---|
| **F5** | Copy to the other panel. The dialog shows the destination path, which you can edit |
| **⇧F5** | Copy As: a copy of the file under the cursor under a new name. Just a name — in the same folder; a path (relative, `~` or `/`) — there, missing folders are created |
| **F6** | Move to the other panel; type just a new name and F6 renames |
| **⇧F6** | Rename the file under the cursor (name only) |
| **F7** / **⌘⇧N** | New folder |
| **⇧F4** | New empty text file, opened in your editor |
| **F8**, **Delete**, **⌘Backspace** | Move to the Trash |
| **⇧F8**, **⇧Delete** | Delete for good (always asks first) |

Hold **Shift** and the F-key bar shows the ⇧ commands (New, Copy as, Rename, Wipe), as in Far Manager — they can be clicked.

## Background operations

Copies, moves and deletes run in the background. A slim line above the F-key bar shows the file, the progress, the speed and the time left. **Details** opens a window with two bars (the current file and everything) and an **In Background** button; **Cancel** stops it. Start another operation meanwhile and it waits in the queue (“+1 waiting”). Click **+N waiting**, or **File → Operation Queue…**, to see the list: the running operation with its progress on top, the waiting ones below. **Del** removes a waiting one (on the running one it asks and stops it), **⌥↑ / ⌥↓** change the order, **Esc** closes.

Fields where a path is typed (F5 / F6 / ⇧F5 “to”, an F2 command, Find Files' folder) suggest folders and files under the field as you type: **↑↓** choose, **Tab** puts the choice in and lets you go on typing, **Enter** puts it in and presses the dialog's button, **Esc** hides the list.

Files are written through a temporary file, so a cancelled copy never leaves a half-written file under the real name.

## When a name already exists

You choose, for this file or for all: **Replace**, **Replace if newer**, **Keep both**, **Skip**, **Abort** — and **Merge** for folders.

## Clipboard

| Keys | What it does |
|---|---|
| **⌘C** | Copy files (also for pasting into Finder, Mail and other apps) |
| **⌘V** | Paste files into the current folder |
| **⌘X**, then **⌘V** | Move (inside ExoCommander; Finder would copy) |
| **⌥⌘V** | Move the files from the clipboard here (the same keys as in Finder) |

## Drag and drop

Drag files between the panels and to or from Finder. It copies; hold **⇧** to move.

## Open, reveal, paths

| Keys | What it does |
|---|---|
| **⇧Enter** | Open with the app set in macOS (a folder in Finder, an archive in Archive Utility) |
| **⌘I** | Get Info |
| **⌘R** | Reveal in Finder |
| **⌘T** | Open the folder in a terminal app (iTerm2 if installed, otherwise Terminal) |
| **F12** / **⇧F12** | Copy the path / the paths of the selected files |
| Right click | Context menu, with Open With |
| F9 | The same context menu for the file under the cursor (or the selected files) |
