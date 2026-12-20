![The coop lobby](images/guide-coop-lobby.png)

The client has its own coop lobby in place of the game's. You host, invite a friend, and start
together. Your partner does not need the client: you can play with someone on the stock game. When
they have the client too, you also share the timer and splits (*Settings > Timer & splits > Challenge
mode > Coop link*).

Coop loads show the client's loading screen only: the game's coop loading videos (the robots
shown while you wait for your partner, while you join and between levels) don't play.

## The lobby

You reach it from **Play** on a coop chamber in [Challenge mode](Challenge-mode) (the Coop
pills), or from **Play** on an online coop category on the [Full game screen](Fullgame).
**Back**, top left, closes it, and leaves the lobby when you're in one.

- The top right switch picks **Challenge mode** or **Practice**. A guest plays in the host's
  mode, so the switch is locked for them. A campaign run says **Full game** above the run.
- The **Course** pills (1 to 6) and the chamber table (**#**, **Chamber**) pick the chamber. For a
  campaign run the table is replaced by "Campaign run: <category>".
- The card on the right says whether **You host** or **You joined** (or "No lobby yet"), the map,
  and a status line, and has two rows: **You** and your partner ("Waiting for a partner" until
  one joins), each with a **Ready** tag.
- **Invites** lists invitations you received, each with **Accept**.
- **Invite a friend** lists your online Steam friends ("In Portal 2" or "Online") with an
  **Invite** button each. **Steam overlay** (I) opens Steam's friends list instead, and **Refresh**
  (R) reloads the list. With nobody online it says "No friend online: invite through the Steam
  overlay". **Star** a friend you often play with (the star beside **Invite**, or **S**) and they
  move to the top of the list, and stay starred next time. Starred friends playing Portal 2 come
  first, then the rest by name; everyone else keeps Steam's order. Press the star again to unstar.
- **Create lobby** (Enter) makes the lobby. **Start** (Enter) is available once both players are
  ready. A guest sees "Waiting for the host" instead.
- **Leave lobby** closes it.

Keys: the up and down arrows pick the chamber, left and right the course, **Enter** creates the
lobby or starts, **Tab** the mode, **I** invites, **F** moves to the friends list (there the arrows
pick a friend, **Enter** invites them, **S** stars them and **Esc** goes back to the chambers),
**Esc** goes back (and leaves the lobby). The
footer shows only the keys you can use: a guest sees **Esc** alone.

## When your partner leaves

If your partner leaves the game, or the connection to them is lost, you come back to the coop
lobby instead of the main menu. The lobby fades in, and a notice says who left. As the host you
still host the same chamber (or campaign run), so you can invite someone straight away. As a
guest who lost the host, you see the lobby without a session, ready to create one or accept an
invite.

You still go to the main menu when you leave yourself, when the host quits, and during a host
swap.

## Accepting an invite

You don't need the Steam overlay or the coop lobby to take a friend's invite. When one comes in, a
notice says who sent it, and a **Coop invite** card shows in the top right of the main menu and
the pause menu: "<friend> invited you to play coop", with **Accept** and **Dismiss**.

- **Accept** joins your friend's session, as accepting in the overlay does. In a map you leave it
  for theirs.
- **Dismiss** hides the card. The friend's next invite shows again.
- A friend who invites you several times shows once, with their newest invite. If several friends
  invite you, the newest shows first and the next one after you accept or dismiss it.

## The host picks

Only the host chooses the chamber. A guest who tries sees "The host picks the chamber", and the
host starts the chamber.

### Select chamber in the pause menu

Once you are playing, **Select chamber** in the [pause menu](The-menus#pause-menu) changes the
chamber without a new invite. In coop only the host can use it; for the guest it is greyed out and
says so. The host picks, and both of you end up in the new chamber.

### Run or Practice mode

The host's Run or Practice mode is the mode for both of you, when you both play with P2SR. When the
host switches, your game switches with it. As a guest you can't switch on your own: the switch and
its bind show "In coop, the host picks Run or Practice mode".

While the host is in Practice, a guest can use **noclip** and **bookmarks**. A guest's bookmarks
are kept in its own game; loading one asks the host's game to move you back, so it needs a host
who plays with the same P2SR version, and the host can refuse with **Guest bookmarks** in
*Settings > Practice > Practice tools*. When a bookmark can't load, you see why. The other
practice tools (savestates, timescale, segment loops) need the server, which runs in the host's
game, so a guest sees why they're unavailable. When the host goes back to Run, your noclip turns
off first.

With a partner who plays without P2SR, each of you keeps your own mode.

## Either of you can restart

The **Restart** key and the pause menu's **Restart** work for the guest (orange) too, and do the
same as when the host presses them: the chamber starts again for both of you, and the attempt ends
as a reset on both sides, so splits, PBs and demos stay in step. In Practice mode it restarts any
map for both of you.

- **A chamber** restarts through the host's game, whether or not the host plays with P2SR: the
  game itself lets either player restart a coop chamber.
- **A fullgame run** (Run mode, outside challenge mode) is reset by the host's client, so as a
  guest your Restart asks the host's game to do it. It resets both players' coop progress the
  same way the lobby's **Reset progress** does (below), then the run starts again from its first
  map. That needs a host who plays with P2SR. With a
  host who doesn't, you see "Only the host can restart this run". A host who is in a menu or
  loading doesn't restart, and you see that too.
- If nothing happens within about a second, you see "The host didn't answer" (or "didn't restart
  the level"). Press it again, or ask your partner.

In Solo Co-op (split screen) both robots are on your computer, so orange's Restart bind restarts
the same way blue's does.

## Resetting coop progress

The speedrun rules ask for a full reset of your coop progress before an online coop run. A
campaign run's lobby has a **Coop progress** card for it, with a **Reset progress** button, so you
never need the console.

Because it **wipes everyone's coop progress for good**, the first press only asks. A panel says
"This resets the coop progress of everyone in this game, your partner included: every course and
taunt is locked again. It can't be undone." Only its **Reset for everyone** button does it;
**Cancel** (Esc) backs out.

How it goes:

1. The host presses **Reset progress** and confirms.
2. With a partner in the lobby, the run's first map loads for both of you, the reset runs, and a
   partner on the client confirms it. Alone, it resets in a splitscreen game of its own.
3. The menu comes back, the lobby hosts the run again and invites your partner again.

The reset is complete: every course is locked again, every taunt too, and the game also forgets
which lines GLaDOS has already said and that you've seen the DLC course's reveal, so her dialogue
plays from the start. On a system where the client can't clear the dialogue yet, the lobby says
"Coop progress reset, except GLaDOS's dialogue".

The card shows the state ("Progress reset" per player). A stock partner is reset by your game
too, but can't confirm it, and the lobby says so. Your own progress isn't restored afterwards.

A run can still start without it. The lobby then says "Started without a progress reset: online
coop runs need one first".

## Swapping who hosts

When you both use the client, you can swap who hosts without leaving the game's own flow. You
both press the same thing: **Swap host** in the [pause menu](The-menus#pause-menu) of a coop map
(or a key bound to `p2sr_coop_swap_host`). The swap starts as soon as both of you have pressed it.

- Whoever presses first sees the entry turn into **Cancel host swap** ("Waiting for ... to press
  Swap host too"); pressing it again takes the press back.
- The other player gets a message saying their partner wants to swap, and their entry still says
  **Swap host**, with a note that the partner pressed it. Pressing it starts the swap.
- Not pressing is a no: a press nobody answers lapses after a minute, and nothing changes.

Once both of you pressed it:

1. The run or attempt that was going ends as a reset. Nothing of the swap counts as run time.
2. The player who becomes host leaves the session, creates a new one from the menu, the same
   session the stock **Play with a friend** creates (the campaign, or challenge mode on the
   chamber you were in), and invites the other player. Its lobby opens.
3. The former host's game closes its session and joins the new one from that invite.
4. The new host presses **Start**. From then on they really host: their game runs the server, they
   own the session and play Atlas, as if they had started from the main menu and invited you.

The swap works when both players are on the client (a version with the host swap), in an online
session from the coop lobby or **Play with a friend**, in campaign or challenge mode, with **Coop
link** on (Settings, Challenge mode). While something is missing the entry is greyed with an
**Unavailable** tag, and pressing it says why: your partner's client is still being checked or is
too old, your partner isn't in the map yet, Coop link is off, or the session didn't come from the
lobby. It doesn't show at all with a partner on the stock game or in splitscreen, where a swap
can't happen.

If something goes wrong halfway, nobody is left without a host. A press taken back, one that
lapses, or the connection dropping before anyone left just calls the swap off. If the new session can't be
created, or its invite never comes, the former host hosts again and invites the other player back.

### Trying it out

You need two Steam accounts that are friends, both on the client: two computers, or a second
account on this one (see [testing real coop](https://github.com/aIIison/client/blob/main/docs/testing-coop.md); two copies on one account can play
coop but can't swap, since the swap goes through a Steam invite).

1. Host a coop chamber from the coop lobby and invite your partner. Start it.
2. As the host, press Esc and pick **Swap host**. It turns into **Cancel host swap**. Pick it again:
   the press is taken back on both sides.
3. Press **Swap host** again. On the partner's computer a message appears; press Esc there: the
   menu has **Swap host** with a note that you pressed it. Wait a minute without pressing: the
   swap lapses, and both of you stay in the chamber with the host hosting.
4. Press **Swap host** on both sides. Both games leave the chamber. The partner's game shows its
   coop lobby, now as host, with you joining. Press **Start** on the new host's side.
5. Check that the lobby card says **You host** on the new host's side and **You joined** on the
   other, and that the new host plays Atlas once the chamber loads.
6. Do the same with the guest pressing first, with both pressing at about the same time, with a key
   bound to `p2sr_coop_swap_host`, and once in a campaign session from the Fullgame screen.

## The partner's respawn and drop

When you host and your partner uses the client too, your partner (orange) respawns and drops on
the same ticks every attempt. Orange appears 6 ticks before you, and the drop from the tube
always takes 71 ticks. Without it, both depended on orange's connection. Above 200 ms ping, the
game holds still for a moment while orange's demo starts, so the drop isn't cut into. During that
moment there's no pause screen, board or menu. It is always on, there's nothing to set, and it
counts in runs. With a partner who doesn't use the client, coop plays as the stock game.

## Your partner's view

The Remote view key (*Controls > Coop*) shows your partner's view while you hold it. To keep it
open all the time, turn on *Settings > Timer & splits > Coop > Always show partner's view*: the
view stays up through level changes, restarts and respawns, with no bind to hold it down. Your
Remote view key still works next to it. It counts in runs, since it is the game's own view.

## Chat

The client draws coop chat itself, in place of the game's chat. New lines fade in at the bottom
left and push the older ones up. Each line stays 12 seconds by default (*Settings > General >
Chat > Seconds a chat line stays*), and at most eight show at once.

![The chat feed](images/chat-feed.png)

Your **Chat** and **Team chat** keys (*Controls > Coop*) open the chat box. It doesn't pause the
game. The last lines show above the line you type, and the mouse wheel scrolls back through them.
In the box:

- **Enter** sends the line and **Esc** closes the box.
- Click and drag to select, **Shift** with the arrow keys extends the selection, **Ctrl+A** selects
  everything and **Ctrl+Left** / **Ctrl+Right** jump a word.
- **Ctrl+C**, **Ctrl+X** and **Ctrl+V** copy, cut and paste with the system clipboard.
- You can select the chat lines above the box too, and **Ctrl+C** copies them.

![The chat box with lines selected](images/chat-box.png)

Some lines never show, because nobody wrote them:

- the name changes of a [recorded partner](Practice-mode), which takes its runner's name and gives it back;
- the sync lines a partner's SourceAutoRecord sends;
- the join, leave and team lines the game itself hides, and whatever its own chat filter hides.

Real chat from your partner always shows. With the HUD turned off, the game's own chat is back.

## In the HUD and the finish panel

The [HUD](The-HUD-and-the-HUD-editor) works for the host and for the guest (orange). The timer shows your partner's
delta when they use the client too.

A checkpoint both players have to reach is one row. Its **Delta** is the time both of you got
there (the later of the two) minus the comparison's time for both: your PB, the WR, your best
segments or the board run you picked. Until both are there, the row has no delta, and **Time**
shows the comparison's time, dimmed, as the time to beat.

Under the split's name, a blue pill for Blue (Atlas) and an orange one for Orange (P-body), always
in that order, hold each player's own delta against the same player in the comparison. A pill
turns gold when that player beat their own best segment there. A pill shows a dimmed dash until
its player gets there, and a dash when the comparison has no split for them. A split only one
player has, like a button only Orange presses, shows just that player's pill. The pills sit on
their own line, so the timer is as wide in coop as in solo; a long split name is shortened with
"…" instead.

A split the comparison never reached, for either player, gets no row until one of you reaches it.
The run-finished panel's **Splits** tab shows the same pills.

![Coop splits with a pill per player](images/coop-split-pills.png)

## With a recorded partner

When you practise a coop chamber with a [recorded partner](Practice-mode#a-recorded-partner), the
**Recorded partner** HUD element at the top of the screen says how you and the partner line up. It
shows only in Practice mode, and only while it has something to say. Each line fades out on its
own. The dot before a line is the colour of the robot it's about.

- **At a meeting point** (an airlock or the exit), the point's name and how much earlier or later
  you got there than the recording's runner did, like a split's delta: blue for earlier, orange
  for later.
- **Partner in 1.20**: you got there first. It counts down until the partner arrives. If the
  partner is stuck waiting on something you skipped, it counts down to the moment the partner
  catches up.
- **Partner waiting for your portal**: the partner has waited 10 seconds for something its run
  needed from you. It says what for: your portal, the door, the fizzler, your press, the cube,
  you (at an airlock or the exit), you to get in place, you to come through (when it holds
  something open for you), you to pass, your bridge, your funnel, or the gel.
- **Waited 0.40 for your portal**: that wait is over, and this is how long it took ("to let you
  through" when it was holding something open for you). Waits under 0.10 aren't shown.
- **Partner didn't wait for your portal**: a move of its run that came in the air, after its last
  action, so a real partner couldn't have waited for you either. It shows once, when the move
  comes.
- **Partner caught up**: you went on to the next meeting point, so the partner faded out and
  back in there.

The meeting point, the finished wait, the missed-wait and the catch-up lines go after 3 seconds.
In **Exact playback** (see [Practice mode](Practice-mode#a-recorded-partner)) the partner never
waits, so only the meeting points show. Like every HUD
element, you can move it or hide it in the [HUD editor](The-HUD-and-the-HUD-editor).

![The Recorded partner element: early at an airlock, late after a wait, and a catch up](images/partner-sync-hud.png)

The waiting lines, for a portal, a door, you at an airlock, you to come through, and a missed wait:

![The Recorded partner element waiting for your portal, the door, you, and you to come through, and a missed wait](images/partner-sync-waits.png)

When the chamber is done, the run-finished panel's **Splits** tab lists the meeting points under
your splits. Each has your time, the recording's time and the delta. The partner's waits before
each point show as pills in its colour, such as "Portal 0.50" (Door, Fizzler, Press, Object, Join, Position, Hold, Pass, Bridge, Funnel and Gel are the others) (see
[Timer, splits, comparisons and the ghost](Timer,-splits,-comparisons-and-the-ghost#splits)).

The PB, the golds and the sum of best count these checkpoints, and each player also keeps best
segments of their own, from the last checkpoint both had passed.

A guest's run-finished panel shows "Your host's time", since the host's game times the chamber,
and says the host picks the next chamber. Its **Restart** works for you too, as the Restart key does.
