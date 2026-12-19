# SteamyPlayer-ESP
**The Virtual Data Deck for Real 8-bit Systems**

Questions? See the [FAQ](FAQ.md).

> 🧪 **Field testing.** The SteamyPlayer ESP is currently in field testing and is not yet on general sale. This manual describes the current test firmware, so features, screens and instructions may change before release.

## Contents
- [Frequently asked questions](FAQ.md)
- [In the box and what you need](#in-the-box-and-what-you-need)
- [The buttons](#the-buttons)
- [Getting started](#getting-started)
- [Playing a file](#playing-a-file)
- [Saving a file](#saving-a-file)
- [Features](#features)
  - [Systems supported](#systems-supported)
  - [Playing a tape](#playing-a-tape)
  - [Saving from the computer](#saving-from-the-computer)
  - [Jukebox](#jukebox)
  - [Screensaver](#screensaver)
  - [File list](#file-list)
  - [Text viewer](#text-viewer)
  - [Options menu](#options-menu)
  - [The Profile page](#the-profile-page)
  - [Tools menu](#tools-menu)
  - [File manager](#file-manager)
- [Connecting the SteamyPlayer to an Amplifier](#connecting-the-steamyplayer-to-an-amplifier)
- [Convert File Type](#convert-file-type)
- [Updating the firmware](#updating-the-firmware)
- [Notices](#notices)

---

## In the box and what you need

### In the box
- The SteamyPlayer.
- A 1 m 3.5 mm mono audio lead.
- A 1 m USB-C to USB-A lead.

### What you need
- **A microSD card.** One isn't included, so you can choose your own.
  - **Format:** FAT32. The player can't read cards formatted as exFAT or NTFS.
  - **Size:** any size FAT32 allows. Tested with cards up to 32 GB. Tape files are tiny, so a 4–32 GB card holds thousands of them.
  - **Cards over 32 GB** (microSDXC) come formatted as exFAT. Reformat them as FAT32 before use. Windows' own formatter won't offer FAT32 above 32 GB, so you'll need a FAT32 formatting tool. A 4–32 GB card is the easiest choice.
  - **Speed:** not important. Any speed class will do, so there's no need to pay extra for a fast card.
  - **Brand:** buy a known brand from a reputable seller. Cheap unbranded cards are a common cause of files that won't load or cards that stop working.
- **A USB port or USB charger** to power the player through the included lead. Any computer USB port or phone charger will do: the player uses less than 300 mA.
- **A different cassette lead, if your computer needs one.** The included lead fits 3.5 mm sockets. A computer with another kind of cassette socket (a DIN socket, for example) needs its own lead.

---

## The buttons

Each button is colour coded and marked with its symbol. Their main jobs are below; the sections that follow say what each one does on each screen.

| | Button | What it does |
|:---:|---|---|
| <img src="images/buttons/encoder.png" width="80" alt="Encoder"> | **ENCODER** (the dial, white) | **Turn** to move through lists and menus, choose a setting or change the volume. **Press** to open, select or confirm, and to play / pause a tape or tune. On the keyboard, **hold** it to save the name. |
| <img src="images/buttons/rewind.png" width="80" alt="REWIND"> | **REWIND** (white) | Goes **back**: up a folder, out of a menu, or cancels. While a tape plays: back to the start of the block (press twice for the start of the tape). |
| <img src="images/buttons/stop.png" width="80" alt="STOP"> | **STOP** (green) | **Stops** and goes back. In the file browser it pages up the list; **hold for 2 s** to search. While a tape plays, **hold for 1 s** to stop and return to the files. |
| <img src="images/buttons/save.png" width="80" alt="SAVE"> | **SAVE** (red, the record button) | **Records** a program saved from your computer: see [Saving a file](#saving-a-file). Elsewhere: zeroes the tape counter; in the File Manager, **hold for 2 s** to choose a file. In the Jukebox it's called **RECORD**: hold it to set the screensaver music. |
| <img src="images/buttons/options.png" width="80" alt="OPTIONS"> | **OPTIONS** (blue) | Opens the **Options** menu. While a tape plays: forward to the next block, or **hold for 1 s** to swap the phase. In the Jukebox: the play mode. |
| <img src="images/buttons/root.png" width="80" alt="SD ROOT"> | **SD ROOT** (purple, the folder) | Pages **down** lists, and steps through the player screens. In the file browser, **hold for 1.5 s** to read the card again after swapping it. |

> 💡 **Lost?** In menus and settings, **REWIND** or **STOP** goes back a step and cancels without changing anything. In the file browser, **REWIND** goes up a folder.

---

## Getting started

This walks you from an empty microSD card to choosing a ZX Spectrum tape to load. Other computers work the same way; only the system you choose is different.

### 1. Put your tape files on the microSD card
1. On your PC or Mac, check the card is formatted **FAT32** (see [What you need](#what-you-need)).
2. Copy your tape files onto the card. You can use any folders you like, for example a folder called **Spectrum** with your .TAP and .TZX files in it. Folders inside folders are fine.
3. Eject the card safely from your computer.

**Folders the player uses.** Apart from these five, the folders on the card are yours to name and arrange as you like. The player makes these itself when it needs them, so don't rename them or keep other files in them:

| Folder | What it's for |
|---|---|
| **/Saves** | Programs you save from your computer, and converted files. |
| **/File_dump** | Reports from **Tools › Dump Tape Info to SD**. |
| **/System** | Firmware updates (see [Updating the firmware](#updating-the-firmware)), and **levels.txt**, the levels you keep for single files (see [Keeping a level](#keeping-a-level)). |
| **/Chiptunes** | Music for the [Jukebox](#jukebox). |
| **/Chiptunes/Playlists** | Your Jukebox playlists. |

### 2. Connect the player to your computer
The SteamyPlayer takes the place of a cassette recorder, so it connects the same way, socket for socket:

| | Socket on the player | Plug | Connects to | Used for |
|:---:|---|---|---|---|
| <img src="images/sockets/play.png" width="60" alt="PLAY symbol"> | **EAR** (marked with the green PLAY symbol) | 3.5 mm | The computer's **EAR** (cassette in / load) | Loading: the tape plays from here into the computer. |
| <img src="images/sockets/mic.png" width="60" alt="MIC symbol"> | **MIC** (marked with the red record symbol) | 3.5 mm | The computer's **MIC** (cassette out / save) | Saving: the computer's SAVE goes into the player. |
| <img src="images/sockets/remote.png" width="60" alt="REMOTE symbol"> | **REMOTE** (marked with the blue remote symbol) | 2.5 mm | The computer's motor (remote) plug, if it has one | Lets the computer start and pause the tape by itself. |

**EAR is all you need to load.** For a ZX Spectrum, plug the included 3.5 mm lead into **EAR** on the player and **EAR** on the Spectrum. (You only need MIC as well when you want to save from the computer; see [Saving a file](#saving-a-file).)

**REMOTE (if your computer has it).** Computers with a motor relay, such as the BBC Micro, Acorn Electron, Amstrad CPC, MSX, Oric, Dragon and TRS-80 CoCo, switch the cassette motor on and off as they load. Their cassette lead has a small extra 2.5 mm plug for it: put it in **REMOTE**. When a tape is loaded in the player, the computer then starts it playing when it's ready to load and pauses it when it stops, just like a real deck. The ZX Spectrum, ZX80 / ZX81 and Mattel Aquarius have no motor control, so there's nothing to connect; you start the tape yourself. With nothing in REMOTE, the player plays and pauses only from its own controls.

> Computers with a DIN cassette socket (such as the BBC Micro, Electron, Amstrad CPC, MSX, Oric, Dragon and CoCo) need their own cassette lead, ending in separate plugs usually marked EAR, MIC and REMOTE. Plug each into the socket with the same name on the player.

### 3. Insert the card and switch on
1. Push the microSD card into the player's card slot.
2. Plug the USB-C lead into the player's **power** socket and the other end into a USB port or USB charger. There's no on/off switch: the player starts as soon as it has power.
3. The start-up screen shows **Please Wait…**, with the system the player is set to underneath, for example **Active: ZX Spectrum**.
4. After a few seconds the **file browser** opens, showing the files and folders on the card. The folder you're in is shown at the top.

| | | What it's for |
|:---:|---|---|
| <img src="images/sockets/power.png" width="60" alt="Power symbol"> | **Power** (USB-C socket) | Power for the player, from the included USB-C lead. |
| <img src="images/sockets/reset.png" width="60" alt="Reset symbol"> | **Reset** button | Restarts the player, like unplugging it and plugging it back in. Use it if the player ever stops responding. A recording in progress is lost, so avoid pressing it while the player is saving or copying a file. |

> If there's no card in the player, the screen shows **INSERT SD CARD**. Just push the card in; the player carries on by itself.
>
> Swapped the card while the player was on? In the file browser, hold **SD ROOT** for about 1.5 seconds to read the card again.

### 4. Find your file
In the file browser:

| Control | What it does |
|---|---|
| **Turn the encoder** | Moves up and down the list. |
| **Press the encoder** | Opens a folder, or loads the file. |
| **REWIND** | Goes back up a folder. |
| **SD ROOT** | Pages down the list. |
| **STOP** | Pages up the list. |
| **Hold STOP for 2 s** | Search: type the start of a file name on the on-screen keyboard. |
| **OPTIONS** | Opens the Options menu. |

Turn the encoder to your **Spectrum** folder and press it to open it.

### 5. Choose the system (the profile)
The **profile** tells the player which computer it's talking to: how loud to play, how to read the tape and which file types it can save. It must match your computer.

**Most of the time the player does this for you.** When you load a tape file made for one computer, such as a Spectrum .TAP, .TZX, .Z80, .SNA or .SZX, the player recognises it and switches to that system. The system's name and badge show with **ACTIVE** for a moment. The table in [How the player recognises each file type](#how-the-player-recognises-each-file-type) lists them all.

**Raw recordings never switch.** A **.WAV** or **.CSW** is just a recording of the sound, so it could come from any computer. It plays with whichever system is selected, so choose the right one yourself **before** loading it. (A ZX81 .TZX is the other exception: select ZX80 / ZX81 first.)

To choose the system yourself:
1. In the file browser, press **OPTIONS**. The Options menu opens with **PROFILE** at the top, showing the system in use.
2. With **PROFILE** highlighted, press the encoder. The **Profile** page opens, ready to change the system.
3. Turn the encoder until it shows **ZX Spectrum**. The page shows its badge, its levels and the file types it loads and saves.
4. Press the encoder to confirm. The system's name and badge show with **ACTIVE**, and the player sets that system's volume and recording level.
5. Press **STOP** (or **REWIND**) to go back to Options, and again for the file browser.

While you're choosing, **STOP** or **REWIND** cancels, keeps the system you had and goes straight back to Options. The player remembers your choice when it's switched off. For everything else on the Profile page, see [The Profile page](#the-profile-page).

---

## Playing a file

### Selecting a file to load
1. Turn the encoder to your tape file and press it.
2. **The player reads the file** into its memory (**Loading to PSRAM…**).
3. **It checks the system.** If the file belongs to a different computer from the one selected, the player switches to the right system by itself and shows its name and badge with **ACTIVE** for a moment. It also sets that system's output volume. Raw recordings (**.WAV** and **.CSW**) are the exception: they never switch, and play with the system you selected (see [Choose the system](#5-choose-the-system-the-profile)).
4. **The player screen opens, paused at the start of the tape**, ready to go. Nothing plays until you or the computer start it:
   - **You:** start loading on the computer (on a Spectrum, type **LOAD ""** and press ENTER; on a Spectrum 128, choose **Tape Loader**), then press the encoder.
   - **The computer:** if it's connected to **REMOTE**, it starts the tape itself when it's ready to load, and pauses it when it stops the motor.

If the screen shows **INVALID FORMAT**, the file isn't a type the player knows or it's damaged.

### The player screens
Press **SD ROOT** to step through the four screens. Every screen has the same footer along the bottom: the time left, how far through the file it is in bytes, the system badge, the speed in baud, the phase, and the percentage played.

| Screen | What it shows |
|---|---|
| **1. VU meter** | A needle meter (marked SIGNAL) that follows the tape signal going to the computer, with the file name and the play / pause symbol. The needle swings with the length of the pulses being sent: steady and high on a lead-in tone, flickering through the data, and down to zero in the gaps between blocks. You can watch the shape of the tape as it loads. |
| **2. Oscilloscope** | The tape signal drawn live as it plays, like a real oscilloscope, with its frequency (Hz) and its level in volts. |
| **3. Block list and live hex dump** | The blocks on the tape (header, data and so on) with the one playing highlighted, and the bytes being sent, shown in hex as they go. |
| **4. Digital dashboard** | A 4-digit tape counter, the time remaining as a large clock, the timing check (see [If a tape won't load](#if-a-tape-wont-load)), the output volume as a bar, and a progress bar. The footer shows the block number here (Block 3/12). |

**WAV files have their own screen**, made for recordings: a VU meter (marked WAV), the **GAIN** (how much the recording is boosted) and the **VOL** (output volume) as bars, whether it's playing or paused, the phase, the time, the file size and a progress bar.

The WAV VU meter works differently from the one for tape files. A WAV is a sound recording, not a list of pulses, so the needle shows how loud the recording is as it plays, after the **GAIN** is applied, and drops to zero when it's paused. If it sits hard against the top on the loud parts, the gain is high enough that the peaks are being clipped; if a computer won't load a quiet recording, raise the gain until the needle swings well up the scale.

### Controls while a tape is loaded
| Control | What it does |
|---|---|
| **Press the encoder** | Play / pause. |
| **Turn the encoder** | Output volume (see below). |
| **REWIND** | Back to the start of the block that's playing (if it has only just started, the block before). **Press twice quickly** to go back to the very start of the tape. On a WAV: back 10 seconds. |
| **OPTIONS** | Forward to the next block. On a WAV: forward 10 seconds. |
| **Hold OPTIONS (about 1 s)** | Swaps the signal's phase (see below). |
| **SAVE** | Zeroes the tape counter at this point, like the counter button on a real deck. On a WAV it changes the gain instead (see Volume). |
| **Hold SAVE (1 s)** | Keeps the level playing now, for this file or for the whole system (see [Keeping a level](#keeping-a-level)). |
| **SD ROOT** | Next screen. |
| **Hold STOP (1 s)** | Stops and goes back to the file browser. |

Rewinding and skipping by block works like rewinding a real tape, but exactly: handy for a multi-part game, or to try a block again. If the tape was playing it carries on from the new place; if paused, it stays paused there. The counter spins to the new position.

### Phase (normal or inverted)
Some computers load better with the tape signal the other way up. The player starts on **INVERTED**. If a computer won't load, hold **OPTIONS** for about a second to swap to **NORMAL**, rewind to the start and try again. The phase is shown on every screen (a highlighted wave in the footer when it's inverted). It goes back to INVERTED when the player is switched off.

### Volume
The level going to the computer is set **digitally** for each system. Every system has its own level, chosen for reliable loading, and the player sets it each time you load a file, so normally you never need to touch it.

If a computer still won't load, for example one that's a bit deaf (a worn or noisy cassette input), **turn the encoder** to raise or lower the level, from 0 to 128. The dashboard and the WAV screen show it as a bar. On its own, your change lasts for this tape: the next file you load starts at its usual level again. To keep it, see below.

**For WAV files**, press **SAVE** to raise the recording's gain a step at a time (it goes round from the highest back to the lowest).

#### Keeping a level
Once you've found the level that loads, you can keep it, either for **this file only** or for **every file of that system**. This is handy for a machine that needs a different level from the standard one, or for a WAV recording that's quieter or louder than most.

1. While the file is loaded (playing or paused), set the level that works: turn the encoder, and for a WAV, press **SAVE** for the gain.
2. **Hold SAVE** for about a second. A box opens, **KEEP THIS LEVEL?**, showing the level now. The tape carries on playing behind it.
3. Turn the encoder to choose, and press it to keep:
   - **This file only:** the file always loads at this level from now on, wherever it is on the card.
   - **All *(system)* files:** this becomes the system's own level, for every file of that system.
   - **Back to the system level:** only shown when this file already has its own level. It goes back to playing at the system's level.

   **STOP** or **REWIND** closes the box without changing anything.
4. A message confirms it for a couple of seconds, **NEW LEVEL SAVED**, then the player screen comes back.

For a tape file the player keeps the output volume. For a WAV it keeps the volume and the gain together.

**Which level a file plays at:** its own level if it has one, otherwise the system's level (yours, if you've kept one), otherwise the player's standard level for that system. When a file with its own level loads, a message says so for a couple of seconds.

**Where they're kept:**
- A system's level is kept in the player, so it stays when you swap cards.
- A file's level is kept on the card, in **/System/levels.txt**. The player knows the file by its name and size, so it keeps its level if you move or copy it to another folder. It stays with that card. If you edit the file so its size changes, it plays at the system's level again.

To see or reset the levels, use [The Profile page](#the-profile-page).

### Hearing the tape
With **Tools › Tape Monitor** switched **ON**, the player's speaker plays the tape as it loads, so you hear the familiar screeches and pulses just like a real cassette.

> ⚠️ **Mind your ears.** Tape data is harsh, piercing sound. At full volume it can be genuinely painful. Set the speaker's **volume wheel** low before you start, and turn it up gently. (The wheel only changes the speaker; the level going to the computer stays the same.)

### When it's finished, or to stop
- **At the end of the tape**, playback stops by itself and the progress shows 100%. Then:
  - Press **STOP** once to go back to the file browser.
  - Or press the **encoder** to rewind to the start, paused, ready to load it again.
- **To stop part-way**, hold **STOP** for a second. Playback stops and you're back in the file browser, in the same folder, ready to choose another file.

### If a tape won't load
Most loading problems come down to one of a few things. Work through them in this order:

1. **The system.** Check the right system is selected in **Options › Profile**, especially for a .WAV or .CSW, which never switch by themselves (see [Choose the system](#5-choose-the-system-the-profile)).
2. **The lead.** Make sure it's in **EAR** on both the player and the computer, pushed fully home. A worn lead or socket is a common cause of loads that come and go.
3. **The phase.** Hold **OPTIONS** for about a second to swap between INVERTED and NORMAL, rewind to the start and try again (see [Phase](#phase-normal-or-inverted)).
4. **The volume.** Turn the encoder to raise or lower the level a little and try again (see [Volume](#volume)). Some computers, and some fast loaders, like it a bit louder or quieter than the system's own level. Once it loads, hold **SAVE** to keep that level for the file or the system (see [Keeping a level](#keeping-a-level)).

**The timing check**

The player sends every pulse of the tape at an exact time, and it keeps a check on how well it managed this. The results are on the **digital dashboard**, the 4th player screen (press **SD ROOT** to get there). They're cleared each time a tape starts from the beginning, and cover the whole load.

| Reading | What it means |
|---|---|
| **LATE** *n* us @ *p*% | The latest any pulse went out, in microseconds (us), and how far through the tape that was. |
| **HELD** *n* us @ *p*% | The longest the player's timing was held up by anything else it was doing, and where. |
| **>20us** *n* | How many pulses went out more than 20 microseconds late. |
| **DRY** *n* | How many times the player's pulse buffer ran empty. Each one leaves a short gap in the signal. |
| **RS** *n* | How many times the timing fell so far behind (over 0.2 ms) that it had to start again from the current moment. Each one is also a gap. |

The readings are **green** when all is well and turn **red** if anything went wrong.

A good load reads something like **LATE 9us**, **HELD 14us**, with **>20us**, **DRY** and **RS** all at **0**. A few microseconds is nothing to a computer: even the fastest loaders allow for far more.

**What it tells you**
- **All green, but the load still failed:** the player sent the tape exactly as it is in the file. Look at the system, the lead, the phase and the volume (above), or try another copy of the file, since some tape images are faulty.
- **Red:** the player's own timing slipped during the load, and the % shows where. Try the load again. If it keeps happening, please send a photo of the dashboard, with the file's name and the firmware version from **Options › About**, to **steamysretrolab@btinternet.com**.

### ZX Spectrum memory snapshots
Emulators can save a **snapshot**: a copy of the Spectrum's whole memory and processor at one moment, such as part-way through a game. The SteamyPlayer can load a snapshot into a **real Spectrum** through the cassette port, and the Spectrum carries on from exactly where the snapshot was taken.

**Supported files**

| File | 48K | 128K |
|---|---|---|
| **.Z80** (versions 1, 2 and 3, compressed or not) | ✓ | ✓ |
| **.SZX** | ✓ | ✓ |
| **.SNA** | ✓ | – (48K only) |

**How it works**
A snapshot isn't a tape; it's a memory dump, so the Spectrum can't load it as it is. When you load one, the player builds a tape for it on the fly:
1. **A short BASIC loader** that runs by itself, loads the next part and starts it.
2. **Boot code** written specially for this snapshot. It uses the Spectrum's own loading routine in its ROM to pull in the memory.
3. **The memory itself.**

When the memory has loaded, the boot code puts everything back as it was: all the processor's registers, the border colour, the interrupt mode and, on a 128K, which memory banks were switched in. Then it jumps straight back into the program. The pulses are a little quicker than a normal Spectrum tape, but well within what the Spectrum's ROM can read.

**Loading a snapshot**
1. Select the .Z80, .SZX or .SNA file in the file browser, as for any tape. The player builds the tape (it takes a moment) and switches to the ZX Spectrum if needed.
2. On the Spectrum:
   - **48K snapshot:** type **LOAD ""** and press ENTER. On a 128K Spectrum, choose **48 BASIC** from the start-up menu first, then type **LOAD ""**. Always load a 48K snapshot in 48K mode: many 48K games crash in 128K mode because of its memory paging.
   - **128K snapshot:** on a 128K Spectrum, choose **Tape Loader**.
3. Press the encoder to play. The block list screen shows the parts as they load: *Z80 Loader*, *Loader Data*, *Boot Header*, *Boot Payload*, then *Memory Dump* (48K) or *RAM Bank 0–7* (128K).

**48K and 128K**
- **A 48K snapshot** is one block of memory (about 48 KB). It loads on any 48K or 128K Spectrum (in 48K mode), and takes around 3 to 4 minutes.
- **A 128K snapshot** holds all eight 16 KB memory banks, about 128 KB, so it takes roughly three times as long. It needs a 128K Spectrum. The time left is always shown on screen.

The player reads what kind each snapshot is from the file itself, so there's nothing to set.

**Good to know**
- The boot code lives in the first few bytes of screen memory while it works, so a few stray dots can stay at the top of the screen until the program redraws it.
- To keep a snapshot as an ordinary tape file that loads on any Spectrum without the SteamyPlayer, convert it to .TAP or .TZX (see [Convert File Type](#convert-file-type)).

---

## Saving a file

The SteamyPlayer records the programs your computer saves and turns them into tape files on the card, like recording onto a blank cassette.

### Setting up the leads
For saving, the signal goes the other way: **from the computer's MIC (cassette out / save) socket into the player's MIC socket**.

| Computer | Lead |
|---|---|
| **ZX Spectrum, ZX81 and other computers with 3.5 mm sockets** | The included 3.5 mm lead, from the computer's **MIC** to the player's **MIC**. |
| **Computers with a DIN cassette socket** | The computer's cassette lead: plug its **MIC** plug into the player's **MIC**. Leave EAR and REMOTE in as well if you like; they don't affect saving. |

> 💡 **Spectrum tip:** the Spectrum sends its save signal out of **both** its MIC and EAR sockets at the same time. So you can leave the lead in the Spectrum's **EAR** socket and just move the other end from **EAR** to **MIC** on the player. No need to reach round the back of the Spectrum between loading and saving.

### Before you save: check the system
The player reads the recording with the decoder for the **selected system** (the profile), so make sure it matches your computer before you start: see [Choose the system](#5-choose-the-system-the-profile). The save screen shows the selected system at the bottom.

### Saving, step by step
1. **In the file browser, press SAVE.** The save screen opens: an oscilloscope window for the incoming signal, a reminder of which sockets to use for this system, and **Press ENCODER to Start**.
2. **Press the encoder to start recording.** A red dot blinks, and the pulse count on the scope climbs as the signal comes in.
3. **Start the save on the computer.** On a Spectrum, type **SAVE "name"** and press ENTER. When it says *Start tape, then press any key*, press a key. You'll see the signal on the player's scope while it saves. (With the [tape monitor](#hearing-the-tape) on, you'll hear it too.)
4. **When the computer has finished** (the Spectrum shows **0 OK**), **press the encoder to stop recording.**
5. The player reads the recording (**Reading tape name…**) and opens the **SAVE AS** screen.

Press **STOP** at any point while recording to abort; nothing is saved. If nothing was received at all, the player says *Nothing to save - no tape signal* (check the lead is in **MIC** on both ends).

### What the player does with the recording
While recording, the player stores every pulse the computer sends, timed exactly. When you stop, it reads them the same way the computer itself would when loading:
- It measures each pulse and turns them into bits, then bytes, using the selected system's tape format.
- It finds the **header** block, where the computer stores the program's **name**, and checks each block against the checksum the computer saved with it.
- It builds the file from those bytes and names it after the program.

If the recording has no name, the player asks you to type one on the on-screen keyboard. For a raw type it suggests RAW_001, RAW_002 and so on. A ZX80 never saves a name, so it always asks. On a Spectrum, the decoded types need the header block with the name in it. A recording without one (a headerless or turbo-loading file) can still be saved as a raw type.

### The SAVE AS screen
The SAVE AS screen shows the program name it found (**FILE:**), the system and how many pulses were recorded (**SYS:**), and the file type, with a line saying what that type is. All the types for this system are in a row along the bottom.

| Control | What it does |
|---|---|
| **Turn the encoder** | Chooses the file type. |
| **Press the encoder** | Saves in that type. |
| **STOP** or **REWIND** | Discards the recording without saving. |

The file is saved in the **/Saves** folder, which then opens in the file browser. If a file with that name is already there, the player asks you to choose **OVERWRITE** or **NEW NAME**.

### Decoded or raw: which type to choose
Each system offers two kinds of file. For a Spectrum, that's **.TAP** and **.TZX** (decoded) or **.WAV** and **.CSW** (raw).

| | Decoded (.TAP, .TZX, .CDT, .UEF, .CAS…) | Raw (.WAV, .CSW) |
|---|---|---|
| **What's in it** | The program's actual bytes, a **byte-for-byte replica** of what the computer saved. | A recording of the sound itself: every pulse, exactly as it came in. |
| **Size** (a typical 48K Spectrum game) | About **50 KB** | About **1 MB** as .CSW, about **13 MB** as .WAV |
| **Works with** | Standard loaders that the player's decoder understands. | Anything, including turbo and custom loaders. |
| **Use it in** | Emulators, other tape players, and the SteamyPlayer. | The SteamyPlayer and most emulators and tape tools. |

**Choose a decoded type whenever you can.** It stores only the program, not the sound around it, so it's far smaller, it's exact, and it's the format emulators and archives use. It can also be converted to other types later without any loss (see [Convert File Type](#convert-file-type)).

**Choose a raw type for anything the decoder can't read**, such as a turbo loader or a copy-protected tape. If you pick a decoded type and the player can't decode the recording, it tells you (*Can't decode - try Raw .WAV / .CSW*) and moves to .WAV, so the recording isn't lost. Of the two raw types, **.CSW** is much smaller and just as exact.

### Recording level
The recording level is set for each system, so normally you never need to change it. If a computer's save doesn't come out right, turn the encoder on the save screen (before or while recording) to adjust the **threshold** shown on the scope. It goes back to the system's level when you load a file or change the system.

### How long a save can be
While it records, the player keeps every pulse in its memory, which has room for about 3.5 million pulses. How much program that holds depends on how many pulses each computer uses for a byte. Every save starts with all of that memory free.

The figures below are **approximate**:

| System | Longest save (about) |
|---|---|
| ZX Spectrum, Dragon / CoCo, Apple II | 200 KB (around 20 minutes of Spectrum loading) |
| Amstrad CPC | 190 KB |
| Oric | 130 KB |
| BBC Micro / Electron | 115 KB |
| MSX | 100 KB |
| Mattel Aquarius | 80 KB |
| ZX80 / ZX81 | 30 KB |
| Acorn Atom (300 baud) | 30 KB |

That's more than any of these computers can save in one go, apart from a fully expanded Atom saving all its memory. If a save is ever too long, the player stops recording by itself and shows **RECORDING FULL**: the end of the save is missing, but what was recorded still goes on to the SAVE AS screen.

---

## Features

### At a glance
- Plays tape files from an SD card into the cassette port of 8-bit computers, in real time and with exact timing.
- Records programs saved from the computer and turns them back into tape files, as decoded files (.TAP, .TZX, .CDT, .UEF, .CAS…) or as exact raw recordings (.WAV, .CSW).
- Converts tape files from one type to another on the player.
- Built-in **Jukebox** for chiptunes from all three classic 8-bit sound chips: AY music (.AY, .YM, .PSG), Commodore 64 SID music (.SID, PSID and RSID) and Atari 8-bit POKEY music (.SAP), with an equaliser and an oscilloscope, folder albums, your own playlists, and Line Out to an amplifier.
- Keep your own output level for a whole system or for a single file: handy for fussy machines and quiet recordings.
- Tape monitor speaker, so you hear the tape while it loads or saves.
- Screensavers with music: Starfield, Floydian, Oscilloscope and Equaliser, or all of them in turn, plus Dim to turn the screen off while the music plays.
- Colour screen with 12 themes and adjustable brightness.

### Systems supported

| System | Plays | Saves (from the computer) | Tested on real hardware |
|---|---|---|---|
| ZX Spectrum | TAP, TZX, Z80, SNA, SZX, CSW, WAV | TAP, TZX, CSW, WAV | Load and save |
| ZX80 / ZX81 | P, 81, O, 80, S, TZX, CSW, WAV | CSW, WAV (not reliable) | Load. Saving to WAV / CSW is not reliable: the ZX81's save signal is weak, and noise on the recording can make the ZX81 stop loading it back early. |
| Amstrad CPC | CDT, CSW, WAV | CDT, CSW, WAV | Load and save |
| BBC Micro / Electron | UEF, CSW, WAV | UEF, CSW, WAV | Load and save (1200 baud) |
| MSX / MSX2 | CAS, TSX, CSW, WAV | CAS, TSX, CSW, WAV | Load and save |
| Oric 1 / Atmos | TAP, CSW, WAV | TAP, CSW, WAV | Load and save |
| Dragon 32/64 | CAS, CSW, WAV | CAS, CSW, WAV | Load; save to come |
| TRS-80 Color Computer (CoCo) | CAS, CSW, WAV | CAS, CSW, WAV | Load; save to come |
| Acorn Atom | TAP, UEF, CSW, WAV | TAP, CSW, WAV | In development |
| Apple II / II+ / IIe | BIN, CAS, CSW, WAV | BIN, CSW, WAV | In development |
| Mattel Aquarius | CAQ, CSW, WAV | CAQ, CSW, WAV | Load and save |
| Atari 2600 (Starpath Supercharger tape loader) | Supercharger tape files | – (the Supercharger only loads) | In development |

> 💡 **More systems on the way.** My aim is to bring as many tape-based computers to the SteamyPlayer as I can. New systems arrive as firmware updates (see [Updating the firmware](#updating-the-firmware)). Is there a machine you'd like to see supported? Get in touch at **steamysretrolab@btinternet.com**.

- Choose the system in **Options › Profile**. Each system has its own output volume, recording level and WAV level, set for reliable loading. You can keep your own levels for a system or for single files: see [Keeping a level](#keeping-a-level).
- **Automatic system detection:** when you load a native tape file, the player checks which system it belongs to and switches to that profile for you. It shows the new system on screen for a moment, and keeps that system selected afterwards. See the next section for how each file type is recognised.
- **Snapshots** (.Z80, .SZX and .SNA) from emulators load into a real Spectrum, 48K and 128K: see [ZX Spectrum memory snapshots](#zx-spectrum-memory-snapshots).
- **WAV files** play on any system.
- **Motor control** is supported: a computer with a cassette motor relay can start and pause the player.

#### How the player recognises each file type

| File type | Switches to |
|---|---|
| SNA, Z80, SZX | ZX Spectrum |
| P, 81, O, 80, S | ZX80 / ZX81 |
| CDT | Amstrad CPC |
| TSX | MSX / MSX2 |
| CAQ | Mattel Aquarius |
| BIN | Apple II |
| TAP | Read from the file: a Spectrum header means **ZX Spectrum**, an Oric sync byte means **Oric**, anything else is treated as **Acorn Atom**. |
| CAS | Read from the file: an MSX header means **MSX**. A Dragon / CoCo leader means **Dragon** or **CoCo**, told apart by the program's load address. A machine-code program stays on CoCo if CoCo is already selected, otherwise it goes to Dragon. Anything else is treated as **Apple II**. |
| UEF | Read from the file: 300 baud Atom blocks mean **Acorn Atom**, otherwise **BBC Micro / Electron**. If Atom is already selected, it stays on Atom. |
| TZX | **Shared by the ZX Spectrum and the ZX80 / ZX81.** If ZX80 / ZX81 is selected it stays there, otherwise it goes to ZX Spectrum. **To play a ZX81 .TZX, select ZX80 / ZX81 first.** |
| WAV, CSW | **Never switch.** These are raw recordings, so they could come from any machine and play with the system you have selected. A WAV starts at that system's WAV level. |

### Playing a tape
See [Playing a file](#playing-a-file): the player screens, rewind and fast forward, phase, volume, the tape monitor, and what to check [if a tape won't load](#if-a-tape-wont-load).

### Saving from the computer
See [Saving a file](#saving-a-file): setting up the leads, recording, the SAVE AS screen and choosing a file type.

### Jukebox

**Options › Jukebox** is a music player for 8-bit chiptunes. It plays:
- **AY music** (.AY, .YM, .PSG): the sound chip of the ZX Spectrum 128, Amstrad CPC, MSX and Atari ST.
- **Commodore 64 SID music** (.SID): both kinds of file, **PSID** and **RSID**, including tunes with speech and samples (like *Ghostbusters*). The player runs the tune's own C64 code and plays it through its own model of the SID chip, as a 6581 or 8580 with PAL or NTSC timing, whichever the file asks for.
- **Atari 8-bit POKEY music** (.SAP): every kind of SAP file in general use, including tunes with speech and samples. The player runs the tune's own Atari code and plays it through its own model of the POKEY chip. See [Atari POKEY music](#atari-pokey-music-sap) below.

**Where the music goes**
- Put your tunes anywhere inside the **/Chiptunes** folder on the SD card. The first time you open the Jukebox it makes **/Chiptunes/AY**, **/Chiptunes/SID** and **/Chiptunes/POKEY** for you, but these are only suggestions: name and arrange your folders however you like, as many levels deep as you like. Each tune plays with the right chip from its file type, wherever it is.
- Two places are fixed: your playlists live in **/Chiptunes/Playlists**, and the SID song length list must be in **/Chiptunes/SID** (see [SID song lengths](#sid-song-lengths)).
- Each folder plays like an album: next, previous and shuffle stay inside the folder the tune came from.
- **Playlists**: build your own lists on the player, mixing AY, SID and POKEY tunes from any folders. See [Playlists](#playlists) below.

**Playing a tune from the file browser**
- Tunes also show in the normal file browser, in /Chiptunes or any other folder. Choose one and press the encoder, just as you would pick a game: it opens straight in the Jukebox player.
- **STOP** takes you back to the file browser, on the same file.
- In the player, next and previous stay inside that folder.

**File list**
- **Turn** the encoder to choose; **press** to open a folder or play a tune.
- **SD ROOT** / **OPTIONS**: page down / up. **REWIND**: up one folder. **STOP**: back to Options.
- **SAVE**: start a new playlist (see below).
- **Hold RECORD for 2 s** on a tune: use it as the screensaver music (**My Tune**). On a playlist: use the playlist (**Playlist**).

**Player**
- **Press** the encoder: play / pause.
- **Turn**: next / previous tune. A quick spin skips several and plays where it stops. A file with several tunes in it (common for .SID and .AY) steps through them before moving on.
- **REWIND**: back to the start of the tune; in the first 3 seconds, the previous tune.
- **OPTIONS**: play mode, **In Order**, **Repeat** or **Shuffle**.
- **SD ROOT**: equaliser or oscilloscope.
- **STOP**: back to the list.
- **Hold RECORD for 2 s**: use this tune as the screensaver music (**My Tune**).

#### Playlists

Your playlists are kept in **/Chiptunes/Playlists**. In the Jukebox they're always at the top of the list, under **[PLAYLISTS]**.

*Making a playlist*
1. In the Jukebox file list, press **SAVE**. The header changes to **NEW PLAYLIST**, with the number of tunes chosen on the right.
2. Browse the folders as normal: the encoder opens a folder and **REWIND** goes back up.
3. **Press** a tune to add it. It's marked with a **+**. Press a marked tune again to take it out. The tunes play in the order you add them.
4. When you've finished, press **SAVE**. At **FINISHED?**, press the encoder to go on, or **STOP** to carry on choosing.
5. Type a name on the keyboard (it suggests PLAYLIST_1, PLAYLIST_2 and so on) and **hold the encoder** to save it.

To give up without saving, press **STOP**. If you've chosen any tunes, the player asks first.

*Playing a playlist*
Open **[PLAYLISTS]** and press a playlist (shown as **[LIST]** and its name). Its tunes are listed in order: press one to play from there. A playlist plays like a folder: next, previous, In Order, Repeat and Shuffle all stay inside it. **REWIND** goes back to your playlists.

*Changing a playlist*
- **Add or remove tunes:** open the playlist and press **SAVE**. Its tunes are already marked with a **+**. Add and remove tunes as when making one, then press **SAVE** and keep the same name to replace it. (A new name saves a copy and leaves the original as it was.)
- **Change the order:** open the playlist and **hold the encoder** on a tune for about half a second to pick it up. **Turn** to move it, then **press** to drop it. The new order is saved straight away. **STOP** puts it back where it was.
- **Rename or delete:** a playlist is an ordinary file, so use the [File manager](#file-manager).

*If a tune goes missing*
If a tune in a playlist has been deleted or moved, it's shown dimmed with **(missing)**, and the playlist skips it when playing. Put the file back where it was and it plays again, or edit the playlist to take it out.

*The playlist file*
A playlist is a plain text (.TXT) file with one tune per line, written as its full path on the card, for example `/Chiptunes/SID/Last_Ninja.sid`. Lines starting with `#` are ignored. You can read it in the [text viewer](#text-viewer), or write and edit playlists on a computer.

#### SID song lengths
A .SID file doesn't say how long its tunes are: on a real C64 the music just keeps looping. For exact lengths, the player uses the song length list from the High Voltage SID Collection (HVSC), **Songlengths.md5**. It isn't supplied with the SteamyPlayer, but it's free to download.

**Setting it up (once)**
1. Download the High Voltage SID Collection from its official site, [hvsc.c64.org](https://hvsc.c64.org/).
2. In the download, find **Songlengths.md5** in the **DOCUMENTS** folder.
3. Copy it onto the SD card, into the **/Chiptunes/SID** folder. It must be on the card: the player can't see it anywhere else.
4. Play any SID in the Jukebox. The first time, the top of the screen shows **Indexing song lengths (once)…** for a few seconds while the player makes a quick index of it (**Songlengths.idx**, next to it). After that, tunes start straight away.

**With the list**, every tune in it shows its length, the progress bar moves, and the tune fades out neatly at its end, then the next tune (or the next tune in the file) plays. When a newer HVSC comes out, just copy its Songlengths.md5 over the old one; the player rebuilds its index by itself.

**Without the list**, or for a tune that isn't in it, the time shows **--:--** and the progress bar doesn't move. The tune still ends by itself: when it goes quiet for a few seconds, or once the player hears it repeat (that takes one pass plus about a minute), or after 6 minutes at most. So a tune can play on for a while before the next one starts.

The list only matches the SID files exactly as they are in HVSC. A tune from somewhere else, or one that has been changed, plays as an unlisted tune.

#### Atari POKEY music (.SAP)
The POKEY was the sound chip of the Atari 400, 800, XL and XE computers. A .SAP file holds a tune's own Atari code and data; the player runs it on its own model of the Atari's processor and POKEY chip, much as it does for SID tunes.

**Where to get tunes.** The Atari SAP Music Archive (ASMA, [asma.atari.org](https://asma.atari.org/)) is a large, free collection of Atari music. It isn't supplied with the SteamyPlayer: download it yourself and copy the tunes you want into **/Chiptunes/POKEY** (or any folder inside /Chiptunes).

**Lengths are built in.** SAP files say how long each tune is, so the time and progress bar work straight away, with no extra list to copy. A tune with no length plays until it goes quiet, or for 6 minutes at most.

**What's shown.** The info line shows **POKEY**, the tune number, **PAL** or **NTSC**, **STEREO** for tunes written for two POKEYs, and the composer when the file names one. The oscilloscope shows the POKEY's four channels, **P1** to **P4**.

**Good to know**
- Stereo tunes play in mono, both POKEYs mixed together.
- Tunes with speech or samples (for example *Ghostbusters*) keep the Atari's processor busy all the time. The player runs it on its second core, so the screen stays responsive. The **CPU a/b%** reading shows how busy the sound (a) and the Atari processor (b) are.
- Not supported: the rare "type R" SAP files, which hold raw POKEY recordings instead of a program.

#### Good to know
- The music plays through the player's speaker. With **Tools › Line Out Audio** it also plays from **EAR** to an amplifier; see [Connecting the SteamyPlayer to an Amplifier](#connecting-the-steamyplayer-to-an-amplifier).
- While a SID plays, the screen shows **CPU a/b% xN**: how busy the player is making the sound (a) and running the C64 code (b), and how finely it's working (x2 to x8). It adjusts itself; if it ever can't keep up, the reading turns yellow.
- Not supported: SID tunes written for two or three SID chips, and RSID tunes that need C64 BASIC.

### Screensaver

**Options › SCREENSAVER** sets a screensaver that comes on when the player has been left alone for a while, with music if you like. A new player starts with it **OFF**. It never starts while a tape is playing or saving.

| Setting | Choices |
|---|---|
| **Screensaver** | **OFF**, Starfield, Floydian, Oscilloscope, Equaliser, Dim or All. With OFF, the other settings are hidden until you choose one. |
| **Start after** | **NOW** (shows it straight away, to try it), or 5 to 30 minutes. If you turn the screensaver OFF and later choose one again, the time you had comes back. |
| **Music** | OFF, Theremin, Arcade AY, Arcade SID, Arcade POKEY, Blue Danube, All, Chiptunes, My Tune or Playlist. |
| **Change every** | Only with **All**: how often it moves on to the next screensaver, 30 seconds to 30 minutes. |

Press a setting to change it, turn the dial, and press again to keep it (**REWIND** or **STOP** cancels).

**The screensavers**
- **Starfield:** a flight through space, with drifting stars and nebulae, passing planets and suns, and the odd jump to hyperspace.
- **Floydian:** a psychedelic, full-colour plasma that pulses, ripples and morphs.
- **Oscilloscope:** the music drawn as live waveforms.
- **Equaliser:** the Jukebox's equaliser, nearly full screen.
- **Dim:** turns the screen off while the music plays, and back on when you wake it.
- **All:** shows Starfield, Floydian, Oscilloscope and Equaliser in turn, changing at the time set in **Change every**.

Starfield and Floydian move in time with the music; with Music OFF they carry on by themselves.

**The music**
- **Theremin**, **Blue Danube** and **Arcade** are built in. Arcade comes in three versions, one for each sound chip: the same tune arranged for the AY (Spectrum, Amstrad), the SID (Commodore 64) with its filter bass and pulse-width lead, and the POKEY (Atari 8-bit) with its buzzing bass.
- **All** plays the five built-in tunes in turn.
- **Chiptunes** plays everything in **/Chiptunes**.
- **My Tune** and **Playlist** play a tune or a playlist you've chosen: hold **RECORD** for 2 s on it in the [Jukebox](#jukebox).
- With Chiptunes or Playlist, the player asks for the play order: Normal or Shuffle.

**While it shows**

| Control | What it does |
|---|---|
| **Turn the encoder** | Next or previous track (with All, Chiptunes or a Playlist). Each track's name shows along the bottom for a few seconds as it starts. With a single tune there's nothing to skip to, so turning leaves the screensaver. |
| **Press the encoder** | Pause: the music and the picture stop, and the track's name stays along the bottom. Press again to carry on. |
| **SD ROOT** | Next screensaver; the music carries on, and the new one becomes your choice. With All it moves on and starts the Change every time again; from Dim it turns the screen back on with the next one. |
| **STOP**, **REWIND** or **OPTIONS** | Leaves the screensaver. |

With [Line Out Audio](#connecting-the-steamyplayer-to-an-amplifier) on, the screensaver music also plays through your amplifier.

> ⚠️ **Photosensitivity:** the screensavers contain moving patterns and gradual changes of brightness and colour, but no rapid flashing. If you have photosensitive epilepsy, or are sensitive to moving patterns, choose the Oscilloscope or Dim, or set **Screensaver** to OFF.

*In development: the screensavers and their settings may change before release.*

### File list
- Browse folders on the SD card.
- **Search** by the start of the file name.
- Sort order (**Tools › Sort**): FAT (card order), Alphabetical, Numeric or by Type.
- .TXT files open in the built-in [text viewer](#text-viewer).
- Chiptunes (.AY, .YM, .PSG, .SID, .SAP) open in the [Jukebox](#jukebox) player.

### Text viewer
Any **.TXT** file on the card can be read on the player: choose it in the file browser and press the encoder. That includes the reports from **Dump Tape Info to SD**, a README on the card, or your own notes. Long lines wrap to fit the screen.

| Control | What it does |
|---|---|
| **Turn the encoder** | Scrolls up or down a line at a time. |
| **SD ROOT** | Next page. |
| **OPTIONS** | Previous page. |
| **Press the encoder** | Switches between large text (10 lines a page) and small text (17 lines a page). Your place in the file is kept. |
| **STOP** | Closes the file and goes back to the file browser. |

The footer shows which lines you're looking at, for example **Ln 11-20 / 85**. Tape Info reports open in small text, so their hex dumps line up.

### Options menu
| Item | What it does |
|---|---|
| PROFILE › | Opens the Profile page, ready to change the system: see [The Profile page](#the-profile-page). |
| TOOLS › | Opens the Tools menu (below). |
| JUKEBOX › | Music player for AY, SID and POKEY chiptunes in the **/Chiptunes** folder: see [Jukebox](#jukebox). |
| SCREENSAVER › | Screensavers with music, which come on when the player is left alone: see [Screensaver](#screensaver). |
| Theme | Cool (the standard black, cyan and white look), LCD, Phosphor, Amber, Spectrum, C64, CPC, Teletext, Pocket, Dark Mode, High Contrast or Synthwave. Turn the dial to preview each one, press to keep it, or press Rewind or Stop to go back to the one you had. Each theme keeps all text, meters and the STEAMYPLAYER ESP logo readable. |
| About | Firmware version, hardware (CPU, flash and memory), memory in use, and where to find the licences. |

### The Profile page
**Options › PROFILE** opens the Profile page for the system in use, with its badge on the right.

| Row | What it shows or does |
|---|---|
| **System** | The system in use. The page opens ready to change it: turn the encoder to choose, press to keep (its name and badge show with **ACTIVE**). **STOP** or **REWIND** keeps the one you had and goes back to Options. To change it again later, press on System. |
| **Tape volume** | The output volume tape files of this system start at (0 to 128). |
| **WAV volume** | The output volume WAV files start at with this system selected (0 to 128). |
| **WAV gain** | How much WAV recordings are boosted (0.4 to 3.0). |
| **Reset to default** | Only shown when you've kept your own level for this system. Puts its tape volume, WAV volume and WAV gain back to the player's standard levels. |
| **Reset file levels (*n* files)** | Only shown when files of this system have their own level. Puts all of them back to the system's level. |

A level you've kept shows in **yellow**, so you can see at a glance where it differs from the standard. The levels are set while a file plays, not here: see [Keeping a level](#keeping-a-level). With System kept, the encoder moves between System and the Reset rows.

Under the rows, the page lists the file types the system **loads** and **saves**. Every system can also save a raw **CSW** or **WAV** recording. The Atari Supercharger is load only, so it shows **Saves: none (load only)**, and **Tape copy: CSW WAV** for copying an original tape into the player.

### Tools menu
| Item | What it does |
|---|---|
| File Manager › | **Delete File**, **Rename File**, **Copy File**, **Move File**, **Create Folder** and **Convert File Type**: see [File manager](#file-manager). |
| Dump Tape Info to SD | Reads a tape file and saves a text (.TXT) file about it in the **/File_dump** folder: a summary (size, system, number of blocks, length), a list of all its blocks, and a complete hex dump of the file. You can read it on the player in the text viewer, or on a computer. Choose several files in a row; STOP finishes. (Not for .WAV files.) |
| Tape Monitor | Turns the tape monitor speaker ON or OFF for loading and saving. |
| Menu Sounds | Turns the menu beeps ON or OFF. |
| Line Out Audio | OFF, or the Line Out volume (10% to 100%). Also plays the Jukebox and screensaver music from the **EAR** socket, to use an amplifier. Press, turn to set (a tune plays so you can hear it), press to keep. Needs a filter lead: see [Connecting the SteamyPlayer to an Amplifier](#connecting-the-steamyplayer-to-an-amplifier). The first time, it asks you to confirm. |
| Brightness | Screen brightness, 10% to 100%. |
| Sort | The order of the file browser: FAT (Raw, the card's own order), Alpha, Numeric or Type. Press, turn to choose, press to keep. |
| Clear Buffers | Frees the player's memory; shows how much is in use. |
| UPDATE FIRMWARE | Installs new firmware from a .bin file in the **/System** folder on the SD card: see [Updating the firmware](#updating-the-firmware). |

### File manager
**Tools › File Manager** lets you look after the files on the card from the player itself, without taking the card out.

> ⚠️ **Deleting, renaming and moving can't be undone.** There's no recycle bin on the player: a deleted file is gone for good, and a renamed or moved file is only where you put it. Keep a copy of anything important on your computer.

**Good to know before you start**
- **Delete, Rename, Copy and Move work on files only, not folders.** To rename or delete a folder, use a computer.
- **Names can be up to 22 characters.**
- **Renaming keeps the file type.** The extension (.TAP, .TZX…) stays as it is and can't be changed by renaming. To change a file's type, use **Convert File Type**.
- **Copying and moving never overwrite.** If the destination folder already has a file with that name, the new one is saved with **_COPY** added (then _COPY2, _COPY3…).

**Finding the file**
Each function opens a file browser that works like the normal one:

| Control | What it does |
|---|---|
| **Turn the encoder** | Moves through the list. |
| **Press the encoder** | Opens a folder. |
| **SD ROOT** / **OPTIONS** | Page down / up. |
| **REWIND** | Up a folder. |
| **STOP** | Back to the File Manager menu. |
| **Hold SAVE for 2 s** | Chooses the highlighted file (the action itself is below). |

| Item | What it does and how to use it |
|---|---|
| **Delete File** | Deletes a file. Browse to it and **hold SAVE for 2 s**. A confirm screen shows the file's name: press **SAVE** again to delete it, or **STOP** / **REWIND** to keep it. |
| **Rename File** | Gives a file a new name. Browse to it and **hold SAVE for 2 s**. The keyboard opens with the current name (without its extension) ready to edit. **Hold the encoder** to save. If another file already has that name, the player says so and nothing changes. |
| **Copy File** | Puts a copy of a file in another folder. Browse to the file and **hold SAVE for 2 s** (*FILE SELECTED!*). Then open the folder you want the copy in and **hold SAVE for 2 s** again to paste. A progress bar shows while it copies. |
| **Move File** | Moves a file to another folder. The same as Copy, but the file is taken out of its old folder. Moving within the card is usually instant. |
| **Create Folder** | Makes a new folder. The keyboard opens straight away: type the name and **hold the encoder** to create it. It's made in the folder you were last in in the file browser. |
| **Convert File Type** | Converts a tape file into another type, such as .TAP to .TZX or a .WAV recording to a proper tape file. See [Convert File Type](#convert-file-type). |

**The on-screen keyboard** (Rename and Create Folder)

| Control | What it does |
|---|---|
| **Turn the encoder** | Moves around the keys. |
| **Press the encoder** | Types the highlighted key. |
| **Hold the encoder** | Saves the name. |
| **STOP** | Deletes the last character. |
| **SD ROOT** | Switches between capitals **[ ABC ]**, small letters **[ abc ]** and numbers and symbols **[ 123 ]**. |
| **REWIND** | Goes back without saving. |

---

## Connecting the SteamyPlayer to an Amplifier

With **Tools › Line Out Audio** switched on, the Jukebox and the screensaver music also play from the **EAR** socket, so you can enjoy your chiptunes through a hi-fi, powered speakers or an amplifier. The sound is mono, so it plays from both speakers.

> ⚠️ **Always use a Line Out filter lead (a low-pass filter lead) to connect an amplifier.**
> The EAR socket is made for computers. The music leaves it as a very fast on-off signal, switching 125,000 times a second (125 kHz). That's far too high to hear, but it's strong. Computers ignore it; an amplifier may not. Fed straight into an amp it can overload the input, make the amp unstable or overheat the tweeters. A filter lead removes the 125 kHz signal and lets the music through untouched.
> The first time you switch Line Out Audio on, the player shows this warning and asks you to confirm.

### Switching it on and setting the volume

1. Plug the filter lead into **EAR** on the SteamyPlayer and into an **AUX**, **LINE**, **CD** or **TAPE** input on the amplifier. Don't use a **PHONO** (turntable) or **MIC** input; those are far too sensitive. Turn the amplifier's volume down.
2. Go to **Options › Tools › Line Out Audio** and press the dial. The first time, read the warning and press the dial to confirm (**STOP** cancels).
3. The setting turns yellow and the **Arcade** tune starts playing, so you can hear the level on your amplifier. Turn the dial to set the Line Out volume, from **10%** to **100%** in steps of 10%. Turn it below 10% for **OFF**.
4. Press the dial to keep it. The tune stops. (**REWIND** or **STOP** puts back what you had.)
5. Start a tune in the Jukebox (**LINE OUT** shows in green under the play mode) and set the amplifier's volume as you like.

New players start at **80%**.

> 💡 **If it sounds distorted or crackly on loud passages**, the amplifier's input is being overdriven: turn the Line Out volume down a step or two, and turn the amplifier up instead.

To switch Line Out off, press **Line Out Audio** and turn the dial down to **OFF**.

Good to know:
- The SteamyPlayer's speaker keeps playing. Turn it down with its volume wheel if you only want the amplifier.
- Line Out only plays the Jukebox and screensaver music. It's never on while a tape is loading or saving: before every tape plays, the EAR socket goes back to that system's own tape level, and the screensaver never starts while a tape is playing or saving. So you can leave Line Out on and still load and save as normal.
- The music changes tracks with the dial as usual; the Line Out volume is only set in **Tools**.

### Building a Line Out filter lead

**Parts**
- A **3.5 mm mono** jack plug for the SteamyPlayer's EAR socket. (EAR and MIC are 3.5 mm; REMOTE is 2.5 mm.)
- For the amplifier: a 3.5 mm **stereo** jack plug (AUX inputs), or two **phono (RCA)** plugs.
- One **1 kΩ** resistor, ¼ W (colour bands brown, black, red).
- One **10 nF** capacitor, ceramic or film, 50 V or more (often marked **103**).
- Screened audio cable, and some heat-shrink sleeving.

**Circuit**

```
EAR plug TIP ────[ 1 kΩ ]────┬───────────► amp LEFT   (stereo plug tip, or left phono pin)
                             ├───────────► amp RIGHT  (stereo plug ring, or right phono pin)
                           ═════ 10 nF
                             │
EAR plug SLEEVE ─────────────┴───────────► amp GROUND (stereo plug sleeve, or both phono shells)
```

**Building it**
1. Fit the resistor and capacitor at the SteamyPlayer end, inside the plug shell if there's room, or just behind it under heat-shrink.
2. Solder one leg of the resistor to the **tip** of the EAR plug.
3. Join the other leg of the resistor to one leg of the capacitor. This point is the filtered output.
4. Solder the other leg of the capacitor to the **sleeve** (ground) of the EAR plug.
5. Wire the filtered output to the cable's inner core(s), and the EAR plug sleeve to the cable's screen.
6. At the amplifier end, connect the core to **both** left and right (stereo plug tip and ring, or both phono pins), and the screen to ground (stereo plug sleeve, or both phono shells).
7. Insulate everything with heat-shrink so nothing can touch.

**Checking it with a meter before use**
- EAR plug tip to the amp plug's left and right: about 1 kΩ.
- EAR plug tip to EAR plug sleeve: open circuit (no reading). If you get a low reading, the capacitor is shorted or wired wrongly.
- Amp plug left/right to ground: no short.

**How it works**

The 1 kΩ resistor and 10 nF capacitor make a low-pass filter that starts to cut at about 16 kHz. Everything you can hear passes; the 125 kHz signal is cut to about an eighth (−18 dB). The resistor costs less than 1 dB of level into a normal amplifier input. For extra protection you can build two stages one after the other (1 kΩ + 10 nF, then another 1 kΩ + 10 nF). That cuts 125 kHz much further, with only a gentle roll-off of the very top treble.

---

## Convert File Type

Converts a tape file on the SD card into another file type without any cables. You can turn a .TAP into a .TZX, a .TZX into a .CSW, or a .WAV recording into a proper tape file such as .TZX, .CDT or .CAS.

The player reads the file the same way it would play it. Then it decodes the file the same way it decodes a recording from your computer, so the result is the same as playing the tape into SAVE, but exact.

### Before you start

**Select the right system first** (the machine profile). The profile decides how the file is read and which file types you can save it as. A .WAV is read with the selected profile's decoder. If the wrong system is selected, it can't be decoded and only the raw types (.WAV / .CSW) will work.

A native file for another machine switches the system while it's being converted, the same as when you load it (see *How the player recognises each file type*). Your selected system comes back when you've finished. WAV and CSW files never switch, so select the right system before converting them.

### Converting a file

1. Go to **Tools › File Manager › Convert File Type** (the last item in the list).
2. Find the file:
   - **Turn the encoder** to move through the list.
   - **SELECT** (press the encoder) opens a folder.
   - **SD ROOT** pages down and **OPTIONS** pages up.
   - **REWIND** goes up a folder.
   - **STOP** goes back to the File Manager.
3. Press **SELECT** on the file. The player reads it. A long .WAV shows a progress bar, and **STOP** cancels it.
4. The **SAVE AS** screen opens, the same one used after recording from a computer. It shows the tape name it found and the system.
   - **Turn the encoder** to choose the file type.
   - **Press the encoder** to save.
   - **REWIND** or **STOP** cancels without saving.
5. The new file is saved in the **/Saves** folder, which opens when the save is done.

If no name is found on the tape (turbo loaders, headerless files, or a ZX80, which never saves a name), the player asks for a name on the keyboard.

### What can be converted

| System | Reads | Can save as |
|---|---|---|
| ZX Spectrum | TAP, TZX, Z80, SNA, SZX, CSW, WAV | TAP, TZX, CSW, WAV |
| ZX80 / ZX81 | P, 81, O, 80, TZX, CSW, WAV | P (ZX81), O (ZX80), CSW, WAV |
| Amstrad CPC | CDT, CSW, WAV | CDT, CSW, WAV |
| BBC / Electron | UEF, CSW, WAV | UEF, CSW, WAV |
| MSX / MSX2 | CAS, TSX, CSW, WAV | CAS, TSX, CSW, WAV |
| Oric 1 / Atmos | TAP, CSW, WAV | TAP, CSW, WAV |
| Dragon 32/64, TRS-80 CoCo | CAS, CSW, WAV | CAS, CSW, WAV |
| Acorn Atom | TAP, UEF, CSW, WAV | TAP, CSW, WAV |
| Apple II | BIN, CAS, CSW, WAV | BIN, CSW, WAV |
| Mattel Aquarius | CAQ, CSW, WAV | CAQ, CSW, WAV |

**.CSW** and **.WAV** are raw recordings. They copy the signal exactly, so they work for any tape, including turbo loaders.

The other types are decoded files. They need a standard loader that the player's decoder understands. If a file can't be decoded, the player says so and moves to the raw types.

### Good to know

- **WAV files** must be normal PCM, 8 or 16-bit, mono or stereo (the left channel is used). Recordings made by the SteamyPlayer, or by most PC recording software, are fine. Compressed WAVs won't open.
- **Snapshots** (.Z80, .SNA, .SZX) can already be loaded on a real Spectrum with the SteamyPlayer, which plays them as a tape with a loader. Converting one gives you an ordinary tape file (.TAP / .TZX) that will load on any Spectrum without a SteamyPlayer, from any tape file player or written to a real cassette.
- **The loaded tape is cleared.** Converting uses the player's tape memory, so any tape loaded in the player is unloaded. Load it again afterwards.
- **The original file is never changed.** The converted copy goes to /Saves.
- **Example:** Converting a .WAV of *Pssst* to .TZX, then that .TZX to .TAP, gave identical data in all three files, and both converted files loaded on a real Spectrum.

---

## Updating the firmware

New firmware adds features and fixes problems. The player updates itself from the SD card, and keeps all your settings.

### Which version you have
The version is shown at the bottom right of most screens (for example **7.00**), and in **Options › About**. What changed in each version is in the [changelog](CHANGELOG.md).

### What you need
A new firmware comes as two files with the same name:
- **The firmware**, for example `SteamyPlayer_7.00_19122026.bin`: the version (7.00) and the date it was made (19 Dec 2026) are in the name.
- **Its release notes**, for example `SteamyPlayer_7.00_19122026.txt`: what's new. The player shows these before you install.

### Installing an update
1. **Copy both files into the `/System` folder** on the microSD card. If the card has no `/System` folder, make one, at the top level of the card.
2. Put the card in the player and power it from the USB lead.
3. Go to **Options › Tools › UPDATE FIRMWARE**. The player reads the folder and lists every firmware file in it, newest first.
4. **Choose the file:** turn the encoder to highlight it, then press the encoder.
5. **The player checks the file** before it changes anything: a tick appears as each check passes. **STOP** cancels.
6. **Check the details:** the screen shows your version and the new one, for example **v7.00 → v7.01**. Press **OPTIONS** to read what's new (STOP to go back).
7. **Hold SAVE for 2 seconds** to install. A ring fills while you hold it; let go early and nothing happens. This stops an update starting by accident.
8. **Wait while it installs.** The screen shows the progress. **Don't unplug the player or take the card out** until it has finished.
9. The player shows **UPDATE COMPLETE** and restarts by itself. The file browser then shows **Now running v7.01** once: press any button.

After a successful update the file is renamed with **.done** on the end (for example `SteamyPlayer_7.01_05012027.bin.done`), so it isn't offered again. You can delete it from the card.

### The firmware list

Each file has a label beside it. Its colour follows the theme you've chosen.

| Label | Means |
|---|---|
| **NEWER** | A later version than the one you have. This is the normal update. |
| **SAME** | The version you already have. Installing it puts the same firmware on again, which can help if something isn't working right. |
| **OLDER** | An earlier version. The player warns you before it installs it. Only go back to an older version if you've been asked to, or if the newer one has a problem. |
| **?** | The version can't be read. It may not be SteamyPlayer firmware. The player warns you before it installs it. |

Firmware from before version 6.40 shows its version without a date.

### The checks
Before anything is written, the player reads the whole file and checks that:
- it's **SteamyPlayer firmware**;
- it's **made for this player's chip** (ESP32-S3);
- it **fits** in the space for updates;
- it **isn't damaged**: every firmware file carries a checksum of itself, and the player works it out again and compares the two.

If any check fails, the player says why and nothing is changed. Copy the file onto the card again and try once more.

### If something goes wrong
The player writes the new firmware into a separate area of its memory, and only switches over once all of it has been written and checked. So if an update can't finish, the player **keeps the firmware it had**:
- If the file can't be read or written, for example the card is pulled out, the screen says **UPDATE STOPPED**, gives the reason, and confirms **Your player is unchanged and still running** the version you had.
- If the power goes off part-way, the player simply starts with the version it had next time it's switched on. Run the update again.

If the player ever won't start after an update, contact **steamysretrolab@btinternet.com** for help.

---

## Notices

- **Changes without notice.** Steamy's Retro Lab is continually improving the SteamyPlayer. Features, specifications, firmware and this manual may be changed, added to or withdrawn at any time without prior notice.
- **Pictures and screens** in this manual are for illustration only and may differ from your player and its firmware.
- **Accuracy.** Every care has been taken to make this manual accurate, but errors and omissions are excepted (E&OE), and Steamy's Retro Lab can't accept responsibility for them.
- **Trademarks.** All product names, trademarks and registered trademarks mentioned belong to their respective owners. They're used only to identify the computers and file formats the SteamyPlayer works with, and don't imply any endorsement.
- **Licences.** The SteamyPlayer firmware, hardware design and this manual are © 2026 Steamy's Retro Lab, all rights reserved: see [LICENSE.md](LICENSE.md). The firmware is built with open-source software, which stays under its own licences: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **Your rights.** None of this affects your statutory rights.
