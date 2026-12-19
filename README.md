# Footlong Patcher

<img src="images/icon.png" width="128" alt="Footlong Patcher icon">

A Quest app that adds the H3VRMP mod loader to your own copy of the game, so you can use mods. The patching all
happens on the headset.

**[Download FootlongPatcher.apk](https://github.com/xavier162/footlong-patcher/releases/latest/download/FootlongPatcher.apk)**

## How it works

The patcher takes the game you have installed, adds the mod loader to it, and installs it again. It keeps the original, so you
can go back whenever you want. It looks for new versions of itself and of the mod loader each time you open it.

You can patch any version of the game. I've tested 20261124C, 20261204F and 20261210B; other versions are not tested by me, so mods may
not work on them.

## What you need

- **A Meta Quest.** I've tested it on a Quest 3.
- **Your own copy of the game from the Meta store**, installed and started at least once.
- **Developer mode turned on.** You turn it on for your headset in the Meta Horizon phone app; Meta asks you to register as a
  developer first, which is free.
- **SideQuest** or another way to install an APK. You need this once, the patcher updates itself after that.
- **Internet**, and Wi-Fi if you want to keep your saves.
- **About 1 GB of free space.**

## How to use it

1. Install the APK on your Quest, for example with SideQuest.
2. Open **Footlong Patcher** from Unknown Sources and choose the game.
3. Pick how to patch:
   - **Keep my saves** - uses wireless debugging. You type in a 6-digit code once.
   - **Quick patch** - no setup, but it deletes your saves.
4. Press **Patch** and follow the steps.
5. Start the game and add mods from the wrist menu: **Mods > Import ZIP**.
   To remove one, open it there and press **Delete mod**.

**When the game gets an update:** press **Restore original game**, update it in the store, then patch it again.

**Does it say "This game already has a mod loader" or "The original game is missing"?** If your mods work, you can leave it like
that. Otherwise press **Start over**: the patcher removes the game, you install it again from the Meta store, start it once, and
patch it. You can keep your saves. Don't uninstall the patcher in between, it holds them.

**Does it say "Wireless debugging is off"?** Android turns it off when your headset restarts or changes Wi-Fi. Turn it on again
in Settings > System > Developer options > Wireless debugging, then press **Try again**. You don't need to pair again.

## More

[What changed](CHANGELOG.md) | [Multiplayer mod](https://github.com/xavier162/h3mp2)

By watermeloncat. Unofficial fan project.
