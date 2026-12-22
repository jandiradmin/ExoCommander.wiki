# Themes and Appearance

> Since version 0.9.0.

## Themes

**Settings → Appearance → Theme**:

- **As in macOS**, **Light**, **Dark** — the system's colours;
- **Pastel Far Manager**, **Graphite**, **Gray**, **Light Pastel** — soft palettes of our own;
- **Solarized Dark**, **Solarized Light**, **Tomorrow Night**, **Tomorrow Night Eighties**, **Zenburn**, **Nord**, **Gruvbox Dark**, **Monokai** — well-known schemes.

A theme colours the lists, the cursor, the column headings, the F-key bar and the command line (including its 16 terminal colours). In the active panel the cursor is filled; in the other panel it is a thin frame. Selected files keep their colour under the cursor too.

## Share, import and make themes

The button next to the theme in **Settings → Appearance**:

- **Share Theme…** writes the current theme to an `.exotheme` file, or sends it with AirDrop, Mail or Messages. You can add your name as the author.
- **Import Theme…** adds a theme from a file. **Enter** on the file in a panel and a double-click in Finder do the same. A sample is shown first.
- **Remove Theme…** removes a theme that was added from a file.

To make your own: share any theme, open the file in a text editor, change the name and the colors (`"#rrggbb"`), import it. The file holds only colors: `background`, `text`, `dim`, `folder`, `marked` (selected files), `cursor`, `cursorText`, `media`, `document`, `archive`, `program`, `bar`.

## Transparency and blur

Like in iTerm2:

- **Transparency** — from solid to see-through;
- **Blur** — how frosted the desktop behind the window looks.

## File colours

**Settings → File Colors**: turn **Color files by type** on or off and edit the groups — colour, name and masks (`*.jpg;*.png`). Built-in groups: **Media**, **Documents**, **Archives**, **Programs**. They take the theme's colours until you pick your own; **Theme Color** gives a group the theme's colour back, **Defaults** restores the list. The first group that matches colours the file.

A colour too close to the background is made lighter or darker by itself, so green never disappears on green.

## Rows and fonts

- **Alternate row colors** — off by default.
- **Font** and **Font size** — the panels and every list over them (favorites, search, F2, F1, the server list, path suggestions, the F-key bar) use this one font: the main line in the chosen size, paths and hints two points smaller. Windows and rows size themselves to it.
- **Row height**, **Terminal font**, **Terminal font size**.
