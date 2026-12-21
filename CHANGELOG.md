# What changed

## Footlong Patcher for Venture 1.1 (2026-12-21)

- Fixed: after patching, the game could stay on its first loading screen (game version 20261215C). The patched game now keeps
  the original game file's signature, which the game checks when it starts.
- Patched with 1.0? Open 1.1 and press **Patch again** (it tells you to). Your saves and mods are not touched.
- Finds the game when Venture keeps its games in another folder (Venture's games folder setting, for example on another drive).

## Footlong Patcher for Venture 1.0 (2026-12-21)

- New: a Windows patcher for the game in Venture on PC. It adds the same mod loader as the Quest patcher, from the same signed
  list, keeps the original game file so you can remove it again, and installs mod ZIPs for you.

## Mod loader 2.10 (2026-12-21)

- Works with game version 20261215C. Open Footlong Patcher and it offers the new loader.
- New: the **Drop mod ZIPs here** folder in the game's files. Copy a mod ZIP into it and the game installs it by itself within a
  few seconds; a new mod starts turned off. What happened is written to Imports.txt in the same folder.
- Fixed: on headsets with more than one account, mods didn't load and Import ZIP did nothing in the other accounts.
- Fixed: the Mods page didn't show up when the game was held up at start, for example by the "finding position in room" window.
- Import ZIP now tells you when the file picker didn't open, or when you cancelled.

## 1.8 (2026-12-20)

- Fixed: "Timed out while trying to find a valid host address and port" when you restore or patch with Keep my saves. Android
  turns wireless debugging off when your headset restarts or changes Wi-Fi. The patcher now tells you, shows how to turn it
  back on, and has a Try again button. You don't need to pair again.
- Fixed: when wireless debugging is on but the patcher couldn't find it, it now looks for it on the headset itself.
- Headsets with more than one account: Keep my saves only works in the main account, the patcher stops before it changes
  anything when another account still has the game, and the patched game is only installed for your own account.

## 1.7 (2026-12-16)

- New: Start over, for when the patcher says the game already has a mod loader or the original game is missing. It removes the
  game, so you can install it again from the Meta store and patch it.
  - Keep my saves copies your saves first and puts them back when you patch. Needs wireless debugging. Don't uninstall the
    patcher in between, it holds your saves.
  - Delete everything needs no wireless debugging, but your saves are gone.

## 1.6 (2026-12-16)

- Fixed: the restart step while patching. The button now says Restart now, and the patcher opens again by itself on the same page.
- Fixed: when the game's big content file was missing, the patcher kept asking for a restart. It now says the files are missing and what to do.

## 1.5 (2026-12-16)

- Fixed: some real copies of the game were refused as "not the store version". That check is gone.
- The patcher still stops when the game file is damaged or already has a mod loader in it.

## 1.4 (2026-12-15)

- Comes with mod loader 2.9. Press Update mod loader in the patcher to put it on a game you patched before.
- New: delete a mod in the headset. Open it on the wrist menu's Mods page and press Delete mod. It asks first.
- New: the Mods page shows whether a mod is OFFICIAL (an H3VRMP release, unchanged), a CHANGED COPY of one, or UNOFFICIAL.
- New: a Credits button on the title menu.
- Loading fix.

## 1.3 (2026-12-15)

- Fixed: Open settings now reaches Android's settings on current Quest software. Press Open on the Settings page that comes up,
  then go to System > Developer options > Wireless debugging.
- Comes with mod loader 2.7.

## 1.2 (2026-12-13)

- The patcher now finds new versions of itself and can install them.
- Coming from 1.0 or 1.1: install this one by hand. After that it updates itself.

## 1.1 (2026-12-13)

- You can now patch any version of the game. Versions I haven't tested show a note first.

## 1.0 (2026-12-13)

- First version.
- Comes with mod loader 2.6 for game versions 20261124C and 20261204F.
- Keep my saves, Quick patch, Restore original game, and mod loader updates without reinstalling the game.
