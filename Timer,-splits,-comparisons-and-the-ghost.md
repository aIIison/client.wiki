## The timer

In challenge mode the timer counts the game's own ticks, not wall-clock time, so a lag spike or a
slow load never changes your time. It starts and stops on its own. The switch is *Settings >
Timer & splits > Timer > Challenge mode timer*.

The **Timer** HUD element ([The HUD](The-HUD-and-the-HUD-editor)) shows the chamber's name with a **CM** tag, the
running time, your gap to the comparison (for example "vs PB 9.20"), and the chamber's splits.

In a fullgame run the **Fullgame timer** element shows the category, the time and the last split
against your PB, and the category's sum of best. How a fullgame run
is started and ended is in [Fullgame](Fullgame).

## Splits

A split is a named point inside a chamber, like "Entry" or "Button". The client takes them from
the community's split triggers for that map (and from your own, if you made some, see
[Practice mode](Practice-mode#trigger-view-and-trigger-editor)). While you play, each split shows
its time and how far ahead or behind the comparison you are at that point: **Delta** is your time
there minus the comparison's, and nothing else. A split you haven't reached yet has no delta; its
**Time** shows the comparison's time there, dimmed, as the time to beat. When the comparison has
split times, a split it never reached is left out until you reach it. The base sets update
once a day unless you turn that off (*Settings > Timer & splits > Custom splits > Update the community trigger
sets*). The switch for splitting at all is *Split triggers* in the same section.

Like in LiveSplit, the splits also show:

- **Golds**: a segment faster than your best one is a gold. Its delta turns gold and the row
  lights up for a moment. To race your golds, compare against **Best segments**: each split's
  time there is your best segments up to it added up. Golds are saved only from runs that count (see
  [What counts as a legal run](What-counts-as-a-legal-run)).
- **Sum of best**: your best segments added up, with this run's golds in it and the time from the
  last split to the finish. It shows a dash until every one of them has a best segment. The route is the chamber's split
  triggers, or your PB's splits when they have some the triggers don't.

The sum of best and the gold highlight each have their own switch in the HUD editor ([The HUD](The-HUD-and-the-HUD-editor)).

Neither shows in Practice mode: savestates, noclip and the other practice tools make a
segment's time meaningless, so a practice attempt never shows a gold or a
sum of best, and never saves a gold. The golds you already have stay. The mode an attempt starts
in decides for the whole attempt: switching mid-attempt changes it from the next one.

In coop, each player also gets a pill on the split's row with their own delta against the same
player in the comparison ([Coop](Coop#in-the-hud-and-the-finish-panel)).

With a recorded partner, the run-finished panel's **Splits** tab also lists the chamber's
**Meeting points** (its airlocks and the exit). Each shows your **Time** there, the **Recording**
runner's time there, and the **Delta** between them, coloured like a split's. The partner's waits
before each point show as pills under its name ("Portal 0.50"). During the chamber the same
deltas show on the HUD ([Coop](Coop#with-a-recorded-partner)).

![Meeting points on the Splits tab](images/partner-sync-finish.png)

The **Attempt** HUD element counts the attempt, your session best, your finished attempts and
the segments your resets happened in.

## Comparisons

*Compare against* decides what your splits and your final time are measured against. Set it in
the chamber browser or in *Settings > Timer & splits > Timer > Compare against*:

| Choice | What it is |
|---|---|
| **Personal best** | Your best run of the chamber |
| **Best segments** | Your best time for each split, added up |
| **World record** | The board's best run |
| **Board run** | A run you picked on the chamber's **Board** tab with **Compare** |

The comparison's name is shown on the timer ("vs PB", "WR" and so on). With **Board run**, the
Board tab says which run it is and how far its splits got. The golds on the run-finished panel are
splits where you beat your best segment. Your best segments start with the ones the first start
imported from your board runs (see [Challenge mode](Challenge-mode#your-times-from-the-boards)),
so **Best segments** and the sum of best work before you play a chamber here. After that, the
splits of your board PB count as best segments too wherever you have no faster one. A board run
recorded with older split triggers can miss a split; its time over two of your splits then
isn't a best segment.

A board run's splits (your board PB, the WR or a **Board run**) come from the boards when they
have splits of the same names. Otherwise, with split triggers that are all zones (such as your
own), they come from the run's demo: the times the run went through each zone.

In coop, the timer also shows your **Partner**'s delta on its own line, marked with your partner's
robot colour. Where the splits have no player pills, they get a **Partner** column beside your own
delta; with pills, those already hold your partner's delta, so the column stays away and the timer
keeps its solo width.

## The ghost

The ghost races the run your splits compare against. It is drawn in the world as your own player
model (Chell, or the robot you play in coop) without its textures: one flat, see-through colour,
with a short trail. The colour says which run it is: blue for your **PB**, gold for the **WR** and
mint for a **Board run**, and a small label with the same name floats above its head. It fades out
as you come close, so it never covers your view. If the game can't draw the model, the ghost is a
flat figure in the same colour with an outline instead. With
**Personal best** it is your own best run; with **World record** or
**Board run** it is that run, built from its demo. It stays that run through restarts and finishes,
until you pick another comparison.

- Switch it with **Ghost** in the chamber browser (or press **G** there), or *Settings > Timer & splits >
  Challenge mode > Ghost*. It starts off.
- It stands, runs, crouches and jumps as the run did. A ghost from a board run's demo only stands and
  runs, as demos don't say more.
- A ghost is saved from your PB attempt. A very long attempt keeps its first 30 minutes.
- In coop the ghost is always the robot you play: Atlas races Atlas's run and P-body P-body's. Each has
  its own saved ghost, and a board run uses the demo of the player who was that robot. Without one
  there is no ghost. Your PB time and splits are shared by both.
- The ghost follows the timer. If a run's demo started late, some way into the elevator, the ghost
  waits there until the timer catches up. It also races the run of a demo you watch.
- The ghost never changes your run. It is a drawing only.

![The three ghost colours and labels](images/guide-ghost-races.png)

## Auto-restart

*Settings > Timer & splits > Challenge mode > Restart behind PB pace* restarts the chamber once you fall
behind your PB's pace by the **Auto-restart margin** (0.5 seconds by default). It starts off.
