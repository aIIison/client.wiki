![The HUD in a challenge mode chamber](images/guide-hud.png)

The HUD is the set of small panels drawn over the game while you play. The switch for all of it
is *Settings > HUD & crosshair > HUD > HUD*.

## The elements

| Element | What it shows |
|---|---|
| **Timer** | The chamber's name, the time, your gap to the comparison, the splits under a row of column names (Split, Time, Delta, and Partner in coop) with their golds, and the sum of best (challenge mode only) |
| **Status chips** | The run badge ("Run · legal" and so on, or "Demo" while a demo plays) and a "Recording demo" chip while a demo records |
| **Inputs** | The keys and buttons you hold: W, A, S, D, Space, Duck, M1 and M2 |
| **Speed** | Your speed in u/s, with a meter, and the horizontal and vertical parts |
| **Attempt** | The attempt number, session best, finished attempts, and resets by segment (challenge mode only) |
| **Fullgame timer** | In a fullgame run: the category, the time, the last split against your PB, and the sum of best |
| **Position** | Where you are: X, Y and Z in world units, at your feet or (if you pick it) at your eyes |
| **Angles** | Where you look: pitch and yaw (roll too, if you turn it on) in degrees |
| **Velocity** | Your velocity along X, Y and Z in u/s; the Speed element shows its length |
| **Performance** | Your frame rate; turn on more to see the frame time, the 1% low, the slowest and fastest frames, your input delay and render time, and graphs of the frame time, frame rate and input delay |
| **Jump stats** | Practice only. Your last jump: the speed you gained or lost in the air, your takeoff speed, and how far and how high it went. Before your first jump each shows a dash |
| **Strafe sync** | Practice only. How well your mouse turns matched your strafe keys during the jump, in percent |
| **Coop connection** | Online coop only (hidden in split screen). Your ping, packet loss and choke to your partner. It says **Good**, or **Lagging** in orange when the connection is the problem |

While a demo plays, the HUD shows the recorded run ([Demos](Demos-and-the-demo-viewer#the-hud-while-you-watch)).

A new HUD shows the timer (or the fullgame timer), the status chips and, in coop, the coop
connection. Inputs, Speed, Attempt, Position, Angles, Velocity, Performance, Jump stats and
Strafe sync are off at first. To add one, open the HUD editor, click **Add element** and turn
it on. A HUD you set up before keeps the elements it had.

### Jump stats and strafe sync

These two help you learn movement, so they only exist in the **Practice** layout: the editor's
picker lists them only while you edit that layout, and they never show in a run.

A jump starts when you leave the ground going up (walking off a ledge isn't one) and ends when
you land. **Gain** is your horizontal speed on your last tick in the air minus your **Takeoff**
speed on your first, in u/s: positive (blue) when air strafing sped you up, negative (orange)
when you lost speed. **Distance** is how far you landed from where you left the ground,
measured flat, and **Height** how far above that point you got, both in units. They show once
you land and stay until the next jump lands.

**Sync** counts every tick in the air where you held a strafe key or turned your view, and
shows the share of them where you did both the same way: turning left while holding the left
strafe key, or right with the right one. 100% means every turn had its key and every key its
turn. It updates live during a jump and keeps the last jump's number after you land.

Both read the game a tick at a time, so they need a frame rate of at least 60 to see every tick.

[Mods](Mods-and-modpacks) can add elements of their own; they show up in the editor too.

The Inputs element's **Shortest press shown** option, in the HUD editor, keeps every press lit
for at least that many milliseconds (0 to 1000, 100 by default; 0 shows the game's ticks exactly),
so a one-tick press such as a scroll-wheel jump stays visible. Like the element's other options it
is kept per layout. A value set before it moved there (Settings > HUD & crosshair > HUD) carries over.

In coop the HUD works for both players, host and guest.

## One layout per mode

There are three layouts: **Challenge mode**, **Fullgame** and **Practice**. The client uses the one
that fits what you are playing, and you can place and set up the elements differently in each.

## The HUD editor

![The HUD editor](images/guide-hud-editor.png)

Open it from the pause menu with **HUD layout**, or from *Settings > HUD & crosshair > HUD* with the **Edit
layout** button.

Every element the layout shows has a frame with its name; hidden elements aren't drawn. The coop
connection is drawn in solo too, dimmed and marked **Coop only**, so you can place it. An element with nothing to show right now, such as the
viewsnap hint on a map without one, shows an example. **Drag** an
element to move it; it snaps to the screen's
edges, the centre lines, a safe margin and to other elements, with guides showing what it lines up
with. Elements always stay on the screen: one dropped past an edge, or made bigger next to one, moves
back inside.

The selected element has a small square on its bottom-right corner. **Drag the square** to make the
element smaller or larger; its edge snaps to the same lines as a move does, and the **Size** option
follows.

The bar sits at the bottom of the screen, or at the top when elements sit in its way there. On a
narrow screen (4:3) it takes two rows. Above it, a line of keys reminds you of **Tab**, the arrow
keys, **Alt** and **Ctrl Z**; it fades while you drag. The bar has:

| Control | What it does |
|---|---|
| **Challenge mode** / **Fullgame** / **Practice** | Picks the layout to edit. A dot marks the one **In use now** |
| **Edit all layouts** | While it is on, every change lands in all three layouts at once: adding, removing, moving, resizing, restyling and resetting. The other two layouts light up to show it. A move or an option changes only that in the others, so an element hidden there stays hidden |
| **Add element** | Opens the element picker (see below) |
| **Reset layout** | Puts every element of this layout back (**Reset all layouts** with **Edit all layouts** on) |
| **Copy to all layouts** | Makes the other two layouts exactly like this one |
| **Share** | Exports this layout or imports someone else's (see below) |
| **Undo** (**Ctrl+Z**) | Takes back the last **Remove**, **Reset**, **Reset layout**, **Copy to all** or **Copy to all layouts**, one step at a time |
| **H** (**Hide**) | Hides the bar so you can see the layout. **H** again shows it |
| **Cancel** | Closes and puts every layout back as it was when you opened the editor. **Edit all layouts** is off again the next time it opens |
| **Done** | Saves and closes |

Hold **Alt** while dragging to move or resize freely without snapping. **Tab** selects the next
element, and the arrow keys (**Nudge**) move it one pixel, ten with Shift.

### Adding elements

![The element picker](images/guide-hud-picker.png)

**Add element** opens a list of every element there is: the client's own under **P2SR Client**,
then each mod's under its name, with how many of them are on. Type in the search box to find an
element by its name or its mod's; scroll the list with the mouse wheel. The switch beside an
element shows or hides it in the layout you are editing: one you turn on appears where it was
last placed (its default place the first time) and is selected, ready to drag. With **Edit all
layouts** on, each switch applies to all three layouts instead, and the picker says so.

The rest of the editor keeps working while the picker is open: click an element to select it, drag
it, resize it and change its options in its panel beside the picker, or nudge it with the arrow
keys. While you type in the search box the keys go to the search. **Close** in the picker's corner,
or **Escape**, closes the picker before anything else (a search with text in it is emptied first).

### Sharing a layout

**Share** opens a panel over the middle of the screen with two sides.

**Export** names the layout you are editing (its own name, or "Challenge mode layout" and so on
the first time) and gives it to you two ways:

- **Copy code** puts a short code on the clipboard, one line starting with `p2sr.hud.`. Paste it
  in a chat or anywhere else.
- **Save as file** writes the same code to a `.p2sr-hud.txt` file in the `shared` folder of your
  P2SR Client data folder. **Show folder** opens that folder.

The code holds every element of the layout: whether it shows, where it sits and its options.

**Import** reads a code with **Paste code** (copy it first), or a file: the newest files in the
`shared` folder are listed, so to import a file someone sent you, put it there and click it.
The layout you are editing shows the import at once. The panel says how many of its elements
show, and lets you change its name. **Import** keeps it in the layout you are editing (**Done**
saves it as usual); **Close** puts back what was there.

What an import never does:

- It changes only the layout you are editing, and only the elements the code names. Your other
  elements stay as they are, and elements from mods you don't have are left out.
- Practice-only elements (jump stats and strafe sync) stay hidden outside the **Practice**
  layout, as they always are.
- A code that is cut short, changed, made for something else (a trigger set) or made by a newer
  version of the client is refused, with a line saying why, and nothing changes.

## Element options

![The options panel for the timer](images/guide-hud-options.png)

Select an element and the **options panel** opens beside it, on the side of the screen away from
the element. Its top names the element and where it sits, with three buttons:

| Button | What it does |
|---|---|
| **Reset** | Puts the element back to its default place and options |
| **Copy to all** | Copies its place, visibility and options into the other two layouts (not shown while **Edit all layouts** is on) |
| **Remove** (**Delete**) | Hides it in this layout. Bring it back with **Add element** |

Every change shows at once and is saved with the layout you are editing, so an
element can look different in each layout. **Cancel** puts the options back too.

An element with many options, such as **Performance**, lists them under small headings
(**Look**, **Frame rate**, **Latency**, **Graphs**). When they don't all fit on the screen, the
list scrolls inside the panel with the mouse wheel; the option you click or type in always
scrolls fully into view.

Every element has these, the fullgame timer and mods' elements included:

| Option | What it does |
|---|---|
| **Size** | Makes the element smaller or larger (50% to 200%). It grows from the corner or edge it is attached to. **−** and **+** go in steps of 10%; the corner square sets any whole percent |
| **Opacity** | Makes the whole element see-through (20% to 100%) |
| **Background** | Turns the dark panel behind the element on or off. Without it the text gets a soft shadow |

These are under **Look**. An element that has **Title**, **Labels** or **Layout** lists them there too.

To make the whole HUD larger or smaller, use **HUD scale** in [Settings](Settings#hud): it comes on top of each
element's own **Size**. Elements stay where they are, so at a large scale you may want to move some apart.

And each one has its own:

| Element | Options |
|---|---|
| **Timer** | **Chamber name**, **Pace** (your gap to the comparison), **Comparison** (the "vs PB 25.45" line), **Splits shown** (0 to 16; the next split always stays in view), **Decimal places** (1 or 2), **Sum of best**, **Gold highlight** |
| **Status chips** | **Run status**, **Recording demo** |
| **Inputs** | **Movement keys** (W, A, S, D), **Jump**, **Duck**, **Mouse buttons** |
| **Speed** | **Meter**, **Horizontal speed**, **Vertical speed**, **Meter full at** (the speed that fills the meter, 500 u/s by default) |
| **Attempt** | **Attempt number**, **Session best**, **Finished**, **Resets**, **Reset segments** |
| **Fullgame timer** | **Sum of best**, **Gold highlight** |
| **Position** | **X**, **Y**, **Z**, **Decimals** (0 to 9, the game's own full precision, 2 by default; Run mode shows at most 2, as the speedrun rules allow), **Point** (**Origin (feet)**, the default, or **Eye**: your view's height above your feet added, 64 units standing and 28 crouched), **Title**, **Axis labels**, **Layout** (**Column** or **Row**, all on one line) |
| **Velocity** | **X**, **Y**, **Z**, and the same **Decimals**, **Title**, **Axis labels** and **Layout** |
| **Angles** | **Pitch**, **Yaw**, **Roll** (off by default), and the same **Decimals**, **Title**, **Axis labels** and **Layout** |
| **Performance** | **FPS** (on by default), **Frame time**, **1% low**, **Min / max**, **Input delay** (**Off**, **Average** or **With 1% high**; off by default), **Render time**, **Frame time graph**, **FPS graph**, **Input delay graph**, **Graph length** (2 to 10 s, 5 by default), **Frame time graph top** (20 ms by default), **FPS graph top** (300 by default), **Input delay graph top** (40 ms by default), **Title**, **Labels**, **Layout** |
| **Jump stats** | **Speed gain**, **Takeoff speed**, **Distance**, **Height**, **Title**, **Labels**, **Layout** |
| **Strafe sync** | **Title** |

![The Position element's options, pointed at the eye](images/guide-hud-position-options.png)

The Performance element's FPS and frame time average the last half second, and its 1% low (the
rate of your slowest 1% of frames) and min / max cover the last five seconds. The numbers change
four times a second. The frame time graph shows the slowest frame of each 1/30 s, so a stutter
stands out; anything past a graph's top is drawn at the top.

![The Performance element with its input delay and render time](images/guide-hud-latency.png)

**Input delay** is the time from the game reading your mouse and keys to that frame being on
your screen. Its label says what it is measured to: **Input to screen** where the client can see
when the driver shows the frame, **Input to present** where it can't (the moment the frame is
handed to the driver, a little earlier). It averages the last half second, like FPS; **With 1%
high** adds **Delay 1% high**, the delay that only your worst 1% of frames over the last five
seconds go past. **Render time** is the time from the start of a frame to the graphics card
finishing it, which only an NVIDIA card with **NVIDIA Reflex** on (Settings, Video) reports; it
doesn't show anywhere else. The **Input delay graph** shows the longest delay of each 1/30 s.
These are measured only while one of them is on, so they cost nothing when they're off.
