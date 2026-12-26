A **mod** adds something to the client, such as a theme or a HUD element. A **modpack** replaces the game's textures, models or sounds. Both are in *Settings > Mods & modpacks*.

![The Mods list](images/mods.png)

## Add a mod

1. Click the folder icon beside **Mods** and put the mod's unzipped folder in there.
2. Restart the game. The mod is switched on by itself.

- **A Native mod is a program that runs inside your game.** Take one only from someone you trust.
- **It says `no mod.json`?** It sits one folder too deep: `mod.json` must be right inside the folder you put in `mods`.
- **Quit the game** before you replace or delete a mod.

## Add a modpack

1. Click the folder icon beside **Modpacks** and put the pack's unzipped folder, or all of its `.vpk` files, in there.
2. Click **Reload**, the two arrows beside it, then switch the pack on.

- **It isn't in the list?** The page names it under the list. A modpack's name can only have English letters, digits, spaces, `_`, `-` and `.`, 48 characters at most. Rename a folder like `My pack (1)` and click **Reload**.
- **It's on, but nothing changes?** `materials`, `models`, `sound` or the `.vpk` must be right inside the pack's folder, not one folder deeper.
- **Change packs between runs.** Any change can restart your level at once.

## What they do to your run

| | Badge | Your times |
|---|---|---|
| **Content** mod | Run · unverified mods | Count |
| **Native** mod | Run · unverified mods | Don't count, even while the mod says **Off in Run mode**. Switch it off and restart the game before a run. |
| [**LiveSplit**](Moving-from-SAR#what-the-imports-bring-over), built in | Run · legal | Count |
| Modpack with nothing but textures from the [rules' list](https://rules.portal2.sr/textures/). Check its 50 MB limit yourself. | Run · legal | Count |
| Any other modpack | Run · unverified modpack | Count, but the run may be banned. The client doesn't know the rules' verified packs yet. |

**A pack in the game's own folder**, such as `portal2_dlc3`, never shows on the badge. The rules apply to it too, and your demos list its `.vpk` files.

## Safe mode

1. If the game no longer starts, start **P2SR Client (safe mode)** from the Start menu or your applications menu. Every mod stays off.
2. Switch the bad mod off in *Settings > Mods & modpacks*, quit, and start the client as usual.

**Safe mode leaves modpacks on.** Take a bad one out of `modpacks` in your [data folder](Install-and-uninstall#where-your-data-is).
