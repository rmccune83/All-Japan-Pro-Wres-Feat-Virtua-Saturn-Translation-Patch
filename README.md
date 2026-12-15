# All Japan Pro Wrestling Featuring Virtua for Sega Saturn: English translation patch

An unofficial English translation of *All Japan Pro Wrestling Featuring Virtua*, a 1997 Sega Saturn wrestling game released in Japan. The patch is for the Japanese disc, Rev A. Everything in the game is translated.

This is a fan project. It is not affiliated with Sega, All Japan Pro Wrestling or the game's rights holders. This repository contains no game files, so you need your own copy of the Japanese disc. The patch is provided on the [Releases](https://github.com/rmccune83/All-Japan-Pro-Wres-Feat-Virtua-Saturn-Translation-Patch/releases) page.

## Credits

- **Translation and hacking:** ryanm8

## What you need

- Your own copy of the Japanese disc: the `.cue` sheet, Track 1 and Track 2.
- Your original Track 1 file must be named exactly `Zen Nihon Pro Wres featuring Virtua (Japan) (Rev A) (Track 1).bin`, be 563,369,856 bytes, and have the SHA-256 `940522202c81d43292bef864418fe97299a0f7230a55b51677d4d11353e2616f`.
- xdelta 3. Version 3.1.0 is the one tested.
- The patch file `Zen Nihon Pro Wres featuring Virtua (Japan) (Rev A) (English v1.0).xdelta` (9,760,757 bytes, SHA-256 `17c449149c9e41b6b820660fe499a780a71f63c44d90a2c63e215e032095d523`), from the [latest release](https://github.com/rmccune83/All-Japan-Pro-Wres-Feat-Virtua-Saturn-Translation-Patch/releases/latest).

## Applying the patch

The patch always starts from the original Japanese Track 1. Apply it to your original file, not to a copy that has already been patched.

1. Create a new folder called `English`.
2. Run xdelta 3 from the folder that holds the patch and your Track 1 file:

   ```
   xdelta3 -d -s "Zen Nihon Pro Wres featuring Virtua (Japan) (Rev A) (Track 1).bin" "Zen Nihon Pro Wres featuring Virtua (Japan) (Rev A) (English v1.0).xdelta" "English\Zen Nihon Pro Wres featuring Virtua (Japan) (Rev A) (Track 1).bin"
   ```

3. Copy the `.cue` file and Track 2 from your disc into `English`. Do not copy the original Track 1, because the patched one is already in `English`. Keep every file name as it is, because the `.cue` file names the tracks.
4. Open the `.cue` file in an emulator, or load it on your Saturn by your usual method.

If your Track 1 does not match the SHA-256 above, this patch is not for your disc. Do not apply it.

### Checking the result

The patched Track 1 should be 563,369,856 bytes with the SHA-256:

```
84cc390551fd6bcca2edc9aa22686ef706b844459b8a3c7dceb9592749ee2b46
```

On Windows you can check it with:

```
certutil -hashfile "English\Zen Nihon Pro Wres featuring Virtua (Japan) (Rev A) (Track 1).bin" SHA256
```

## Unlocked modes

The title screen menu has two items that the original game does not show. This patch makes both always visible:

- **NEWSPAPER** lets you see all the newspapers in the game, with their text translated. In the original, this item only appears after a button code is entered on the PRESS START screen.
- **DEBUG** opens the game's debug menu, which gives access to some debug settings, and lets you play as The Patriot. In the original, this item is not shown at all.

The patch also makes two small changes to the game's program code: the title menu, so that NEWSPAPER and DEBUG are always shown, and the Featuring mode name-entry grid, so that each grid cell types its letter straight away.

## What is translated

Everything in the game is translated. That covers:

- The title screen logo, credit line and menu
- The options and sound screens
- The demo captions, the loading message and the 1P mode prologue
- The wrestler profile pages and bios
- The training move lists, the Featuring mode move table and the LEVEL UP! screen
- Featuring mode (create-a-wrestler): name entry, age, sport picker, quiz, appearance, status screen, password, season schedule and Hall of Fame
- The series match schedules, league tables, Triple Crown title cards and end-of-series results
- The 1P mode match card, commentary, walk-out captions and winner's comments
- The advice messages, injury messages, danger panels and save-data warnings
- The VS mode password and data panels, and the Player Select and Training Select bars
- The FULL HOUSE / THANK YOU FOR COMING end card
- The newspapers
- The movie credits. Staff names are romanised, and some spellings are best guesses.

## Reporting problems

For mistranslations, bugs or suggestions, please open an issue on this repository.
