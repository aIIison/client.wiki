Mods add things the client doesn't have: themes, HUD layouts and elements, screens, or their own
logic. Modpacks replace game files, like materials and models. Both live in your data folder
([where](Install-and-uninstall#where-things-are)), never in the Portal 2 folder.

## Mods

![The Mods page](images/guide-mods.png)

*Settings > Mods* lists every mod in one list, and the navigation on the left names each one with
a dot for its state (blue loaded, orange off in Run mode, a ring off, red error); click a name to
open that mod's settings, or, for a mod without settings, to jump to it in the list. To add a mod, put its folder in `mods` inside your data folder and restart the game.
**Open mods folder** (the folder icon) at the top shows that folder in your file manager. The page names the folder
if you have none yet ("No mods yet. To add one, put its folder in ..."). The search at the top
searches every Settings page, mods included.

Each mod shows its name, version and author, a description, and tags:

| Tag | Meaning |
|---|---|
| **Native** | It has its own program code and runs inside the game |
| **Content** | Only data: a theme, HUD layout, element or screen. It cannot change gameplay and is always fine in runs |
| **Practice only** | It is switched off in Run mode and comes back in Practice mode |
| **Built in** | Comes with the client (the **LiveSplit** mod), exactly as this version of the client built it. It can't be deleted |
| **Unverified** | A native mod that isn't one of the client's own. It turns the run badge to "Run · unverified mods" ([What counts as a legal run](What-counts-as-a-legal-run)) |

The client recognises its own mods by their contents, not by where they are: a changed copy of
the LiveSplit mod, or any other native mod in the client's own `mods` folder, is **Unverified**.

Each mod has a switch. Mods load once, when the game starts, so a switch applies at the next
start, and its note says "Loads at the next start" or "Stays off from the next start". The state
reads **Loaded**, **Off in Run mode**, **Off** or **Error**, and a mod that failed shows why in
red under its name.

Once you have changed a switch, the notice at the top offers **Quit to apply**: it asks first,
then quits the game, and the mods load as switched when you start it again.

The keyboard works the page as it works Settings: **Up** and **Down** move between mods, **Left**
and **Right** switch the mod off and on, **Enter** flips it, **Shift+Enter** opens its settings,
and **Page Up** and **Page Down** go to the page before or after. **Esc** clears the search, else
closes the page.

### A mod's settings

![A mod's settings on the Mods page](images/guide-mod-settings.png)

A mod that has settings has a **Settings** button (the sliders icon) beside its switch; a mod
without settings has none. The button, the mod's name in the navigation, or **Shift+Enter** opens
its settings in place of the list, under the mod's name and version. They work like any other
Settings rows: change them with the mouse or the keyboard (**Up** and **Down** move, **Left** and
**Right** change a value, **Enter** switches or binds, **Del** resets, **Shift+Enter** or a right
click opens Key & conditions). The back arrow next to the mod's name, **Esc**, or **Mods** in the
navigation takes you back to the list. The search at the top finds a mod's settings too, under
the mod's name, and opens them at the row it found.

### LiveSplit

The built-in **LiveSplit** mod starts, splits and stops LiveSplit or LiveSplit One with the
client's challenge mode and fullgame times. It only sends times and is allowed in runs.

1. In LiveSplit, right-click and choose **Control > Start TCP Server** (again each time LiveSplit
   starts), and set it to compare against **Game Time**.
2. Start the game. The main menu shows "LiveSplit connected" once it is connected; the mod keeps
   retrying quietly until LiveSplit is up.

On Linux, or for LiveSplit One, switch on **Use LiveSplit One** in the mod's settings (*Settings >
Mods*, click **LiveSplit**), open
**Connect to Server** in LiveSplit One and enter `ws://localhost:16834`, with timing set to
**Game Time**. The default port is 16834 for both.

## Modpacks

![The Modpacks page](images/guide-modpacks.png)

*Settings > Modpacks* lists the modpacks in their load order. A modpack is a folder in the
`modpacks` folder of your data folder, with loose files in the game's layout (`materials/...`,
`models/...`) or VPK files. A VPK put straight into the `modpacks` folder is a modpack too, named
after its file: one `.vpk` on its own, or a `name_dir.vpk` with its `name_000.vpk` and so on next
to it (those archives go with it and aren't modpacks of their own). **Open modpacks folder** (the folder icon) at the top
shows the `modpacks` folder in your file manager, and the page names it if you have none yet.
**Reload** (the circling arrows icon beside it) reads the folders again; see below.

- **VPK files** go at the top of the modpack's folder: one `.vpk` file on its own, or a
  `name_dir.vpk` with its `name_000.vpk`, `name_001.vpk` and so on next to it. The game reads
  version 1 VPKs only; the row says so for another version and leaves it out. The client mounts a
  copy, so you can edit or replace your VPK while the game runs and press **Reload**.

- Each row has a switch to turn the modpack on or off, and up and down arrow buttons (**Up** and **Down**) to change its place.
  By keyboard: **Up** and **Down** move between the rows, **Left**, **Right** or **Enter** switch
  one, **Shift+Up** and **Shift+Down** move a modpack in the order, and **Page Up** and **Page
  Down** scroll between *Load order* and *How they load*, which are one list, and on to the pages
  around.
- **Apply changes on their own** reloads a modpack a moment after a file in its folder changes,
  as **Reload** does.
- **Load order**: the first modpack in the list wins where two hold the same file, and every
  modpack wins over the game's own files and its DLC.
- **Reload** reads the folders again and reloads what changed in the running game: the materials
  and textures that changed, and every model when a model changed. Sounds change when the game
  loads them again.
- **A warning under the modpack.** A switched-on modpack that isn't approved and holds more than
  allowed textures shows "Not approved for runs. Runs using this pack may be banned." under its
  name, in every mode. It still loads.

  ![A modpack row with the warning](images/modpacks-not-approved.png)
- **Collision files stay out of runs.** A modpack with a collision file (`.phy`) never loads in
  Run mode, approved or not. Its row says "Not loaded in Run mode: changes physics (file). It
  loads in Practice mode." It loads normally in Practice.
- **Only allowed textures keep a run verified.** A modpack the moderators haven't approved is
  fine in Run mode only if every file it holds, loose or inside a VPK, is a texture on the
  speedrun rules' [allowed texture list](https://rules.portal2.sr/textures/): a `.vtf` at exactly
  the path the list gives. Any other file (a `.vmt`, a model, a sound, a collision file `.phy`, a
  texture not on the list) makes the run unverified while the modpack is loaded. Its row then
  shows the warning above. Take those files out and Reload to
  keep the run verified. A readme next to the modpack's folders doesn't count.
- **The level restarts by itself.** When a change applies while you are in a map (Reload, a change
  **Apply changes on their own** finds, or switching a modpack on or off), the level loads again
  once, so what the game reads only when a map loads shows too. A challenge mode chamber restarts
  the way the Restart key restarts it, so a run's attempt ends as a reset. Any other map starts
  again from its start (for both players in coop, when you host; as a guest, the host restarts
  it), and a fullgame run keeps going, timed as for any level restart. Nothing restarts in the
  menu, or when nothing changed.
- **Never in the middle of a run on its own.** While a run's timer is going, a change **Apply
  changes on their own** finds doesn't restart the level: it waits for the next load (the next
  map, a restart of your own, or the menu) and applies then. **Reload** and the switches still
  apply at once.
- **Models change as the level restarts.** When a model changes while you are in a map, the new
  model shows once the level has loaded again (or when you leave the map), never in the middle of
  a level, so nothing holds on to the old model.
- The game folder is never changed. A modpack's own VPK comes out when you leave the map, so a
  change to it or switching it off applies then.
- A modpack that has a problem shows its error under its name. The page's notice says why modpacks
  are off, or what the last change did.

Any modpack loads in Practice and in Run mode. In Run mode the run stays verified only if every
loaded modpack was approved by the speedrun moderators or holds nothing but allowed textures
(above). The moderators approve modpacks by their exact files: change, add or remove a file and it
is no longer the approved one. None is approved yet. Any other loaded modpack stays loaded and
the run badge reads "Run · unverified modpack": you can finish the run and it still counts, shown
as unverified. See [What counts as a legal run](What-counts-as-a-legal-run#modpacks-in-run-mode).

## Safe mode

If a mod stops the game starting, start it with **P2SR Client (safe mode)**: in the Start menu's
**P2SR Client** folder on Windows, in the applications menu on Linux. The game then starts with
every mod off (their switches stay as they are), and the Mods page says so.
