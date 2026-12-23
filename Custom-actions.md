Make your own actions out of the client's settings, the game's options and one game action, then
give them a key like any other. An example is a zoom that lowers your field of view and mouse
sensitivity together while a key is held. They are at the end of
*Settings > Keys & mouse > Custom actions*.

![The Custom actions section of Keys & mouse](images/custom-actions-list.png)

## Your actions

Each action shows its name, its keys and what it does ("While held · 2 settings and a game action").

- **New action** at the top makes one and opens it.
A row's buttons are small icons; hold the mouse over one to see its name.

- **Edit** (the pencil) opens the action under its row; **Done editing** closes it.
- **Duplicate** makes a copy with the same steps.
- **Delete** (the bin, red under the mouse) asks once more, then deletes the action and takes it off its keys.

## Editing an action

![An action open in the editor](images/custom-actions-editor.png)

| Row | What it does |
|---|---|
| **Name** | The action's name. Renaming it keeps its keys |
| **When its key is pressed** | **Each press** sets the steps every time you press the key. **Toggle** sets them, and the next press puts back the values from before. **While held** sets them while the key is down and puts the values back when you let go |
| **Only in** | Where a press of the key does anything: single player or coop, blue or orange, challenge mode, fullgame or Practice mode. The same choices as a setting's places ([Settings](Settings#a-rows-menu-values-by-place-and-its-keys)). A held action you let go of somewhere else still puts its values back |
| **Key** | The keys the action is on. **Set key** opens [Keys & mouse](Controls) at the action's row, waiting for a key |

**Steps** lists what the action does. Each step sets one setting or game option to the value you
give it, with the same control the setting has: a switch, a number with **-** and **+** (or type
it), or a choice with **-** and **+**. **Remove** takes a step away. An action has 12 steps at most.

**Add a step** opens a search over every setting, every game option on **Video**, **Audio** and
**Controls**, and the game's actions (**Duck**, **Use**, **Jump** and the others). Type to narrow
it down and click the one you want. A new step starts at the value the setting has now.

A step can also hold a game action: **Each press** and **While held** hold it while the key is
down, **Toggle** holds it until the next press. A **Toggle** with **Duck** is a crouch toggle.

## Key does...

![A Key does step, choosing what Wheel Up does](images/custom-actions-key-does.png)

**Add a step** also offers **Key does...**: while the action is on, a key you choose runs a game
action instead of its own. For example, a **While held** action with *Mouse wheel up does Jump*
jumps with the wheel while you hold the action's key, and the wheel is **Use** again (or whatever
it was) the moment you let go.

1. Pick **Key does...** in the step search.
2. Press the key, mouse button or wheel to remap. **Esc** cancels.
3. Pick the game action it should do instead.

How it behaves:

- It works in **Each press**, **Toggle** and **While held** actions, and follows **Only in**.
  In an **Each press** action it lasts as long as the action's key is down.
- It changes none of your binds and writes nothing to your settings, so a crash, an alt-tab or
  quitting the game can never leave a key stuck on something else.
- Ending the action while the remapped key is still down lets go of the game action it started.
- Each remapped press still does exactly one action, and a remap is allowed in runs.
- An action can have several **Key does** steps. They aren't the action's one game action, so
  it can still hold one. **Esc** can't be remapped, and a key can be remapped once per action.
- To change a remap, **Remove** it and add it again.

## The rules every step follows

- A step sets its setting exactly as if you set it yourself. A number stays in its range.
- A setting that only works in Practice mode does nothing in Run mode.
- A setting's own values by place still apply: the step changes its own value, and where a
  place of the setting holds, that place's value counts.
- An action holds **one game action at most**, because the rules allow one action command per key
  press. The search greys out the others once an action has one, and picking one says why.
- An action only ever runs when you press its key. Nothing runs on its own when a map loads.

## Keys

![Your keys on Controls, with custom actions' keys](images/controls-your-keys.png)

An action's key is set with **Set key** in its editor, which opens [Controls](Controls#your-keys)
at **Your keys**, waiting for the key. **Your keys** lists every key with its job, an action's
keys and its **Key does...** remaps included: a remap shows on its key's line, as what the key
does while the action is on.
Change or clear a key there; **Go to** on an action's line brings you back to its editor.
