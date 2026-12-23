![The key map, with a key that works differently in challenge mode](images/key-map.png)

*Settings > Keys & mouse* is the one page for the mouse and every gameplay key, the client's actions
included: **Key map**, then **Mouse**, **Movement** and **Custom actions**.

## The key map

**Key map** shows what every key and mouse button does, coloured by kind. There are two ways to change a key:

- **Key first**: click a key or press it, then click an action. The key does that now, instead of what it did.
- **Action first**: click the box beside an action, which shows its keys or **No key**. It says **Press a key**: press
  one, or click one on the picture. The action keeps the keys it had.

The key lights up and a bar at the top says what changed, with **Undo**.

- You can also **drag** an action onto a key, or a key onto another to swap them. Without the mouse: the arrows move,
  **Enter** goes to the actions and picks one, **Del** empties the key and **Ctrl+Z** undoes.
- **The tabs pick a place** (**Tab** goes to the next): **Everywhere**, **Single player**, **Coop**,
  **Challenge mode**, **Full game** and **Practice**. What you set in a place works only there, in place of what the
  key does everywhere else. In a place, the keys that differ are lit and the others faded.
- **Everything a key can do** lists every action with its keys. **No key yet** and **In use twice**
  shorten it.
- **Search a key or an action** shortens that list too, and dims the keys that have nothing to do with it. **Enter**
  picks the first match.
- The key you are on shows what it does. The **x** removes an action from it, and **Add another** lets the key do one
  more thing. When one press would do two of the game's actions, it warns you: in a run, one press may only do one.
- **More** on an action has the rest: a toggle or only while held, only for **Blue**, **Orange** or some maps, whether
  the key's usual action **Runs too**, and **Swap with another key**.
- **Mouse** and **Number pad** switch the picture on the right.
- **List** shows the keys as rows instead, as described below.

## The mouse

Section **Mouse**: **Mouse sensitivity** (how far the view turns for each count of the mouse, 0.01
to 20), **Invert mouse** (moving the mouse forward looks down) and **Raw input** (reads the mouse
directly, without the system's acceleration). Each has **Reset**, and **Mouse sensitivity** has
**Key & conditions** on a right click or **Shift+Enter**, like the other numbers ([Settings](Settings#a-rows-menu-values-by-place-and-its-keys)).

## How the keys are saved

Each key you set here for **Everywhere** is the **game's own bind** for that action. The game keeps it in its own
configuration, like a key you set in the stock options, and the client writes nothing of its own
for it. That means the keys work the same with or without the client's screens, and a key you set
here also shows up if you look at the game's binds some other way.

Keys used inside the client's own screens (arrows, Enter, Esc, a screen's shortcut letters) are
fixed and are not on this page.

A key for one place is kept by the client, as a [custom action](Custom-actions) that works only there.

## Changing a key in the list

Pick **List** at the top right of the key map.

Each action lists the keys it has. An action can have several.

- **Add key**: click it, then press a key, a mouse button or the mouse wheel. The button says
  **Press a key** while it waits, and Esc cancels.
- The small **x** on a key removes just that key.
- **Clear** (the circled x) removes all of the action's keys. A row with none says **Not bound**. A bar at the top
  then says what was cleared, with **Undo**, for a few seconds.
- **Reset** puts an action back on the game's own keys (W for **Move forward**, Ctrl for **Duck**).
  It shows only while the keys differ. The client's actions and **Team chat** have no keys by
  default, so they have no **Reset**: **Clear** does that.
- **Restore defaults** at the top does **Reset** for every row of the page that has a default: the
  three mouse rows and every action that has default keys. Keys of the client's actions
  (**Restart**, the practice keys), settings' keys and custom actions' keys stay. It can be undone too.
- A row shows more than four keys as "+N".
- One key can do several things. Adding a key that is in use keeps what it did, and a line under
  the row says what else it does ("W also does Remote view"), commands the page doesn't know
  included. **Unbind there** takes that one off the key.
- The client lets go of every held action when the key goes up. Without the client the game only
  lets go of the first one.

The search box at the top finds an action by name, and every other setting too. The page is one
list of all the groups below: click a section on the left to scroll to it, and the highlight
follows as you scroll.

The keyboard works as on the rest of Settings ([Settings](Settings#reset-restore-defaults-and-undo)):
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
| **Viewsnaps** | **Arm next snap**, **Previous snap**, **Reset mouse**, **Record snap from this view**, **Route editor**: see [Viewsnaps](Viewsnaps) |
| **Triggers** | **Trigger editor** (F7 by default) and **Drop a split zone** (F8 by default). Practice mode only |
| **Coop** | **Ping**, **Gestures**, **Remote view** (your partner's view), **Voice chat**, **Chat**, **Team chat** |
| **Game** | **Quick save**, **Quick load**, **Pause**, **Screenshot**, **Console** (opens and closes the console, the client's own while its console is on) |

## Your keys

![Your keys, with a key that does two things and a custom action's keys](images/controls-your-keys.png)

A key can get its job in three places: an action on this page, a setting's key
([Settings](Settings#a-rows-menu-values-by-place-and-its-keys)) and a [custom action](Custom-actions).
**Your keys**, the last section, lists every bound key once, wherever it was set up: letters and
digits first, then the named keys (Space, Shift, the F-keys...), then the mouse and its wheel.
Each line names the key, what it does ("Jump", "Split per chapter: toggle", "Crouch toggle") and
where that was set up: **Controls**, the section of the setting's row (for example **Fullgame**),
**Custom action**, or **Console or cfg** for a bind this page has no row for. A key with several
jobs lists them together ("Move forward, Remote view · Controls"). A custom action's **Key
does...** step shows on the same line ("Jump · Controls; Scroll jump makes it Duck while on"): the
key does that while the action is on. The search finds a key by its name or by what it does.

A line in orange is a conflict: the key does several things on each press, or several custom
actions remap it (the one turned on last wins).

Each line has:

- **Change key**: press another key, and everything this key does moves there; what the other key
  did stays on it. Esc cancels. A move can be undone like a Clear.
- **Clear** (the circled x): takes everything off the key.
- **Go to** (the target): opens what set the key up: the action's row on this page, the setting's
  row, or the custom action in its editor. For a key with several jobs, the first one.

When you pick a bind in a setting's key menu, or **Choose a key** in a number's **Key & conditions**
bar, or **Set key** on a custom action, Keys & mouse scrolls to **Your keys**, where a line at the
top waits for the key (**Not bound**, or **Another key** when it has keys already) and stays in
view until you press one or cancel. A setting's key is named by the row and what it does: "Console
height: 40 / 60" toggles between two values, "Console height: 60 while held, else 40" holds one of
them while the key is down.

Practice keys that are not bound do nothing. They are unbound until you pick them.

## Movement options

**Slow walk** is a key in the key map's **Movement** group; its speed is in the **Movement** section.

![The Mouse, Movement and Custom actions sections](images/controls-movement-options.png)

| Row | What it does |
|---|---|
| **Slow walk** | A key like **Jump** or **Duck**: while you hold it you walk at the speed below, forward, back and sideways, slower than the game's, never faster. Unbound by default. Allowed in runs, challenge mode included |
| **Slow walk speed** | The speed, 0 to 175, 84 by default; 175 is the game's normal speed. Like any client row it has **Reset**, a menu (right click or **Shift+Enter**) with **By place** and **Bind**, and the search |

Holding **Slow walk** changes the game's speeds only while the key is down; letting go puts your own
values back, and so does quitting the game.

## If you used an older build

Keys that earlier builds kept in the client's own settings (the restart key, the practice keys and
the trigger editor keys) are moved to the matching game bind once, the first time a level starts,
and the old setting is cleared. The key then works as it did before.

**Slow walk** used to be a switch. A key you had bound to switch it, or to hold it on, is now on
the **Slow walk** key row, and holding it walks slowly. If you had left the switch on, it is off now:
bind a key on **Slow walk** to walk slowly.

Earlier builds bound **Quick save** and **Quick load** to commands the game doesn't have. Those keys
get the right command the first time a level starts; whatever else they do stays.
