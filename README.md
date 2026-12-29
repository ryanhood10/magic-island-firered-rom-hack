# Magic Island: a Pokemon FireRed ROM hack

![Title screen of Magic Island](screenshots/1-title.png)

**A new story after the end of Pokemon FireRed, with a new island, a new villain and a ninth gym.** Modded by
**Eldrin Studios** with Claude, for the YouTube series *How to ROM Hack*.

You were the Champion, and then you retired. Now Professor Oak calls: there's a ninth gym on Magic Island, nobody has
ever beaten its leader, and the island is in trouble. Pick six of your old Pokemon off the shelf and take the ferry.

> **This is a patch, not a game.** It holds only our changes and does nothing by itself. You need your own copy of
> Pokemon FireRed. There is no game file here, and please don't ask for one.

## Download

**[Get the latest release](../../releases/latest)** and download `magic-island-v1.0.zip`. Inside: the patch, these
instructions, the game guide and the checksums.

| You need | |
|---|---|
| Your own Pokemon FireRed | English (USA), version 1.0, unmodified |
| A patcher | [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) (works in your browser, nothing to install) |
| An emulator | [mGBA](https://mgba.io/downloads.html) is the one we built and tested it on |

## Quick start

1. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser.
2. **ROM file:** pick your own copy of Pokemon FireRed.
3. **Patch file:** pick `magic-island-v1.0.bps`.
4. Press **Apply patch** and save the new file.
5. Open the new file in mGBA and choose **New Game**.

The step-by-step version, with help for when something goes wrong: **[INSTALL.md](INSTALL.md)**

## What's new

- **A new story** that starts after FireRed ends. You come out of retirement for it.
- **A new island** with a lighthouse, a sea cave, a tower, houses, a harbor and a Pokemon Center.
- **Your old team, on a shelf.** Twenty Pokemon in your bedroom. Take six.
- **A new villain:** Eldrin, a wizard with a purple hat, a long white beard and somebody else's Mewtwo.
- **A ninth gym** in a three-floor tower, with wind, levers and warp pads, and four of Eldrin's students in the way.
- **New scenes** with Mew and Mewtwo.
- **A ninth badge** with its own place on your Trainer Card.
- **Hidden moves work out of the bag.** You never have to teach Surf, Strength or Waterfall to anybody.
- **Secrets:** a card game, a fish with a grudge, a sunken shrine, and one shelf that is always empty.

It takes roughly one to two and a half hours, depending on how much you look around.

| | |
|---|---|
| ![The island](screenshots/2-island.png) | ![Inside the lighthouse](screenshots/3-lighthouse.png) |
| ![Mewtwo in the Sea Cave](screenshots/4-mewtwo.png) | ![Wind in the tower](screenshots/5-tower.png) |
| ![Eldrin wants to battle](screenshots/6-eldrin.png) | ![Nine badges](screenshots/7-nine-badges.png) |

## Stuck?

The **[game guide](GAME-GUIDE.md)** goes from your bedroom to the ninth badge, with tips first and the answers folded away.

## Is my file the right one?

| File | Size | SHA-1 | CRC32 |
|---|---|---|---|
| Your FireRed, before | 16,777,216 bytes | `41cb23d8dccc8ebd7c649cd8fbb58eeace6e2fdc` | `DD88761C` |
| Magic Island, after | 16,777,216 bytes | `8d46d6936a9d2dd8566dd9dbf27291235c095a59` | `FBBBC0FA` |

Rom Patcher JS shows both numbers when you pick your file. More in [CHECKSUMS.txt](CHECKSUMS.txt).

## Good to know

- **Start a New Game.** An old FireRed save doesn't have this story in it.
- **Tested on mGBA only.** Other emulators and real hardware haven't been tested. If something looks broken, try mGBA first.
- **How it was tested:** this exact version was played from New Game to the end by a script, twice.
- **Found a bug?** [Open an issue](../../issues) and say where you were, what you did, and which emulator you use. A
  screenshot helps a lot.

## Watch how it was made

**[Eldrin Studios on YouTube](https://www.youtube.com/@EldrinStudios)** shows the whole build in the series *How to ROM Hack*:
how to put your own gym leader in Pokemon, from the first build to the final boss.

## Credits

- **[pret/pokefirered](https://github.com/pret/pokefirered)**, the FireRed decompilation. None of this exists without that team.
- **[Porymap](https://github.com/huderlem/porymap)** by huderlem and contributors, for the maps.
- Our own characters, buildings and tiles: made with Claude Code and Canva.
- Everything else in the game: the creators of Pokemon FireRed.

The full list is in [CREDITS.md](CREDITS.md).

## The rules

- **Free, always.** Never sell it, and never put it on a cartridge to sell.
- **Share the patch or this page, never a patched game.**
- Pokemon and Pokemon FireRed are trademarks of Nintendo, Creatures Inc. and GAME FREAK inc. This is an unofficial fan
  project. It has no connection to them, and they haven't approved it.
