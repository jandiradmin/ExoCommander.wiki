# Panels and Navigation

## Moving around

- **Enter** opens a file or enters a folder; **⌥↑** goes up. **Backspace** only erases: in the filter, or in the command line.
- **⌥↓** enters the folder under the cursor without ever opening a file.
- **← / →** put the cursor on the first / last item.
- **⌘[** and **⌘]**, **⌥← / ⌥→** or the mouse side buttons go back and forward in the panel's own history; the cursor returns to the file it was on.
- **⌃U** swaps the panels' folders.
- **⌘⇧.** shows or hides hidden files.

On a MacBook keyboard ⌃PageUp / ⌃PageDown are fn+⌃+↑/↓, which macOS takes for window tiling; use **⌥↑ / ⌥↓** instead.

## Filter by typing

Just type: the list shows only names containing what you typed, in any keyboard layout — a letter typed on the Ukrainian or Russian layout matches its English key too. Names typed in the wrong layout are found as well: `ghbdtn` finds `привет`, with the other reading shown gray in brackets. What you typed is shown in a line under the list.

With `*`, `?` or `;` it's a mask: `*.jpg;*.png`. **Backspace** erases, **Esc** clears the filter (the selection stays).

With **Settings → Behavior → typing goes to the command line** on, letters go to the command line, as in Far Manager, and **⌥F** filters the list.

## Path field

**⌘L** puts the cursor in the path above the panel. Folder suggestions appear as you type (folders first, then files):

- **↑↓** or a click put a suggestion into the field,
- **Tab** completes the name,
- **Enter** goes there, **Esc** hides the suggestions.

A server address (`user@host:/path`, `sftp://…`) and a path inside an archive (`~/Downloads/site.zip/css`) work too.

## Favorites and recent folders

The **star** left of the path, or **⌘F1 / ⌘F2** (also ⌥F1 / ⌥F2, ⌃1 / ⌃2) for the left / right panel, opens favorites with the panel's 15 recent folders below. **⌃⇧F1 / ⌃⇧F2** open recent folders directly.

- Pick a folder with **1–9**, then **A–Z** — the physical key, so it works in any layout.
- **⌘D** or **+ Add** adds the current folder; **Del** removes one.
- The last item is **Connect to Server…** (⌘K).

## Sorting

Click a column header, or use **View → Sort by Name, Size, Modified, Type**, and **Ascending / Descending**.

- Folders stay on top; untick **View → Folders First** (also in the toolbar's sort menu) to sort them among the files. Each panel keeps its own choice.
- Names are compared without case, as in Far Manager: signs (`_`) first, then digits, then letters (`_Auto`, `2026…`, `Auto`, `Авто`).
- **Type** sorts by extension, then by name — files and folders alike (`site.com`, `site.ru`).

## Folder sizes

**F3** on a folder counts its size, and that of the selected folders, and shows it in the Size column instead of `<DIR>`. On `..` it counts every folder of the list. While it counts, the number grows in a pale colour; done, it turns to the normal one. The status line shows the total so far; **Esc** stops. Also **File → Folder Size**. Space on a folder still opens Quick Look.

## Panels update themselves

When files change in the shown folder (Finder, Terminal, a download), the panel updates by itself; **⌃R** reads the folder again. If the folder is deleted, the panel goes to the nearest folder above that still exists.
