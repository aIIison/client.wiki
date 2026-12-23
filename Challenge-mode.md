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

**The panel on the right** shows the selected chamber. Its two tabs are below; it reopens on
the one you had open, and the browser on the chamber you were last on:

- **Your runs**: everything about your own runs on one page, which scrolls when it doesn't fit.
  At the top are your personal best, the world record, your gap to it and your board rank. Under
  them come a chart of your last 16 finished attempts with their median, this session's attempts
  and the segments you reset in most. Then **All attempts**, every attempt this client has kept of
  the chamber: **Attempts**, **Finished** and **Finish rate** count run and practice attempts
  alike. **Median** is the median of your last 64 finished runs (at most) and **Best time** your
  best finished run, both from Run mode only. **Where attempts end** shows each reset attempt by
  the split it was heading for, with a bar, the count and its share; the segment you reset in most
  is highlighted. A chamber without splits has no such list. Last comes your PB history: your
  personal bests, newest first, from the boards and from this client.
- **Board**: the chamber's leaderboard. On this tab your PB, the world record,
  your gap and your rank sit on one line at the top, so more of the board fits. The list scrolls
  through the whole board and opens on your place; **My PB** and **WR** jump to your run and to the
  top. Each row has **Compare** (make this run
  what your splits compare against, see [Timer, splits, comparisons and the
  ghost](Timer,-splits,-comparisons-and-the-ghost)), **Watch** (play its demo, see [Demos](Demos-and-the-demo-viewer)) and **Video**
  (opens its page in your browser). A coop run shows both players side by side, Atlas in blue and
  P-body in orange, each with their own **Watch** (the demo from their side), **Video** (when that
  player uploaded one) and **Practice with this partner**, and the run's one **Compare** beside its
  time. On older runs, where the boards don't know who hosted, the players have no colour.
  **Practice with this partner** makes that run the one your splits compare against and starts the
  chamber in Solo Co-op with that player as your recorded partner, you as the other robot (see
  [Practice mode](Practice-mode)). On an older run the client first downloads that player's demo
  to find out which robot they were, then starts.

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

- **Play** (Enter) starts the chamber in Run mode, whichever mode you were in. For a coop chamber it opens the
  [coop lobby](Coop) to invite a partner.
- **Practice** (P) starts the chamber in [Practice mode](Practice-mode).
- **Watch PB demo** (W) plays your best run's demo: the one on the boards when that run is faster than
  the PB on this computer, which is downloaded first, else the one on this computer. The demo's title
  says which. Offline, you get the one on this computer.

Keys: the up and down arrows pick a chamber, left and right change the chapter, **1** to **4**
switch the panel's tabs, **B** opens the board, **G** toggles the ghost, **C** switches between
vs PB and vs WR, **Ctrl+F** jumps to the search box and **Esc** goes back.

**Tab** walks through the panel: the board (on the Board tab), then **Compare against** and
the three switches; **Shift+Tab** goes back. The one you are on has a blue outline. Up and down move
between them and through every run on the board, left and right change it (the comparison, a switch, or which button of a board row),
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

A run ends at the end flags. The few single player chambers without flags end when you leave the level.

The game pauses when you finish. Your time, gap to PB, world record and board rank stay
at the top while you look at other chambers. Select the save status under the chamber name
or press **I** to see what happens to the submission and why a run didn't count.
See [What counts as a legal run](What-counts-as-a-legal-run).

- **Pick a chamber.** Choose a chapter above the list on the left: the single player chapters
  after a single player chamber, the coop courses after a coop chamber. Select a chamber to see
  its leaderboard, then choose **Play** or press **Enter** with the list focused. You can
  also double-click a chamber to start it.
- **Compare times.** Scroll the **Leaderboard** or jump to **My PB** or **WR**. Each gap
  is relative to your PB for the selected chamber. Steam friends have a small friend icon on their picture. Turn on
  **Friends only** to rank just you and your friends. **WR** returns to the full board.
  Use the demo icon to watch a demo and the play icon to open a video. In coop, each player has
  their own demo, video and **Practice with this partner**, which leaves the chamber and starts it
  in Solo Co-op with that player as your recorded partner.
- **Review the run.** **Splits** always shows the chamber you finished. Check your split
  times, golds, sum of best and PB history here. The table has four columns: **Split**,
  **Time**, **Compare** and **Delta**. **Compare against** next to
  the tabs picks what each split is measured against: **Personal best**, **Best segments**,
  **World record** or **Board run**. Each split then shows that comparison's time and your delta to
  it, in the timer's colours, and the line under the splits gives your gap to it. It starts at the
  comparison your timer uses; a pick here only changes this screen, not your setting. A split the
  comparison has no time for shows a dash. Compare against **Best segments** to see each split
  against your golds added up. After a practice attempt it shows no golds or sum of best.

The board opens around your PB by default, or at the top if you have no PB. Choose a different
**Leaderboard starting position** in [Settings > Demos & boards > Leaderboards](Settings#leaderboards).
The buttons on the finish screen only affect the current visit.

**R** restarts, **N** loads the next chamber, **W** plays your demo and **M** goes to the
main menu. **Esc** returns to the chamber. Use the arrow keys to move between and within
lists, **Space** to open the chapter picker (or **Compare against** while the Splits list is
selected), **Page Up** or **Page Down** to change chapters
and **Tab** to switch between Leaderboard and Splits. **Enter** restarts when the screen
opens, loads a selected chamber or plays the selected leaderboard demo.

After **Watch demo**, or a board demo, the end of the demo takes you to the screen you started
from: this chamber browser, or the [Practice screen](Practice-mode#starting-practice).

In coop, a guest sees "Your host's time", since the host's game times the chamber, and a line saying
the host picks the next chamber. **Restart** works for the guest too and restarts for both of you
([Coop](Coop#either-of-you-can-restart)).
