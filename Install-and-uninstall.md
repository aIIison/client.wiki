You need Portal 2 on Steam. The client has its own folder and shortcut. Start Portal 2 from Steam and you play without it.

## Windows

1. Download `p2sr-client-<version>-setup.exe` of the newest version from [Releases](https://github.com/aIIison/client/releases) and run it.
2. Start Steam, then **P2SR Client** from your desktop or the Start menu.

Windows may block it: choose **More info**, then **Run anyway**.

## Linux

You need the Linux version of Portal 2, not Proton. The client doesn't find a Steam from Flatpak or Snap.

1. Run this in a terminal. It installs the newest version:
   ```
   curl -fsSL https://raw.githubusercontent.com/aIIison/client/main/scripts/get.sh | sh
   ```
2. Start Steam, then **P2SR Client** from your applications menu.

## Add it to your Steam library (optional)

1. In Steam, choose *Games > Add a Non-Steam Game to My Library*, then *Browse*.
2. Pick `p2sr.exe` in `%LOCALAPPDATA%\Programs\P2SR Client`. On Linux pick `p2sr` in `~/.local/share/p2sr-client`, with the file type *All files*.

**Portal 2's launch options in Steam don't reach the client.** Put the ones you want in this new entry, or on Windows behind the path in the shortcut's *Target*.

## Updating

The client updates itself. Leave **Test versions too** on in *Settings > General > Updates*: there is no full release yet, so nothing arrives without it.

- **By hand:** close the game and install the newer version as above. Your data stays; options in the shortcut's *Target* don't.
- **Back to an older version:** turn **Install by itself** off first, or the newer one comes back. Then install the older one: extract its `win32.zip` or `linux-x86.tar.gz` and run `Install.cmd` or `sh install.sh`.

## Where your data is

- **Windows:** `%APPDATA%\P2SR Client`
- **Linux:** `~/.local/share/p2sr-client`

Your settings, times, demos, mods and logs are in there, so back up that folder. Your keys and most game options aren't: Portal 2 keeps those.

**On Linux the client itself is in this folder too.** Don't delete it to reinstall: run the command above again.

## Removing

- **Windows:** **Uninstall P2SR Client** in the Start menu.
- **Linux:** `sh ~/.local/share/p2sr-client/install.sh --uninstall`

Your data stays. Delete its folder yourself if you want your times and demos gone for good.

Portal 2 keeps the keys, mouse, sound and graphics options you changed in the client. If you had a key for `restart_level`, bind it again: the client's **Restart** took its place.
