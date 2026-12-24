Coming from SourceAutoRecord (SAR) and LiveSplit? The client can bring your setup and your times
over, so you don't start from nothing: your binds, settings and split triggers from SAR or
srconfigs, and your fullgame PBs, golds and every attempt from your LiveSplit splits files. Both imports show every
change before anything happens, and both can be undone.

## Where to find the imports

**On the first start.** Once your times have come in from the boards, the main menu shows a
card once: **Import SAR setup** (only when the client finds a SAR setup in Portal 2's `cfg`
folder), **Import LiveSplit splits** and **Not now**. **Esc** is the same as **Not now**. The card
doesn't come back, so if you skip it, use Settings.

![The first start's import card on the main menu](images/guide-import-offer.png)

**Any time later.** Both imports are on *Settings > Import*, one row each. **Import…**
starts the import. **Undo** shows only while there is an import to undo, and the note under the
row says when it was imported, in your local time.

| Row | What it does |
|---|---|
| **SourceAutoRecord or srconfigs** | **Import…** opens the review of your SAR setup; **Undo** puts everything the import changed back |
| **LiveSplit** | **Import…** opens the review, where you choose `.lss` files or find the ones LiveSplit opened lately; **Undo** takes every LiveSplit import out again |

![The Import page](images/settings-import.png)

## The SAR setup

The client reads Portal 2's `cfg` folder: `autoexec.cfg` and the files it runs (listed under
it), other files that use SAR's commands, and srconfigs if you use it. Each file has a switch, and
**Add file…** takes one more that you run yourself. Your cfg files are only read, never changed.
The review lists every change before you press **Apply**:

![The SAR setup import's review](images/settings-sar-import.png)

**Going through a big setup**

- **Search** (the field at the top, or **Ctrl+F**) filters every section at once: files, key
  binds, settings, custom actions, trigger sets, values by place and skipped lines. It finds a key, its
  old or new bind, a setting's name or a file name. Matches are marked and each section's heading
  counts them ("3 of 12"). **Esc** empties the search, a second **Esc** closes the review.
- **Sections fold**: click a heading (or its arrow) to fold or open it; the review remembers it
  until you quit. **Skipped** starts folded.
- **Files sit under the file that runs them**, as deep as your `exec` lines go. A file that runs
  others has an arrow and, when folded, says how many files it holds. Files under the first level
  start folded; while you search, the ones holding a match open by themselves.
- **Where each line comes from**: every bind, setting, action, rule and skipped line names its
  file and line (`binds.cfg:12`); point at it to see that line of your cfg.
- **Leave single lines out**: each bind, setting, custom action, trigger set and value by place has
  its own switch. The counts at the bottom follow. A key that starts a custom action you leave
  out is left out with it.
- **Keyboard**: **Up** and **Down** move, **Space** switches the line or folds the heading,
  **Left** and **Right** fold, **Enter** applies.

![Searching the review for "fov"](images/settings-sar-import-search.png)

![A key, two settings and a custom action switched off](images/settings-sar-import-off.png)
**What comes over**

- **Key binds** become the client's own: a toggle alias switches the matching Settings row, a
  +/- pair holds it, a value flip switches between two values, and scroll redirects or binds that
  do several things become [custom actions](Custom-actions). A bind that only works in challenge
  mode gets that row's value in challenge mode. Other game binds stay as they are.
- **Commands the client has its own for**: a key that restarts the level (`restart_level`, `do_reset`,
  `restart`, on its own or in an alias) becomes **Restart**. `sar_teleport_setpos` and `sar_teleport`
  become **Save bookmark** and **Load bookmark**, `sar_chat` becomes **Chat**, a toggle of
  `in_forceuser` becomes **Switch robot**, and a toggle of `host_timescale` between 1 and another speed
  becomes **Timescale** with that speed.
- **Settings**: every SAR setting the client has a row for, with its value:

  | SAR | Client |
  |---|---|
  | `sar_force_fov` | Video > View: Field of view (the number, kept from 45 to 140) |
  | `sar_force_viewmodel_fov` | Video > View: Portal gun field of view (kept from 40 to 90) |
  | `sar_prevent_ehm`, `sar_frametime_uncap`, `sar_disable_no_focus_sleep`, `sar_prevent_steam_logon_disconnect` | Session settings > Entity handles (EHM): Prevent EHM; Performance > Game fixes: Real frame time above 1000 fps, Full speed in the background; Coop > Partner: Keep partner when Steam fails |
  | `sar_disable_weapon_sway`, `sar_disable_viewmodel_shadows` | Video > View: No weapon sway; Video > Graphics quality: No shadows on the portal gun |
  | `sar_fast_load_preset`, `sar_loads_uncap` | Performance > Speed: Faster loads |
  | `sar_autorecord` | Demos & boards > Demos: Record every attempt |
  | `sar_demo_blacklist_all` | Demos & boards > Demos: Block demo commands (All commands) |

  SAR's HUD settings (`sar_hud_*`, `sar_ihud`, `sar_sr_hud`, `sar_strafesync`) don't come over:
  the skipped line names the client's element to show in the HUD editor instead (Position,
  Velocity, Inputs, Timer, Strafe sync and so on). SAR's crosshair and portal indicator settings
  don't come over either: set up your own in *HUD & crosshair > Crosshair*.
- **Trigger sets**: your `sar_speedrun_cc` splits, on the [Split triggers page](Settings#split-triggers).
- **Changed by place**: settings your `sar_on_load` lines change only on some maps or in some
  places (coop, challenge mode, ...) become that setting's
  [values by place](Settings#a-rows-menu-values-by-place-and-its-keys): it has that value there and
  its own value elsewhere. A switch your setup turns on only there is off elsewhere. The FPS cap
  and the fields of view come over the same way, on their Video page rows. An srconfigs category
  becomes its place: `sp_cm` and `coop_cm` are challenge mode, `fullgame` and `anypc` are single
  player's full game, and `amc`, `ac` and `solocoop` are coop's full game. A rule for another
  game option, or one that runs game commands, is skipped with the reason.
- **Binds that work in one place**: a key behind srconfigs' `cm_only`, `non_cm_only` or `cat_only`
  becomes a custom action that works only there, such as a crouch key for challenge mode. What
  can't be limited to a place is listed under what is skipped.

**Viewsnaps.** srconfigs' viewsnap routes are built into the client: turn on
[Viewsnaps](Viewsnaps) and bind **Arm next snap**, **Previous snap** and **Reset mouse**. Your
`viewsnap` binds and `sar_dpi_scale` are not imported yet.

**What is skipped, and why**

Each skipped line says why. The common reasons:

- The client has nothing like the SAR command or setting (ghost servers, SAR events the client
  has no rule for, commands that run as the game quits).
- A bind does more than a client bind can: it runs game commands on and off, holds several game
  actions (the rules allow one per key press), or cycles through more than two states.
- srconfigs' own setup (category detection, toasts, ghost servers, demo names): the client does
  what runs need of these itself.
- A condition or an exec the client can't follow, or a file that isn't there.
- `sar_load_delay`: the client's Load delay is set for each coop session, in *Session settings >
  Coop*, and never saved, so the import leaves it.

When your cfg files bind those keys again (at every start, or when you run one by hand), the
client puts your imported binds back, so you don't need to edit them. A key you change yourself
afterwards stays as you set it.

**Undo** on the **SourceAutoRecord or srconfigs** row puts your binds, settings, custom actions and
trigger sets back as they were before the import, and the values by place it added with them.

## LiveSplit splits

Choose one or more `.lss` files, or press **Find LiveSplit's files** to bring in the Portal 2
splits LiveSplit opened lately (show it LiveSplit's `settings.cfg` once). Each file gets a page
that shows which category it is and how each segment lands on the client's splits; change the
category or any segment if the guess is wrong. **Import** brings in your PB and its splits, your
best segments, your finished runs as PB history and every attempt with where it was reset, in
sessions, so your reset statistics start with your whole history.
[Fullgame](Fullgame#importing-your-livesplit-splits) has the details.

- Your own times are never replaced by slower ones: the faster PB and the faster best segment
  count.
- Individual level categories aren't imported: the client has no place for them.
- **Undo** on the **LiveSplit** row takes every LiveSplit import out; your own runs
  stay.

## Your times from the boards

Your challenge mode PBs, PB history and golds come from the boards by themselves on the first
start, and **Import…** on the **Leaderboards** row (*Settings > Import > Your times*) reads them again
([Challenge mode](Challenge-mode#your-times-from-the-boards)).
