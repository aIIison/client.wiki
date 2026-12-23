A demo is a recording of a run that the game can play back. With **Record every attempt** on (*Settings >
Demos & boards > Demos*, on by default) the client records every attempt for you and keeps your personal
bests forever. Other demos are kept up to **Demos to keep** (100 by default; 0 keeps them all). A
full game or chapter run's demos count as one. Demos are in `demos` inside your data folder (see
[Install](Install-and-uninstall#where-things-are)).

## The Demos screen

Open **Demos** from the main menu.

![The Demos screen](images/guide-demos.png)

- The table lists **Map**, **Category**, **Time**, **Date** and **Size**. Personal bests carry a
  **PB** tag, a reset attempt shows "Reset" for its time, and a demo whose file is gone shows
  "Missing".
- Click a column's head to sort by it, and again to turn the order around; the arrow shows which
  column and which way. Newest first is where it starts. By time, resets come last either way. Key
  **S** goes on to the next column, **Shift+S** turns the order around.
- **Search demos** (or **Ctrl+F**) keeps the demos whose map, category or file name has the text
  in it. **Esc** empties the field.
- **Map** is a list of every map you have demos of, in the game's order, with "All maps" first.
  **M** opens it; the left and right arrows step to the previous or next map.
- **All demos** / **PBs only** (key **P**) filters the list.
- The card on the right names the demo, its file name (see below), **Time**, **Recorded (UTC)**
  and **Size**.

### Renaming a demo

The card's name field is the demo's file name, without `.dem`. Click it (or press **F2**), type a
new name and press **Enter**; **Esc** keeps the old one. The file is renamed in the demos folder
and the demo keeps its place, its PB tag and its ghost. A name can't start with a dot, can't use
`/ \ : * ? " < > |`, and can't be another demo's.

Buttons:

| Button | What it does |
|---|---|
| **Play** (Enter) | Watches the demo in the game. This screen comes back when it ends |
| **Open folder** (O) | Opens the demos folder |
| **Delete** (Del) | Asks "Delete this demo? The file is removed for good." and has **Delete** and **Cancel**. A PB demo asks again, "This is a personal best demo. Delete it anyway?", with **Delete PB demo** |

If a file is gone, **Delete** only removes it from the list.

### Verification

Every demo the game records while the client runs, its own and the ones you start with `record`,
carries verification data for the people who check runs, in the format the speedrun moderators
set for every tool that writes into demos: which client recorded it (version, a checksum of its
files, Run or Practice mode and the run badge), every library that was loaded (the client and
everything it loads from its folder, such as its newer DXVK, each native mod and the game's own
files, each with a fingerprint of its file), the settings at the
start and every change during the demo (your crosshair and portal indicator too, with a
fingerprint of a picture you chose), the content mods that were on and where their HUD elements
were, checksums of the game's script and pack files, and the
timer's start, splits, pauses and finish. A native mod can add its own data under its own name.
The demo still plays in the game without the client.

The client also **signs** every demo file when the game closes it: at the end of a recording,
at a level change (a recording that goes through several levels is one file per level), and when
the game quits. The signature covers every byte of the file and the list of loaded libraries.
Change one byte and the signature no longer holds. A release of the client signs with its own
key. A build you made yourself signs as a "development build", which never counts as signed.

The key ships inside the client, so the signature stops casual editing, not someone determined to
dig the key out. SourceAutoRecord's signature has the same limit.

The card's **Verification** block reads it from the selected file. While it does, each line says
"Checking…"; a line with nothing to show has "—".

| Line | What it shows |
|---|---|
| **Signature** | "Valid (release build)" (in green), "Development build" for a demo from a build of your own, "Missing" for a demo recorded before this format or by something else, or "Invalid (edited after signing)" (in red) |
| **Plugins** | How many libraries the demo lists ("3 recorded"), with how many the client couldn't hash ("3 recorded · 1 without a hash": the verifier checks those by hand), "Not signed" or "Breaks the demo data format" (in red), "SourceAutoRecord's older data" for a demo in the old layout, or "No plugin data" for a demo from elsewhere |
| **Client** | The client's version, the mode, and the run badge's status for the demo |
| **Settings** | How many settings differ from the defaults at the start, and how many changed during the demo |
| **Game files** | How many game files were checked |
| **Timer** | "Finished" or "Reset" with the time, the splits and the pauses |

## Watching other demos

- **Watch demo** (W) on the [run-finished panel](Challenge-mode#when-you-finish) plays the
  demo of the run you just finished.
- **Watch PB demo** in the chamber browser plays your best run, from the boards when it is faster
  than the one on this computer.
- **Watch** on a row of a chamber's **Board** tab downloads and plays that player's run. On a
  coop run, each player's **Watch** plays it from their side. Downloaded
  demos use up to **Demo cache size (MB)** of disk (*Settings > Demos & boards > Boards*, under **Advanced**), the least
  recently watched going first.

Watching a demo never changes your runs: the bar says "Watching a demo · nothing here changes your
runs".

Single-player demos play smoothly. The game runs single player in steps of two ticks, and a demo
that starts on the wrong tick of a step looks choppy, so the client lines it up first: right after
the demo loads it jumps back to the start once and takes one step a tick at a time. This takes a
moment, and the playback bar and the timer appear once it's done. Coop demos of online games
are evened out as they start: their recordings hold the network's unevenness, which would show as a
stuttering camera. The recording itself doesn't change.
Nothing is needed from you: it happens for every demo you watch through the client, and the game's
own settings are back as they were afterwards.

## Commands in demos

A demo keeps the console commands its recording ran and runs them again as it plays, so someone
else's demo could load their config, rebind your keys or change your sensitivity. The client stops
that. In *Settings > Demos & boards > Demos*, under **Advanced**:

- **Block demo commands**: **All commands** (the default) blocks every one, **The list** blocks only
  the commands on the list below, **Off** lets them all run. A demo's movement and other key commands
  (`+jump`, `-forward`...) and the few commands coop timing needs always run.
- **Blocked demo commands**: the list for **The list**, separated by commas. An entry blocks every command whose name
  starts with it, so `m_` covers every mouse setting. It starts with: `exec`, `bind`, `unbind`,
  `alias`, `host_writeconfig`, `p2sr_`, `sensitivity`, `m_`, `joy_`, `cl_fov`, `fov_desired`,
  `volume`, `snd_musicvolume`, `fps_max`, `connect`, `disconnect`, `quit`, `exit`, `toggleconsole`,
  `showconsole`, `con_enable` and `sv_cheats`. **Reset** brings it back.

This works for every demo, also ones the game plays itself, and only while a demo plays, so it's
fine during runs.

## The timer while you watch

A challenge mode demo shows the challenge mode HUD the way the run looked live: the timer counts
the run's time, each split appears when the demo reaches it, and the comparison you picked (*Compare
against*, see [Timer and ghost](Timer,-splits,-comparisons-and-the-ghost)) stays on screen with its deltas. The timer
follows the demo itself, so it stays right when you pause, change the speed or jump forward or
back. Going back clears the splits the demo hasn't reached yet.

- For your own demos the final time is the attempt's time. For a board run it is its time on
  the board. The demo's last frame shows the final time and its delta.
- Splits come from the chamber's split triggers. A chamber whose splits need more than zones (a
  button, a portal) shows the time and the final comparison, without splits.
- A watched run is never saved: it doesn't count as an attempt, a PB or a gold.

A full game or chapter run's demos, played with **Watch** on the [Fullgame](Fullgame) screen's
**Board** tab, show the **Fullgame timer** instead. Most board runs carry their timer's own count in
their last demo, and then the time is the board's: each demo adds what the speedrun timer counted
for it (a Vault save's start time, the Tube Ride's and Long Fall's fixed times, coop without the
waits for your partner included), and the run ends on the time the board lists. A run without
that count adds up its demos instead: each demo already played counts its whole length and the
one playing adds its own time; loading between demos adds nothing, coop levels count their whole
demo, and the time starts as a new game's. Either way, a new map's demo splits against your PB
for the category, as a live run would, and the run's end (the moon shot, a coop outro, a
chapter's last map) shows its final split and time. A demo you play on its own that isn't a
challenge mode run shows no run timer.

## The HUD while you watch

The HUD shows the recorded run: speed, position, angles, velocity and inputs come from the demo, not
from you. A demo doesn't say when the player stood on the ground, so the jump stats and strafe sync
show "—", and the coop connection stays hidden. A demo started from the console shows "—" for the
player's values.

To see only the game, press **H** (or **Hide UI** in the playback bar). The demo plays on, the bar's
keys still work, and **H** brings everything back. So does the end of the demo.

To keep the HUD but hide the playback bar, press **C** (or **Hide bar**). **C** brings the bar
back; **H** still hides everything, and brings back the HUD without the bar. Both are also on the
Controls page under **Demos**, for a key of your own.

Hiding leaves nothing on screen: press the same key to bring it back. While the bar shows, the HUD
elements at the bottom of the screen (such as speed and inputs) move up so the bar doesn't cover
them; with the bar hidden they slide back to their own places.

## The playback bar

While a demo plays, a bar at the bottom shows its title, the elapsed time and the length, with a
seek bar you can click. The buttons:

| Button | Key | What it does |
|---|---|---|
| **Start** | R | Back to the beginning |
| **-5 s** | Left arrow | Back five seconds |
| **Play** / **Pause** | Space | Plays or pauses |
| **+5 s** | Right arrow | Forward five seconds |
| **Frame** | F | One frame forward, and pauses (two ticks in a single-player demo) |
| **Previous** / **Next** | P / N | A full game or chapter run's demos: the run's demo before or after this one |
| **Maps** | M | A full game or chapter run's demos: opens the map selector (see below) |
| **Slower** / **Faster** | Down / Up arrow | Changes the speed, shown between them |
| **Blue: name** / **Orange: name** | B | A coop run from a board: switches to that player's side |
| **Hide bar** | C | Fades out only the bar; the HUD stays, and its bottom elements move back down. **C** brings it back |
| **Hide UI** | H | Fades out the bar, the HUD and notices; **H** brings them back |
| **Stop** | Esc | Asks before ending the demo (see below) |

Going back keeps the bar up and shows where the demo now is.

**Stop** and **Esc** ask **Leave the demo?** first, so a stray press doesn't lose your place. The
demo pauses while it asks. **Leave** (Enter) ends the demo; **Keep watching** (Esc) closes the
question and the demo goes on from the same moment, or stays paused if you had paused it. The
question shows even with the bar or the whole demo UI hidden, and the other playback keys wait
until you answer.

![The Leave the demo? question over a demo](images/demo-leave.png)

In a single-player demo every jump (the seek bar, **-5 s**, **+5 s**, **Start** and **Frame**) lands
on a tick that keeps the demo smooth, so it may land a tick away from where you clicked, and plays
on as smoothly as from the start.

### Moving through a run's demos

When a full game or chapter run's demos play from the [Fullgame](Fullgame) screen's **Board** tab,
**Previous** and **Next** play the run's demo before or after the one you are watching, from its
start. **Maps** (M) opens a list over the bar: the run's maps in order, each with the split the
Fullgame timer shows for it. A map the runner played in several demos (a save reload, or a map
split across demos) lists each of its demos under it, in the order they were recorded, with its
length. The demo playing is marked. Click a map to play its first demo, or a demo to play that one;
**M** or **Esc** closes the list.

![The map selector over a run's demos](images/demo-maps.png)

Moving to another demo isn't leaving: the run goes on from the demo you picked, on to the next one
when it ends. The Fullgame timer starts the demo at the run's time up to there, with the splits
before it. **Previous demo** and **Next demo** are also on the Controls page under **Demos**, for a
key of your own.

Switching sides goes on from the same moment, paused or not, at the same speed. The other player's
demo downloads while you watch; if it isn't there yet, the run plays on until it is, and the bar
says so. If it can't be downloaded, the side you are on stays.
