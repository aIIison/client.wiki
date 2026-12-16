Have a setting change on its own when certain maps or kinds of game load, and go back when you
leave them. An example is a lower FPS cap on one chamber, or the dot crosshair only in coop. Open
**Settings**, then **Load rules** in the list on the left.

![The Load rules page](images/load-rules-list.png)

## Your rules

Each rule shows what it sets ("FPS cap: 30") and where ("On Tube Ride and Long Fall · Only in Coop").

- **New rule** at the top asks what the rule should set: type to search every Settings row and
  game option, then pick one. The rule starts with that setting's current value and opens.
- **Edit** (the pencil) opens the rule under its row; **Done editing** closes it.
- **Move up** and **Move down** (the arrows) change the order.
- **Delete** (the bin) asks once more, then deletes the rule. A value it set goes back.

## Editing a rule

![A rule open in the editor](images/load-rules-editor.png)

| Row | What it does |
|---|---|
| **Setting** | What the rule sets. **Change** picks another |
| **Value** | The value it sets, shown as its Settings row shows it: a switch, a number in the row's range, or a list to pick from |
| **Maps** | The maps it acts on. **Choose maps** opens the official map list; search it by name or chapter ("chapter 5") and tick maps. **Any map** clears the list, so it acts on every map |
| **Only in** | Single player or coop, blue or orange, challenge mode, fullgame or Practice mode. The same choices as a setting's **Only in** ([Settings](Settings#a-rows-menu-where-it-acts-and-its-keys)) |
| **Fullgame category** | A list: **Any category**, or only fullgame runs of one category |

## How they work

- **When a rule acts**: each time a map has loaded, every rule whose maps, **Only in** and
  category fit sets its setting. Switching between Run and Practice mode in a level
  checks the rules again.
- **Order**: the rules act from the top down, so when two set the same setting, the lower one wins.
- **Putting it back**: when a map loads that no rule for a setting fits, the setting goes back to
  what it was before the first rule set it. If the game closes on a rule's map, it goes back at
  the next start.
- **Run mode**: a rule sets its setting exactly as you would yourself. A Practice mode only
  setting can't get a new rule in Run mode, and its rule acts only in Practice mode. Settings that
  change how you move, like Slow walk, change at a load only in Practice mode and challenge mode,
  as the run rules allow ([What counts as a legal run](What-counts-as-a-legal-run)).
- **From SAR**: [importing a SAR setup](Settings#import) turns its `sar_on_load` rules for certain
  maps or categories into load rules. **Undo import** takes them out again.
