![The Controls page](images/guide-controls.png)

*Settings > Controls* is the one page for the mouse and every gameplay key, the client's actions
included. It is one list: **Mouse** first, then the key sections below, then **Setting binds** and **Custom actions**.

## The mouse

Section **Mouse**: **Mouse sensitivity** (how far the view turns for each count of the mouse, 0.01
to 20), **Invert mouse** (moving the mouse forward looks down) and **Raw input** (reads the mouse
directly, without the system's acceleration). Each has **Reset**, and **Mouse sensitivity** has
**Key & conditions** on a right click or **Shift+Enter**, like the other numbers ([Settings](Settings#a-rows-menu-where-it-acts-and-its-keys)).

## How the keys are saved

Each key you set here is the **game's own bind** for that action. The game keeps it in its own
configuration, like a key you set in the stock options, and the client writes nothing of its own
for it. That means the keys work the same with or without the client's screens, and a key you set
here also shows up if you look at the game's binds some other way.

Keys used inside the client's own screens (arrows, Enter, Esc, a screen's shortcut letters) are
fixed and are not on this page.

## Changing a key

Each action lists the keys it has. An action can have several.

- **Add key**: click it, then press a key, a mouse button or the mouse wheel. The button says
  **Press a key** while it waits, and Esc cancels.
- The small **x** on a key removes just that key.
- **Clear** removes all of the action's keys. A row with none says **Not bound**. A bar at the top
  then says what was cleared, with **Undo**, for a few seconds.
- **Reset** puts an action back on the game's own keys (W for **Move forward**, Ctrl for **Duck**).
  It shows only while the keys differ. The client's actions and **Team chat** have no keys by
  default, so they have no **Reset**: **Clear** does that.
- **Restore defaults** at the top does **Reset** for every row of the page that has a default: the
  three mouse rows and every action that has default keys. Keys of the client's actions
  (**Restart**, the practice keys) and **Setting binds** stay. It can be undone too.
- A row shows more than four keys as "+N".
- One key can do several things. Adding a key that is in use keeps what it did, and a line under
  the row says what else it does ("W also does Remote view"), commands the page doesn't know
  included. **Unbind there** takes that one off the key.
- The client lets go of every held action when the key goes up. Without the client the game only
  lets go of the first one.

The search box at the top finds an action by name, and every other setting too. The page is one
list of all the groups below: click a section on the left to scroll to it, and the highlight
follows as you scroll.

The keyboard works as on the rest of Settings ([Settings](Settings#keys-reset-and-undo-on-video-audio-and-controls)):
Up and Down move between rows, Enter waits for a key to add, Delete clears the action, Page Up
and Page Down scroll to the previous or next section, and Ctrl+Z undoes a Clear, a Reset or Restore
defaults.

## The actions

| Section | Actions |
|---|---|
| **Movement** | **Move forward**, **Move back**, **Move left**, **Move right**, **Jump**, **Duck** |
| **Portal gun** | **Fire blue portal**, **Fire orange portal** |
| **Interaction** | **Use**, **Zoom** |
| **Run** | **Restart**: restarts the challenge mode chamber the way the game's own Restart does (R by default). In practice mode it restarts any map from its start, challenge mode or not. Outside challenge mode in run mode it restarts the fullgame run. In coop it works for either player and restarts for both, see [Coop](Coop#either-of-you-can-restart) |
| **Practice** | **Save bookmark**, **Load bookmark**, **Save savestate**, **Load savestate**, **Noclip**, **Timescale**, **Restart segment**, **Loop between bookmarks**, **Loop between splits**, **Set slot serial**. Practice mode only, see [Practice mode](Practice-mode) |
| **Triggers** | **Trigger editor** (F7 by default) and **Drop a split zone** (F8 by default). Practice mode only |
| **Coop** | **Ping**, **Gestures**, **Remote view** (your partner's view), **Voice chat**, **Chat**, **Team chat** |
| **Game** | **Quick save**, **Quick load**, **Pause**, **Screenshot**, **Console** (opens and closes the console, the client's own while its console is on) |

## Setting binds

![A new setting bind waiting for its key](images/guide-controls-setting-bind.png)

**Setting binds** lists the keys you gave to settings: a switch's **Toggle**,
**On while held** or **Off while held**, and a number's two values. It is always in the list on the
left; while it has none it says how to add one. When you pick a bind in a setting's key menu, or
**Choose a key** in a number's **Key & conditions** bar, Controls scrolls down to the new row,
which waits for the key and stays in view until you press one or cancel. You can clear these keys
there or from the row's own menu ([Settings](Settings#a-rows-menu-where-it-acts-and-its-keys)). A row
goes away when its last key is cleared. A number's key is named by its values: "Console height: 40 / 60"
toggles between them, "Console height: 60 while held, else 40" holds one of them while the key
is down.

## Custom actions

**Custom actions**, the last section, has a row for each of your own actions, named after it. Make
and edit them on [Custom actions](Custom-actions); its **Set key** brings you here, to the action's
row, waiting for a key. Renaming an action keeps its keys.

Practice keys that are not bound do nothing. They are unbound until you pick them.

## Movement options

The game's **Movement** section ends with the client's movement rows. They work like any client row: **Reset**, a menu
(right click or **Shift+Enter**) with **Only in** and **Bind**, and the search.

![Controls, with the movement rows at the end of Movement](images/controls-movement-options.png)

| Row | What it does |
|---|---|
| **Slow walk** | Walks at the speed below instead of the game's: you move forward, back and sideways slower, never faster. Off by default. Allowed in runs |
| **Slow walk speed** | The speed, 0 to 175, 84 by default; 175 is the game's normal speed. It acts only while **Slow walk** is on |
| **Funnel into portals** | The game's help that eases you into a portal you walk toward. On by default. Switching it off changes how you play, so only Practice mode does: in Run mode the row says so and the game's funnel stays on |

Bind **Slow walk** to a key as a toggle, or as **On while held** for the usual hold-to-walk-slowly key.
A row changes the game's value only while it differs from the default. Switching it off, or quitting
the game, puts your own value back. In a run an **Only in** condition on **Slow walk** doesn't switch
it by itself when a map loads, except in challenge mode before the attempt starts; a key press always works.

## If you used an older build

Keys that earlier builds kept in the client's own settings (the restart key, the practice keys and
the trigger editor keys) are moved to the matching game bind once, the first time a level starts,
and the old setting is cleared. The key then works as it did before.

Earlier builds bound **Quick save** and **Quick load** to commands the game doesn't have. Those keys
get the right command the first time a level starts; whatever else they do stays.
