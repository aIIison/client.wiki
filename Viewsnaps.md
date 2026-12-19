> Viewsnaps are being tested and aren't in a release yet. This page describes them as they will
> ship.

A viewsnap turns one small mouse movement into an exact view change, for the precise portal shots
in about fifteen maps. From a view you can reach the same way every time (looking straight up or
down, or along a known direction), one count up and one count right lands the view exactly on the
shot. The client comes with the community's routes, converted from srconfigs (thanks to its
authors), so you don't need SAR or srconfigs: they work on every map that has one.

The client never moves your view. It only changes your mouse settings for the snap; your own mouse
does the turning.

## Using them

1. **Viewsnaps** and **Show the snap hint** are on by default; both are in Session settings (pause menu, Run section) and on the Settings page **Viewsnaps**: the same rows are in both places, with the count divider.
2. Bind **Arm next snap**, **Previous snap** and **Reset mouse** on the [Controls](Controls) page
   (the **Viewsnaps** section).
3. On a map with a route, press **Arm next snap**. With **Show the snap hint** on, the hint on the
   HUD, a card in the bottom left corner, says which snap is armed ("Snap" and "1 / 2") and, a row
   each, which way to move ("1 up 1 right"), the axis it locks and any warning. You can move it in
   the [HUD editor](The-HUD-and-the-HUD-editor).
4. Look where the hint says (for example all the way up), then move the mouse slowly in that
   direction until the view jumps onto the shot. The mouse has to travel the snap's count divider
   before the game sees one count, so you have time to stop. The client doesn't watch your mouse:
   it never says that a snap landed, the same as srconfigs.
5. Press **Arm next snap** for the next snap of the route yourself. After the last one it puts your
   mouse back. **Previous snap** goes back one, and **Reset mouse** puts your mouse back at any time.

![The viewsnap hint on the HUD](images/viewsnap-hint.png)

![Session settings with Viewsnaps on](images/session-settings-viewsnaps.png)

While a snap is armed the client keeps your sensitivity, mouse yaw, mouse acceleration and **Raw
input** exactly as you had them (0.76 comes back as 0.76), and puts them back when you press **Reset mouse**, turn
Viewsnaps off or quit. Restarting the map or
resetting the run (a restart, an auto restart, loading the run's start) does the same at once: the
snap is disarmed and your own mouse values are back. If the game closes while a
snap is armed, they come back at the next start.

A snap turns **Raw input** (Controls, Mouse) on while it is armed, because the count divider works
on the raw mouse; **Reset mouse** puts your own setting back. Mouse smoothing and zoom make a snap land a little off: the hint names them in a short
line while a snap is armed, but nothing changes them.

## At a load

With Viewsnaps and **Arm at a challenge mode load** on (both on by default), a challenge mode map's
first snap is armed as the map loads (the rules allow automatic changes of your mouse settings at a
load only there). Turn that row off to arm it yourself. Nothing else arms at a load, in Practice
mode or a fullgame run: press **Arm next snap**, which works in every run.

## Mini-snaps

Some snaps are **mini-snaps** (Repulsion Intro's seamshot, Secret Panel's Pancake and Waffle, Funnel
Maze). A mini-snap doesn't jump: it turns your view in small steps, as srconfigs' minisnap does (at
most 2 degrees up or down a step, the left-right steps in proportion), while your mouse moves at
your own speed, so you can keep moving and bunnyhopping. The hint says roughly
where to aim, for example "Mini-snap · about 20° up 95° right · keep moving": turn there by eye and
the view lands exactly on the angle for the next snap.

## Axis lock

A snap or mini-snap can lock an axis, as srconfigs' horizontal-only sensitivity does: **Yaw only**
turns only left and right and holds your pitch still, **Pitch only** turns only up and down and holds
your yaw. While such a snap is armed, the hint's **Lock** row says **Pitch locked** or **Yaw locked**.
A locked pitch turns only a ten-thousandth of the usual amount per step, with the count divider
slowing it further, so a stray movement up or down can't throw the angle off. The routes that come
with the client lock the axis a snap doesn't turn, as srconfigs does (a mini-snap leaves pitch free).

## Auto count divider

With **Auto count divider** on (the default), each snap picks its own divider, separately for left-right and
up-down, so the snap lands after the same hand movement you would make to turn that far with your
own sensitivity. A 90 degree turn takes as much mouse travel as it always does; a direction the
snap doesn't turn moves as usual. Aiming between snaps is never divided and your sensitivity is
never changed. The divider works like setting your mouse to a lower DPI (left-right and up-down
apart, as some mice allow): what counts is where your hand is, not how fast it got there, so the
same mouse movement always gives the same angle, and moving back to where you started turns you
back to exactly where you were (Crazy Box's 2 degree turns out and back land on 90 again). With it
off, every snap uses srconfigs' one divider for both directions: the **Count divider** row, which
shows only then, for a snap.

## Routes with a choice

Some maps have several routes: Crazy Box (Easy, Hard, Challenge mode), Secret Panel (Pancake, Syrup,
Waffle) and any map where you added a route. The choices are the map's routes themselves, so a route
you add shows up there too. Pick the one that arms there with **Use** on its row on the Settings page **Viewsnaps** or, for
the map you're on, with the map's row in Session settings; the client remembers it for each map, and until you pick one the first route of the map arms. A route choice from SAR
(srconfigs' Crazy Box or Secret Panel setting) comes over with [the SAR import](Moving-from-SAR). The route editor
is only for changing routes.

## The Viewsnaps page

The Settings page **Viewsnaps** is laid out like the [Triggers page](Settings#triggers-page): the
viewsnap rows first, then the routes of every map in two sub-sections, **Your routes** and **Base
routes**. A map uses your own routes when you have a file for it, else the base routes; the base
routes of a map you have your own for show as replaced. Each route shows under its map's name by its
own name (Pancake, Syrup) and where it is for (Orange, Challenge mode); **In use** marks the route
the map arms, or every route of one choice that arms in its own place (Blue and Orange, for example).
**Use** picks the route a map arms, **Edit**
opens the route editor on the map you are playing, and the reset button (**Revert to base**) deletes
only your file for the map, after a second press.

The base routes stay current on their own, as the community trigger sets do: once a day the client
checks [srconfigs](https://github.com/p2sr/srconfigs) for newer routes and, when there are some,
converts them and uses them from the next start. Your own routes are never changed. To keep the
routes that came with the client, turn off **Update the community viewsnap routes** on this page.

![The Viewsnaps page in Settings](images/viewsnaps-page.png)

## Your own routes

The route editor is a panel over the game, like the trigger editor's. Open it with **Edit viewsnaps**
on the **Practice tools** heading of Session settings (Practice mode, like **Edit triggers** on the
Trigger tools heading), with **Edit routes for this map** on the Settings page **Viewsnaps**, or
with the **Route editor** key on [Controls](Controls) (the **Viewsnaps** section). It works in Run mode as well as Practice mode. **Hide** or Escape closes it; **Move
left** and **Collapse** keep it out of the way.

The panel shows the routes of the map you're on, and nothing else. It works like the trigger
editor: a map uses the routes that come with the client until you change them. The line under the
title says which you see: **The base routes: an edit makes them your own**, or **Your own routes for
this map**. Change anything (or record a snap) and the map's routes become yours, all of them, saved
at once; from then on they replace the base routes for that map. **Reset to base** (a second press
confirms) throws your routes for the map away and the base routes come back. On a map without base
routes the button says **Delete all**.

Open a route with its edit button to rename it and change its snaps: where each starts and lands
(pitch and yaw), its kind (**Snap** or **Mini-snap**), its axis lock (**Both axes**, **Yaw only** or
**Pitch only**) and the hint the HUD shows. Every snap uses the **Auto count divider**, or the
**Count divider** row when that is off. **New route** adds an empty route for
the map, and the bin button deletes one (press it again to confirm).

Each snap has **Try snap**: it arms that snap at once and hides the panel, so you can test it
without starting the route again. On a map with no route, the panel only offers **New route** and
**Record snap from this view**.

Your routes are kept one file per map in the **viewsnaps/user** folder of your P2SR Client data
folder (for example `sp_a3_crazy_box.viewsnaps.json`), the same way your own split triggers are
kept. A client update brings new base routes but never touches yours. To share a map's routes,
press **Share**: copy them as a code to paste in a chat, or save them as a file. To use routes
someone sent you, load their map, press **Share**, then **Import**: the panel shows them until you
import them as your own routes for that map, or cancel. Routes you made in an earlier version are
kept, together with the base routes they sat beside.

![The route editor on Crazy Box with the base routes](images/viewsnaps-editor.png)

### Record snap from this view

You can record a snap instead of typing it, in Run mode or Practice mode. Look where the snap starts
(for example straight down) and press the **Record snap from this view** key on
[Controls](Controls), or **Record snap from this view** in the route editor. Then turn to where the
snap should land and press it again: the snap is added to the route you have open, else to your
own route for this map (a new one is made on the base routes), with a hint saying which way to move ("1 up 1
left"). The toast names the route, and the new snap is marked in the route editor. Recording only
reads your view; it changes nothing in the game.

## Runs

Viewsnaps are allowed in runs. Arming automatically at a map load only happens in challenge mode. See [What counts as a legal run](What-counts-as-a-legal-run).
Viewsnaps work on Windows for now.
