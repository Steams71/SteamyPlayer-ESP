# SteamyPlayer ESP – Changelog

What's new in each firmware version. To update, see [Updating the firmware](README.md#updating-the-firmware).

## 7.00 – December 2026 – first public release

The first firmware for sale, after field testing.

### What it does
- Plays tape files into 12 kinds of 8-bit computer, in real time and with exact timing: ZX Spectrum, ZX80 / ZX81, Amstrad CPC, BBC Micro and Electron, MSX, Oric, Dragon 32/64, TRS-80 CoCo, Mattel Aquarius, Acorn Atom, Apple II and the Atari 2600 Starpath Supercharger (the last three are still in testing).
- Saves from the computer, as the machine's own file type (.TAP, .TZX, .CDT, .UEF, .CAS and more) or as an exact .CSW / .WAV recording.
- Loads .Z80, .SNA and .SZX snapshots into real 48K and 128K Spectrums.
- Converts tape files on the player.
- Live screens while loading: VU meter, oscilloscope, block list with hex dump, and a dashboard with a tape counter and a timing check.
- Jukebox for AY, Commodore SID and Atari POKEY music, with playlists, screensavers with music, and Line Out to an amplifier.
- File manager, text viewer, 12 colour themes, and firmware updates from the SD card.

### New since the field-test builds
- **Keep your own levels.** While a file plays, hold **SAVE** to keep the level that loads it, for that file only or for every file of that system. See [Keeping a level](README.md#keeping-a-level).
- **Options › PROFILE** is a page of its own: change the system, see its levels and the file types it loads and saves, and reset levels. See [The Profile page](README.md#the-profile-page).
- **Line Out volume:** Tools › Line Out Audio is OFF or 10–100%, with a tune playing while you set it.
- **RECORDING FULL:** a save too long for the memory stops by itself and says so, and every save now starts with all the memory free. See [How long a save can be](README.md#how-long-a-save-can-be).
- **Screensaver OFF** is on the Screensaver row, and a new player starts with it off.
- **Menus:** Screensaver moved to Options, and Sort to Tools.
- **Arcade** for the SID and the POKEY, as screensaver music.

### Fixed
- A tune opened from the file list could start on Shuffle; it now always starts In Order.
