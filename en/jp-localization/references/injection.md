# Injection methods

## Method priority
1. **Override without a DLL** (top priority). Use an override path the game already reads.
   - DA:O's override folder
   - Infinity EE's `lang/ja_JP` and override, WeiDU mods (for EET, add a row to compatibility.tbl)
   - UE3's `Localization\JPN`
   - HoMM6's numbered Data23.orc (combined with msimg32.dll)
   - HoMM5's pak priority
   - Caution: overrides work per file, so missing IDs come out blank. Ship complete files, English included. If a same-name file exists in the user folder, it hides the game's file entirely (HoMM7).
2. **File redirection through a proxy DLL**
   - Hook CreateFileA/W (IAT), FindFirstFile and fopen.
   - Have the game read rebuilt, translated files from `%TEMP%` or `%LOCALAPPDATA%\<abbrev>_JP`.
   - Include size and mtime in the cache key.
   - Use a different cache folder name for each title. When UFO and TFTD shared one, each deleted the other's cache.
3. **Replacement at load time**
   - Targets are loader functions: the mes loader (Arcanum), table loading (HoMM4 identifies tables by an FNV of the first 2 lines), memcpy (SpellForce), ReadString (HoMM3), GetString (Hexplore).
4. **Replacement at draw time**
   - Replace the font/drawing functions and look up the translation in a table by `FNV(English text)`. The DLL then needs no English text.
   - On a miss, try in this order: %s/%d patterns → splitting into known fragments → `{0}` template matching (IVAN, Dredmor's combat messages).
   - Also translate the %s arguments of composed strings. Tell callers apart by return address (write per-caller translations in context.json).

## Choosing the proxy DLL
- **Pick a DLL that the exe or one of its dependent DLLs imports.** Candidates: winmm, version, dinput8, dinput, dsound, wsock32, msimg32, DWrite, wing32, opengl32.
- **DLLs that a compatibility shim loads from System32 first cannot be used.** AcGenral/apphelp preloads version.dll (HoMM3 switched to wsock32, W3 to winmm).
- **For DOSBox-based games, put winmm.dll in the DOSBox folder.**
- **Generate the exports from the real DLL and forward all of them.**
  - Use `gen_proxy.py`. winmm has 192 (194) exports, version has 17.
  - Create forwarders with `#pragma comment(linker,"/export:...")`.
  - Before release, try LoadLibrary of dinput.dll and similar with the proxy already loaded. When only 83 exports were forwarded, dinput.dll could not find mmioCreateChunk and users got an error.
- **Do not load XInput and the like in DllMain; load them lazily.**
- **Use MinHook for hooks.** Embed data as RCDATA (LZ4/LZNT1) or keep it in external files.

## DOSBox-based games
- **Embed the callback instruction `FE 38 nn` in the game code and handle it on the C side.**
  - Check the original bytes before writing. Avoid positions overlapping relocation words (`mz.py check`) and addresses that are jump targets.
  - Do not put it in an exit (pop/ret) shared by several functions. Instead, rewrite the return address to a trampoline at the entry (Ravenloft).
  - DOS4GW checks for "WATCOM" right after the entry jmp, so do not rewrite that jmp (HoMM2).
  - When emulating a push, use ES = PHYS_ES>>4. Reading Segs.val gave 0 (DragonStrike).
  - When returning from a hook, preserve the game's assumptions (B=0 and so on) (Dragon View).
- **Three ways to apply patches.**
  1. On fopen, return a patched copy.
  2. Intercept INT21 3D/3F/42/3E and serve a virtual file (Drakkhen).
  3. For a compressed exe, search conventional memory and patch on every fopen.
- **Read files with your own CRT.** Mixing in msvcrt's FILE* crashed DOSBox (HoMM2).
- **The DOSBox conf can also be swapped for a private copy via the fopen hook.** Useful for scaler adjustments and the like (MOO1, Wasteland).
- **Emulator applications.** A SNES ROM can be patched in memory (Dragon View). Another approach is a GL proxy that matches 8x8 glyphs and replaces them (Ultima II).

## Where to put strings inside the exe
- **Squeeze them in place.** There is a byte limit.
- **Relocate them to free space and rewrite every reference (fixups, push imm, `mov ax,imm; jmp`, far pointer pairs).**
  - Free-space candidates: unused error-message areas (Al-Qadim's EXE_RETARGET), 4KB carved from a free DOS MCB ("HFJP" etc.), scratch space right after the font, the area past an LE object's vsize.
  - Placing data before vsize clobbers the stack or BSS (HoMM1 froze on the loading screen).
  - If there is no free space, overwrite in place and restore it on the next call (DQK).
- **Watch for tail sharing and mid-string references.**
  - Tail-sharing examples: "MALE" = "FEMALE"+2, Black Knight→Knight, alignment letters at the end of class names, fopen's mode "r" shared with the end of a string.
  - Mid-string reference example: '@R@Digging…'
  - Relocate those with individual keys (MM3's `P.<slot>`). Have a script that checks whether pointers in multiple tables overlap (`mm3_slots.py`).
- **Rewrite every entry of a fixed-length table in place.** Repointing only the first pointer makes the remaining entries read other memory (Avernum).
- **Padding an in-place translation with 0s breaks records that are walked sequentially.** Do not put extra 0s after any string except the last (HotL).
- **Replace literals only at sites whose instruction types are on a whitelist** (Eschalon 2).
- **Enlarge buffers / preserve sizes.**
  - Enlarge the malloc size of decode buffers (Al-Qadim 0x12c→0x800).
  - Pad where the original size must be kept (intro, GFF frames).

## Rebuilding resources and images
- **Text baked into images.** If you can decode the format and draw with a free font, redraw it. If not, leave it in English and say so on the page.
- **Always keep trailing data after the palette (click masks and the like).** Discarding it broke clicks on the world map (Arena).
- **Frame 1 of a button is often a full image, not a diff.** Re-encode in the same format as the original. If you change the size, fix w,h in the header too (MOO2's LBX).
- **Do not replace files that do not fit the original size.** Point the DAT entry table at a virtual region past EOF instead (LEGO LOTR).
- **Hook the listing function to inject a virtual file.** Name it zz~jp.pk3 so it wins the sort order (RTCW).
- **Inventory every entry to avoid untranslated images** (MOO2's LBX).
- **After building an atlas, decode the output and compare it with the original.** New glyphs had spilled into the original glyph area (LEGO LOTR). Also check the texture size limit (LEGO SW had a fixed 2MB, patched to 16MB).

## Engine-specific runtime hooks
- **Mono**: load a C# DLL on the first mono_runtime_invoke, and detour JIT-compiled methods from C# (Fallout Shelter).
- **IL2CPP**: hook BuildLookup after il2cpp_init. It crashes unless you use gc_disable and write barriers (W3).
- **Electron**: swap package.json from version.dll so a custom main is loaded, and serve files with protocol.interceptFileProtocol (Emerald Woods).
- **UE1**: redirect the .int files. Wrap GlobalSetProperty and the string constants in GNatives (Enforcer).
- **UE3**: hook GetCommandLineW to append `-LANGUAGE=JPN` (HoMM7).
- **NOP out language-check branches by byte pattern** (HoMM6's 0x409 skip).
- **When rewriting tables in memory, write them before the objects are constructed** (Mystara).
- **CreateFile hooks do not work with PhysicsFS-based games.** Hook XML_Parse and PHYSFS_mount (Dredmor).
- **id Tech 3 x64**: hook SDL_LoadFunction (RealRTCW).

## Version-tolerant injection (Harmony / C#)
- **Find patch targets by search.** Do not hard-code them by parameter type order (Caves of Qud's Hooks.cs).
  - Look types up by full name; if not found, search the game assemblies by simple name. This survives namespace moves. If a method is not found, also search nested types (Origin.Loader etc.).
  - Collect methods by candidate names. From the patch method's parameters (names, positional `__0` etc., types, ref, `__instance`, `__result`), work out what the target must provide, and apply only to matching candidates.
  - Receive patch parameters by position `__0`, not by name. Receive types as a common base (`IReadOnlyList<string>`, `object`). One build then accepted both 2.0.211's `string[]`/`List<string>` and 2.0.213's `IReadOnlyList<string>`.
  - Log at startup which patch hit which method and which were not found. Try patches for types that exist only in some versions only when the type is present.
- **Verify that one DLL supports multiple versions.** Copy each version's Managed folder to ref/<version> and compile against each. From `ilspycmd --ilcode` output, extract only the member-reference lines (call/callvirt/newobj/ldfld …) and compare them (tools/compat_check.py). If they match, the DLL calls the same functions on both versions. Where they differ, switch to reflection (Compat.cs).
- **Names can collide with the game's extension methods.** `string[].Contains` resolved to a ZString extension when referencing the newer version, and compilation failed. Use `Array.IndexOf`.
- **If there is an official translation entry point, feed your translations there.** CoQ 2.0.213's `XRL.Language.Strings.TryGetString(Context, ID, out Result)` puts the ID (the English template) in Result and returns false on a miss. In a postfix, look up the translation table, replace Result, and set `__result = true`. Conversations use the result only when it is true. Do not use partial translations (translating part of a line) here: the fragment "There" crept in and got mixed into the intro text.
  - Learn from the official example files (the ▶ marks in ExampleLanguage/*.example.xml) which attributes should be translated (tag, part, attribute), apply those rules to all the data, and extract. Pick up places not covered by the examples (in CoQ, the Origins intro text <p>) separately.

## Movie subtitles
- **Hook targets.**
  - Bink: hook BinkOpen, BinkCopyToBuffer and BinkClose via the IAT (FoT, SpellForce, KOTOR, TFTD).
  - Smacker: SmackToBuffer, SmackDoFrame (HoMM3, DeathKeep).
  - DirectShow/WMV: find the vtable via RTTI and draw in DoRenderSample (Divinity II).
  - Audio-triggered: hook the playback function by name hash (RTCW, the DM voice in Fantasy Empires).
- **Restore the subtitle band's pixels from a saved copy before drawing each frame.** This handles delta decoding and designs that alternate between 2 buffers. Measure how the game copies the previous frame before designing this (DeathKeep).
- **Identify movies by name, or by width, height and frame count.** When stretched to full screen, correct for the stretch ratio (SpellForce).
- **For burned-in subtitles, erase the band and draw over it.** Detect them with movie_cards.py (KOTOR).
- **GL contexts and textures may be recreated around movies.** Verify the recreation path with a test that forces the loss deliberately (KJP_SIMLOSS).
- **Subtitles were turned off under HD Mod.** Hooking froze the logo video (HoMM3).
- **First find out which videos contain speech** (HoMM3: 2 out of about 240).
- For the transcription procedure, see translation.md.
