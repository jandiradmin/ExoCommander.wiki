# User Commands (F2)

**F2** opens your list of commands; press a command's key or **Enter** to run it. Output appears in a window, or tick **Run in Terminal** to watch it live.

| In the list | |
|---|---|
| **Ins** or **+** | Add a command; its line starts with the file under the cursor |
| **F4** | Edit |
| **Del** | Delete |
| **⌥↑ / ⌥↓** | Reorder |
| **F1** | Help with examples |

The same list is in **Settings → Commands**.

## Placeholders

| Symbol | Becomes |
|---|---|
| <code>%f   !.!</code> | name of the file under the cursor |
| <code>!   !`</code> | its name without the extension / its extension |
| <code>%F</code> | full path of the file under the cursor |
| <code>%s   !&</code> | names of the selected files (or the file under the cursor) |
| <code>%S</code> | full paths of the selected files |
| <code>%d   !/</code> | the current folder / the same ending in “/” |
| <code>%o</code> | the other panel's folder |
| <code>!#</code> | the next symbol comes from the other panel: !#!.! |
| <code>!?Title?default!</code> | asks for a value when the command runs, e.g. a host or a count |
| <code>!!   %%</code> | an exclamation mark / a percent sign |

File names are quoted for the shell, also inside quotes written in the command. `!?Title?value!` is inserted as typed, so it can hold several words or options.

## Examples

| Command | What it does |
|---|---|
| <code>ping -c !?Count?4! !?Host?google.com!</code> | asks for the host and the count, then pings; tick “Run in Terminal” to watch it live |
| <code>bash ~/scripts/backup.sh %S !?Target?/Volumes/Backup!</code> | a bash script with the selected files and one more parameter |
| <code>zip -r !?Archive?archive!.zip %s</code> | packs the selection into an archive with the name you type |
| <code>cp -R %S %o</code> | copies the selection into the other panel's folder |
| <code>open -a Preview %S</code> | opens the selected files in an app |
| <code>ssh !?Server?user@host!</code> | in Terminal: connects to the server you type |
