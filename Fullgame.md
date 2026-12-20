![The Full game screen](images/guide-fullgame.png)

The **Full game** screen (main menu) times full game, chapter and course runs. It splits on map
changes and removes load time, so your time is the game's own: the time its demos hold.

## Choosing a category

The three tabs **Full game**, **Chapters** and **Courses** switch the list (Left and Right arrows).
Pick a category with the up and down arrows. Each row shows your PB or "No PB yet".

| Tab | Categories |
|---|---|
| **Full game** | **Single Player: No SLA**, **Cooperative: All Main Courses**, **Cooperative: Any%**, **Cooperative: All Courses**, **Solo Co-op** |
| **Chapters** | **Chapter 1: The Courtesy Call** to **Chapter 9: The Part Where He Kills You** |
| **Courses** | **Course 1: Team Building** to **Course 6: Art Therapy**, and the **Solo Co-op Course 1** to **6** versions |

*Settings > Timer & splits > Fullgame > Experimental categories* adds **Single Player: SLA** and the
**Chapter 1 SLA** to **Chapter 9 SLA** categories. SLA times menuing, and the client's own menu
makes those times differ from the stock game's.

The selected category has one card, laid out like a chamber's on the
[challenge mode screen](Challenge-mode): its name, the **Your runs** and **Board** tabs, the
**Start** choice, and **Play**, **Practice** and **Continue** at the bottom whichever tab is open.

**Your runs** shows your **Personal best**, **Sum of best** and **Attempts**, then the category's
attempt stats under **All attempts**: **Attempts**, **Finished**, **Finish rate**, the **Median**
of your last 64 finished runs (at most), your **Best time** and **Where attempts end**: your reset
runs by the chapter split they were heading for, with the one you reset in most highlighted.
They follow the category you pick. A chapter's stats are those of the setups it starts with now,
like its PB.

## Starting a run

**Play** (Enter) starts the category in Run mode, whichever mode you were in, and **Practice** (P)
in Practice mode. **Continue** (C) loads the game's newest save and keeps the mode you are in. The
line above the buttons names that save ("Quicksave", "Autosave" or the save's file name) and how
old it is.

### The start, and the bundled saves

For **Single Player** full game and chapter 1, the **Start** switch picks how the run begins (Tab
goes to the next start the client has):

| Start | What it is |
|---|---|
| **New game** | A fresh new game |
| **Container Ride save** | The approved Container Ride save, with the time the rules give it |
| **Vault save** | The approved Vault save, with the time the rules give it |

The two saves are the ones published in speedrun.com's Portal 2 resources. They come with the
client (in its `saves` folder) and are checked when it is installed. There is no way to import
your own save or make one, and no download button. If a save's file is missing (a build without
them), its button is greyed out and a note says "The Vault save is missing from this client:
reinstall it to add it", or the same for the Container Ride.

The same choice is in *Settings > Timer & splits > Fullgame > Single player start*, and the category is in
*Settings > Timer & splits > Fullgame > Category*.

### Chapter runs

A chapter run from chapter 2 on starts the way that chapter starts in the middle of a full game
run, as speedrun.com's board variables have it. Two rows in *Settings > Timer & splits > Fullgame*,
both on by default, set this up:

- **Chapter runs start with betsrighter**: in chapters 2 to 9 the player takes no damage.
- **Chapter 9 starts with crouch fly**: chapter 9 starts with the funnel crouch fly carried over
  from Repulsion Polarity.

### Coop categories

An online coop category needs a partner. **Play** on one opens the [coop lobby](Coop) for a
campaign run, with a **Reset progress** step, since the rules ask for a full coop progress reset
before an online run. **Solo Co-op** runs are listed, but can't be started from the client yet: the
screen says "Solo Co-op runs can't start from the client yet."

## The Board tab

![The Board tab on Cooperative: All Main Courses](images/guide-fullgame-board.png)

A category speedrun.com has a full game board for (**Single Player: No SLA** and **SLA**, the
three **Cooperative** categories and **Solo Co-op**) has a **Board** tab on its card (B). Your PB,
sum of best and attempts fold into one line above the board's runs: place, runners, time, date,
and on the right each run's buttons. Esc goes back to **Your runs**.

The board shows its first 100 runs, and the rest come in as you scroll: near the end of the list the
next 100 load, with a "Loading more runs…" line under the last run, until the whole board is there.
If a part can't load, that line says so with a **Retry** button.

![The next runs loading under the board's first 100](images/guide-fullgame-board-more.png)

| Button | What it does |
|---|---|
| **Watch the run's demos** | Downloads the demos the run links (Google Drive, Dropbox or MediaFire) and plays them in order. The screen comes back on the board when they end or you leave them |
| **Video** | Opens the run's video in your browser |
| **The run on speedrun.com** | Opens the run's page |

A run whose demos can't be watched says why on its row: "No demos linked", or "Demos on a site
the client can't fetch" when they're on another host. While demos download, a bar shows how far
along they are; **Cancel** (Esc) stops it. The board comes from speedrun.com, and the client keeps
the last one it loaded, so without a connection the tab shows that one and says how old it is.
Watching a run is allowed in Run and Practice mode, like the challenge mode boards.

## Timing

- The fullgame timer counts the game's ticks from the start rule, on map changes, and **Load
  removal** pauses it while the game loads. Both can be switched off in Settings (**Fullgame
  autosplitter**, **Load removal**).
- Pausing doesn't add time, except on **Wakeup** (sp_a1_wakeup) in a single player run: the rules
  time a pause there, so the timer counts it too. `p2sr_status` and the client's log show those
  paused ticks for verifiers.
- **Split per chapter** splits once per chapter, not on every map change.
- Chapter runs time from the chapter's first map to its last map's end. Coop levels are timed
  from the moment the players get their screens back to the transition.
- The **Fullgame timer** element of the [HUD](The-HUD-and-the-HUD-editor) shows the category, time and last split
  against your PB, its possible time save (gold and lit up for a moment when it beats your best
  segment), and the category's sum of best.

## LiveSplit

The built-in LiveSplit mod sends your challenge mode and fullgame times to LiveSplit or LiveSplit
One. See [Mods and modpacks](Mods-and-modpacks).

### Importing your LiveSplit splits

Coming from LiveSplit? Bring your fullgame, chapter and course history along: in *Settings >
General > Import*, the **Import LiveSplit splits** row's **Import…** button opens the review (the
main menu offers it once on the first start too, see [Moving from SAR](Moving-from-SAR)). Bring
your files in one of two ways:

- **Choose files…** opens your system's file dialog; pick one or more `.lss` splits files.
- **Find LiveSplit's files** reads the list of splits LiveSplit opened lately and brings in its
  Portal 2 ones. The first time, show it LiveSplit's `settings.cfg` in LiveSplit's folder; the
  client remembers the folder. LiveSplit's files are only read, never changed.

Each file gets its own page, with a tab per file when there are several:

![The LiveSplit import's review](images/guide-livesplit-import.png)

- The **category** is guessed from the file's category name, its speedrun.com variables and its
  segments, chapter and course categories included (a file that says Betsrighter or Fly goes to
  that chapter setup); change it if it's wrong. **Splits per chapter** switches between one
  split per map and one per chapter. **Leave this file out** takes a file off the review.
- Each segment shows its PB split and best segment, and the split it lands on. Segments are
  matched by name (map and chapter names, common short names); LiveSplit's subsplit marks are left out and each section's name shows above its first segment, and a skipped segment's time counts in the next split and by order when
  the counts are the same. Change any segment's split, or set it to **Skip**.
- **History** says what the file's attempts bring: how many, how many were reset and finished,
  in how many sessions and over which dates. Attempts LiveSplit only counted, without a date,
  add to the attempt count only. LiveSplit's other comparisons (such as Best Split Times) are
  named as not imported: the client compares with your PB and golds.
- When your splits start at a different time than the client's start (for example a Vault save
  start against a new game), a warning says so. Times are imported as they are.
- **Import** (**Import all** with several files) brings in each file's PB and its splits, your
  best segments, your finished runs as PB history and every attempt with where it was reset, so
  the stats' reset map, median and attempt counts include them. A long history is built
  in the background with a progress bar. Game Time is used when the file has it, Real Time
  otherwise.

Your own times are never replaced by slower ones: the faster PB and the faster best segment of
each split count. An attempt you also played with the client running is counted once. Importing
the same category again replaces the earlier import. The row's **Undo** button removes every
LiveSplit import, its attempts included, and leaves your own runs as they were. Individual
level categories aren't imported.
