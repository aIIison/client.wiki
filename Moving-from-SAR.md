Coming from SourceAutoRecord (SAR)? You can keep SAR and [try the client](Install-and-uninstall). It is **not approved for speedrun submissions yet**, so use SAR for runs you may want to submit. The client's challenge mode times still reach the boards through Steam, except from [Practice mode](Practice-mode).

## Trying it is safe

- **SAR stays installed.** Start Portal 2 from Steam and you have SAR. The **P2SR Client** shortcut starts the game without SAR.
- **`autoexec.cfg` and the files it runs are only read.** The game still runs them; SAR's lines do nothing here.
- **Keys and game options are shared.** Change one here and it changes in SAR too, except the FPS cap and field of view. Your `restart_level` key, or R, gets the client's **Restart**, which SAR doesn't know. Bind it back there: `bind r restart_level`.

## What you did in SAR, and where it is here

| With SAR | In the client |
|---|---|
| `restart_level`, srconfigs' `do_reset` | **Restart**. Outside challenge mode and Practice mode it starts your full game run again. |
| `sar_fast_load_preset` | On by default: a challenge mode restart takes about 0.7 seconds; the stock game takes 6. |
| `sar_autorecord` | On by default. PB demos are kept; of the others only the newest 100. |
| `sar_hud_*`, `sar_sr_hud`, `sar_ihud` | **HUD layout** in the pause menu, one for each mode. |
| `sar_lphud` | Challenge mode only: **Game's own timer** (*Settings > HUD & crosshair*). |
| `sar_crosshair_*`, `sar_quickhud_*` | *Settings > HUD & crosshair*. Your crosshair .png works, your quickhud pictures don't. |
| `sar_speedrun_cc_*` | *Settings > Split triggers*. The community's mtriggers are built in. |
| `ghost_set_demo` | **Ghost** in the challenge mode menu. It races your PB, or any **Board** run you press **Compare** on. |
| `sar_teleport` | Bookmarks, in [Practice mode](Practice-mode). Only savestates bring portals back; they need a game restart first. |
| `sar_alias`, `cond` | Custom actions, in *Settings > Keys & mouse*. They can't run console commands; the game's `alias` still can. |
| `sar_on_load` | Right-click a setting, then **Add a place…**: another value on a map or in a mode. |
| `sar_cheat_hud` | The run badge. "Legal" there doesn't mean approved for submissions. |
| srconfigs' viewsnaps | Built in, same routes: [Viewsnaps](Viewsnaps). |

![The HUD layout editor](images/sar-hud-editor.png)

## What the imports bring over

The imports are in *Settings > Import*.

- **SAR and srconfigs:** your binds and the aliases they run, settings and your own split triggers. Files you run by hand are listed, but switched off.
- **LiveSplit:** PBs, golds and every attempt from full game, chapter and coop course splits.
- **The boards:** your challenge mode PBs and golds come by themselves.

Your HUD, crosshair and old demos don't come over.

- `sar_dpi_scale` doesn't slow your aim here: lower your mouse's DPI instead.
- **Undo** puts everything the import changed back as it was. Press it before you go back to SAR: most imported keys do nothing there.

![The review of a SAR import](images/sar-import-review.png)

**LiveSplit:** set its *Settings > Startup Behavior* to *Start TCP Server*, restart it, and compare against **Game Time**. On Linux, connect LiveSplit One to `ws://localhost:16834`.

## What only SAR has

- Approval for submissions, and auto-submit
- TAS, and rendering demos to video
- Live ghost races, several ghosts at once, and ghosts from any demo file or in full game runs
- Your own HUD text, a portal counter outside challenge mode, strafe and velocity graphs, and a free camera
- Other games, such as Aperture Tag and Portal Stories: Mel
