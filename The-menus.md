The client replaces the game's menus with its own. Everything is reachable with the mouse, and
the hints along the bottom of each screen list the keys.

## Main menu

![The main menu](images/main-menu.png)

The left side lists where you can go:

| Entry | What it opens |
|---|---|
| **Challenge mode** | The [chamber browser](Challenge-mode): all chambers, PBs, ghosts, instant restart |
| **Fullgame** | The [Fullgame screen](Fullgame): autosplits, load removal, categories |
| **Practice** | A map list to start any map in [Practice mode](Practice-mode) |
| **Demos** | The [Demos screen](Demos-and-the-demo-viewer): auto-recorded runs and playback |
| **Settings** | [Settings](Settings): HUD editor, binds, mods |
| **Quit to desktop** | Closes the game, after asking: press it again (or Enter again) to quit, Esc to stay |

A blue line marks the selected entry. Press **Right** to move to **Resume** and **Left** to
return to Challenge mode.

Beside it, one panel groups your times and session totals.

- **Continue** shows your last chamber, personal best, world record, gap to the record and
  number of attempts. Choose **Resume** to play it again. Before your first chamber, the panel
  says "Nothing played yet".
- **Recent PBs** shows one row per chamber with its number, name, when you set the time, the
  time itself and how much you improved. Click a row to open that chamber in the
  [chamber browser](Challenge-mode).
- **This session** shows your attempts, new PBs and play time.

On the right is your player card:

- **Your name, picture and role** on the challenge mode boards. The role is the highest one your points
  earn now, and Legends stays once you reached it. Click it to open your page on the boards' website.
- **Challenge mode** shows your points and place overall, in single player and in coop, how many
  world records and top 10 places you have, and how many chambers you have a time in. Points have
  the colour of the role they earn. Click it to open [Challenge mode](Challenge-mode).
- **Fullgame** shows your best time and place in each category on speedrun.com. Add your name there
  once: choose **Add speedrun.com name**, or fill in *Settings > Demos & boards > Boards > Your
  speedrun.com name*. Click a row to open that category's board on the [Fullgame screen](Fullgame).

On the other screens your picture, name and role are in a box at the top right. Point at it to see the
same card, or click it to open your page on the boards' website.

Places have the same colours as on the boards' website everywhere in the client. First place is
a trophy, except for your places by points, which stay numbers.

The top right has the run badge (see [What counts as a legal run](What-counts-as-a-legal-run)) and the
**Run** / **Practice** switch. The bottom line shows the client's version and status dots for
**Auto demos** and **Split triggers**; click one to open its row in Settings.

Keys: the arrow keys move, **Enter** selects, **Tab** switches between Run and Practice, **C**
opens the [pre-run check](What-counts-as-a-legal-run#the-pre-run-check), **F1** opens Settings.

The menu's background drifts through the chambers' pictures, and the bottom right names the one
showing ("Background"). *Settings > General > Menus > Moving
chamber pictures* turns that off for one still picture.

## Run mode and Practice mode

The **Run** / **Practice** switch is on the main menu and the pause menu.

- **Run** is for runs. Everything that changes gameplay, such as savestates, noclip and timescale,
  is switched off and locked. The badge says how legal the setup is.
- **Practice** turns those tools on. Nothing you do in it counts as a PB, is saved as a run or is
  submitted to the boards.

A Settings row that only works in Practice shows "Practice mode only: switch with Run / Practice
in the pause menu" while you are in Run mode. Details are in
[What counts as a legal run](What-counts-as-a-legal-run).

## Pause menu

![The pause menu](images/guide-pause-menu.png)

Press **Esc** in a level to open the pause menu. A blue line marks the selected action.

| Entry | What it does |
|---|---|
| **Resume** | Back to the game |
| **Restart chamber** | A new attempt, like the restart key. In a challenge mode chamber, or in any map in practice mode, where it starts the level again from its start. In coop the guest can use it too, and it restarts for both of you ([Coop](Coop#either-of-you-can-restart)) |
| **Select chamber** | Another chamber, still in challenge mode. See below |
| **Swap host** | In coop with a partner on the client: you both press it, and the host role goes to the guest. See [Coop](Coop#swapping-who-hosts) |
| **Settings** | Opens Settings (HUD editor, binds, mods) |
| **Session settings** | Opens the [Session settings panel](Settings#session-settings-panel): the savestate and bookmark slots, the practice timescale, EHM, the trigger view, the PB ghost. Their values last until the game restarts. The trigger editor opens from there |
| **HUD layout** | Opens the [HUD editor](The-HUD-and-the-HUD-editor) to drag the HUD's elements into place |
| **Exit to menu** | Leaves the level for the main menu |
| **Quit to desktop** | Closes the game |

The same **Run** / **Practice** switch and the run badge are at the top right. Keys: arrows,
Enter, Esc to resume, Tab to switch mode, C for the
[pre-run check](What-counts-as-a-legal-run#the-pre-run-check), F1 for Settings.

### Leaving a run

While a run's timer is going in Run mode, **Restart**, **Exit to menu** and **Quit to desktop**
first ask "Leave the run? Enter again to confirm", and switching to **Practice** (Tab or the
switch) asks the same at the top. Press it (or click it) again to go ahead; Esc or another entry
keeps the run going. Outside a run they act at once.

### Select chamber

**Select chamber** swaps the entries for a list of chambers. It shows the chapters (or coop
courses when you are in coop) as tabs, a table with **Chamber**, **PB** and **Attempts**, and a
**Load chamber** button (Enter). **Back** returns to the pause menu. You stay in your current
session, so coop partners can change chamber together without a new invite.

The chamber panel on the right takes the same keys as in [Challenge mode](Challenge-mode): up and down pick a chamber, left and right change the chapter, **1** to **4** switch the panel's tabs, **B** opens the board, **G** toggles the ghost, **C** switches between vs PB and vs WR, **Tab** walks through the board's rows and the run settings, and **Esc** leaves the panel, then goes back. The hints at the bottom show them.

In coop only the host chooses. For a guest, and while a demo plays, the entry is greyed out and its
second line says why. See [Coop](Coop).

If you started from the [Practice screen](Practice-mode#starting-practice), the entry's second
line reads **Back to the Practice screen**. It leaves the level and opens Practice at the chamber
you are in. When you're hosting an online coop game, it shows the list above instead, so your
partner stays with you.

## Loading screen

Every load is covered by the client's own loading screen: the map's name, its chapter and a
progress bar, with the run badge. It replaces the game's loading screen. Each load is one
continuous screen: it fades in over the last picture of the game when the load starts, stays
through the whole load, and fades out into the first frame you can play, with no black frames
in between. Its bar fills once per load; a load that starts while it is still up carries on the
same bar. In a fullgame run it also shows the run time, which stands still while loads are
removed.

The game starts the same way: from its first frame until the main menu is ready, the window shows
the P2SR mark and one progress bar that follows the game's real start-up steps. The game's own
start-up picture is swapped for the same mark at run time (the game's files are never changed), so
nothing jumps when the client takes over.

![The boot screen](images/boot-screen.png)

## Console

The client has its own console in place of the game's. It drops down from the top of the screen.
Open and close it with the key bound to **Console** (Controls > Game). You never need it for normal
play. In a level, opening it pauses the game exactly as the game's own console does (the same
pause, at the same moment, not the pause menu's), and closing it lets the game run again on the
same tick as the game's console would, whether you close it with its key, Esc or its close
button. Tricks that depend on the console's pause, such as Betsrighter in Wakeup, work the same.
Opened over the pause menu, it leaves the pause menu as it was.

It shows the game's output with a **Filter** box (its text is kept for the next start, and
*Settings > General > Console > Filter* edits it too), a **Copy** button, a **Clear** button and
**Close**, plus **Jump to the newest line** when you have scrolled up. Typed commands run in the
game's console as usual, with completion. Keys: Enter runs, Tab completes, the up and down arrows
walk the history, Ctrl A selects all, Ctrl C copies, Ctrl F filters, Esc closes. A right click on a
line offers **Copy** and **Select all**.

Completion lists 8 matches at a time. Tab goes through all of them, and the list scrolls along;
Shift Tab goes back. After a command and a space it offers what can follow it, such as map names
after `map`, demos after `playdemo` or the slots after `p2sr_save`. After a variable it offers the
value it has now and its default, after `toggle` and the other commands that take a variable the
variables, and after `+p2sr_action` your custom actions by number, with their names beside them. A
bind completes from start to end: the key, with what it does now, then the command and its own
words, with quotes added where they are needed. After a `;` the next command completes too. The
game's developer messages are on.

To make it taller or shorter, drag its bottom edge (the bar in the middle of that edge lights up
under the mouse). It keeps room for the input line and a few lines of output, and always leaves a
strip of the game below it. The height is kept for the next start, and a double click on the edge
puts the default back. *Settings > General > Console > Console height* sets the same height;
**Lines at the top left** and **Seconds they stay** set how many recent lines show at the
top left of the screen during play, and for how long (see [Settings](Settings#console)).

![The console with the mouse on its bottom edge](images/console-edge.png)
