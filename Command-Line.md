# Command Line

The line under the panels is your own shell (zsh, with your settings, completion and history), always in the active panel's folder.

- **⌃\`** puts the cursor in the line; press it again to go back to the panel. A click in the line works too.
- **Enter** runs the command. The terminal opens over the whole window for at least a second to show the output; a longer command keeps it open until it ends, then the panels come back — as in Far Manager.
- **⌃O** shows the whole terminal with everything the commands printed; **⌃O** again brings the panels back. Use it for vim, htop or mc.
- **cd** in the line takes the panel to that folder, and going to another folder in the panel takes the line there (only while nothing is running in the shell).
- While the cursor is in the line, F-keys and ⌃ keys (⌃P, ⌃F, Tab…) belong to the shell.
- After `exit` a new shell starts.

The terminal font and size are in **Settings → Appearance**.

**⌘T** opens the folder in an outside terminal app — iTerm2 if installed, otherwise Terminal; change it in **Settings → Behavior**.
