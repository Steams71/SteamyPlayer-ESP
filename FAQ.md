# SteamyPlayer ESP – Frequently Asked Questions

**The Virtual Data Deck for Real 8-bit Systems**

Back to the [manual](README.md).

- [What is the SteamyPlayer?](#what-is-the-steamyplayer)
- [What's the Jukebox?](#whats-the-jukebox)
- [Is it a MaxDuino or TZXDuino clone?](#is-it-a-maxduino-or-tzxduino-clone)
- [Which computers does it work with?](#which-computers-does-it-work-with)
- [Does it work with the ZX Spectrum Next?](#does-it-work-with-the-zx-spectrum-next)
- [What about Commodore and Atari 8-bit computers?](#what-about-commodore-and-atari-8-bit-computers)
- [Can it really save from my computer?](#can-it-really-save-from-my-computer)
- [Will it load turbo and protected tapes?](#will-it-load-turbo-and-protected-tapes)
- [Does it come with games or an SD card?](#does-it-come-with-games-or-an-sd-card)
- [How is it powered?](#how-is-it-powered)
- [Do I need a computer to use it?](#do-i-need-a-computer-to-use-it)
- [Can I do any file management on the SD card without a computer?](#can-i-do-any-file-management-on-the-sd-card-without-a-computer)
- [Was it made with AI?](#was-it-made-with-ai)
- [Is it open source?](#is-it-open-source)
- [How do I get one?](#how-do-i-get-one)

---

### What is the SteamyPlayer?

Two things in one box: a tape deck for real 8-bit computers, and a chiptune player of its own.

**The data player and recorder.** A solid-state replacement for the cassette deck of an 8-bit computer. Put your tape files on a microSD card, plug the player into the computer's cassette sockets, and load them just as you would from tape, at real tape speed and with exact timing. It works the other way too: when the computer saves, the player records it and turns it back into a tape file on the card. While a tape loads, the colour screen shows what's happening: a VU meter, an oscilloscope, the list of blocks with a live hex dump, and a dashboard with a tape counter and a timing check. You can hear it too: the built-in **tape monitor** speaker plays the familiar tape screeches as the data goes in, with its own volume wheel.

**The Jukebox.** A standalone chiptune player that needs no computer at all, playing through that same built-in speaker: see [What's the Jukebox?](#whats-the-jukebox)

### What's the Jukebox?

The Jukebox is almost a second machine inside the SteamyPlayer: a standalone chiptune player for the music of the 8-bit era, with no computer needed. Put your favourite tunes on the card and it plays them through its speaker, so it can sit on the desk playing Rob Hubbard or the Spectrum 128 classics while you work.

- **Three sound chips, each with its own engine.** AY music from the Spectrum 128, Amstrad CPC, MSX and Atari ST (.AY, .YM, .PSG), Commodore 64 SID music (.SID, including tunes with speech and samples), and Atari 8-bit POKEY music (.SAP). The player runs each tune's own original code on its own model of the chip, just as the original machine did.
- **Albums and playlists.** Each folder plays like an album, in order, on repeat or shuffled, and you can build your own playlists on the player, mixing all three chips.
- **Something to watch.** An equaliser or an oscilloscope of each voice as it plays, and screensavers that move in time with the music.
- **Through your hi-fi.** With Line Out, the music also plays through an amplifier (with a simple filter lead).
- **Exact song lengths** for SID tunes when you add the free High Voltage SID Collection's length list.

No music is supplied: there are large free archives of chiptunes online, such as the High Voltage SID Collection for the C64 and the Atari SAP Music Archive. The manual's [Jukebox section](README.md#jukebox) has the details.

### Is it a MaxDuino or TZXDuino clone?

No. Those are great players, and the SteamyPlayer plays tape files too, but it's a different design with its own firmware, written from scratch for a dual-core ESP32-S3. It isn't based on their code. It also does things a playback-only device doesn't:

- **It saves as well as loads.** The computer's SAVE comes back as a proper .TAP, .TZX, .CDT, .UEF or .CAS file, named from the tape header, or as an exact .CSW or .WAV recording of anything, turbo loaders included.
- **It loads snapshots into real hardware.** .Z80, .SNA and .SZX files load into a real 48K or 128K Spectrum and carry on where the snapshot was taken.
- **It converts files on the player,** for example .TAP to .TZX, or a .WAV recording to a proper tape file.
- **It shows the load as it happens,** and checks its own timing to the microsecond, so if a load fails you can tell whether the player sent it perfectly.
- **It shows text files on its screen,** handy for reading a game's instructions or a cheat code without leaving the computer.
- **It's also a standalone chiptune player.** The [Jukebox](#whats-the-jukebox) plays AY, Commodore SID and Atari POKEY music on its own sound engines, with playlists, screensavers with music, and Line Out to a hi-fi.

### Which computers does it work with?

The ZX Spectrum, ZX80 / ZX81, Amstrad CPC, BBC Micro and Electron, MSX, Oric, Dragon 32/64, TRS-80 CoCo and Mattel Aquarius are tested on real machines. The Acorn Atom, Apple II and the Atari 2600 Starpath Supercharger are in testing. The [table of systems](README.md#systems-supported) in the manual shows what each one plays and saves.

When you load a file made for one computer, the player recognises it and switches to that system by itself, with that machine's own volume level. New systems arrive as free firmware updates from the SD card.

### Does it work with the ZX Spectrum Next?

It should: the Next loads from tape like any Spectrum. It hasn't been tested on a Next yet, so reports are very welcome. Two tips from Next owners:

- The Next's tape input needs a louder signal than an original Spectrum. If it won't load, turn the volume up with the dial; once it loads, hold **SAVE** to [keep that level](README.md#keeping-a-level) for next time.
- For the best compatibility, choose a 48K or 128K mode on the Next before loading.

### What about Commodore and Atari 8-bit computers?

Not at the moment. The Commodore 64, VIC-20, C16 and Plus/4 use a proprietary tape system: the Datassette plugs into an interface of Commodore's own, not an audio socket. The Atari 400, 800, XL and XE are much the same: their cassette recorders connect through Atari's SIO interface. So a plain audio lead from the SteamyPlayer won't work with either.

If there's enough interest, support may be added in a firmware update. The SteamyPlayer would provide the tape signal, and connecting it to the computer would be up to you, for example through an adapter made for that machine's tape port.

### Can it really save from my computer?

Yes. Plug the computer's MIC (cassette out) into the player's MIC socket, press SAVE on the player, then SAVE on the computer. The player reads the recording the way the computer would when loading it back, finds the program's name and checks every block. You then choose the file type: the machine's own (.TAP, .TZX, .CDT, .UEF, .CAS and so on) or a raw .CSW / .WAV copy. The manual has the [full steps for saving](README.md#saving-a-file).

### Will it load turbo and protected tapes?

It sends every pulse of a .TZX or .CDT file at its exact length, including turbo loaders and protection schemes such as Speedlock. A timing check on the dashboard shows how precisely each pulse went out. If one still won't load, the manual's [troubleshooting section](README.md#if-a-tape-wont-load) has the things to try.

### Does it come with games or an SD card?

No. It comes with a 3.5 mm audio lead and a USB-C lead. You'll need a microSD card formatted FAT32 and your own tape files: the manual has [more on the card to use](README.md#what-you-need). No games or ROMs are supplied.

### How is it powered?

From any USB port or USB phone charger through the included lead. It uses less than 300 mA.

### Do I need a computer to use it?

Only to copy files onto the microSD card. Everything else is done on the player: choosing files, saving, converting, managing files and even firmware updates, which load from the card.

### Can I do any file management on the SD card without a computer?

Yes. **Tools › File Manager** looks after the files on the card from the player itself:

- **Delete, rename, copy and move** files, and **create folders**.
- **Convert File Type:** turn a tape file into another type, such as .TAP to .TZX, or a .WAV recording into a proper tape file. The original is kept and the new file goes in **/Saves**.

A computer is still needed to put files onto the card in the first place, and to rename or delete folders. There's no recycle bin on the player, so deleting can't be undone. The manual's [File manager section](README.md#file-manager) has the details.

### Was it made with AI?

Partly, and I'm happy to say how. I designed the SteamyPlayer: the hardware, the PCB and the case, and the software too — how it loads (the whole file parsed into memory and fed to the timing core in chunks, so the SD card never gets in the way), how each system is set up, what it can do and how you use it. The firmware code was written by Claude, an AI, to my design, and it writes the manual and this FAQ too (I hate admin). Every feature has been tested by me on real machines, and with field testers. If something doesn't load on your machine, I'm the one who'll get it fixed.

*Dave, Steamy's Retro Lab*

### Is it open source?

No. The SteamyPlayer firmware, hardware design and manual are © Steamy's Retro Lab, all rights reserved (see [LICENSE.md](LICENSE.md)). The firmware was written from published specifications and doesn't contain other players' code. It's built with some open-source libraries, which keep their own licences: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

### How do I get one?

The SteamyPlayer is in field testing and is expected to go on sale in January 2027. To go on the waiting list, email **steamysretrolab@btinternet.com**.
