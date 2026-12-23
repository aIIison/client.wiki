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
  the story, without the challenge mode timer on the HUD. **Edit triggers** starts the chamber the same way and opens its
  [trigger editor](#trigger-view-and-trigger-editor) once you are in. The
  [viewsnap route editor](Viewsnaps#your-own-routes) opens from **Viewsnaps** on the **Editors**
  row of Session settings. Going back to a chamber
  list from a chamber you started here, with **Chamber list** on the
  [finish panel](Challenge-mode) or **Select chamber** in the
  [pause menu](The-menus#select-chamber), brings you back to this screen.

The **Takeover** block on the same screen starts the chamber in a [takeover](#takeover).

## A recorded partner

A coop chamber on the **Practice** screen also has a **Start** choice: **Alone** or **With
recorded partner** (**Tab** switches it), and **Start in practice** (Enter) starts the one picked. **With
recorded partner** and **Challenge mode** are on until you change them, and stay as you leave them.
With a partner online, it starts for both of you.

A recorded partner needs the **Challenge mode** switch on: with it off, **With recorded partner**
can't be picked and the chamber starts alone. Your choice comes back when you switch it on.

With a recorded partner, the chamber starts as Solo Co-op in challenge mode, and the other robot replays the partner of the run your
splits compare against: your personal best, the world record, or the run you picked with **Compare**
(below). When your personal best has no demo of both robots, the world record's partner plays. The demo downloads from the boards, so you
need to be online the first time.

![The Practice screen on Doors, with a recorded partner](images/guide-practice-partner.png)

With **Challenge mode** on, **Recorded partner** shows what you'll get: **You play** (Blue or Orange, the same choice as in
*Session settings*; changing it there while a partner is on starts the chamber again with you as
the other robot), **Partner timing** (Adaptive or Exact, the same as in *Session
settings > Recorded partner*), the
**Run** the partner replays
(its runners, and whether it's the world record or its place on the board), its **Time**, and how
its **Demo** is doing: waiting for the board, downloading, ready, no demo of the partner's robot,
or couldn't be downloaded. The download starts as soon as you pick the chamber, so the start is
quicker. Without a demo, or offline, the chamber starts alone. When the download failed,
**Retry download** tries again.

To practise with another run's player, press **Compare** on that run in the chamber's **Board** tab
in the [chamber browser](Challenge-mode), then **Practice**. **You play** picks your robot.

**Partner timing** sets how it plays: **Adaptive** (the default) or **Exact**. A change takes effect
at the next level start.

### Adaptive

The partner plays its run with a body, like a player beside you.

- **What blocks a player blocks it**: a shut door, a light bridge across its path, or you. It can
  block you too.
- **It waits when something is missing**: your portal, an open door, a bridge, a funnel, the floor,
  gel, your press or a cube you bring. It stands until that is there, then goes on. The
  partner says in the chat what it waits for (see [Coop](Coop#with-a-recorded-partner)).
- **It keeps what you need**: its portals, its bridge, its funnel or a door it holds open stay
  until you have used them.
- **It times itself to you**: what its run did while the other player was in the air, such as
  catching them with a portal, it does at the same point of your flight. It jumps, or throws you
  something, only once you are in place.
- **It can fall.** Take away the portal or bridge it is jumping to and it falls for real. It
  stays where it lands, and says in the chat what was missing. Restart, or load a savestate, to bring
  it back.
- **It only plays its run's route.** You can do your part later than the run's player did, but it has
  to be the same part. On another route the partner stands and says what it needs. A portal of yours
  can stand further along the same wall, floor or ceiling, if the partner can get to it from there.
  When its own shot would take away a portal of yours it still goes through, it shoots right beside it if
  there is room. Portals the run replaces on purpose are still replaced.

If you do your part when the run's player did, you won't notice it wait: it goes on within a few
hundredths of a second. If you're faster, it doesn't hurry: you wait for it. When the chamber is done, the run-finished panel shows how long
it waited, and its **Splits** tab lists each wait (see
[Timer, splits, comparisons and the ghost](Timer,-splits,-comparisons-and-the-ghost#splits)).

### Exact

The partner repeats its recording tick for tick, for timing drills. It never waits: it goes on
whether or not the door is open or your portal is there. You can't block it: where its run would
put it inside you, it steps just beside you (or onto you, or under you, whichever is nearest) and
goes back to its run as soon as you're out of the way.

### In both

- It moves as its runner moved, so it never drifts off its run, and its jumps, flings and trips
  through portals look as they did in the run. It looks, shoots portals and presses use with the
  same keys as in the run, from the same spot, so its portals land where the run's did, unless the
  world has changed (your own portals in the way, for example).
- The chamber goes as in its run too: the run starts as long after the load as that one did, so
  droppers, lasers and moving panels are where they were then. The wait for it, up to about two
  seconds, passes faster than normal. A cube or ball from a dropper falls, lands and rolls as it did
  in the run.
- It can't be killed: turrets, crushers and goo don't stop it. If its runner died in the run, it
  comes back at the respawn as they did.
- If the game can't place it on its run, there is no recorded partner: the chamber plays without
  one and a short notice says so.
- What it does to the chamber happens as in its run: every button it pressed (by standing on it,
  brushing past it or using it), every cube or ball it picked up or dropped. If your game doesn't
  get the same result within a few ticks of the run's moment, the partner gets it anyway: the
  button goes down (or up), or the object goes into (or out of) its hands. An object it was
  carrying that gets left behind, for example when it's moved through a portal ahead of it, is
  put back in its hands. On Fling Crushers it opens the first door with its own two quick presses,
  as its runner did, and you don't need to press anything.
- After a savestate load it is where it was when you saved, and a restart starts it again. When the
  run ends, it stands still.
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
  its runner aimed without a countdown lands where the run's view pointed.

## The tools

Each tool is a key. Set the keys on the [Controls page](Controls) under **Practice**. With no key
bound, use the tool from the pause menu's *Session settings*: each tool has a row or button there that
does exactly what its key does (noclip, timescale and the segment loop are switches that show whether
the tool is on; the bookmark and savestate slots have Save and Load buttons; the EHM serial has a Set
button). The **Instant savestates** row under **Savestates and restarts** has **Restart to change**
(see below). The tools work only in Practice mode; in Run mode the panel
hides their sections and offers **Switch to Practice**.

| Tool | Controls row | What it does |
|---|---|---|
| Bookmarks | **Save bookmark**, **Load bookmark** | Saves your position, and takes you back to it. The **Bookmark slot** setting (1 to 9) picks which of nine |
| Savestates | **Save savestate**, **Load savestate** | Saves the game, and loads it on the map it was saved on. The **Savestate slot** setting (1 to 9) picks which |
| Noclip | **Noclip** | Fly through walls, or stop |
| Timescale | **Timescale** | Switches between normal speed and the **Practice timescale** setting (0.5 by default, from 0.1 to 10) |
| Segment loops | **Restart segment**, **Loop between bookmarks**, **Loop between splits** | Go back to the start of the looping segment; loop from bookmark 1 to bookmark 2; or loop between two split zones |
| Custom EHM | **Set slot serial** | The next time the entity in the **EHM entity slot** setting is removed, its slot gets the **EHM serial** setting's serial (16384 by default, the one that causes entity handle misinterpretation). The game says which slot changed |

### Instant savestates

Savestates are kept in memory. They load in a moment without a loading screen, and they work in
challenge mode: the timer and the splits go back too. Each one takes about 350 MB of memory and
lasts until you change the map or quit.

Keys you hold while a savestate or a bookmark loads stay held, so you keep moving from the loaded
spot. Keys you held when you saved it aren't pressed again. Your options and key binds stay as they are now, too.

They only exist in a game started with them. To keep a copy of the game's memory, they replace
the game's memory allocator as it starts, so **no run counts in a game started with them**: the
badge says **Run · not legal** even in Run mode (see [What counts as a legal run](What-counts-as-a-legal-run)).
That is why only a new start changes them:

- **Restart with instant savestates** starts the game again with them, for that game only. In
  Practice mode it is at the top of the main menu, the pause menu and the Practice screen. **Restart to
  change** on the **Instant savestates** row does the same (*Settings > Practice > Savestates and restarts*,
  and *Session settings*).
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

In Solo Co-op (split screen) a savestate holds both robots, so it works there too. It also works in
online coop, when both players run this version of P2SR: a load takes both of you back, with the timer
and the splits. A guest uses the same keys, and the savestate is made in the host's game. The host can
refuse them with **Guest savestates** (*Session settings > Savestates and restarts*, shown while hosting;
on by default). A savestate from before your partner joined the level doesn't load.

In online coop the host's mode is both players' mode, and a guest has noclip, bookmarks and savestates only
([Coop](Coop#run-or-practice-mode)). A guest's bookmark loads through the host's game: the host
needs the same P2SR version, and its **Guest bookmarks** row (*Session settings > Savestates
and restarts*, shown while hosting; on by default) can refuse them.
If a load doesn't happen, the guest sees why, for example "your host isn't in Practice mode".

Savestates only work in Practice mode. A game started with instant savestates is never legal, in
either mode, until you restart for runs.

**Loop between splits** uses the two split zones named in *Session settings > Loops*:
**Loop start split** (**First split zone** by default) and **Loop end split** (**Next split zone**
by default). The lists show the current map's splits. The key starts the loop, or ends one that is
running. The section's **Restart segment** button starts the looped segment again.

## Instant restarts

With **Instant restarts** on (the default), the Restart key in Practice puts you back at the level's
start without a loading screen. The first restart loads the level and prepares it. It needs
**Instant savestates** and about 400 MB of memory. It works in single player and in Solo Co-op, with or
without a recorded partner; in online coop a restart loads the level as always.

**Time before the start** (1 to 15 seconds, 3 at first) is how long before the door or elevator lets
you go you land, for a prewalk. In Solo Co-op it counts back from the drop. Restarting after a death, or **Reload level**, loads the level once.
A key bound to **Reload level** (*Settings > Keys & mouse > Key map*) always loads it. Both rows are
under *Settings > Practice > Savestates and restarts*.

## Takeover

Play on from any point of the run you compare with. In *Session settings > Takeover* pick
**Take over at** and **Lead-in**, then press **Start** or your **Take over** key (*Settings > Keys &
mouse*, under **Practice**). With **Your point**, press the key while the run plays. Restart goes
back to the point; **Stop**, the pause menu's Restart or another map ends it. It never counts as a
run. Takeover is for chambers in challenge mode.

You can also set it up before the level starts: on the **Practice** screen, choose **Take over**, the
run (your personal best, the world record or the run you picked on the board), the point and the
lead-in, then **Start**. The run plays up to that point and you go on from there. Your splits and a
recorded partner use the same run.

It works in Solo Co-op too: beside a recorded partner, who keeps exactly in step until you have the
controls, or with both robots playing the run and both yours after the handover. That needs a run
from the boards with both players' demos. It doesn't work in online coop.

In a game with **Instant savestates**, **Take over** or Restart brings you straight back to the lead-in.
From the second try on, the line shows which try it is and your best gap to the run at the finish. After
a death the chamber loads and the run plays again up to your point. An attempt you took over records no
demo.

## Trigger view and trigger editor

Split triggers are the zones that time your splits. In Practice mode you can see and edit them.

**Trigger view** (*Pause menu > Session settings > Tools > Show triggers*, off at first) draws the zones in the world.
The ones your splits are tied to are drawn in the accent blue with their name, and the part of a
zone that lies behind a wall is dimmed with dashed edges. **Show every map trigger** also draws
every other trigger of the map in grey. (Linux draws zones only, for now.)

**Trigger editor** opens with **Edit triggers** in the [pause menu](The-menus#pause-menu) or on the
Practice screen, with **Edit** on the [Split triggers page](Settings#split-triggers) (*Settings >
Split triggers*, for the map you are playing), or with the **Trigger editor** key (Controls > Triggers, F7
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

An imported set is your own set from then on: it is listed on the Split triggers page, **Revert**
removes it, and it times your runs in Run mode like a set you made yourself. Importing is
part of the trigger editor, so it works in Practice mode only. A code that is cut short or
changed, one for another map or for a HUD layout, or one made by a newer version of the client
is refused with a line saying why, and your set stays as it was.

Your own sets for a map are listed in *Settings > Split triggers*, see [Settings](Settings#split-triggers).
**Make it yours** there copies the community's file for a map so you can edit it; **Revert** goes back
to the community's.
