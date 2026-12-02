# SteamyPlayer-ESP
The Virtual DataDeck for real 8 bit Retro systems

> **Work in progress.** This manual is being written alongside the firmware and will grow as features are finished and tested.

## Contents
- [In the box and what you need](#in-the-box-and-what-you-need)
- [Getting started](#getting-started)
- [Features](#features)
  - [Systems supported](#systems-supported)
  - [Playing a tape](#playing-a-tape)
  - [Saving from the computer](#saving-from-the-computer)
  - [Jukebox](#jukebox)
  - [File list](#file-list)
  - [Options menu](#options-menu)
  - [Tools menu](#tools-menu)
- [Connecting the SteamyPlayer to an Amplifier](#connecting-the-steamyplayer-to-an-amplifier)
- [Convert File Type](#convert-file-type)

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

## Getting started

This walks you from an empty microSD card to a ZX Spectrum tape loaded in the player, ready to play. Other computers work the same way; only the system you choose is different.

### 1. Put your tape files on the microSD card
1. On your PC or Mac, check the card is formatted **FAT32** (see [What you need](#what-you-need)).
2. Copy your tape files onto the card. You can use any folders you like, for example a folder called **Spectrum** with your .TAP and .TZX files in it. Folders inside folders are fine.
3. Eject the card safely from your computer.

The player makes its own folders when it needs them, such as **/Saves** for programs you save from your computer.

### 2. Connect the player to your computer
The SteamyPlayer takes the place of a cassette recorder, so it connects the same way, socket for socket:

| Socket on the player | Plug | Connects to | Used for |
|---|---|---|---|
| **EAR** | 3.5 mm | The computer's **EAR** (cassette in / load) | Loading: the tape plays from here into the computer. |
| **MIC** | 3.5 mm | The computer's **MIC** (cassette out / save) | Saving: the computer's SAVE goes into the player. |
| **REMOTE** | 2.5 mm | The computer's motor (remote) plug, if it has one | Lets the computer start and pause the tape by itself. |

**EAR is all you need to load.** For a ZX Spectrum, plug the included 3.5 mm lead into **EAR** on the player and **EAR** on the Spectrum. (You only need MIC as well when you want to save from the computer; see [Saving from the computer](#saving-from-the-computer).)

**REMOTE (if your computer has it).** Computers with a motor relay, such as the BBC Micro, Acorn Electron, Amstrad CPC, MSX, Oric, Dragon and TRS-80 CoCo, switch the cassette motor on and off as they load. Their cassette lead has a small extra 2.5 mm plug for it: put it in **REMOTE**. When a tape is loaded in the player, the computer then starts it playing when it's ready to load and pauses it when it stops, just like a real deck. The ZX Spectrum, ZX80 / ZX81 and Mattel Aquarius have no motor control, so there's nothing to connect; you start the tape yourself. With nothing in REMOTE, the player plays and pauses only from its own controls.

> Computers with a DIN cassette socket (such as the BBC Micro, Electron, Amstrad CPC, MSX, Oric, Dragon and CoCo) need their own cassette lead, ending in separate plugs usually marked EAR, MIC and REMOTE. Plug each into the socket with the same name on the player.

### 3. Insert the card and switch on
1. Push the microSD card into the player's card slot.
2. Plug the USB-C lead into the player and the other end into a USB port or USB charger.
3. The start-up screen shows **Please Wait…**, with the system the player is set to underneath, for example **Active: ZX Spectrum**.
4. After a few seconds the **file browser** opens, showing the files and folders on the card. The folder you're in is shown at the top.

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
1. In the file browser, press **OPTIONS**. The Options menu opens with **Profile** at the top, showing the system in use.
2. With **Profile** highlighted, press the encoder.
3. Turn the encoder until it shows **ZX Spectrum**.
4. Press the encoder to confirm. The system's name and badge show with **ACTIVE**, and the player sets that system's volume and recording level.
5. Press **STOP** (or **REWIND**) to go back to the file browser.

While you're choosing, **STOP** or **REWIND** cancels and keeps the system you had. The player remembers your choice when it's switched off.

### 6. Load the file
1. Turn the encoder to your tape file and press it.
2. The screen shows **Loading to PSRAM…** while the file is read into the player's memory.
3. If the file belongs to a different system, the player switches to it and shows **ACTIVE** for a moment.
4. The **player screen** opens with the tape loaded, paused and ready to play.

If the screen shows **INVALID FORMAT**, the file isn't a type the player knows or it's damaged.

Your tape is loaded. Start loading on the computer (on a Spectrum, type **LOAD ""** and press ENTER; on a Spectrum 128, choose **Tape Loader**), then press the encoder to play. If your computer uses REMOTE, it starts the tape itself. See [Playing a tape](#playing-a-tape) for the controls while it plays.

---

## Features

### At a glance
- Plays tape files from an SD card into the cassette port of 8-bit computers, in real time and with exact timing.
- Records programs saved from the computer and turns them back into tape files, as decoded files (.TAP, .TZX, .CDT, .UEF, .CAS…) or as exact raw recordings (.WAV, .CSW).
- Converts tape files from one type to another on the player.
- Built-in **Jukebox** for chiptunes: AY music (.AY, .YM, .PSG) and Commodore 64 SID music (.SID, PSID and RSID), with an equaliser and an oscilloscope, folder albums, playlists (coming soon), and Line Out to an amplifier.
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

### Jukebox

**Options › Jukebox** is a music player for 8-bit chiptunes. It plays:
- **AY music** (.AY, .YM, .PSG): the sound chip of the ZX Spectrum 128, Amstrad CPC, MSX and Atari ST.
- **Commodore 64 SID music** (.SID): both kinds of file, **PSID** and **RSID**, including tunes with speech and samples (like *Ghostbusters*). The player runs the tune's own C64 code and plays it through its own model of the SID chip, as a 6581 or 8580 with PAL or NTSC timing, whichever the file asks for.

**Where the music goes**
- Put your tunes in the **/Chiptunes** folder on the SD card: AY tunes in **/Chiptunes/AY**, SID tunes in **/Chiptunes/SID**. You can make folders inside those, as many levels deep as you like. The folders are made the first time you open the Jukebox.
- Each folder plays like an album: next, previous and shuffle stay inside the folder the tune came from.
- **Playlists** (coming soon): build your own lists on the player, mixing AY and SID tunes. They'll be kept in **/Chiptunes/Playlists**.

**File list**
- **Turn** the encoder to choose; **press** to open a folder or play a tune.
- **SD ROOT** / **OPTIONS**: page down / up. **REWIND**: up one folder. **STOP**: back to Options.

**Player**
- **Press** the encoder: play / pause.
- **Turn**: next / previous tune. A quick spin skips several and plays where it stops. A file with several tunes in it (common for .SID and .AY) steps through them before moving on.
- **REWIND**: back to the start of the tune; in the first 3 seconds, the previous tune.
- **OPTIONS**: play mode, **In Order**, **Repeat** or **Shuffle**.
- **SD ROOT**: equaliser or oscilloscope.
- **STOP**: back to the list.
- **Hold RECORD for 2 s**: use this tune as the screensaver music. In the file list, holding RECORD on a folder uses the whole folder.

**SID song lengths**
A .SID file doesn't say how long its tunes are. For exact lengths, copy **Songlengths.md5** from the High Voltage SID Collection (HVSC, in its DOCUMENTS folder) into **/Chiptunes/SID**. The first time you play a SID, the player indexes it ("Indexing song lengths (once)…", a few seconds). After that, every listed tune shows its length and fades out neatly at the end. Tunes that aren't in the list play until the music repeats or goes silent, with a limit of 6 minutes.

**Good to know**
- The music plays through the player's speaker. With **Tools › Line Out Audio** it also plays from **EAR** to an amplifier; see [Connecting the SteamyPlayer to an Amplifier](#connecting-the-steamyplayer-to-an-amplifier).
- While a SID plays, the screen shows **CPU a/b% xN**: how busy the player is making the sound (a) and running the C64 code (b), and how finely it's working (x2 to x8). It adjusts itself; if it ever can't keep up, the reading turns yellow.
- Not supported: SID tunes written for two or three SID chips, and RSID tunes that need C64 BASIC.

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
| Jukebox › | Music player for AY and SID chiptunes in the **/Chiptunes** folder: see [Jukebox](#jukebox). |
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
| Line Out Audio | Also plays the Jukebox and screensaver music from the **EAR** socket, to use an amplifier. Needs a filter lead: see [Connecting the SteamyPlayer to an Amplifier](#connecting-the-steamyplayer-to-an-amplifier). The first time, it asks you to confirm. |
| Brightness | Screen brightness, 10% to 100%. |
| Screensaver › | **Screensaver:** Starfield, Fireworks or Oscilloscope. **Start after:** OFF, NOW, or 5 to 30 minutes. **Music:** OFF, Theremin, Arcade, Blue Danube, All, Chiptunes (everything in /Chiptunes), My Tune or My Folder. **Order** for folder music: Normal or Shuffle. The screensaver never starts while a tape is playing or saving. |
| Clear Buffers | Frees the player's memory; shows how much is in use. |
| Update Firmware | Installs new firmware from a .bin file in the **/System** folder on the SD card. |

---

## Connecting the SteamyPlayer to an Amplifier

With **Tools › Line Out Audio** switched on, the Jukebox and the screensaver music also play from the **EAR** socket, so you can enjoy your chiptunes through a hi-fi, powered speakers or an amplifier. The sound is mono, so it plays from both speakers.

> ⚠️ **Always use a Line Out filter lead (a low-pass filter lead) to connect an amplifier.**
> The EAR socket is made for computers. The music leaves it as a very fast on-off signal, switching 125,000 times a second (125 kHz). That's far too high to hear, but it's strong. Computers ignore it; an amplifier may not. Fed straight into an amp it can overload the input, make the amp unstable or overheat the tweeters. A filter lead removes the 125 kHz signal and lets the music through untouched.
> The first time you switch Line Out Audio on, the player shows this warning and asks you to confirm.

### Switching it on

1. Go to **Options › Tools › Line Out Audio** and press the dial.
2. The first time, read the warning and press the dial to confirm (**STOP** cancels). It then shows **ON**. Press the dial again to switch it **OFF**.
3. Plug the filter lead into **EAR** on the SteamyPlayer and into an **AUX**, **LINE**, **CD** or **TAPE** input on the amplifier. Don't use a **PHONO** (turntable) or **MIC** input; those are far too sensitive.
4. Turn the amplifier's volume down, start a tune in the Jukebox (**LINE OUT** shows in green under the play mode), then turn it up.

Good to know:
- The SteamyPlayer's speaker keeps playing. Turn it down with its volume wheel if you only want the amplifier.
- Line Out only affects the Jukebox and screensaver music. Tapes play exactly as before, at their normal level.
- The level is about the same as a CD player (roughly 0.5 to 1 V on loud passages).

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
