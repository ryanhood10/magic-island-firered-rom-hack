# How to install and play Magic Island

About five minutes. You need your own copy of Pokemon FireRed, a patcher and an emulator.

## 1. Check your copy of FireRed

The patch only fits **Pokemon FireRed, English (USA), version 1.0**, with nothing changed in it.

| | |
|---|---|
| File ending | `.gba` |
| Size | 16,777,216 bytes (16 MB) |
| CRC32 | `DD88761C` |
| SHA-1 | `41cb23d8dccc8ebd7c649cd8fbb58eeace6e2fdc` |

The easy way to check: pick your file in Rom Patcher JS (step 2). It shows the CRC32 and the SHA-1 by itself.

To check by hand:

- **Windows** (PowerShell): `Get-FileHash "your-file.gba" -Algorithm SHA1`
- **Mac**: `shasum "your-file.gba"`
- **Linux**: `sha1sum "your-file.gba"`

Is your file zipped? Unzip it first. Keep a spare copy of the original.

## 2. Put the patch on it

### In your browser (Windows, Mac, Linux, Chromebook, phone)

1. Go to <https://www.marcrobledo.com/RomPatcher.js/>.
2. **ROM file:** choose your FireRed. Wait until the checksums show up.
3. **Patch file:** choose `magic-island-v1.0.bps`.
4. Press **Apply patch**. Your browser saves a new file.
5. Rename it to something you'll recognize, like `Magic Island.gba`.

### With a program instead

1. Download **Floating IPS (Flips)** from <https://github.com/Alcaro/Flips/releases>.
2. Open it and press **Apply Patch**.
3. Choose `magic-island-v1.0.bps`, then your FireRed.
4. Save the result as `Magic Island.gba`.

**Did it work?** The new file is 16,777,216 bytes with the SHA-1 `8d46d6936a9d2dd8566dd9dbf27291235c095a59`.

## 3. Play it

1. Download **mGBA** from <https://mgba.io/downloads.html> and install it.
2. In mGBA: **File > Load ROM...** and choose `Magic Island.gba`.
3. On the title screen press Start, then choose **New Game**.

### Buttons in mGBA

These are mGBA's own defaults. You can change them in its settings under Keyboard, and most controllers work when you
plug them in.

| Game Boy Advance | Keyboard |
|---|---|
| D-Pad | Arrow keys |
| A (talk, yes, pick) | X |
| B (back, no, hold to run) | Z |
| Start (menu) | Enter |
| Select | Backspace |
| L and R | A and S |

### Saving

Press **Start**, then **SAVE**, like in the normal game. mGBA keeps your save in a `.sav` file next to the game with the same
name. If you move or rename the game, move and rename the `.sav` with it.

## When something goes wrong

| What you see | What to do |
|---|---|
| "Checksum mismatch", "invalid", or the patcher refuses | Your FireRed isn't the version the patch was made for. Compare it with step 1 |
| Your SHA-1 starts with `dd5945db` | That's FireRed version 1.1. This patch needs version 1.0 |
| The file is smaller or bigger than 16,777,216 bytes | It's still zipped, or something was changed or added. Use a clean copy of your own |
| It starts, but it's the normal FireRed | You opened the original. Open the new, patched file |
| White or black screen | Check the SHA-1 of the new file (step 2). If it's right, try mGBA |
| It opens an old game, or looks strange after loading | It found an old save. Give the patched game a new name, then start a New Game |
| "The save file is corrupted" or it won't save | Use mGBA. In other emulators, set the save type to Flash 128K |

Still stuck? Open an issue on this page with your emulator, the message you see, and the size and SHA-1 of your files.
**Never attach a game file.**
