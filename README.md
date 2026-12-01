# SteamyPlayer-ESP
The Virtual DataDeck for real 8 bit Retro systems

> **Work in progress.** This manual is being written alongside the firmware and will grow as features are finished and tested.

## Contents
- [Features](#features)
  - [Systems supported](#systems-supported)
  - [Playing a tape](#playing-a-tape)
  - [Saving from the computer](#saving-from-the-computer)
  - [File list](#file-list)
  - [Options menu](#options-menu)
  - [Tools menu](#tools-menu)
- [Convert File Type](#convert-file-type)

---

## Features

### At a glance
- Plays tape files from an SD card into the cassette port of 8-bit computers, in real time and with exact timing.
- Records programs saved from the computer and turns them back into tape files, as decoded files (.TAP, .TZX, .CDT, .UEF, .CAS…) or as exact raw recordings (.WAV, .CSW).
- Converts tape files from one type to another on the player.
- Built-in AY music player (.AY, .YM, .PSG) with an equaliser and an oscilloscope.
- Tape monitor speaker, so you hear the tape while it loads or saves.
- Screensavers with music.
- Colour screen with themes and adjustable brightness.

### Systems supported

| System | Plays | Saves (from the computer) | Tested on real hardware |
|---|---|---|---|
| ZX Spectrum | TAP, TZX, Z80, SNA, SZX, CSW, WAV | TAP, TZX, CSW, WAV | Load and save |
| ZX80 / ZX81 | P, 81, O, 80, S, TZX, CSW, WAV | P (ZX81), O (ZX80), CSW, WAV | Being tested |
| Amstrad CPC | CDT, CSW, WAV | CDT, CSW, WAV | Load and save |
| BBC Micro / Electron | UEF, CSW, WAV | UEF, CSW, WAV | Load and save (1200 baud) |
| MSX / MSX2 | CAS, TSX, CSW, WAV | CAS, TSX, CSW, WAV | Load and save |
| Oric 1 / Atmos | TAP, CSW, WAV | TAP, CSW, WAV | Load and save |
| Dragon 32/64 | CAS, CSW, WAV | CAS, CSW, WAV | Load; save to come |
| TRS-80 Color Computer (CoCo) | CAS, CSW, WAV | CAS, CSW, WAV | Load; save to come |
| Acorn Atom | TAP, UEF, CSW, WAV | TAP, CSW, WAV | Awaiting owners' reports |
| Apple II / II+ / IIe | BIN, CAS, CSW, WAV | BIN, CSW, WAV | Awaiting owners' reports |
| Mattel Aquarius | CAQ, CSW, WAV | CAQ, CSW, WAV | Load and save |

- Choose the system in **Options › Profile**. Each system has its own output volume, recording level and WAV level, set for reliable loading.
- **Automatic system detection:** when you load a native tape file, the player checks which system it belongs to and switches to that profile for you. It shows the new system on screen for a moment, and keeps that system selected afterwards. See the next section for how each file type is recognised.
- **Snapshots** (.Z80, .SNA, .SZX; 48K and 128K) are loaded on a real Spectrum as a tape with a fast loader.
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
- **Encoder:** turn for volume, press for play / pause.
- **REWIND:** back one block; press twice quickly to go back to the start.
- **OPTIONS:** forward one block; hold for about 1 s to swap the signal phase (normal / inverted), for computers that need the other polarity.
- **SAVE:** zero the tape counter, like a real deck. On a WAV, SAVE steps the gain instead, and holding it returns to the system's WAV gain.
- **SD ROOT:** cycles the four player screens: signal meter, oscilloscope (with frequency and level), block list with live hex dump, and digital dashboard.
- **STOP:** hold for 1 s to stop and go back to the file list.
- A real-time tape counter shows the position; it spins to the new reading on rewind / fast forward.

### Saving from the computer
- Start recording on the player, then type SAVE on the computer.
- When the save is finished, the **SAVE AS** screen shows the program name it found, and lets you choose any of the system's file types.
- If no name is found, you type one on the on-screen keyboard.
- If the file already exists, you choose between Overwrite and New Name.
- Files go to the **/Saves** folder.

### File list
- Browse folders on the SD card.
- **Search** by the start of the file name.
- Sort order: FAT (card order), Alphabetical, Numeric or by Type.
- .TXT files open in a built-in text viewer.

### Options menu
| Item | What it does |
|---|---|
| Profile | Chooses the computer system. |
| Tools › | Opens the Tools menu (below). |
| Help › | On-screen help: Playing a File, Saving from the Computer, Navigating Menus, Updating Firmware. |
| AY Player › | Music player for .AY, .YM and .PSG files in the **/AY** folder and its sub-folders. Play modes: In Order, Repeat or Shuffle. Shows an equaliser or an oscilloscope. Hold RECORD for 2 s to make a tune or folder the screensaver music. |
| Sort | FAT (Raw), Alpha, Numeric or Type. |
| Theme | Default, Spectrum, Oric, BBC Micro, Amstrad, or Custom (choose your own background, text, line and header colours). |
| About | Firmware version, hardware (CPU, flash and memory) and memory in use. |

### Tools menu
| Item | What it does |
|---|---|
| File Manager › | **Delete File**, **Rename File**, **Copy File**, **Move File**, **Create Folder** and **Convert File Type**. |
| Dump Tape Info to SD | Reads any tape file and writes a text report of its blocks to the **/File_dump** folder. |
| Tape Monitor | Turns the tape monitor speaker ON or OFF for loading and saving. |
| Menu Sounds | Turns the menu beeps ON or OFF. |
| Brightness | Screen brightness, 10% to 100%. |
| Screensaver › | **Screensaver:** Starfield, Fireworks or Oscilloscope. **Start after:** OFF, NOW, or 5 to 30 minutes. **Music:** OFF, Theremin, Arcade, Blue Danube, All, AY Folder, My Tune or My Folder. **Order** for folder music: Normal or Shuffle. The screensaver never starts while a tape is playing or saving. |
| Clear Buffers | Frees the player's memory; shows how much is in use. |
| Update Firmware | Installs new firmware from a .bin file in the **/System** folder on the SD card. |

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
