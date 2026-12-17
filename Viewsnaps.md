> Viewsnaps are being tested and aren't in a release yet. This page describes them as they will
> ship.

A viewsnap turns one small mouse movement into an exact view change, for the precise portal shots
in about fifteen maps. From a view you can reach the same way every time (looking straight up or
down, or along a known direction), one count up and one count right lands the view exactly on the
shot. The client has srconfigs' routes built in, so you don't need SAR or its `viewsnap.cfg`.

The client never moves your view. It only changes your mouse settings for the snap; your own mouse
does the turning.

## Using them

1. Turn on **Viewsnaps** in [Settings](Settings#viewsnaps) (Practice, Viewsnaps).
2. Bind **Arm next snap**, **Previous snap** and **Reset mouse** on the [Controls](Controls) page
   (the **Viewsnaps** section).
3. On a map with a route, press **Arm next snap**. The hint on the HUD says which snap is armed
   ("Snap 1 of 2") and how to move, for example "1 up 1 right".
4. Look where the hint says (for example all the way up), then move the mouse slowly in that
   direction until the view jumps onto the shot. The mouse has to travel the **Count divider**'s
   counts before the game sees one, so you have time to stop.
5. Press **Arm next snap** for the next snap of the route. After the last one it puts your mouse
   back. **Reset mouse** puts it back at any time.

![The viewsnap hint on the HUD](images/viewsnap-hint.png)

While a snap is armed the client keeps your sensitivity, mouse yaw and mouse acceleration, and puts
them back when you press **Reset mouse**, turn Viewsnaps off or quit. If the game closes while a
snap is armed, they come back at the next start.

Viewsnaps need **Raw input** on (Controls, Mouse); with it off, **Arm next snap** says so and does
nothing. Mouse smoothing and zoom make a snap land a little off: arming warns you about them but
changes nothing.

## At a load

With **Arm the first snap at a load** on, a map's first snap is armed as the map loads, in Practice
mode and in challenge mode. A fullgame run never arms on its own (the rules allow automatic changes
of your mouse settings only there): press **Arm next snap**, which works in every run.

## Auto count divider

With **Auto count divider** on, each snap picks its own divider, separately for left-right and
up-down, so the snap lands after the same hand movement you would make to turn that far with your
own sensitivity. A 90 degree turn takes as much mouse travel as it always does; a direction the
snap doesn't turn moves as usual. Aiming between snaps is never divided and your sensitivity is
never changed. With it off, every snap uses the **Count divider**.

## Routes with a choice

Two maps have several routes. **Crazy Box route** (Easy, Hard, Challenge mode) and **Secret Panel
route** (Waffle, Pancake, Syrup) pick the one the map arms.

## Runs

Viewsnaps wait for the verifiers' approval. While the row is on, the run badge says a fix isn't
verified yet; times still count. See [What counts as a legal run](What-counts-as-a-legal-run).
Viewsnaps work on Windows for now.
