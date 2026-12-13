# Footlong Patcher

<img src="images/icon.png" width="128" alt="Footlong Patcher icon">

A Quest app that adds the H3VRMP mod loader (Melon Patch) to your own copy of the game, right on the headset. No PC needed.
By watermeloncat.

**Unofficial fan project, not made by or linked to the game's developer.** There are no game files here: the patcher works on
the copy you bought and installed from the Meta store, and refuses copies of the game from anywhere else.

## Beta: read this first

This is a first beta. It has been tested on a Quest 3 with test copies, **not yet on a game installed from the store**. Back up
anything you can't lose. If it doesn't work for you, use **Restore original game**, or uninstall the game and install it again
from the store.

## Download

**[FootlongPatcher.apk](https://github.com/xavier162/footlong-patcher/releases/latest/download/FootlongPatcher.apk)** (what changed: [CHANGELOG.md](CHANGELOG.md))

Supported game versions: 20261124C and 20261204F.

## How to use it

1. Install the APK on your Quest, for example with SideQuest. It appears under **Unknown Sources** as Footlong Patcher.
2. Open it and choose the game.
3. Pick how to patch:
   - **Keep my saves** needs wireless debugging. You type in a 6-digit code once.
   - **Quick patch** needs no setup, but **deletes your saves**.
4. Press **Patch** and say yes when the headset asks to remove and install the game.
5. Start the game. Mods go in from the wrist menu: **Mods > Import ZIP**.

**Game updates:** the store can't update a patched game. Restore the original, update it in the store, then patch again.

**Mod loader updates:** the patcher checks this page when you open it and offers a newer mod loader when there is one. Your saves
and mods stay.

## What is in this repository

- The app itself is under [Releases](https://github.com/xavier162/footlong-patcher/releases). It is signed as `CN=Footlong Patcher`. SHA-256 of the certificate:
  `b64703c5750cf4eaa2286b9d9df98066d2d87cea405d8a87036bd7693417ce2f`
- `loaders.txt` - the mod loaders and the game versions they work with. The first line is a signature; the patcher ignores the
  list unless it was signed with the developer's key.
- `loaders/<version>/` - the mod loader's files. The patcher checks each one's size and SHA-256.
- [THIRD-PARTY.md](THIRD-PARTY.md) and `licenses/` - other people's software inside the app and the loader.
