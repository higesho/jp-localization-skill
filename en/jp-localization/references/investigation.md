# Investigation (engine identification, where text and fonts live, version differences)

Titles in parentheses are where the technique came up.

## Identify the executable format and engine
The format decides the next steps, so check it first.

### DOS (bundled with DOSBox)
- **Watcom DOS/4G LE** (DOS/16M stub 0xf444)
  - Disassemble with `le.py` / `ledis.py`. Link addresses are code 0x10000, data 0x60000 and similar (Al-Qadim, Fantasy Empires, Menzoberranzan, EoB3, HoMM1/2).
  - Some engines defeat LE analysis (DreamForge / Ravenloft). In that case, locate code by file-offset patterns.
- **Borland real mode + VROOMM overlays**: resolve the selector table (Dark Sun, Stronghold, Spelljammer).
- **EXEPACK** (Turbo Pascal, QuickBASIC)
  - The "RB" signature alone is not enough to detect it. Also check the entry code `8cc0051000` and relocs=0 (Gold Box).
  - Unpack it inside the DLL and rebuild the MZ. Recompute minalloc.
- **Compressed exes that cannot be patched statically** (SEA-AXE / Hillsfar and others): on every fopen, signature-search conventional memory and patch it.
- **Setups where a TSR-style COM works**: MM2/MM3, Ultima V.

### Windows
- **ASLR**: check DllCharacteristics 0x40.
  - Without ASLR you can hook fixed addresses directly (Arcanum, FoT, HoMM3/4, Dungeon Lords).
  - With ASLR, rebase by `GetModuleHandle(NULL)-0x400000` (BTTF Ep3).
- **RTTI present**: vtables can be found by name (Divinity II, KOTOR2).
- **COFF symbols present**: apply MinHook by symbol name (IVAN).
- **An open-source reimplementation exists**: it gives clues to function addresses (arcanum-ce for Arcanum).
- **SteamStub** (the on-disk .text is encrypted)
  - If it is already decrypted at DllMain time, hook there (Interceptor, Eschalon).
  - If not, dump the running process to get addresses. Do a late_init at the first Direct3DCreate9 or similar, then patch (SpellForce 2 FiD, BTTF, D2R).
  - Modifying the exe file makes it fail to start with "Application load error 3:0000065432". Patch in memory or use a proxy DLL (Mystara HD).
  - Launching directly requires `steam_appid.txt` or the env var `SteamAppId`. Remove whatever you placed after testing.
- **Packed exes**: IAT hooks still work (HoMM7).

### Newer engines
Look up cases per engine in title-index.md.
- Infinity EE: BG/IWD
- Unity Mono: Fallout Shelter
- Unity IL2CPP: Wasteland 3
- Godot: Battle at Antares
- UE1: Enforcer
- UE3: HoMM7
- Odyssey: KOTOR
- Eclipse: Dragon Age
- Telltale: BTTF
- Electron: Emerald Woods
- id Tech 3: RTCW
- LEGO TT: the LEGO titles

## Look for leftover Japanese support in the engine
- A hidden language slot (index 5 of Mystara's language table).
- Unused ja_JP support (the BG2EE 2.7 exe knows MEIRYO).
- Remnants of an official Japanese edition (LEGO Batman 3).
- Some games crash when language ID 0x411 is returned (LEGO Marvel, Batman 3). In that case return 0x409 and put Japanese into the English slot.

## Where the text is
**Search for "where it becomes a display string" rather than "where it is read".** Examples: TxtToString (Elite), IL2CPP BuildLookup (W3), I2 LanguageSource (Fallout Shelter). Another approach is to dump all English strings from running memory and use that as the source text.

### Identify the drawing functions as a full set
Cover draw, putchar, character width, fit, wrap, linecount, line break and split together. With the full set you cover nearly all text (HoMM3 took 9 functions, Divine Divinity also 9, Fantasy Empires covered all text with 3). Leave any out and English-oriented processing remains there.

### Sweep every source of text
- Exe string pools, fixed-length tables in .data, archives, map headers, script messages.
- Save data. Beyond Divinity's quest text was inside data.000.
- Text baked into images.
- Real examples of extraction misses:
  - Strings wrapped in color codes (EoB1)
  - 4-character strings (EoB2)
  - Treating `<...>` as tags dropped 164 lines (HoMM6)
  - Wrong column number (all HoMM3 artifact descriptions were English)
  - Unextracted header section (HoMM4)
  - Missing a game-specific call type (Geneforge)

### Known storage formats
- 7-bit packed: GPL / Al-Qadim, Krynn
- 6-bit packed with 0x80 as length: ECL / Gold Box, DQK
- Westwood 2-character dictionary / bigram: DragonStrike, Hillsfar
- XOR 0xDC: Menzoberranzan
- `+0x37` encoding: Dungeon Hack and others
- Resources with an offset table (HACK.TBL): rebuild the table together with the data
- UFO's ENGLISH.DAT: table[i] points to string i-1 (watch the off-by-one)
- Custom archives: HoMM6 .orc (modified ZipCrypto), HoMM7 upk (LZO), LEGO GAME.DAT, Divinity II .dv2
- For ciphers whose keys are hard to reimplement, call the game's own functions from the DLL to decrypt. Extract by emulating with unicorn (Blowfish in BTTF Ep5).

### Where fonts live
- Mac NFNT (SYSFILE.LIB / Al-Qadim)
- FONT resources inside GFF (Krynn)
- Rows on an on-screen GIF (Fantasy Empires)
- An 8x8 font behind a far ptr (Gold Box)
- Inside the loader COM (Shadow Sorcerer)
- Scaleform/GFx swf (HoMM6, Divinity II)
- TMP/NGUI (Unity)
- ft2 textures (LEGO)

## DOSBox addresses
DOSBox's internal globals (CallBack_Handlers, cpu_regs, Segs, TLB, the DOS21 handler, GFX_StartUpdate/EndUpdate, RENDER) sit at different locations in each build.

### Differences between the main builds
- Steam 0.74-3: baseline
- GOG 0.74-2.1: +0xe000. IllegalHandler is -0x10
- SVN: +0x3b000
- Archives 0.74-3: +0x2020
- Steam 0.74 (some): Segs.val is 32-bit (segstep 4)
- Steam 0.72, inXile 0.74: have their own tables

### Countermeasures
- Select the `g_builds[]` / `verify_dosbox()` table by DOSBox.exe's md5 plus byte checks. Always include this dual-build check in new patches.
- Verify each address against the code that references it (Drakkhen's REF table).
- Install callbacks lazily: put them into a free CB_HANDLERS slot the first time the EXE is fopen'ed (UFO).
- Even without the GOG version at hand, borrow GOG's DOSBox and test with the Steam version's data (`win.py start gog`). State "GOG game itself untested" in the readme.

## Find functions and data by pattern
- If the game version may change, do not hard-code addresses. Search with signatures that mask fixups and rel32 (`msig.py`, `sigs.py`, `find_code`).
  - Try the fixed address first; if it misses, search the executable section for a unique hit (Dragonshard, ToEE's UI-scale float).
  - For early-access games, locate hooks by search (Emerald Woods).
- After an update, check the hook sites with `check_exe.py` (Elite).
- At startup, compare the bytes at the hook sites and do nothing on a different version (Eschalon's game_ok).
- The same source compiled differently will not match the same signatures (TFTD differs from UFO).

## Sweep versions and variants
- Steam/GOG/Epic, Classic/DC, Aspyr editions, fan patches (MOO2 1.51), unofficial patches (Arcanum UAP).
- Mods: HoMM3 HD Mod copies the exe, so you cannot rely on the exe name. It has its own #en.ini. HoMM7's H7.5 and UCP ship their own packages without INT files.
- With vs. without DLC (Dredmor).
- Identify versions by size + CRC. Prepare a diff script for when a new version comes out (BaA's baa_update.py).
- State unsupported versions on the page (Geneforge's GOG/Epic).

## Copy protection
- Look at the comparison code first. If the Steam/GOG version already disables it, there is no need to show the answer (MOO1, Spelljammer, Al-Qadim and others).
- If it is active, decode the answer from the game data and display it as "（答え：…）" ("(Answer: ...)") (RoA2's PASSWORD.DAT, Gold Box, Krynn, DragonStrike, Stronghold, Ravenloft).
- In tests, get past it with the answer written to the log.

## Investigation tools
- peek.py: inspect memory
- stacks.py: inspect stacks
- eip.py: find where a frozen process is stuck
- tdis.py, ledis.py, fdis.py: disassemblers
- dbxmap.py: map DOSBox addresses
- RAM layout table: prevents buffer overlaps (in Dragon View the name buffer overlapped the glyph buffer)
