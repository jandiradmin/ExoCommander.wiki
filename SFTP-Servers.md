# SFTP Servers

## Connecting

**⌘K** opens the server list. Enter an address — `user@host`, `host:port`, or a host from `~/.ssh/config` — or pick a saved server.

| In the list | |
|---|---|
| **↑↓**, **Enter** or double click | Connect |
| **Ins** or **+** | Save a server (name, host, port, user, key, start folder, password) |
| **F4** | Edit |
| **Del** | Remove |

You can also type `user@host:/path` or `sftp://…` straight into the path field (⌘L). **Connect to Server…** is also the last item of the favorites list.

## How it works

ExoCommander uses the system `ssh`, so your keys, agent, `~/.ssh/config`, ProxyJump and known hosts behave exactly as in Terminal. Passwords, key passphrases and “trust this new host?” are asked in the window; passwords can be kept in the Keychain.

## On a server

| Keys | What it does |
|---|---|
| **F5 / F6** | Upload and download between the Mac and the server |
| **F6 / ⇧F6** | Rename on the server |
| **F7** | New folder |
| **F8** | Delete (servers have no Trash, so it always asks) |
| **Enter / F3** | Download a file to a temporary folder and open it |
| **⏏** button, **Go → Disconnect** | Disconnect |

Favorites, recent folders and the Go menu take the panel back to the Mac and close the session.

Planned: drag and drop with servers, F4 with upload on save, permissions, resuming, copying between servers, FTP.
