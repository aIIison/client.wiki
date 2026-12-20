Practice mode turns on the tools that help you learn a chamber and that a run may not use. It also
turns the game's cheats on for you, and Run mode puts back the value they had before. Nothing you do
in it counts as a PB, is saved as a run or goes to the boards. See [What counts as a legal
run](What-counts-as-a-legal-run).

## Starting practice

- Switch **Run** / **Practice** on the main menu or the pause menu (**Tab**), or
- press **Practice** in the [chamber browser](Challenge-mode), or **Practice** (P) on the
  [Fullgame screen](Fullgame), or
- open **Practice** on the main menu. It lists every map under the same chapter pills as
  challenge mode (with **Coop** pills for the courses), a table with **#**, **Chamber** and
  **File**, and **Start in practice** (Enter). Its badge says **Practice**, since everything it
  starts is in Practice mode. It reopens on the chamber you were last on. A coop chamber starts
  as Solo Co-op (both robots on your screen) unless you're hosting a coop game, where it starts
  with your partner. The **Challenge mode** switch beside the chamber starts it in challenge
  mode, with the challenge mode timer; it stays as you leave it. Off, the chamber starts as in
  the story. **Edit triggers** starts the chamber the same way and opens its
  [trigger editor](#trigger-view-and-trigger-editor) once you are in. The
  [viewsnap route editor](Viewsnaps#your-own-routes) opens from **Edit viewsnaps** on the Practice
  tools heading of Session settings. Going back to a chamber
  list from a chamber you started here, with **Chamber list** on the
  [finish panel](Challenge-mode) or **Select chamber** in the
  [pause menu](The-menus#select-chamber), brings you back to this screen.

## A recorded partner

A coop chamber on the **Practice** screen also has a **Start** choice: **Alone** or **With
recorded partner** (**Tab** switches it), and **Start in practice** (Enter) starts the one picked. The
choice stays as you leave it.
With a recorded partner, the chamber starts as Solo Co-op in challenge mode, whatever the switch
says, and the other robot replays the partner of a board run: the world record, or the run you
picked with **Practice with this partner** (below). Its demo downloads from the boards, so you
need to be online the first time.

![The Practice screen on Doors, with a recorded partner](images/guide-practice-partner.png)

**Recorded partner** shows what you'll get: **You play** (Blue or Orange, the same choice as in
*Session settings*), **Partner timing** (Adapts to you or Exact playback, the same as in *Session
settings > Recorded partner*), the
**Run** the partner replays
(its runners, and whether it's the world record or its place on the board), its **Time**, and how
its **Demo** is doing: waiting for the board, downloading, ready, no demo of the partner's robot,
or couldn't be downloaded. The download starts as soon as you pick the chamber, so the start is
quicker. Without a demo, **With recorded partner** can't be picked. When the download failed,
**Retry download** tries again.

To practise with another run's player, open the chamber's **Board** tab in the [chamber
browser](Challenge-mode) (or the board on the finish screen) and press **Practice with this
partner** next to that player's name. They become your recorded partner and **You play** switches
to the other robot.

- Every tick the partner is exactly where its runner was, moving as they moved, so it never
  drifts off its run, and its jumps, flings and trips through portals look as they did in the run.
  It looks, shoots portals and presses use with the same keys as in the run, from the same spot,
  so its portals land where the run's did, unless the world has changed (your own portals in the
  way, for example).
- It never stands in you: where its run would put it inside you, it steps just beside you (or onto
  you, or under you, whichever is nearest) and goes back to its run as soon as you're out of the way.
- If the game can't place it on its run, there is no recorded partner: the chamber plays without
  one and a short notice says so.
- What it does to the chamber happens as in its run: every button it pressed (by standing on it,
  brushing past it or using it), every cube or ball it picked up or dropped. If your game doesn't
  get the same result within a few ticks of the run's moment, the partner gets it anyway: the
  button goes down (or up), or the object goes into (or out of) its hands. An object it was
  carrying that gets left behind, for example when it's moved through a portal ahead of it, is
  put back in its hands. On Fling Crushers it opens the first door with its own two quick presses,
  as its runner did, and you don't need to press anything.
- It plays its run on its own time and waits only where its run needed you: your portals it
  went through, a door or fizzler your button opens, your half of a two-lever press, an object
  you carried to it, you in place for a stand or a touch, or you at an airlock, team door or the
  exit. It never goes through something that isn't open, and it keeps what you still need: it
  holds a door or portal open until you've come through. If you do those things when its run
  did, it never slows. If you're late, it slows to a stop just before and goes on once you've
  done your part, so the rest of the chamber stays in step with you. If you're faster, it doesn't
  hurry: you wait for it. If you took another way and are waiting at the next airlock while it
  still waits for something you skipped, after a second it fades out and back in there. The
  **Recorded partner** element at the top of the HUD shows all of this as you play: how early or
  late you were at each meeting point, when the partner gets there, what it waits for and when
  it caught up (see [Coop](Coop#with-a-recorded-partner)). When the chamber is done, the
  run-finished panel shows the time it waited (see [Challenge mode](Challenge-mode)).
- **Partner timing** sets this, with two choices: **Adapts to you** (the default) as above, or
  **Exact playback**, where the partner repeats its run tick for tick and never waits, for timing
  drills. In Exact playback no wait line, cue or catch-up ever shows. A change takes effect at
  the next level start.
- It follows the level's time: after a savestate load it is where the run was at that moment, and a
  restart starts it again. When the run ends, it stands still.
- **Retry from meeting point** takes you both back to where you last met: the chamber's start, or
  the last airlock or team door you got through together. Press its key (*Controls > Practice*)
  or pick it in the [pause menu](The-menus#pause-menu), right under **Restart chamber**, where it
  shows in Practice mode with a recorded partner. It needs a game started with instant savestates
  (see [The tools](#the-tools)); the client keeps that spot by itself each time you meet, in a
  savestate of its own, so your nine savestate slots stay yours.
- **Loop between meeting points** (its key is under *Controls > Practice* too) drills one stretch:
  it goes back to the last meeting point, and each time you both reach the next one, it shows the
  stretch's time and takes you back again. Press the key again to stop.
- It follows you from chamber to chamber: **Next chamber** on the run-finished panel, a chamber
  picked from the pause menu's chamber list or the game's own move to the next map each bring a
  partner for the new chamber, from that chamber's own run. A chamber whose run has no demo of the
  partner's robot plays without one and says so; the next one has a partner again. Going back to
  the menu, loading a single-player map, switching to Run mode or starting a map without a partner
  ends it.
- **You play** picks your robot: Blue (Atlas, the default) or Orange (P-body). The partner plays
  the other one, from the demo of the runner who played it in the run. Playing Orange, you take
  the orange robot's spawn and its buttons, and the ghost races the orange runner.
- When you play Blue, the game's coop scoreboard (held on the game's scoreboard key, Tab by
  default) lists the orange partner under its runner's name. Playing Orange, the blue partner keeps
  your Steam name there, as it does in any Solo Co-op game.
- It pings, counts down and taunts where its runner did in the run, at the same moment. A ping
  its runner aimed without a countdown lands where the run's view pointed. Turn them off with
  **Partner pings and taunts**.

## The tools

Each tool is a key. Set the keys on the [Controls page](Controls) under **Practice**. With no key
bound, use the tool from the pause menu's *Session settings*: each tool has a row or button there that
does exactly what its key does (noclip, timescale and the segment loop are switches that show whether
the tool is on; the bookmark and savestate slots have Save and Load buttons; the EHM serial has a Set
button). In a game started without instant savestates, the **Savestates & bookmarks** heading
has **Restart with instant savestates** (see below). The tools work only in Practice mode; in Run mode the panel
hides their sections and offers **Switch to Practice**.

| Tool | Controls row | What it does |
|---|---|---|
| Bookmarks | **Save bookmark**, **Load bookmark** | Saves your position, and takes you back to it. The **Bookmark slot** setting (1 to 9) picks which of nine |
| Savestates | **Save savestate**, **Load savestate** | Saves the game, and loads it on the map it was saved on. The **Savestate slot** setting (1 to 9) picks which |
| Noclip | **Noclip** | Fly through walls, or stop |
| Timescale | **Timescale** | Switches between normal speed and the **Practice timescale** setting (0.5 by default, from 0.1 to 10) |
| Segment loops | **Restart segment**, **Loop between bookmarks**, **Loop between splits** | Go back to the start of the looping segment; loop from bookmark 1 to bookmark 2; or loop between two split zones |
| Recorded partner | **Retry from meeting point**, **Loop between meeting points** | Back to where you and a recorded partner last met; or loop from there to the next meeting point (see [A recorded partner](#a-recorded-partner)) |
| Custom EHM | **Set slot serial** | The next time the entity in the **EHM entity slot** setting is removed, its slot gets the **EHM serial** setting's serial (16384 by default, the one that causes entity handle misinterpretation). The game says which slot changed |

### Instant savestates

Savestates are kept in memory. They load in a moment without a loading screen, and they work in
challenge mode: the timer and the splits go back too. Each one takes about 350 MB of memory and
lasts until you change the map or quit.

Keys you hold while a savestate or a bookmark loads stay held, so you keep moving from the loaded
spot. Keys you held when you saved it aren't pressed again.

They only exist in a game started with them. To keep a copy of the game's memory, they replace
the game's memory allocator as it starts, so **no run counts in a game started with them**: the
badge says **Run · not legal** even in Run mode (see [What counts as a legal run](What-counts-as-a-legal-run)).
That is why they aren't a setting, and why only a new start changes them:

- **Restart with instant savestates** starts the game again with them, for that game only. In
  Practice mode it is at the top of the main menu, the pause menu and the Practice screen, and on
  the **Savestates & bookmarks** heading in *Session settings*, while the game has none.
- **Restart for runs** starts the game again without them. It is beside the **Run** /
  **Practice** switch and in the pre-run check while the game has them.
- **The next time you start P2SR Client** after a game with them, it asks before the game starts:
  **Start with instant savestates** or **Start for runs**. Start for runs is the default, so Enter,
  Escape or closing the window gives a game where runs count. The answer is for that start only.
  After a game without them it asks nothing.

A restart closes the game and starts it again in a few seconds, back where you were: the same map
(or menu screen) in Practice mode with instant savestates, standing where you stood and moving as
you moved, or in Run mode without them, at the map's start. Split screen comes back as split
screen on the same map, both players at their spots in Practice mode. It is one screen from start
to end: the game fades into a screen that says what it switches to, that screen stays where the
game's window was while the game closes and starts again, and its bar runs on until you are back.
In exclusive fullscreen the display may blink once while the game swaps. Online coop doesn't carry
over: the game comes back to the main menu and says so, and you start the session with your
partner again. If the game can't put you back where you were, it starts the map from its start
and tells you why. Without instant savestates, the savestate keys only say what
they need. On Linux the game can't restart itself yet, so instant savestates aren't available
there for now.

In Solo Co-op (split screen) a savestate holds both robots, so it works there too. In online coop
it doesn't: your partner's game keeps going and couldn't follow a load.

In online coop the host's mode is both players' mode, and a guest has noclip and bookmarks only
([Coop](Coop#run-or-practice-mode)). A guest's bookmark loads through the host's game: the host
needs the same P2SR version, and its **Guest bookmarks** row (*Session settings > Savestates &
bookmarks*, shown while hosting; on by default) can refuse them.
If a load doesn't happen, the guest sees why, for example "your host isn't in Practice mode".

Savestates only work in Practice mode. A game started with instant savestates is never legal, in
either mode, until you restart for runs.

**Loop between splits** uses the two split zones named in *Session settings > Segment loops*:
**Loop start split** (**First split zone** by default) and **Loop end split** (**Next split zone**
by default). The lists show the current map's splits. The key starts the loop, or ends one that is
running. The section's **Restart segment** button starts the looped segment again.

## Trigger view and trigger editor

Split triggers are the zones that time your splits. In Practice mode you can see and edit them.

**Trigger view** (*Pause menu > Session settings > Trigger tools > Show triggers*, off at first) draws the zones in the world.
The ones your splits are tied to are drawn in the accent blue with their name, and the part of a
zone that lies behind a wall is dimmed with dashed edges. **Show every map trigger** also draws
every other trigger of the map in grey. (Linux draws zones only, for now.)

**Trigger editor** opens with **Edit triggers** in the [pause menu](The-menus#pause-menu) or on the
Practice screen, with **Edit** on the [Triggers page](Settings#triggers-page) (*Settings >
Triggers*, for the map you are playing), or with the **Trigger editor** key (Controls > Triggers, F7
by default). The game shows beside the panel:

![The trigger editor](images/guide-trigger-editor.png)

- **Move left** / **Move right** puts the panel on the other side of the screen, and **Collapse**
  folds it to its title bar (**Expand** opens it again). Zone names under the open panel are
  dimmed.
- **SPLITS, IN ORDER**: the rules, with **Zone where I stand**, **Up** and **Down** (arrow buttons), **Remove** (the bin) and
  **Undo**. The **Drop a split zone** key (F8 by default) also drops a zone where you stand.
- **Undo** (or Ctrl+Z) takes back your last change: a removed rule, a move, a rename, a new
  action, a drag or a turn. One drag, or one name typed, is one step.
- **SELECTED**: the chosen rule's kind (**Start**, **Split** or **Stop**) and **Turn left** and
  **Turn right**. Click a zone, a map trigger or its name in the world to select its rule. Drag a face's handle in the world to resize a zone, or its centre to move it.
  Below them, a zone's **Centre**, **Size** and **Turn**, or what an input rule fires on.
- **Inputs**: opens a panel beside the editor. Play the map and the entity inputs that fire show
  there; click one to split on it.
- **Save and test**, **Hide** (the zones stay drawn), **Stop editing** and **Share**. An
  **Unsaved** tag shows while you have changes. **Stop editing** with unsaved changes asks first:
  **Save and stop**, **Discard** or **Cancel**.

Switching to Run mode closes the editor, drops what you haven't saved and clears the zones from
the screen.

### Sharing a trigger set

**Share** opens a panel over the game, like the HUD editor's (see
[Sharing a layout](The-HUD-and-the-HUD-editor#sharing-a-layout)).

- **Export** names the set you are editing and gives it as a code (**Copy code**, one line
  starting with `p2sr.triggers.`) or as a `.p2sr-triggers.txt` file in the `shared` folder of
  your P2SR Client data folder (**Save as file**). Unsaved changes are included.
- **Import** reads a code (**Paste code**) or one of the files listed from the `shared` folder.
  The set must be for the map you have loaded. Its zones show in the world at once and the
  panel says how many rules and splits it has; change its name if you like. **Import** saves it
  as your own set for this map, the same as **Save and test**, and the next attempt uses it.
  **Close** puts back the set you were editing.

An imported set is your own set from then on: it is listed on the Triggers page, **Revert to
base** removes it, and it times your runs in Run mode like a set you made yourself. Importing is
part of the trigger editor, so it works in Practice mode only. A code that is cut short or
changed, one for another map or for a HUD layout, or one made by a newer version of the client
is refused with a line saying why, and your set stays as it was.

Your own sets for a map are listed in *Settings > Triggers*, see [Settings](Settings#triggers-page).
