> The client is **not yet approved for Portal 2 speedrun submissions**. Until verifiers approve
> it, don't record runs you may want to submit with the client loaded. This page says what the
> client itself checks and shows, and what is waiting for approval.

The client doesn't decide what verifiers accept. It tells you, on screen, exactly what is on, and
it keeps runs that clearly aren't legal from being saved or submitted.

## Run mode and Practice mode

The **Run** / **Practice** switch ([The menus](The-menus#run-mode-and-practice-mode)) is the main
control.

- In **Run** mode, everything that changes gameplay is off and locked.
- In **Practice** mode those tools work, and no attempt is saved as a run, counts as a PB or is
  submitted to the boards.

## The run badge

The badge sits at the top right of the menus and in the HUD's **Status chips**. In the menus its
colour tells the level at a glance: blue with a check mark when the run is legal, amber when
something isn't verified, orange when the run isn't legal, and grey in Practice mode.

![The run badge: legal, unverified, not legal and Practice](images/run-badge-levels.png)

It reads:

| Badge | Meaning |
|---|---|
| **Run · legal** | Nothing the client knows about is in the way |
| **Run · fixes not verified** | Something the client does that verifiers haven't approved yet is on (see below) |
| **Run · unverified mods** | A native mod other than the client's own is loaded, or a content mod that isn't approved (see [Mods](#mods)) |
| **Run · unverified modpack** | A modpack that isn't approved and holds more than allowed textures is loaded (see [Modpacks](#modpacks-in-run-mode)) |
| **Run · unverified plugins** | A server plugin such as SourceAutoRecord runs in the game (see [Server plugins](#server-plugins)) |
| **Run · unverified** | More than one of the reasons above, or the client can't read the game's `sv_cheats` or timescale and so can't vouch for the run |
| **Run · not legal** | `sv_cheats` is on or the game's timescale isn't 1, or was at some point of the attempt or run going on; a game setting is outside the rules (see [Settings the rules limit](#settings-the-rules-limit)); a development command was used in Run mode; the game was started with instant savestates; the game was started for a scripted test; or the client is a development build |
| **Practice** | You are in Practice mode |

A run that had cheats on stays **Run · not legal** after you turn them off again. Turning `sv_cheats`
on, or changing the timescale, at any point while an attempt or a fullgame run is going makes that
whole attempt or run not count. The badge says so until it is over: it clears when you restart or
start a new attempt, when a map loads outside a run, or when you switch between Run and Practice.
After a finish it stays until the next start, so it agrees with the run-finished panel. The game's
loading screens don't count, and Solo Co-op runs, which may keep `sv_cheats` on, are never marked.

The client's development commands (the ones that draw in the world, move or drive a player, force
the frame pacing, change how a coop partner spawns, or print what the game is doing) only work in
Practice mode. Trying one in Run mode does nothing, but marks the attempt or run going on as not
legal. Switching to Run turns off what they left on from Practice. If one that changes something was
on, the attempt going on is marked too, and the next attempt starts clean.

A game started for one of the client's scripted tests says **Run · not legal** with the reason
"Test mode" for the whole session. You won't see it when you start the game the usual way.

A game started with instant savestates (**Restart with instant savestates** in Practice mode, or
**Start with instant savestates** when the client asks at the next start) says **Run · not legal** with the reason "Instant savestates" for the
whole session: they replace the game's memory allocator as it starts, which runs can't have. The
reason goes into the demos' signed data, and no time is uploaded to the boards. **Restart for
runs**, beside the Run / Practice switch and in the pre-run check, starts the game again without
them, back where you were (see [Practice mode](Practice-mode#instant-savestates)). A game started
the usual way has none of them.

A development build of the client (one built from source, not a release) always says **Run · not
legal** with the reason "Development build" in Run mode, because its demos are signed with a
development key that verifiers don't accept. A release build and Practice mode are unaffected.

### Settings the rules limit

The speedrun rules' command list allows some game settings only within limits, and bans changing
others. The client checks every one it can read, when you switch to Run mode and whenever one
changes, and the tickrate whenever a map loads:

| Setting | Allowed |
|---|---|
| `fps_max` | 30–999 (so the game never runs above 1000 fps) |
| `cl_fov` | 45–140 |
| `cl_forwardspeed`, `cl_backspeed`, `cl_sidespeed` | 0–175 |
| `cl_mouselook`, `cl_showpos`, `developer`, `mat_fullbright` | 0 or 1 |
| `sensitivity`, `cl_yawspeed`, `cl_pitchspeed`, `m_yaw`, `m_pitch`, `m_forward`, `m_side`, `zoom_sensitivity_ratio`, `cl_anglespeedkey` | any number, but not NaN or infinite |
| `rate` | left as the game set it: 10000, or the value Steam's own connection setting gave it as the game started (up to 30000) |
| `cl_cmdrate`, `cl_updaterate` | the game's own: 30 and 20 |
| `cl_interp`, `cl_interp_ratio` | the game's own: 0.1 and 2 |
| `vm_debug`, `net_fakelag`, `net_fakejitter`, `net_fakeloss` | 0 |
| Tickrate | the game's own 60 ticks a second: don't start the game with `-tickrate` |

Where the rules write a banned setting with a value next to it (`rate`, `cl_interp`,
`cl_interp_ratio`), the client reads it as "don't change it": the value is the game's own.

A setting outside the rules makes the badge **Run · not legal**, with a reason such as "fps_max is
outside the rules (allowed 30–999)" or "rate was changed from the game's 30000 (the rules ban
changing it)". The [pre-run check](#the-pre-run-check) has a button that sets it back: to the
best value for a run (`fps_max` 999, full movement speed), to the nearest allowed value for a
personal choice such as the field of view, or to the game's own. If a setting goes outside the rules while an attempt
or run is going, that attempt doesn't count even after you set it back, like cheats; the next
attempt clears it.

The rules also limit SourceAutoRecord's settings. The client keeps SourceAutoRecord out, and its own
features stay within those limits: HUD readouts show at most two decimals in Run mode, and the
field of view the client keeps through loads is `cl_fov` itself. A custom crosshair or portal
indicator is allowed by the rules only in a setup your category's moderator approved; ask them
before you use one in a run.

## Server plugins

The client doesn't run other server plugins. A plugin such as SourceAutoRecord that is set up in
the game's `addons` folder isn't loaded while the client runs: the client keeps it out as the game
starts, and says so with a message when the main menu comes up. Your `addons` folder stays as it
is, so the plugin loads again when you start Portal 2 without the client. A plugin kept out
doesn't affect your runs. This works the same on Windows and Linux.

## The pre-run check

![The pre-run check](images/guide-pre-run-check.png)

Click the badge on any screen that shows it (the main menu, Challenge mode, Fullgame, Practice,
Demos or the pause menu), or press **C** on the main menu or the pause menu, to open the
**Pre-run check**. It lists everything about your setup that is in the way, in two groups:

- **Keeps attempts from counting**: Practice mode, cheats, a changed game speed (now, or earlier in
  the attempt or run going on), game settings the client can't read, a server plugin, unverified
  native mods, a development command used in Run mode, instant savestates and each
  setting outside the rules.
- **Counts, but shows as not verified**: a content mod or modpack that isn't approved, test mode in a
  scripted test, and a development build.

Each line has a button that fixes it: **Switch to Run**, **Turn cheats off**, **Set to 1**, **Turn
off**, **Turn them off**, **Restart for runs**, or for a setting outside the rules **Set to** its nearest allowed value
(for example **Set to 999** for `fps_max`), or the game's own value for a setting the rules ban
changing (for example **Set to 30000** for `rate`). Some fixes only take effect later, and
the line says when instead: mods switched off go from the next start, and a modpack's
sounds come out when you leave the map. A server plugin, or game settings the
client can't read, can't be fixed from inside the game: the line says what to do at the next
start, and so can a changed tickrate. Cheats, a game speed or a setting that were outside the
rules earlier in the attempt are already set back, so their lines say the next attempt clears
them. Use **↑** and **↓** to pick a line, **Enter** to fix it, and **Close** (Esc) to leave.

With nothing left it says **Run · legal**: nothing in your setup stands in the way. The check is
about your setup only; the client itself is still waiting for the verifiers' approval, as the
check's bottom line says. The check closes on its own when a level starts from
the menus, or when the game resumes from the pause menu.

### Before a run starts

![The pre-run check holding a challenge mode start](images/guide-pre-run-check-start.png)

You don't have to remember to open it. In **Run** mode, when something is in the way, the check
comes up by itself before anything that could count starts: **Play** or **Continue** for a
challenge mode chamber, **Next chamber**, **Select chamber** in the pause menu, **Restart** (the
key, the pause menu's or the run-finished panel's), and **Play** or **Continue** on the Fullgame
screen. The start waits behind it. Fix what you can, then:

- **Play anyway** (or **Play** once everything is fixed) starts it. Whatever is left shows on
  the run's badge, as before.
- **Cancel** (Esc) doesn't start anything.

It only asks once for the same problems: after **Play anyway**, restarts and later starts with
the same problems go straight ahead. It asks again when the problems change, or when they come
back after a start that had none. A restart in the middle of a chamber pauses the game while
the check is up, and lets it run again when you choose. Starts in **Practice** mode, and starts
with nothing in the way, never stop here.

Something that was only on earlier in the attempt or run (cheats, a changed game speed, a setting
outside the rules) doesn't stop a start that begins a new one, such as **Restart**, because that
start clears it. **Continue** on the Fullgame screen in the middle of a run goes on with the same
run, so there the check still comes up.

## Which attempts count

An attempt is saved, counts as a PB and may be submitted only when the badge had none of these at
any point from its start to its end: Practice mode, cheats, a changed timescale, an unknown game
setup, unverified plugins, unverified native mods, a development command or a setting outside the rules. Fullgame runs work the same way: a run that had one
of them isn't saved, so it never becomes your PB or sets a gold.
The **run-finished panel** says "Saved" or "Not saved", with the reason. A run that doesn't count
is also held back from the game's own leaderboard upload, and the panel says "Not submitted to the
boards".

"Fixes not verified" doesn't stop an attempt counting. It only tells verifiers and you that part
of the client is waiting for approval.

## What is what

Every feature has a status. This is the table the client works from.

### Allowed in a run

The timer, splits and comparisons, the fullgame timer, autosplitter and load removal, split
triggers, auto demos, the HUD, the ghost and auto-restart, the coop link and lobby, the
leaderboards, the client's own menus, loading screen and console, and keeping your field of view
through loads. The game's own challenge mode popups are hidden, the game's coop score panel is
hidden, the game's own challenge mode timer panel is hidden unless you turn it on, SourceAutoRecord's sync chat lines are kept out of the chat, the game's background
workshop downloads are paused while the client runs, a portal gun that went missing in single
player comes back when the level starts, a coop host (blue) sends heavy props to the partner all
the time so they don't arrive in one stalling burst. **Keep partner when Steam fails**
(*Settings > Coop > Partner*, on by default) keeps a coop partner connected when the connection
to Steam fails or Steam answers too late; a partner who isn't logged on to Steam is still dropped. **Render scale** and **Intensity** (*Settings > Video*) are allowed at
any value, like **Brightness**. **Full speed in the background** (*Settings > Performance > Game fixes*) is allowed
too: it only keeps the game at full speed while its window isn't focused. None of these change
gameplay.

Above 1000 fps the stock game counts every frame as at least a millisecond, so game time and
physics run ahead of real time. The client takes that floor out while a level runs, so game time
follows real time at any frame rate; below 1000 fps nothing changes. It is on by default, is
**Real frame time above 1000 fps** in *Settings > Performance > Game fixes*, and is allowed in runs on or
off.

Every row on *Settings > Performance* is allowed too, on or off:

- **Speed**: **Faster rendering**, **Faster loads**, **Mouse on its own thread**, **Newer DXVK**,
  **Shadow refresh rate**, **Partner view rate**, **Render queue depth** and **Fewer controller
  probes**.
- **Game fixes**: **No small angle decay**, **No minor angle decay**, **Real frame time above 1000
  fps** and **Full speed in the background**.
- **Video > Frame rate & latency**: **Low latency** and **Steadier frame limiter**.

**NVIDIA Reflex** and **AMD Anti-Lag 2** (*Settings > Video > Frame rate & latency*) are allowed at any value.
These rows change when a frame starts or how fast it is drawn, never game time: each was measured
against wall time ([the verification pass](https://github.com/aIIison/client/blob/main/docs/verification.md)).
The shadow, flashlight, occlusion, frame limiter, loading and render-queue fixes and **Newer DXVK**
were approved by verifiers on conditions the client meets: Run mode counts **Shadow refresh
rate** and **Partner view rate** as off below 30 a second, and **Faster rendering**'s in-world
screen fix acts only in the coop hub. The client counts **Low latency**, **Mouse on its own
thread**, **NVIDIA Reflex** and **AMD Anti-Lag 2** as allowed on that same proof; like the rest of
the client, they wait for the verifiers' approval. The **All performance fixes** switch turns the
first four sections off or on at once.

### Modpacks in Run mode

**Modpacks** are files mounted over the game's (see [Mods and modpacks](Mods-and-modpacks#modpacks)).
Any modpack loads in Practice and in Run mode. A modpack leaves the run verified only if:

- the speedrun moderators approved it, by its exact files (changing, adding or removing any file
  means it is no longer the approved modpack; none is approved yet), or
- every file it holds, loose or inside any of its VPKs, is a `.vtf` texture at a path on the
  rules' [allowed texture list](https://rules.portal2.sr/textures/), such as the portal gun's,
  the cubes' or the buttons'.

Anything else, even one texture that isn't on the list or one `.vmt`, model, sound or collision
file, needs the moderators' approval for the whole modpack. A modpack with a collision file (`.phy`) never loads in Run mode, approved or not. Any other such modpack stays loaded in Run
mode, and while it is the badge reads **Run · unverified modpack**. The pre-run check names it
with a **Turn it off** button. The run can still be finished and submitted, and the boards show it
as unverified. Allowed modpacks leave the badge as it is, and your demos record every modpack that
was loaded.

A stock setup's badge reads **Run · legal**.
The badge is about your setup: the client itself isn't approved for submissions to the boards yet.

### Practice only: off in Run mode

Savestates, bookmarks and teleports, noclip, timescale, segment loops, custom EHM (the **Set slot
serial** key), the trigger view and the trigger editor. In Run mode their keys and buttons
do nothing but say they work in Practice mode only, and the *Session settings* panel hides their
sections.

**Funnel into portals** (the game's help into a portal you walk toward) is on in Run mode in a
fullgame run, where its row is locked. In a challenge mode run you may switch it off, and the run
stays legal; the demo's signed data records it as allowed there. Practice mode can always switch it
off.

### Mods

The client's own mods (the built-in LiveSplit mod) are fine as long as they are exactly what the
client shipped; the client checks their contents. Any other native mod, or a changed copy of a
built-in one, turns the badge to "Run · unverified mods" unless verifiers approve it later, and no
attempt counts while it is loaded.

A **content mod** can't change gameplay, but it can change what you and a verifier see. It leaves the
run verified only if it is on the client's approved list, by its exact files: change, add or remove a
file and it is no longer the approved one. Any other content mod stays loaded and turns the badge to
"Run · unverified mods" too, also when it was loaded in Practice before you switched to Run. The run
still counts and is submitted, shown as unverified. Your demos record every content mod that was
loaded and where its HUD elements were.

A mod that declares itself practice only is off in Run mode. See [Mods and
modpacks](Mods-and-modpacks).

## Demos carry the proof

Every recorded demo holds verification data: the client's version and mode, the run badge's
status, every loaded library with a fingerprint of its file, the settings and their changes, game
file checksums and the timer's events. It uses the format the speedrun moderators set for every
tool that writes into demos, so verifiers check it with their own validator. The client signs
each demo file, so an edited demo shows as "Invalid (edited after signing)"; a demo from a build
of your own says "Development build" and doesn't count as signed. The Demos screen shows both for
each demo ([Demos](Demos-and-the-demo-viewer#verification)).

## Runs follow the speedrun rules

Run mode allows what the main game's speedrun rules allow, no more:

- The fullgame timer counts exactly the ticks the run's demos hold, so a run's time is its demos'
  time.
- The only saves offered for a run are the approved Vault and Container Ride saves that come with
  the client ([Fullgame](Fullgame)). You can't import your own.
- Coop runs are timed per level, and the rules ask for a full coop progress reset before an online
  run; the lobby has a button for it ([Coop](Coop)).
