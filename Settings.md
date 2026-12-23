Open **Settings** from the main menu, or from the pause menu (F1 works on both). The **Close**
button at the top right leaves; **Esc** does the same.

![Settings, the Timer & splits page](images/settings-keyboard.png)

## How the screen works

The left side lists the pages, in this order: the game's own settings first, **Video**, **Audio**
and **Controls**, then the client's own, **HUD & crosshair**, **Timer & splits**, **Demos & boards**,
**Practice**, **Triggers**, **Viewsnaps**, **Custom actions** and **Performance**, then **Mods** and **Modpacks**,
**General** and **About**. **Page Up** and **Page Down** turn through
them in the same order, and so do the search results.
Every page with sections (the client's own pages, **Video**, **Audio**, **Controls**,
**Modpacks**, **Triggers** and **Viewsnaps**) is one list of all its
sections, with a heading over each, and its sections are listed under the open page. Click a
section to scroll the list to it. As you scroll, the section you are reading stays highlighted.

- **Nothing needs saving.** Options and keys, the game's own included, are saved when you close a menu, survive a
  crash, and stay as they are when you load a savestate. Only a key bound in the console while you play waits for the
  next pause or the end of the level.
- **Search all settings** at the top of the page finds rows on every page: the client's own
  sections, mods and their settings, **Video**, **Audio** and **Controls**. It looks at a row's name,
  its description and its section, and every word you type has to appear somewhere ("hud scale"
  and "scale hud" find the same row). Pages without rows of their own, like **Triggers**, are
  found by their name. Matches are grouped by page, then by section; "No settings match your
  search." means nothing matched.
- Click a match, or move to it with Tab or the arrow keys and press Enter, to open its page at its
  section. The row stays highlighted until you pick another section or page. Enter in the search
  box opens the first match. **Esc** clears the search; with no search, it goes back.
- **Numbers** can be typed: click anywhere on the row. Enter or clicking away keeps the number, **Esc**
  puts the old one back. **Up** and **Down** step it like **-** and **+**; hold **Shift** (or use
  **Page Up** and **Page Down**) for ten steps at once, **Alt** for a tenth of one. A step suits
  the number: most go in small steps while the value is small and larger ones as it grows (0.1s
  below 1, 1s up to 10, 10s up to 100), and a few have their own. Frame rate caps step through
  common rates (30, 60, 120, 144, 165, 240, 300, 360, 500 and the highest), fields of view go by
  1, volumes and render scale by 5%, and mouse sensitivity by 0.01 below 1 and 0.1 above. The
  HUD layout editor's numbers and custom actions' steps work the same way.
- **Ctrl+F** jumps to the search box, here and on every other screen that has one. The search box
  on **Video**, **Audio** and **Controls** is the same one.
- A switch toggles with a click. A number has **-** and **+** buttons and can also be typed:
  press Enter or leave the field to apply it. A choice opens a dropdown.
- A **colour** shows a swatch beside its hex code. Type a code (`#RRGGBB`, the short `#RGB`, or
  with two more digits for the opacity where the colour has one; the `#` and the case don't
  matter), or click the swatch, or press Enter on the row, to open the picker: drag in the square
  for how light and how strong the colour is, and along the strip under it for its hue. A colour
  with an opacity has a second strip for it. The hex code and the **R**, **G** and **B** (and
  **A**) numbers, 0 to 255, can be typed and follow every drag; **Up** and **Down** step a number.
  Text that isn't a colour turns its field's outline red and changes nothing. The small swatches
  at the bottom are ready-made colours. Every change applies at once; **Esc**, Enter or a click
  outside closes the picker.

  ![The colour picker open on the crosshair's Colour row](images/settings-colour-picker.png)
- A grey row is locked. Its note, which stays readable, says why: "Practice mode only: switch with Run / Practice in the
  pause menu", or "Unavailable: ..." with the reason the feature couldn't start in this game
  session. A row marked "Not approved for runs yet: while it's on, the run badge says so" works,
  but the run badge will say so while it is on ([What counts as a legal run](What-counts-as-a-legal-run)).
- **Reset**, the round arrow button at the end of a row, shows only on a row whose value isn't
  its default, and puts it back. Hold the mouse over a row's buttons to see their names. Each
  section heading has **Reset section** (the same round arrow), which shows when any row under it was changed and puts
  all of them back at once (locked rows stay as they are).
- Changes are saved at once.

### By keyboard

The whole list works without the mouse. The keys are listed under the list:

| Key | What it does |
|---|---|
| **Up**, **Down** (**Home**, **End**) | Move between rows. The row you are on has a blue outline and scrolls into view. The first press shows where you are |
| **Left**, **Right** | Change the value: a switch goes off or on, a number steps down or up (hold **Shift** for ten steps), a choice moves to the previous or next entry |
| **Enter** or **Space** | Switch a toggle, open a choice's list or a colour's picker, or wait for a key on a key row |
| **Delete** | Reset the row |
| **Shift+Enter** | Open the row's **Key & conditions** menu, as a right click on the row does |
| **Page Up**, **Page Down** | Scroll to the previous or next section; past the last one the next page, and before the first one the previous page at its last section |
| **Esc** | Clear the search, or leave Settings |

A click on a row moves the keyboard there too, without the outline. The Mods and Modpacks pages
work the same way ([Mods and modpacks](Mods-and-modpacks)).

### A row's menu: values by place, and its keys

Right-click a row for its **Key & conditions** menu (**Shift+Enter** on the keyboard; the hints
under the list name both). Rows have no button for it. The menu opens under the row's controls
and the row stays highlighted while it is open. Right-clicking a row that has no menu does nothing.
The menu's first line says what it is for. In the open menu, Up and Down move, Enter or
Space picks, and Esc closes it.

![A row's Key & conditions menu, opened by a right click](images/settings-row-menu.png)

**By place** gives the row another value in certain places. The row keeps its own value, and
each place you add has a value of its own. The menu lists them ("Challenge mode: 60"); pick one to
change it, or **Add a place…** for a new one (up to 8).

![A row's values by place, open under it](images/settings-by-place-editor.png)

The list opens under the row and pushes the rows below down. Its first line is the row's own
value (**Everywhere else**). Then each place has a line with its value and the row's own control
(a switch, or a number with - and +), **Move up**, **Move down** and **Remove**. **Add a place**
at the end adds a new line. Click a place's name to open it under its line:

- **Where**: three groups, and you can pick any mix. **Single player** or **Coop**; **Blue** or
  **Orange** (the coop colour you play: the host is blue and the partner is orange, and in
  splitscreen you count as both); **Challenge mode**, **Full game** or **Practice** (Practice
  mode on, whatever you play). Picks in the same group are alternatives, and every group you
  picked has to match: **Coop** plus **Orange** means "when I play orange in coop".
- **Maps**: **Choose maps** opens a search over every official map, by name or chapter; tick the
  ones you want. **Any map** clears them. With both maps and **Where**, both have to match.

![A place's maps being picked](images/settings-by-place-maps.png)

Every change is kept at once; **Done** (or Esc) closes the list. A new place counts once it
names somewhere or some maps.

The **FPS cap**, **Field of view** and the other Video options the client keeps for you change by
place too: a tag after the option's name shows its places, and clicking it opens the same list
under the option.

While you are in a place, the row has that place's value; when you leave it, the row is back at
its own value. At the menu you are in no place. If several places match, one that names maps
wins over one that doesn't, then the one higher in the list. Run mode still applies on top: a
Practice mode only setting stays off in a run whatever its place says, and settings that change
how you move only change at a load in Practice mode and challenge mode.

A row with places shows the first as a tag next to its name, and how many more ("CM: 60 · +2").
Its note says when a place sets it where you are ("Coop here: On"). **Changed by place**, next to
the search in the bar at the top, lists every setting that has places.

![Changed by place: every setting with places](images/settings-by-place-filter.png)

A setting's **Only in** from before became one of its places: the setting is off (or at its
default) on its own, and has its old value in that place.

**Bind** gives an on/off row a key:

- **Toggle** switches the row, like clicking it.
- **On while held** keeps the row on for as long as the key is down.
- **Off while held** keeps the row off for as long as the key is down.

A number row's key has the same three choices, for two values you give it:

- **Toggle** changes the row to the other value with each press, and it stays there.
- **Second value while held** sets the second value while the key is down, and the first one
  when you let go.
- **First value while held** sets the first value while the key is down, and the second one
  when you let go.

Picking one opens a bar at the top of the page: the three choices again (change your mind there),
**First value** (the row's value now) and **Second value**, then **Choose a key**. The number rows
on the game option pages, such as the field of view or the volume, open the same bar on a right
click or **Shift+Enter**. A number key you made with an earlier build keeps working as **Toggle**.

![The bar that gives Console height a key](images/settings-number-key.png)

The menu opens above the row's controls when there isn't room for it below, so a row at the
bottom of a page shows all of it.

Picking one opens [Controls](Controls#your-keys) and scrolls it down to **Your keys**, where a new
line waits for the key. Those keys
are listed there with every other key, so you can change or clear them later. A bound row's menu
shows its keys too, with a **Remove** entry for each one and **Remove all binds** when there are
several. A held key wins over
the row's limit. It never wins over Run mode: a practice-only row stays off in Run mode whatever
you hold, and a run's demo records what was really on.

Some rows have a smaller menu or none. **Newer DXVK** has none, because it applies at the next
start. **Demos to keep** and **Demo cache size (MB)** have none, because a limit could delete
demos. Choice and text rows have none either. **All performance fixes** offers only **Toggle**.

## Keys, Reset and undo on Video, Audio and Controls

These pages use the keys of [By keyboard](#by-keyboard), the hints under the list name them: **Up**
and **Down** go through the whole page, and **Page Up** and **Page Down** scroll from section to
section. Two differ: **Delete** on a key row of [Controls](Controls) clears the action's keys, and a right click or **Shift+Enter** on a
number opens its **Key & conditions** bar. **Ctrl+Z** undoes the last Clear, Reset of an action's keys or
Restore defaults.

- **Reset** on a row puts it back to the game's default (the client's for **Portal visibility
  optimization** and **Screenshots with saves**: off), and shows only while the value differs.
  **Resolution**, **Display mode**, **Vertical sync**, the detail rows, **Anti-aliasing**,
  **Anisotropic filtering** and **Motion blur** have none: the game picks those for your computer.
- **Restore defaults** at the top resets every row of the page that has a default. A bar then says
  what changed, with **Undo**, for a few seconds.
- A number row shows its range under its description ("0% to 100%").
- A new **Resolution** or **Display mode** asks "Keep this display mode? It goes back in 10 s."
  **Keep** (or Enter) keeps it. **Revert** (or Esc), leaving the page, or letting the time run out
  goes back to the mode you had, so a mode your screen can't show puts itself right.

## Video
Sections **Display** and **Quality**, which hold the game's own options, then **Portal gun**:
the game's **Portal gun field of view** first, then the client's own rows. **NVIDIA Reflex** or
**AMD Anti-Lag 2** is at the end of **Display** on a graphics card that has it, and **Fullbright**
is at the end of **Quality**. A client row on Video, Audio or Controls works as it does on the
client's own pages: the same controls, Reset, its menu (right click or **Shift+Enter**) with
**By place** and **Bind**, the search and the keys.

![Video, with the Portal gun section: its field of view and the client's rows](images/settings-video-portal-gun.png)

| Row | What it does |
|---|---|
| **Resolution** | The game's size in pixels |
| **Display mode** | **Exclusive fullscreen** (switches the display to the game's resolution), **Borderless fullscreen** (keeps the desktop's and alt-tabs at once; both run equally fast) or **Windowed** |
| **Render scale** | Draws the 3D view at 25% to 100% of the resolution and stretches it to fill the screen: lower is faster and blurrier. Allowed in runs at any value. The client keeps it across restarts |
| **Brightness** | The display gamma, 1.6 to 2.6: lower is brighter. Works in every display mode |
| **Intensity** | Multiplies every colour on the screen, 0.2 to 2.0: 1.0 leaves the picture as it is. Allowed in runs at any value. The client keeps it across restarts |
| **FPS cap** | The highest frame rate the game draws at, 30 to 999. The client keeps it across restarts |
| **Vertical sync** | Waits for the display before each frame: no tearing, more input delay. It works the same in every display mode: a borderless or normal window follows it too, not only fullscreen |
| **Field of view** | How wide the view is, 45 to 140 degrees. The client keeps it through every load |
| **Anti-aliasing** | **Off**, **2x MSAA**, **4x MSAA** or **8x MSAA** |
| **Anisotropic filtering** | **Off**, **2x**, **4x**, **8x** or **16x** |
| **Shader detail** | **Low**, **Medium**, **High** or **Very high** |
| **Effect detail** | **Low**, **Medium** or **High** |
| **Model and texture detail** | **Low**, **Medium** or **High** |
| **Motion blur** | Blurs the view while it turns fast |
| **Portal visibility optimization** | Draws through portals only what their visibility sets say can be seen. Off by default. The client keeps it through every load |
| **Screenshots with saves** | Takes a screenshot with every save. Off by default, which makes saving faster. The client keeps it through every load |

### NVIDIA Reflex and AMD Anti-Lag 2
The graphics card makers' own ways to start each frame just in time, so what you do shows on screen
sooner. The row shows only on a graphics card that has it: **NVIDIA Reflex** on an NVIDIA card,
**AMD Anti-Lag 2** on an AMD card, and neither on other cards. Both are allowed in runs and leave
the run badge as it is.

![Video's Display section on an NVIDIA card, with NVIDIA Reflex at the end](images/settings-video-display.png)

| Row | What it does |
|---|---|
| **NVIDIA Reflex** | **Off** (the default), **On**, or **On + Boost**, which also keeps the graphics card's clocks up. A change applies at once, with no restart |
| **AMD Anti-Lag 2** | **Off** (the default) or **On**. A change applies at once, with no restart |

Either one takes the place of **Low latency**'s own pacing (*Performance > Frame rate & latency*)
while it is on: the two would only add delay together, so **Low latency** steps aside. Both are off
by default: in the client's measurements Reflex showed frames later than **Low latency** with no
frame cap and with vertical sync, and Anti-Lag 2 hasn't been measured yet.

### Portal gun
**No weapon sway** and **No shadows on the portal gun** are off by default and only change how
the gun looks to you. Both are allowed in runs: **No weapon sway** as SourceAutoRecord's is, and **No shadows on the portal gun**
because it only changes how the gun is lit.

| Row | What it does |
|---|---|
| **Portal gun field of view** | How wide the portal gun is drawn, 40 to 90 degrees. The client keeps it through every load |
| **No weapon sway** | The portal gun stays fixed in view instead of trailing behind as you turn |
| **No shadows on the portal gun** | Projected lights and the shadows of things in front of you no longer fall on the gun |

A missing portal gun needs no row: when a single player level starts (a map or a save loads) and
your gun has gone missing, the client brings it back as the game itself would, every time.

### Fullbright
The end of Video's **Quality** section has two rows, **Fullbright** and **Fullbright brightness**.

![Video, with Fullbright at the end of Quality](images/settings-video-fullbright.png)

| Row | What it does |
|---|---|
| **Fullbright** | Lights every surface a little, so dark rooms are easier to see. Off by default. Allowed in runs |
| **Fullbright brightness** | How much light it adds, 0 to 1, 0.05 by default. It acts only while **Fullbright** is on |

Both rows are also in the pause menu's [Session settings](Settings#session-settings-panel), in the Run section: the same settings, saved the same way. The brightness shows there only while **Fullbright** is on.

The row changes the game's lighting only while it is on. Switching it off, or quitting the game,
puts your own lighting back, so the game's own config never keeps it. Like any switch it can be
limited to where it acts and bound to a key (toggle, or on while held) from its menu.

## Audio
Sections **Volume**, **Voice** and **Menus**.

| Row | What it does |
|---|---|
| **Master volume** | Every sound the game makes |
| **Music volume** | The soundtrack, on top of the master volume |
| **Mute in the background** | No sound while the game window isn't focused |
| **Mute dialogue** | Silences GLaDOS, Wheatley, the announcer, Cave Johnson, the cores and the potato, and other sounds no longer duck under them. Off by default |
| **Voice volume** | Your coop partner's voice chat |
| **Menu sounds** | The client's menus play the game's own UI sounds. On by default |
| **Menu sound volume** | How loud the menu sounds are, on top of the master volume (80% by default) |

The menu sounds are Portal 2's own, played by the game's sound system, so the master volume and
**Mute in the background** apply to them and they never end up in a demo. Every screen uses the
same ones:

| When | Sound |
|---|---|
| The pointer reaches something you can click (at most one every 0.08 s) | `ui/menu_focus.wav` |
| A click that picks, confirms or opens | `ui/menu_accept.wav` |
| Back, Close, Cancel or Leave | `ui/menu_back.wav` |
| A switch turned on, or off | `ui/ui_menu_flip_single_01.wav`, `ui/ui_menu_flip_single_02.wav` |
| A number's **-** or **+**, a step through values | `ui/move.wav` |
| A screen opened or closed with a key (F1, Esc) | `ui/ui_coop_hud_activate_01.wav`, `ui/ui_coop_hud_deactivate_01.wav` |
| A message that something worked, or failed | `ui/beepclear.wav`, `ui/menu_invalid.wav` |

**Mute dialogue** only changes what you hear. The lines still play, in silence, so scenes,
captions and everything that waits for a line happen at the same moment as with it off. Switching
it off in the middle of a line plays the rest of the line. It lasts through map loads and configs.
Music and the tractor beam, gel and other sound layers behave as they do with it off. It is
allowed in runs.

## Controls
The mouse (**Mouse sensitivity**, **Invert mouse**, **Raw input**), then every gameplay key, then
**Your keys**, every bound key in one list. Described on its own page: [Controls](Controls).

## Custom actions
Your own actions, made of settings, game options and one game action, each with its own key.
Described on its own page: [Custom actions](Custom-actions).

## HUD & crosshair

### HUD
| Row | What it does |
|---|---|
| **HUD** | Draws the in-run HUD: timer, splits, speed, inputs and status |
| **Edit layout** (button) | Opens the [HUD editor](The-HUD-and-the-HUD-editor) |

### Crosshair
Your own crosshair and portal indicator in place of the game's. Both are off by default and
allowed in runs. Like the game's, they show only where the game would show its crosshair: not while
you hold an object, while the game hides its HUD (waking up, cutscenes, camera views), while dead,
while loading or in the pause menu. The portal indicator also stays off while the game's own
portal brackets are turned off (`hud_quickinfo` 0); the client never changes that setting. The section's heading shows a preview of both, twice their size, which follows
every change, and an **Open folder** button that opens the `crosshairs` folder in your user data
folder, where your own pictures go.

Every row in this section is locked while a map is loaded, in Practice and in Run mode: the rows
fade, the section's heading says *Locked while a map is loaded: change it from the main menu*, and a
key bound to one of them does nothing there. Set your crosshair from the main menu; what is set
when a map loads stays until you leave it. A picture you add to the folder shows in the lists at
the main menu.

In a Run mode attempt the lock lasts for the whole attempt, through every map change and on the
main menu in between: the heading says *Locked for the Run mode attempt: change it once the
attempt ends*, and a By place value for another map doesn't come in, nor does one from the
first map go away, until the attempt is over. Once the run is reset or finished you can change
the rows from the main menu again.

The rows come in four groups: **Shape**, **Size**, **Colour** and **Portal indicator**. Sizes are
in pixels and take fractions, such as an arm length of 2.5. Settings from before this layout
(Opacity, Centre dot, Crosshair picture, Hide the portal indicator, Portal indicator pictures,
Size mode, Window height) are moved into the rows below the first time the client starts, places
included, so your setup looks the same: a Window height becomes the **Crosshair size** that looks
the same with **Scale with resolution** on, and a thickness between the half-pixel steps moves to
the nearest one.

![The Crosshair section: Shape, Size with Scale with resolution and Crosshair size, Colour, Portal indicator](images/settings-crosshair.png)

| Row | What it does |
|---|---|
| **Custom crosshair** | Draws your crosshair in place of the game's four dots. In Solo Co-op, with both views on the screen, each robot's view draws its own crosshair and portal indicator, shapes or pictures, centred in that view and from that robot's own gun; both use the same settings |
| **Crosshair style** | Classic (four arms round a gap), Classic with a centre dot, T (no top arm), T with a centre dot, or Dot; or a PNG file from the `crosshairs` folder (up to 256 pixels a side), listed by name, drawn in place of the shapes, centred, **Crosshair size** pixels across. A picture takes the **Colour** and **Outline**: a white or grey picture comes out in the colour, and with the colour left white a coloured picture keeps its own colours. A file you add shows in the list within a second while Settings is open from the main menu. A file that isn't a usable PNG gives a message, and the shapes are drawn instead |
| **Scale with resolution** | Off (the default): every size in this section is exact screen pixels, the same on any window. On: every size is in 1080p pixels and grows and shrinks with your window's height, so the crosshair looks the same at any resolution (on a 1440p screen, 3 pixels become 4). It applies to the game's crosshair, a picture, your shapes and the portal indicator alike |
| **Crosshair size** | How many pixels across the game's crosshair, and a crosshair picture, are drawn (0 to 256, steps of 1). 21 by default, the game's own size: its four dots sit 10 pixels each way of the centre. The game's dots move apart with it but stay one pixel each, and its portal brackets grow with it. A picture is drawn this wide, its height in proportion. 0 leaves the game's crosshair as the game draws it and a picture at its own size. Your own shapes keep their **Arm length**, **Gap** and **Thickness** |
| **Arm length**, **Gap** | In pixels: 6 and 3 by default, in steps of 0.5 |
| **Thickness** | In pixels: 2 by default, 0.5 to 16 in steps of 0.5 |
| **Outline** | A black border this many pixels wide (0 to 4, 1 by default, in steps of 0.25), so the crosshair shows on any wall. A picture gets it too; set 0 for a picture that has its own |
| **Scaling** | **Smooth** (the default): a fraction of a pixel is drawn soft, the part of the pixel it covers, and pictures scale smoothly. **Point**: every edge on a whole pixel, crisp, and pictures and picture sets scale pixel by pixel |
| **Colour** | Picked from the swatch, or typed as `#RRGGBB`, white by default; `#00FF00` is green. Add two digits for the opacity, `#RRGGBBAA`: `#00FF0080` is half-seen green, `00` unseen, `FF` solid. Anything else keeps the default. It tints a crosshair picture too; white keeps the picture's own colours |
| **Custom portal indicator** | Draws your portal indicator in place of the game's brackets: blue on the left, orange on the right, a side only for a portal your gun can fire. A side is solid while its portal is placed |
| **Portal indicator style** | Brackets like the game's (dim while the portal isn't placed), bars or squares (an outline while it isn't); a picture set, a folder in `crosshairs` holding four PNG files, `blue_placed`, `blue_empty`, `orange_placed` and `orange_empty`, drawn in place of the shapes, each side as far from the centre as the shapes' sides (a set missing a file isn't listed); or **Hidden**: no portal indicator at all, neither the game's brackets nor your own. It works only while **Custom portal indicator** is on; with it off the game's own brackets show whatever the style says |
| **Blue portal colour**, **Orange portal colour** | Each side's colour, picked from the swatch or typed as `#RRGGBB`, or `#RRGGBBAA` with its opacity |

## Timer & splits

### Timer
| Row | What it does |
|---|---|
| **Challenge mode timer** | Times challenge mode runs from the game's ticks, with splits and comparisons |
| **Game's challenge mode timer** | Shows the game's own Portals and Time panel in challenge mode chambers, next to the client's timer. Off by default |
| **Compare against** | What the splits and final time are measured against: **Personal best**, **Best segments**, **World record** or **Board run** ([details](Timer,-splits,-comparisons-and-the-ghost#comparisons)) |

### Custom splits
Split triggers split chambers at custom points, from the trigger sets on the
[Triggers page](Settings#triggers-page).

| Row | What it does |
|---|---|
| **Split triggers** | Splits chambers with the community's custom split triggers |
| **Update the community trigger sets** | Once a day, downloads newer split triggers from p2sr/portal2-mtriggers. Your own sets are never changed |

## Viewsnaps page
The viewsnap rows, then every map's routes, laid out like the [Triggers page](#triggers-page) (see
[Viewsnaps](Viewsnaps)). The rows are the same as in the Run section of
[Session settings](Settings#session-settings-panel), plus **Update the community viewsnap routes**,
which is only here.

| Row | What it does |
|---|---|
| **Viewsnaps** | Arms a map's viewsnaps with the **Arm next snap** key. On by default |
| **Auto count divider** | Each snap picks its own count divider from your sensitivity. On by default |
| **Count divider** | How far the mouse moves before the game sees one count, 1 to 10000, 500 by default. Right under Auto count divider, shown only while that is off |
| **Arm at a challenge mode load** | Arms the map's first snap as a challenge mode map loads. On by default |
| **Show the snap hint** | Shows the armed snap and which way to move on the HUD. On by default |
| **Update the community viewsnap routes** | Once a day, downloads newer viewsnap routes from p2sr/srconfigs. Your own routes are never changed. On by default |

Under the rows, **Your routes** and **Base routes** list every route with its map. **Use** picks the
route a map arms, **Edit** opens the route editor on the map you are playing, and **Revert to base**
deletes your file for the map (a second press confirms).

### Challenge mode
| Row | What it does |
|---|---|
| **Restart behind PB pace** | Restarts the chamber once you fall behind PB pace. Off by default |
| **Auto-restart margin** | How many seconds behind your PB you must be for that restart (0 to 60, 0.5 by default) |
| **Ghost** | Races the run your splits compare against. Off by default |
| **Coop link** | Shares the timer and splits with a coop partner who also uses the client |

### Fullgame
| Row | What it does |
|---|---|
| **Fullgame autosplitter** | Splits fullgame runs automatically on map changes |
| **Load removal** | Pauses the fullgame timer while the game loads |
| **Solo Co-op: only your robot's view** | In split screen, the robot you control fills the screen instead of half of it; the Switch robot key switches the view with the controls. While it shows, the game's picture-in-picture option (`ss_pipsplit`) is set to 2 and put back afterwards. On by default |
| **Category** | The category runs are timed and kept under ([Fullgame](Fullgame)) |
| **Split per chapter** | Splits once per chapter instead of on every map change |
| **Experimental categories** | Adds Single Player SLA and its chapters to the categories. Menuing is timed there, and the client's own menu makes those times differ from the stock game's |
| **Single player start** | How Single Player and chapter 1 runs start: **New game**, **Container Ride save** or **Vault save** |
| **Chapter runs start with betsrighter** | Chapters 2 to 9 start as they would in the middle of a full game run: the player takes no damage. A board variable on speedrun.com. On by default |
| **Chapter 9 starts with crouch fly** | Chapter 9 starts with the funnel crouch fly a full game run carries over from Repulsion Polarity. A board variable on speedrun.com. On by default |

### Coop
| Row | What it does |
|---|---|
| **Always show partner's view** | Keeps your coop partner's view open the whole time, as if you held the Remote view key, through level changes, restarts and respawns. Your own Remote view key still works, and turning the row off while you hold it leaves the view open until you let go. Allowed in runs: it is the game's own view. Off by default |

## Demos & boards

### Demos
| Row | What it does |
|---|---|
| **Auto demos** | Records every attempt to a demo and keeps PB demos forever |
| **Demos to keep** | How many demos that aren't personal bests are kept (100 by default). A full game or chapter run's demos count as one. 0 keeps them all |

### Leaderboards
| Row | What it does |
|---|---|
| **Leaderboards** | Shows the challenge mode boards and downloads runs to watch |
| **Leaderboard starting position** | Opens the [finish screen](Challenge-mode#when-you-finish) at **Around my PB** (default), **World record** or **Friends only**. Without a PB, the list starts at the top. |
| **Use the old boards when offline** | When the boards can't be reached, reads single player times and demos from board.portal2.sr instead |
| **Demo cache size (MB)** | How much disk downloaded board demos may use (32 to 65536, 1024 by default). The least recently watched go first |
| **Import my times** (button) | Reads your PBs, PB history and golds from the boards again, as the first start does (see [Challenge mode](Challenge-mode#your-times-from-the-boards)). While an import runs, it says how far it got |

## Practice

### Practice tools
Preferences for practice. The in-play tools and everything you change while playing (noclip,
timescale, segment loops and their splits, the recorded partner and its options, savestate and
bookmark slots, guest bookmarks, EHM, the trigger view) are on the
[Session settings panel](Settings#session-settings-panel), where each tool has a row or button that
does what its key does. See [Practice mode](Practice-mode).

### Session settings panel
What you change while playing is not in Settings. Open **Session settings** in the pause menu (Esc
in a level). The rows work as they do everywhere else: Enter switches a row, the arrows change a
number, **Del** resets it, **Shift+Enter** opens its key and conditions, and **Esc** or **Back**
closes the panel. A click anywhere beside the panel closes it too, and a click on a pause menu
entry (**Resume**, **Restart chamber**, **Settings**...) does what the entry does at the same time.
A bound key still works.

The panel only shows what applies where you are. **Run** is always there; the practice sections show
in Practice mode, **Recorded partner** in a coop chamber, **Coop** in coop, and **Guest bookmarks**
while you host online coop. **In Run mode the practice sections are hidden**, and one line at the top
says the practice tools are in Practice mode, with a **Switch to Practice** button. That button
switches at once, never asks, and keeps the panel open: **Run** stays where it is and the practice
sections fade in under it. Sections fade in and out as you switch.

**Most rows here last until the game restarts.** A section whose tools start at their default every
time you start the game says so under its heading. The rows that are also in Settings (Compare
against, Ghost, Restart behind PB pace, Auto-restart margin, Auto demos, Fullbright, Fullbright brightness, Always show partner's view)
and the preferences that belong to a tool (Practice timescale, the loop splits, the recorded
partner's options, Guest bookmarks) are saved and keep their value.

The tools that act when you use them have rows too, so you can use them with no key bound. A tool's
row shows what the tool is doing now and does exactly what its key does: press the key and the row
follows.

The Run section also has the viewsnap rows, saved like the others and also on the **Timer & splits**
page **Viewsnaps**: the same settings in both places (see [Viewsnaps](Viewsnaps)):
**Viewsnaps** (arms a map's viewsnaps with the **Arm next snap** key, on by default), **Auto count
divider** (on by default), **Count divider** (1 to 10000, 500 by default, shown while Auto count
divider is off), **Arm at a challenge mode load** (on by default) and **Show the snap hint** (on by
default), then one row for each map with more
than one route (Crazy Box, Secret Panel, any map where you made your own route) to choose the route
it arms: Session settings shows only the row of the map you're on. The keys are on
[Controls](Controls), and the route editor opens from **Edit viewsnaps** on the Practice tools heading.

![Session settings in Practice mode: the Run and Practice tools sections, and Save and Load beside the slots](images/session-settings-tools.png)

#### Run
The run options of a chamber's panel (the CM browser's and the pause menu's *Select chamber*), so
you can change them mid-session. Apart from **Funnel into portals** they are the same settings as
there and in Settings (Timer, Challenge mode, Demos): a change in one place shows in the others.

| Row | What it does |
|---|---|
| **Compare against** | What the timer's splits and final time are measured against: your PB, your best segments, the world record or a run you chose |
| **Ghost** | Races the run your splits compare against |
| **Restart behind PB pace** | Restarts the chamber once you fall behind PB pace |
| **Auto-restart margin** | How far behind PB pace **Restart behind PB pace** waits before it restarts. Shows only while that is on |
| **Auto demos** | Records every attempt to a demo (the chamber panel's **Record demo**) |
| **Funnel into portals** | The game's help that eases you into a portal you walk toward (on by default). A challenge mode run and Practice mode can switch it off; a fullgame run keeps it on (see [What counts as a legal run](What-counts-as-a-legal-run)) |

#### Practice tools
| Row | What it does |
|---|---|
| **Noclip** | Flies through walls while on, the same as the **Noclip** key |
| **Timescale** | Plays at the practice timescale while on, the same as the **Timescale** key |
| **Practice timescale** | The game's speed while **Timescale** is on (0.1 to 10, 0.5 by default). Saved |
| **Route line** | A soft line shows where the run you compare against goes next, from where you are. It works in challenge mode with the ghost on or off, and is off in Run mode |

#### Savestates & bookmarks
In Practice mode the heading has a restart button: **Restart with instant savestates** in a game
started without them, **Restart for runs** in one started with them (see
[Practice mode](Practice-mode#instant-savestates)). Instant savestates are not a setting.

| Row | What it does |
|---|---|
| **Savestate slot** | The savestate, 1 to 9, that **Save savestate** and **Load savestate** use. The two buttons beside it save and load that savestate |
| **Bookmark slot** | The bookmark, 1 to 9, that **Save bookmark** and **Load bookmark** use. The two buttons beside it save and load that bookmark |
| **Guest bookmarks** | Only while you host online coop: lets your guest load its bookmarks, which moves its player in your game; off refuses them (on by default). See [Coop](Coop#run-or-practice-mode) |

#### Segment loops
The **Restart segment** button on this section starts the segment you are looping again.

| Row | What it does |
|---|---|
| **Loop between splits** | Loops the segment between the **Loop start split** and **Loop end split** while on, the same as its key |
| **Loop start split** | The split zone **Loop between splits** starts in |
| **Loop end split** | The split zone that ends a pass of **Loop between splits** |
| **Loop between bookmarks** | Loops between two bookmarks while on, the same as its key |

#### Recorded partner
In a coop chamber. Outside challenge mode the **Recorded partner** switch is locked, since a recorded
partner needs challenge mode. See [Practice mode](Practice-mode#a-recorded-partner).

| Row | What it does |
|---|---|
| **Recorded partner** | Starts the chamber again with a board run's partner as the other robot; off stops the partner |
| **You play** | Your robot with a recorded partner: Blue (Atlas, the default) or Orange (P-body); the partner plays the other one. Changing it while a partner is on starts the chamber again with you as the other robot |
| **Partner timing** | How the recorded partner plays. **Adaptive** (the default): it has a body. It waits for what it needs from you and keeps what you still need, and you can block it. **Exact**: its recording, tick for tick, for timing drills. A change takes effect at the next level start. Also on the Practice screen |

#### Coop
In coop: online coop and Solo Co-op. Load delay goes back to 0 when the coop session ends (leaving
for the menu, or the partner going back to the lobby); a level change or restart keeps it.

| Row | What it does |
|---|---|
| **Always show partner's view** | The same setting as in Settings: keeps your partner's view on screen in coop |
| **Load delay** | Waits this many milliseconds (0 to 5000) at the end of every coop load, as SourceAutoRecord's `sar_load_delay` does. Coop runners use it to choose where Bridge Testing's ball cycle is when they start. 0, the default, adds no wait; single player never waits. It is this session's only: the client never saves it, so it has no values by place or keys. It is allowed in runs |

#### Trigger tools
Drawing and editing split triggers in the world, in Practice mode. The trigger sets themselves are
on the [Triggers page](Settings#triggers-page). The **Edit triggers** button on this section opens the
trigger editor for the map you are playing.

| Row | What it does |
|---|---|
| **Show triggers** | Draws triggers and split zones in the world. Off at first |
| **Show every map trigger** | **Show triggers** also draws the map's other triggers, in grey |

#### EHM
**Prevent EHM** is a fix for the game's server, from SourceAutoRecord, which the rules recommend
and allow in runs; setting up EHM on purpose is still practice only.

| Row | What it does |
|---|---|
| **Prevent EHM** | Keeps every entity slot's serial off 16384, so entity handle misinterpretation (EHM) can't happen |
| **EHM entity slot** | The entity slot, 0 to 8191, that **Set slot serial** changes (0 by default) |
| **EHM serial** | The serial, 0 to 32767, that **Set slot serial** gives the slot (16384 by default, the one that causes EHM). The check button beside it is **Set slot serial** |

A fullgame run's **Category** and **Split per chapter** stay in Settings (the Fullgame section),
with slow walk, fullbright and the other preferences.

## Triggers page
The **Triggers** page is the list of split trigger sets, not rows. It is one list in two
sections, **Your sets** first, then **Base sets**, each listing maps with their state. Click a
section on the left, or press **Page Up** and **Page Down**, to scroll to it.

- **Your sets** are the sets you made or changed in the trigger editor. Each one replaces its
  map's base set, and always wins over it.
- **Base sets** are the community's sets from portal2-mtriggers, for every map you haven't made
  your own set for.
- The set in use now is tagged **Loaded now**.
- **Edit** (the pencil) opens the [trigger editor](Practice-mode#trigger-view-and-trigger-editor) on that set
  when its map is the one you are playing (Practice mode); for another map it says to load it
  first. While you play a map that has no set yet, **Make a set for this map** at the top does the
  same.
- **Export for SAR** (the tray with an arrow) writes your set in SourceAutoRecord's command syntax. **Revert to base**
  (the back arrow) deletes only your own file for that map. It asks first: press **Revert to base**
  again to do it, or **Cancel**. For a map with no base set it is **Delete** (the bin).

![The Triggers page asking before a revert](images/guide-triggers-page.png)

## Performance
Rows that make the game run faster or show what you do sooner, in five sections: **Frame rate &
latency**, **Rendering**, **Input**, **Loading** and **Fixes**. Every row on the page is allowed in
runs and leaves the run badge as it is ([What counts as a legal run](What-counts-as-a-legal-run#allowed-in-a-run)).
Every switch is on by default except **Don't sleep when unfocused**.

![Settings, the Performance page](images/settings-performance.png)

The top row, **All performance fixes**, switches every row of the first four sections off or back on
at once, for comparing the game with and without them. **Newer DXVK** and the rows under **Fixes**
keep their own switches.

A row whose place in the game the client couldn't find stays off, and its row says "Unavailable:"
and why. Each row's description in the game says what it does in plain words.

### Frame rate & latency
| Row | What it does |
|---|---|
| **All performance fixes** | Switches every row of Frame rate & latency, Rendering, Input and Loading off, or back on |
| **Steadier frame limiter** | Runs the game at your **FPS cap** (Video) instead of about 2% below it, timing each frame from when the last one was due, and waits on a precise timer instead of keeping a processor core busy. A late frame starts the timing over: no extra frames are run to catch up, and game time stays real time |
| **Low latency** | When frames would wait for the graphics card or the display (no frame cap, or **Vertical sync** on), starts each frame just in time, so what you do shows on screen sooner: about 2 ms sooner with no cap and about 4 ms with vertical sync in the client's measurements. Below a cap your graphics card keeps up with, it changes little. Game time is unchanged. It steps aside while **NVIDIA Reflex** or **AMD Anti-Lag 2** (Video) is on. Windows only for now |
| **Render queue depth** | How many frames the renderer may work behind the game: 1, the default, is the game's own; 2 can be smoother |

### Rendering
| Row | What it does |
|---|---|
| **Faster rendering** | One switch for six fixes that skip shadow and lighting work that wouldn't change the picture, and keep the game's multicore rendering on: unchanged shadows aren't drawn again, rooms with many lights draw faster, the hidden-object pass is skipped on maps with nothing to hide behind, in-world screens stay out of shadows in the coop hub, and shadow work another view already did this frame is reused. A higher frame rate in lit rooms, with the same picture |
| **Shadow depth refresh rate** | Also reuses shadows across frames, drawn again this many times a second (0 to 1000, 120 by default; 0 turns it off). Lower is faster. Runs allow 0 or 30 and up: in Run mode 1 to 29 count as off |
| **Partner view rate** | How many times a second your coop partner's view (the picture-in-picture, or the other half in split screen) is drawn (0 to 1000, 120 by default; 0 draws it every frame). Lower is faster. Runs allow 0 or 30 and up: in Run mode 1 to 29 count as 0 |
| **Newer DXVK** | Renders through DXVK 3.0.2, the tested build that comes with the client, instead of the game's older one. Takes effect at the next start. The game's own file stays as it is. Windows only for now |

### Input
| Row | What it does |
|---|---|
| **Mouse on its own thread** | Reads the mouse on a thread of its own, so a 4000 or 8000 Hz mouse no longer lowers the frame rate. Aiming, clicks and the wheel stay the same, on the same frames. It acts while **Raw input** (Controls) is on. Windows only for now |
| **Fewer controller probes** | Looks for newly plugged-in controllers once a second instead of on every frame |

### Loading
| Row | What it does |
|---|---|
| **Faster loads** | Skips the loading screen's fade-in and minimum time, and lifts the frame cap while a level loads, so map changes and restarts are quicker. Your cap comes back after |

![The Input, Loading and Fixes sections](images/settings-performance-fixes.png)

### Fixes
Every row here is allowed in runs, the angle decay rows too, as SourceAutoRecord's patches are.
**Don't sleep when unfocused** is off by default, the other rows on.

| Row | What it does |
|---|---|
| **Don't sleep when unfocused** | When the game window isn't the one you're using, the game normally pauses a little every frame to save power, which slows it down. With this on it keeps running at full speed in the background, which costs power. Windows only for now |
| **Keep partners when Steam logon fails** | A coop partner stays connected when the host's connection to Steam fails or Steam answers too late, instead of being dropped with "No Steam logon". A partner Steam says isn't logged on is still dropped, as in the game |
| **Real frame time above 1000 fps** | Above 1000 fps the stock game counts every frame as at least a millisecond, so game time and physics run ahead of real time. With this on each frame counts as the time that really passed; below 1000 fps nothing changes |
| **No minor angle decay** | The game rebuilds your view every frame, and the rebuild loses a tiny bit each time, so a view you hold still slowly drifts. This computes the pitch part of the rebuild more precisely, as SourceAutoRecord's minor angle decay patch does. Windows only for now |
| **No small angle decay** | While the mouse doesn't move on an axis, that axis keeps its angle exactly, as SourceAutoRecord's small angle decay patch does: the yaw always, the pitch when you're upright or looking less than 45 degrees up or down (on Windows only past 15 degrees). Windows only for now |

One more server fix from SourceAutoRecord is always on, allowed in runs, and has no row: when you
host coop (you play blue, Atlas), dynamic props, their bone followers and portal bumpers are sent
to your partner all the time, not only while they can see them, so they don't all arrive at once
and stall the game. Single player and playing as orange are left as they are.

## Mods
The mods page: [Mods and modpacks](Mods-and-modpacks).

## Modpacks
The modpacks page: [Mods and modpacks](Mods-and-modpacks#modpacks).

A mod can add its own settings. They are on the **Mods** page: click the mod's name in the
navigation, or its **Settings** button, to open them
([A mod's settings](Mods-and-modpacks#a-mods-settings)).

## General

### Interface
| Row | What it does |
|---|---|
| **Interface scale** | How big the menus and screens are. **Auto** sizes them to your screen: normal size at 1080p, a little bigger on larger screens, a little smaller below 1080p. Pick 80% to 150% to set the size yourself. Your HUD keeps its own sizes (HUD layout) |
| **Confirm mode switches** | While a run is going, the pause menu's switch to Practice asks first (on by default). Off switches at once. Restart, Exit to menu and Quit to desktop always ask during a run, since they end it |

### Menu
| Row | What it does |
|---|---|
| **Cycle chamber pictures** | The main menu's background drifts through the chamber pictures. Off keeps one still picture |

### Console
| Row | What it does |
|---|---|
| **Show client details** | Also shows the client's own status lines and traces in the console: what a feature did, loads, the recorded partner's waits and the like. Off by default, so the console holds only what you need: errors, a feature that turned off and why, and the answers to the commands you run |
| **Console height** | How far down the screen the client's console reaches, in percent (5 to 100, 40 by default). It always keeps room for its input line and a few lines of output, and a strip of the game below it. Dragging the console's bottom edge sets it too, and a double click there puts it back |
| **Lines at the top left** | How many recent console lines show at the top left of the screen (0 to 32, 0 by default, which shows none) |
| **Seconds at the top left** | How long a console line stays at the top left of the screen (1 to 60 seconds, 8 by default) |
| **Filter** | The console shows only the lines that contain this text, ignoring case; empty (the default) shows every line. It is the same text as the console's **Filter** box: typing in the box changes it, and it is still there the next time you start the game |

The client keeps the game's developer messages on (they show dimmed in the console) and turns the
game's physics penetration error boxes off. Neither is a setting, and neither changes gameplay.

![The Console rows under General, Show client details off](images/settings-console.png)

### Chat
| Row | What it does |
|---|---|
| **Seconds a chat line stays** | How long a chat line stays in the feed before it fades (1 to 60 seconds, 12 by default) |

### Import
Both imports, coming from SAR and LiveSplit, in one place. [Moving from SAR](Moving-from-SAR) says
what each brings over, what it skips and why, and how to undo it.

| Row | What it does |
|---|---|
| **Import SAR setup** | **Import…** opens a review of your SourceAutoRecord setup: your binds, settings and split triggers from SAR or srconfigs. Nothing changes until you press **Apply**. **Undo** puts your binds, settings, values by place, custom actions and trigger sets back as they were before the import |
| **Import LiveSplit splits** | **Import…** picks a LiveSplit `.lss` file and shows how it matches before importing its PB, best segments, finished runs and attempts; **Undo** takes every LiveSplit import out again ([Fullgame](Fullgame#importing-your-livesplit-splits)) |

**Undo** shows only while there is an import to undo, and the note under the row says when it was
imported, in your local time.

The review reads Portal 2's `cfg` folder: `autoexec.cfg` with the files it runs listed under it,
other files that use SAR, and srconfigs if you use it. Each file has a switch; **Add file…** takes
one more you run yourself. Your cfg files are only read, never changed.

- **Key binds** become the client's own: a toggle alias switches its Settings row, a +/- pair
  holds it, a value flip switches between two values, and scroll redirects or binds that do
  several things become [custom actions](Custom-actions). A bind only for challenge mode gets
  that row's value in challenge mode. Plain game binds stay as they are.
- **Settings**: SAR settings the client has a row for (Prevent EHM, no weapon sway, ...).
- **Trigger sets**: your `sar_speedrun_cc` splits, on the [Triggers page](Settings#triggers-page).
- **Changed by place**: settings you only change on some maps or in some places become the
  setting's [values by place](Settings#a-rows-menu-values-by-place-and-its-keys).
- **Skipped**: anything the client has nothing like, each with the reason.

The review has a search over every section, sections and file trees that fold, the file and line
each change comes from, and a switch on each line to leave it out; [Moving from SAR](Moving-from-SAR#the-sar-setup)
has the details.

When your cfg files bind those keys again (at every start, or when you run one), the client puts
your imported binds back, so you don't need to edit them. A key you change yourself afterwards
stays as you set it.

![The SAR setup import's review](images/settings-sar-import.png)

### Updates
| Row | What it does |
|---|---|
| **Check for updates** | Every time the client starts, asks whether a newer P2SR Client is out and says so in a short message and under **About**. Off, the client never asks, downloads or installs anything. Takes effect at the next start |
| **Include pre-releases** | Test versions that come out before a full release count as updates too. On by default while there is no full release yet; off waits for full releases |
| **Install updates automatically** | Downloads a newer version in the background while you play and installs it the next time you start the game. A short message says "Update 0.x.y downloaded: it installs the next time you start", and the next start says "Updated to version 0.x.y." Off, you're only told a new version is out. On by default |

An update is only installed when it is signed by the client's release key and matches its
checksums; the first beta's release has no signature, so it is only announced. Installing never
restarts the game for you and never touches the Portal 2 folder: the new files go into the
client's own folder before the game starts, and if anything goes wrong the old ones are put back
and **About** says why. A build you made yourself never updates on its own.

On a build you made yourself, with **Check for updates** on, the **Updates** heading has an
**Install 0.x.y** button that takes you back to a published build: the newest release, or the
newest pre-release while **Include pre-releases** is on. Pressing it once turns it into
**Confirm install 0.x.y**; pressing that downloads the version and checks it exactly like an
update. It replaces your build the next time you start the game. If the download doesn't match
its signature or checksums, nothing is installed and a short message and **About** say why.

![The Updates rows under General](images/settings-updates.png)

![Install button on a build you made yourself, asking to confirm](images/settings-updates-dev-install.png)

## About
Shows **P2SR Client**'s version and what the update check found: "This is the latest version.",
"Version 0.x.y is downloaded: it installs the next time you start.", or, when a newer release is
out but isn't installing itself, "Version 0.x.y is out." with an **Open release page** button that
opens it in your browser (and, when it can't install itself, why). Without a connection it shows
the last answer it had. It also shows the **Client folder** it runs from ("Nothing in the Portal 2 folder
is changed"), and the **License** (GPL-3.0, with a permission that lets mods use any license).
`LICENSE.txt` and `THIRD_PARTY_NOTICES.md` in the client folder list the code it includes.
