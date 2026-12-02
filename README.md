# chimera-core-syndicatfx

[SyndicatFX](https://github.com/swfans/syndicatfx), the port of Syndicate (Bullfrog, DOS, 1993) built on
the original game's code, as a [Chimera](https://github.com/ToolAssisted-run/chimera) **game core**
(`"kind": "game"`, see Chimera's `docs/game-cores.md`): the whole game - the menus, the world map, the
briefings, team selection and the missions - stepped one pass of its loop at a time in miniBox's sandbox,
packaged as `syndicatfx.chimeraCore`.

**Built on upstream SyndicatFX with five small patches**, and **translated, not rewritten**: SyndicatFX is
the original `MAIN.EXE` as i386 assembly plus a C library layer, which only builds for 32-bit x86, while
Chimera's cores are x86-64. The core builds SyndicatFX as one static i386 ELF (musl, and an SDL2 shim of its
own in place of SDL, and a small OpenAL of its own) and translates that ELF's machine code to portable C
(`xlat/elf2c.py`): every instruction over a 32-bit address space kept in guest memory, the game's own
pointers staying 32-bit. Nothing of the game is reimplemented by hand.

## What it is

- **Syndicate from the Syndicate Plus CD** (`SYNDICAT\DATA`, the base game; American Revolt is not in
  SyndicatFX). The package carries none of the game's data: its 438 files are the project's **firmware**.
  A missing one is named. A file of your own - a modified one - may take an original's place: the core
  takes it as it is, and the project pins its hash. The original sprites are used (`MSPR-0.DAT`), not
  SyndicatFX's fan pack.
- **The same game as the original, turn by turn**: the level block (the seed, the people, vehicles,
  weapons, effects, commands, objectives) matches the DOS executable running in DOSBox-X at every turn of
  the runs in `tests/oracle/README.md` - 3,851 turns without input and a 2,120-turn firefight.
- **A step is one pass of the game's loop** (SyndicatFX's frame, 1/16 s): a mission turn, a menu's pass,
  a frame of an animation. The step ends where the game reads its input. The clock is virtual: the game's
  logic never reads it, and a wait that does (the animations' frame delay) sees 1 ms go by at each look,
  so a step that waits lasts as long as the wait (its length is reported per step).
- **The picture is 640x480 at all times**: a mission's picture as the game draws it, and a menu's 320x200
  scaled up to it (each pixel 2 wide and 2 or 3 rows high in turn), so the window keeps one size.
- **The controls are the mouse and the keyboard**: the pointer is two axes over the picture shown, with the
  left and right buttons; the keys are the PC keyboard's
  (letters and digits for the company and agent names and the agent keys, F1-F12, arrows, Esc, Enter,
  Space and the rest).
- **Scrolling a mission with the pointer works as in the game itself, which needs the pointer on an exact
  row or column to scroll down or right** (Chimera issue 708). A mission is drawn in the game's 640x480 mode:
  a 640x400 view of the map, rows 40 to 439 of the picture, with a black band above and below it. The game
  scrolls the map while the pointer is on the edge of the view, but its check (`scroll_map`, 0x1E400 in
  `MAIN.EXE`) looks for the exact edge values of its 320x200 mode, where every position is doubled: column
  638 and row 398, never 639 or 399. SyndicatFX's 640x480 mode passes the pointer through as it is
  (`src/mouse.c`), so in the picture the map scrolls:
  - left with the pointer in column 0, and up anywhere in rows 0 to 40;
  - right only in column 638, the second column from the right edge. Column 639 does not scroll;
  - down only in row 438, the second-to-last row of the view. Row 439 and the black band below do not
    scroll.

  To scroll down or right, put the pointer on that row or column and keep it there. In TAStudio or a
  script, that is a Mouse Position Y from 59802 to 59938 (row 438) and a Mouse Position X from 65332 to
  65433 (column 638). Playing live, the row and the column are one screen pixel wide at 1x window size,
  two at 2x, and so on. Chimera's Capture Mouse keeps the pointer one pixel inside the picture: at some
  window sizes that lands on column 638, but never on row 438. No key can do it instead: the game also
  scrolls with the keypad's 8, 4, 6 and 2, and the core has no keys for those. The core keeps the game's
  behaviour as it is.
- **Settings**: the language (English, French, Italian - the original's `-c`): the menus from SyndicatFX's
  translations, the briefings from the CD's own sets. The sound card: the Sound Blaster (the default, the
  only card the game supports) or none (the original's `-s`).
- **Sound**: the Sound Blaster's, rendered at 44100 Hz for exactly the time each step covers.
  - The digitized sounds, one at a time as the card played them (patches/0003). SyndicatFX's bfsoundlib
    plays them through OpenAL; the core's OpenAL (`i386/oal.c`) is a mixer inside the translated program
    that plays its sources only when a step ends, so the sound is part of the machine's state.
  - The FM music is the original's own: its music driver - `GAMEFM.DLL`, AIL/32's Ad Lib driver, from the
    game's files - loaded and run as it is by an interpreter in the translation runtime
    (`xlat/xl_interp.c`), on a C port of the AIL/32 layer `MAIN.EXE` drives it with (`i386/ail32.c`,
    patches/0004). Its timer interrupt runs at the PIT's own period (120 Hz), each at its time; the chip is
    Nuked OPL3 in OPL2 mode, every write rendered where it happened. SyndicatFX itself has no path to this
    music (its OpenAL build needs WildMIDI and plays other instruments). The register writes are the
    original's, write for write (`tests/oracle/README.md`).
  - The music is not only sound: when a mission is won or lost, the game plays a song and ends the mission
    when it has finished (0x10D9E), so the music decides how many turns that takes. The game is otherwise
    the same with sound and without: the oracle runs match either way.
- **Memory**: `Level` (the level block, in place), `Arena` (the translated program's whole 64 MiB address
  space) and a small `Game State` block (steps, turns, mission, ended). **Properties** by name: the level's
  random seed and timer, the steps, turns and mission.

## The patches

- `patches/0001`: SyndicatFX's C remake of `SetBFSampleStatus` dropped the original's check for a missing
  sample table (0x387E0 in `MAIN.EXE`), so a game without sound crashed when the first mission started.
- `patches/0002`: the core's hooks - no pacing to the wall clock (the core steps the game), the flag that
  makes `game_update`'s input read the step boundary, the game loop's turn hook, and no call of the
  separate intro program.
- `patches/0003`: SyndicatFX plays every sound the game asks for at once, over a mixer; the original's
  card driver (AIL 2) plays one digitized sample at a time - a new one replaces what plays
  (`AIL_play_VOC_file`), and the game's sound priorities (`BFSonundUnkn1`, 0x388F0) hold only until the
  card is done. The patch restores that.
- `patches/0004`: the music as the original plays it (above): `InitMIDI` and the `BFMidi*` functions as
  `ASM_InitMIDI` (0x3B5B0) and the routines after it, on the core's AIL/32 layer and the game's driver.
- `patches/0005`: the enemy agents' order search (`CPGetObjective`, 0x16E40) ended at 0x9C632, where the order
  list ends in `MAIN.EXE`. SyndicatFX has the list at another address, so an enemy squad with no free order
  got one from outside the list (in Pacific Rim the enemy agents stood still). The patch ends the search at
  the end of the list, so the original's second pass and its default order are reached again.

## Using it in Chimera

Chimera ships no cores and downloads nothing. Download the core's `.chimeraCore` package from this
repository's [Releases](https://github.com/ToolAssisted-run/chimera-core-syndicatfx/releases) page (dated
`nightly-YYYY-MM-DD` builds), or build it, and put it in the `cores` folder beside
Chimera's program (or the folder chosen in Tools > Core Manager... > Change folder...). The same file works on Linux
and on Windows. The game's own files are not in the package: a project brings them as firmware (above).

## Building

```
git submodule update --init
pip install capstone pyelftools polib
make -C waterbox -f native.mk -j$(nproc)    # the native reference, the harnesses, sfx-run
make -C waterbox -f guest.mk -j$(nproc)     # core.wbx
./waterbox/build-package.sh                 # build/package/syndicatfx.chimeraCore
```

The first build also sets up the rootless i386 toolchain (`tools/setup-i386-toolchain.sh`: Ubuntu's 32-bit
libgcc and a static musl, no root and no multilib install needed), builds SyndicatFX for i386 (`i386/`) and
translates it (`tools/translate.sh`, about 390 thousand lines of C). miniBox is taken from `MB=`/
`MINIBOX_DIR`, else `~/chimera/extern/chimera-common-minibox`, with its guest toolchain built.
`./waterbox/build-package.sh -r <chimera>` writes the package into a Chimera source checkout's `build/Cores`
instead.

The whole build, as CI does it, is in [docs/BUILDING.md](docs/BUILDING.md); [AGENTS.md](AGENTS.md) is the
guide for an AI coding agent.

## The gate

`./waterbox/run-gate.sh [-d <SYNDICAT\DATA dir>]` (or the files in `tests/roms-local`): the build, the
declarations, the refusal of a project without the game's files, a file of the project's own in an
original's place, native == sandbox over a run into the first mission (with teeth), a savestate
before every step, a new host in the middle, turbo, the sound (heard; none without a card, and the same
game), the property table with a poke and a freeze, and a deterministic package.

## Where things are

- `xlat/`: the translator (`elf2c.py`), its runtime (`xlat.h`, `xlat_rt.c`: flags, x87, dispatch), the
  interpreter for code the program loads at run time (`xl_interp.c`: the music driver) and a native test
  runner for any static i386 musl program (`xlrun.c`).
- `i386/`: the i386 build of SyndicatFX: the SDL2 shim, the host calls, the OpenAL mixer (`oal.c`), the
  AIL/32 layer (`ail32.c`), the vorbisfile stubs, the C++ header shim, the config headers.
- `waterbox/`: the machine (`sfx-machine.c`: the arena, the Linux i386 syscalls over an in-memory file
  system, the coroutine the game runs on, the step boundary, the PIT and the FM chip; `opl3.c` is Nuked
  OPL3), the driver, the exports, the domains and
  properties, the tables (`tables.py` makes `waterbox.config`, the keybinds and `sfx-tables.h`), the
  harnesses and the gate.
- `tests/`: movies and step scripts, `sfx-run.c`, and the oracle procedure.

## Licence

This repository is GPL-3.0-or-later. SyndicatFX's C sources are GPL-3.0-or-later; **its `src/syndre.sx`
is Bullfrog's own `MAIN.EXE`, disassembled, which carries no licence** - SyndicatFX distributes it in good
faith for owners of the game and will take it down if the copyright holders object, and a package of this
core carries that code, translated, the same way (`waterbox/package-licenses.json`). musl libc is MIT;
Nuked OPL3 (`waterbox/opl3.c`) is LGPL-2.1-or-later.
