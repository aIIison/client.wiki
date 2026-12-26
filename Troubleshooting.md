## It doesn't start

- **You see Portal 2's own menu.** Start **P2SR Client**, not Portal 2 in Steam. If you did, [report it](#report-a-bug).
- **On Linux nothing happens.** The reason is at the end of `logs/p2sr.log` in your [data folder](Install-and-uninstall#where-your-data-is). The client can't use the Proton version of Portal 2, or a Steam from Flatpak or Snap.
- **It worked until you added a mod.** Start it in [safe mode](Mods-and-modpacks#safe-mode) and switch the mod off.
- **It worked until you turned a modpack on.** Take the pack out of `modpacks` in your data folder.

## While you play

- **Your mouse feels stuck.** A [viewsnap](Viewsnaps#your-mouse-feels-stuck) is armed.
- **R threw you back to the start of the game.** Outside challenge mode it restarts your whole full game run; in Practice mode only the level.
- **R doesn't restart, or F7 opens the trigger editor.** Give **Restart** or **Quick load** a key in *Settings > Keys & mouse*.
- **No PB, or nothing on the boards.** Click the [run badge](What-counts-as-a-legal-run#the-run-badge): the check says what spoils your runs. If only the timer is missing, add it in **HUD layout**.
- **No ghost, or an old one.** The client records your ghost only while **Ghost** is on, in coop one for each robot. Turn it on before you go for a PB.
- **Your splits run against the WR, not your PB.** **Compare** on a board run switches every chamber to board runs: the WR where you picked none. Press **vs PB** in the chamber's panel.
- **A demo is gone.** Only your PBs and the newest 100 others stay, resets included. Copy a demo out of the folder to keep it, or set *Settings > Demos & boards > Demos to keep* to 0 (all).
- **Workshop maps don't download.** Get them on the **Workshop** page in the main menu.
- **The demo bar is gone.** Press **C**, or **H** if everything is gone.
- **A setting says "Unavailable".** Restart the game. After a Portal 2 update it may need a newer client.
- **You want to start over.** Close the game and rename your data folder. On Linux the client is in it too: [install it](Install-and-uninstall) again.

## Report a bug

1. Sign in to [GitHub](https://github.com/aIIison/client/issues) and choose **New issue > Blank issue**.
2. Write what you did, what you expected and what happened: the map, Run or Practice, alone or in coop.
3. Zip the `logs` folder from your data folder and attach it. After a crash, do this before you start the client again: the next starts overwrite it.
4. If the game starts, open the console with `` ` `` and press **Clear**. Type `p2sr_status`, press Enter, then **Copy**, and paste it into the issue.
5. After a crash on Windows, add the newest `crash_p2sr.exe_….dmp` from the `dumps` folder in Steam's folder.

**Issues are public.** The status shows your Steam ID and your computer's user name, and the files can too.
