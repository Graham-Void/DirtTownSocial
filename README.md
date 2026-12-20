# Dirt Town Social

A friends menu, invites, and bigger games for **Dirt Town**.

- See your Steam friends in-game and who's playing Dirt Town right now
- Join a friend's game, or invite them to yours, in one click
- Host games for **up to 8 players** (the base game allows 4)
- A pop-up when a friend starts playing, plus a "recently played with" list
- Press **F8** in-game to open the menu

> Not made by or affiliated with Skyturns. If the game crashes with the mod installed, report it here, not to Skyturns.

## Install

1. Download **`version.dll`** from the [latest release](https://github.com/Graham-Void/DirtTownSocial/releases/latest).
2. Put it in the game's folder, next to `Dirt Town.exe`
   (in Steam: right-click Dirt Town -> Manage -> Browse local files).
3. Launch the game and press **F8** for the menu.

The mod keeps itself up to date -- new versions install the next time you launch.

## Privacy

The mod sends an **anonymous heartbeat** every few minutes so the author can count how
many copies are active. It contains only:

- a random id generated on your machine the first time it runs (not tied to your Steam,
  Discord, name, or anything else), and
- the mod version.

No account, no personal data, and your IP address is not stored. The id is just a random
number used to tell one running copy from another. It is used for nothing but a count of
active copies.

**To turn it off:** set `enabled=0` under `[stats]` in `DirtTownSocial.ini` (in the game
folder). The mod works exactly the same with it off.

## Uninstall

Delete `version.dll` from the game folder.