Challenge mode is the client's main feature: a chamber browser, a timer that counts the game's own
ticks, instant restart, automatic demos and a ghost of your PB.

## Your times from the boards

The first time the client starts with your Steam account, it reads what the boards already know of
you, so nothing starts empty: your personal best on every challenge mode chamber, each chamber's PB
history and, from your board runs that have splits, your best segments (golds). A short message
says when it starts and what came in. It runs in the background, a little at a time, and only reads
from the boards: nothing is ever sent to them. If the boards can't be reached, nothing is changed
and the next start tries again.

Imported times are marked as from the boards: the chamber browser says **From the boards** under
such a PB, and the PB history lists them with your local ones. A run you play that is faster still
becomes your PB and your gold, as always. To read your data from the boards again, for example
after a new PB on another computer, use **Import my times** in *Settings > Demos & boards > Leaderboards*.
Switching **Leaderboards** off stops an import that is running.

## The chamber browser

![The challenge mode browser](images/guide-challenge-mode.png)

Open it from the main menu with **Challenge mode**.

**Choosing a chamber.** The **Chapter** pills (1 to 9) and the **Coop** pills (1 to 6) switch the
list. The table shows each chamber's **#**, **Chamber** name, your **PB**, the world record
(**WR**), your **Gap** to it and your **Attempts**. Above the table, **Sum of PBs** adds up your
bests and **Completed** counts the chambers you have finished. Type in **Search chambers** to find
a chamber across every chapter.

The times of a chapter show together once the boards have answered, and stay as they are while you
look at them. Until then a dash stands in for each time and the panel says "Loading the board…". A
newer answer shows the next time you open the chapter.

**The panel on the right** shows the selected chamber. Its four tabs are:

- **Your runs**: your personal best, the world record, your gap to it and your board rank, a chart
  of your last 16 finished attempts with their median, this session's attempts and the segments
  you reset in most.
- **PB history**: your personal bests, newest first, from the boards and from this client.
- **Stats**: every attempt this client has kept of the chamber. **Attempts**, **Finished** and
  **Finish rate** count run and practice attempts alike. **Median** is the median of your last
  64 finished runs (at most) and **Best time** your best finished run, both from Run mode only.
  **Where attempts end** shows each reset attempt by the split it was heading for, with a bar,
  the count and its share; the segment you reset in most is highlighted. A chamber without splits
  has no such list.
- **Board**: the chamber's leaderboard. On this tab and on **Stats** your PB, the world record,
  your gap and your rank sit on one line at the top, so more of the board fits. Each row has **Compare** (make this run
  what your splits compare against, see [Timer, splits, comparisons and the
  ghost](Timer,-splits,-comparisons-and-the-ghost)), **Watch** (play its demo, see [Demos](Demos-and-the-demo-viewer)) and **Video**
  (opens its page in your browser). A coop run shows both players, Atlas in blue above P-body in
  orange, each with a **Watch** for the demo from their side; on older runs, where the boards don't
  know who hosted, they have no colour. With a recorded partner on (Settings, Client, Practice), a coop
  run with a demo also has **Practice with this partner**: it makes that run the one your splits
  compare against and starts the chamber in Solo Co-op with its partner (see [Practice
  mode](Practice-mode)).

  ![A coop board with Practice with this partner](images/guide-board-practice-partner.png)
 A download shows its progress with a **Cancel** button. The
  tab only appears when the boards know the chamber.

Under every tab, just above **Play**, are the run settings, always in view:

| Setting | What it does |
|---|---|
| **Compare against** | What your splits are measured against. **vs PB** and **vs WR** switch in one click; the list next to them has every choice |
| **Ghost** | Race the run your splits compare against |
| **Auto-restart when behind** | Restarts once you fall behind PB pace |
| **Record demo** | Saves every attempt, keeps PBs forever |

They are the same switches as in *Settings* (*Timer & splits* and *Demos & boards*) ("Ghost", "Restart behind PB pace", "Auto demos",
"Compare against").

**Buttons.**

- **Play** (Enter) starts the chamber in the current mode. For a coop chamber it opens the
  [coop lobby](Coop) to invite a partner.
- **Practice** (P) starts the chamber in [Practice mode](Practice-mode).
- **Watch PB demo** (W) plays your best run's demo: the one on the boards when that run is faster than
  the PB on this computer, which is downloaded first, else the one on this computer. The demo's title
  says which. Offline, you get the one on this computer.

Keys: the up and down arrows pick a chamber, left and right change the chapter, **1** to **4**
switch the panel's tabs, **B** opens the board, **G** toggles the ghost, **C** switches between
vs PB and vs WR, **Ctrl+F** jumps to the search box and **Esc** goes back.

**Tab** walks through the panel: the board's rows (on the Board tab), then **Compare against** and
the three switches; **Shift+Tab** goes back. The one you are on has a blue outline. Up and down move
between them, left and right change it (the comparison, a switch, or which button of a board row),
Enter or Space selects, and Esc leaves the panel. The hints at the bottom of the screen show these
keys while you are in the panel.

## Playing a chamber

The timer starts and stops by itself, from the game's ticks. Press your **Restart** key
(Controls > Run; R by default) for an instant new attempt, or use **Restart chamber** in the
[pause menu](The-menus#pause-menu). Every attempt records a demo while **Auto demos** is on; your
PBs are kept forever.

If **Restart behind PB pace** is on, the client restarts for you once you are behind your PB by the
**Auto-restart margin** (0.5 seconds by default, set in *Settings > Timer & splits > Challenge mode*).

## When you finish

![The run-finished screen](images/guide-run-finished.png)

The client's own run-finished screen replaces the game's scoreboard. It is one window with three
columns and an action bar, and the game is paused behind it.

The header names the chamber, says whether the run was **Saved**, or **Not saved** with the reason
and what to change so the next one counts (for example "Turn off sv_cheats"; see
[What counts as a legal run](What-counts-as-a-legal-run)), and what happens with the boards, for
example "The game submits it to the boards". The client holds back the game's own submission for a
run that doesn't count.

- **Level select** (left): the chapter tabs and the chapter's chambers with your PB and gap to the
  world record. The chamber you just ran is marked. Pick any chamber and press Enter to load it
  without going through the main menu.
- **Run summary** (middle): your **Final time**, with a **New PB** tag when you beat your best, your
  **Gap to PB** and **PB** (**Previous PB** after a new PB), **Sum of best**, the **World record**,
  your **Gap to WR** and **Board rank**, each split with its time, your gold for it and the possible
  time save (a split where you beat your best segment lights up as the screen opens), the **Golds**
  count and, in a practice run with a recorded partner, how long it waited for you.
- **Board** (right): **Top** shows the first places and **Around me** puts this run at its rank among
  its neighbours. A row with a demo has a play icon: pick it and press Enter to watch. Under it a
  small chart of your PB history for the chamber, each bar labelled with its time and the newest in
  blue. With no board data the column says why and the rest still works.

For a run that isn't saved, the gaps and the rank are greyed out: they show how the run went, but
nothing changes.

Buttons: **Restart** (R), **Next** with the next chamber's name, for example **Next: Smooth Jazz**
(N), **Watch my demo** (W) and **Main menu** (M). Left and right move between the columns, up and
down within one, Page Up and Page Down change the chapter, Tab switches the board between Top and
Around me, and Enter acts on the focused column: it restarts from the run summary (so Enter-mashing
still restarts), loads the chamber in the level select and watches the demo of a board row. Esc
closes the screen and takes you back to the chamber. At 1280 pixels wide and below the board is a tab
next to the run summary and the level select shows names and PBs only.

After **Watch my demo**, or a board demo, the end of the demo takes you to the screen you started
from: this chamber browser, or the [Practice screen](Practice-mode#starting-practice).

In coop, a guest sees "Your host's time", since the host's game times the chamber, and a line saying
the host picks the next chamber. **Restart** works for the guest too and restarts for both of you
([Coop](Coop#either-of-you-can-restart)).
