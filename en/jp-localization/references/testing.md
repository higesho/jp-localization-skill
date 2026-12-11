# Test harness

## Basic principles
- **Put test features in the test build only.** Guard them with `#ifdef <PREFIX>_TEST` and output the build to `build\test\` with `build.bat test`.
- **What goes into the test build:**
  - A unique window title in the form "XXJP-TEST <pid>". One way is to hook SDL_WM_SetCaption and set it there.
  - An input channel. Receive commands through shared memory (TESTIO) or cmd.txt.
  - Screen dumps.
  - A log of drawn text.
  - Switches controlled by environment variables.
- **The harness itself.** Give `tools/win.py` the commands start [gog] / shot / click / fclick / key / stop / glshot. `dosbox_ctl.py`, `game.py`, and `tio.py` are harnesses with the same role.
- **Do not interfere with the user's work.** Bringing windows to the front, SetForegroundWindow, moving the real mouse, and switching to fullscreen are forbidden. Operate only on windows that belong to your own PID. Another session may be running DOSBox or similar on the same desktop.

## Injecting input (methods that work without focus)
- **DOSBox / SDL**
  - Send events with SDL_PushEvent from testio.c inside the test DLL. They arrive even when the window is minimized.
  - Set env `SDL_VIDEODRIVER=windib`.
  - Write into the BIOS keyboard buffer at 40:1A/1C/1E with WriteProcessMemory.
  - Send numeric keypad keys as VK_NUMPAD codes plus scan codes.
  - Put windowed and autolock=false in test.conf. Without disabling autolock, the first click is swallowed.
- **DirectInput**
  - Inject buffered data and call SetEvent for each device (Dragonshard).
  - If the Steam overlay wraps DI, patch its vtable too (Elite).
- **Hook GetAsyncKeyState / GetKeyboardState** (Dungeon Lords, ToEE).
- **Inject into PeekMessage** (HoMM3). Send hotkeys as WM_CHAR (Arcanum).
- **Virtual cursor**
  - Fake GetCursorPos / SetCursorPos / ClipCursor / ClientToScreen.
  - Send a click in the order "set position -> nudge by ±1 -> click" (SpellForce).
  - Send double-clicks as WM_LBUTTONDBLCLK (HoMM4).
- **Newer engines**
  - For Raw Input (Rewired), use a magic lParam value.
  - For FingerGestures, create a fake provider (Fallout Shelter).
  - Drive Electron via CDP (Emerald Woods).
  - Wrap SDL_PollEvent (IVAN).
- **Give the event pump a reentrancy guard.** Without one, the game crashed silently (SpellForce).
- **Mouse correction and quirks**
  - Coordinate correction: y×0.97, halve x, scale proportionally to the INT33 range.
  - Calibrate relative mouse input by moving in small steps (slowcal.py).
  - Hold a button press for about 0.35 seconds. If the first click is ignored, send it twice or use a hotkey.
- **When input does not arrive**
  - Some setups only deliver keys when your own DLL is loaded. To compare with the English version, use a DLL with an empty translation table (DQ_EMPTY) or an English-display switch (_EN=1).
  - In some games, clicks on the game world do not work from the harness (combat in W2, W3). In that case, record it as unverified. In W3, press key 1 before clicking the world.

## Capturing the screen
- **DOSBox**
  - Save the SDL surface to BMP inside SDL_UpdateRects / SDL_Flip. Save it within the update call to avoid torn frames. Do not forget SDL_LockSurface.
  - Locking the SDL surface from a capture thread freezes DOSBox. Force a redraw with SDL_VIDEOEXPOSE instead (Stronghold).
  - PrintWindow captures can come out white. With windib they work. For openglnb output, use PrintWindow(hwnd,dc,3) (MOO2).
  - Dump OpenGL output via dump.req -> out.bin (glshot).
  - Take native-resolution screenshots for the website with Ctrl+F5.
- **D3D**: Grab the back buffer in a Present hook. This also works while movies play (Dungeon Lords, SpellForce, LEGO).
- **GL**: Hook gdi32full!SwapBuffers and read with glReadPixels. This works even for hidden windows (Eschalon 2).
- **Other methods**: ffmpeg ddagrab, DXGI duplication, Steam F12.
- **When the release DLL cannot be captured, use instead**: a liveness check, verifying hooks with ReadProcessMemory, and inspecting generated caches.
- **Movies**: Use a mode that saves movie frames without input (MOVIE / MOVIEDUMP). Dump the subtitle band with and without subtitles and count the matches.

## Logs and automatic cross-checking (this pays off the most)
- **Drawn-text logs**
  - drawn.txt: records each drawn JP string alongside the EN width.
  - overflow.txt: records overflows.
  - UNTR|: records untranslated text.
  - miss.txt: records English text not found in the table.
  - `draw@caller`: records per call site.
  - Cross-check these against the translation automatically (Geneforge, Eschalon, Fantasy Empires, Dungeon Lords, IVAN).
- **TraceText and fopen logs.** Also log the copy-protection answer so tests can get past it.
- **Exhaustive checks**
  - Load every map in turn (sweep.py).
  - Walk every menu (check_menus.py).
  - Scan memory for Japanese text (relcheck.py).
  - Run every string through a rendering simulation (texttest.py, wrapsim.py).
- **Keep logs out of the release build.** With the release build, drive the game with a fixed number of key presses.

## Reaching hard-to-trigger scenes
- **Write guest memory or saves directly**
  - poke.py: rewrite scripts to trigger NPC scenes.
  - dpoke.py: turn conditional branches into jmp.
  - tp.py: rewrite coordinates to teleport.
  - Edit save bytes to create items or states.
- **Force branches or displayed text with environment variables**: EOBJP_DISPTEST, H2JP_ARTCOND, DVSWAP, `cine N` in test.conf.
- **Temporarily build with the long text you want to check placed in a line shown somewhere easy to reach** (MM3).
- **Use scripts that follow fixed routes**: to_menu.sh, go_*.py.
- **Use shortcuts**: launching a map directly, copying a starting save, wizard mode, chapter-summary screens.

## Common pitfalls
- **Pressing Esc on the title screen or main menu quits the game** (EoB3, Krynn, FoT, Demon Stone).
- **Sending keys on a key-rebinding screen rewrites the bindings** (DragonStrike).
- **The game pauses, minimizes, or stops calling Present when not in the foreground** (KOTOR, Batman 3, BTTF Ep5). Some games exit with a divide-by-zero in the background (Hexplore).
  - Workaround: `SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0`.
- **Another session holds exclusive mode**: this causes device loss. Use a fake DirectDraw (HoMM3, Darkest Hour).
- **Hot-patch d3d9 Reset / Present in the code, not in the vtable.** Patching only the vtable let the game actually go fullscreen and change the desktop resolution (Dragonshard).
- **The Steam overlay re-hooks Present**: re-patch from a watchdog thread.
- **GOG's ddraw wrapper re-applies its hooks after DllMain**: unwrap it (HoMM4).
- **Compatibility settings for old games**: `__COMPAT_LAYER=DWM8And16BitMitigation` (Divine Divinity).
- **Games with subtitles OFF by default**: LEGO, BTTF.
- **Games that go fullscreen or show a language selection screen only on first launch**: W3, BTTF.
- **Games that need a launcher such as Ubisoft Connect**: HoMM7.
- **Games that need steam_appid.txt placed temporarily**: DA:O, LEGO, HoMM7.
- **When SteamStub restarts the process**: pass settings through a flag file instead of environment variables (Wasteland).
- **A leftover process from the previous run locks the DLL**: check for running processes before testing.
- **Judging click success by image diffs gives false positives** (HoMM3).
- **fheroes2 reads HOME first**: under Git Bash, set a test HOME.
- **Windows reserved names**: con.py cannot be used as a file name.
- **.bat files with Japanese rem lines**: run them from PowerShell with `chcp 65001`.

## Cleanup (every time)
- **Test on a copy (game_test) whenever possible.** Back up existing saves first. Steam Cloud also syncs saves under %LOCALAPPDATA%.
- **Restore what the game wrote.** cfg, ini, registry, My Games, Roaming / Local settings, and data such as DEFAULT.PTY. List the items to restore in cleanup.txt. Do not change existing resolution settings.
- **Remove what you placed.** Test DLLs, steam_appid.txt. Restore any older winmm.dll that was there originally. If `win.py stop` deletes the release DLL, put it back after testing.
- **Blur the Steam user name shown on title screens in published images.** Delete captures that contain authentication tokens.
- **If the startup log shows many exceptions, also launch without the patch and compare the counts.** If the counts match, the patch is not the cause. In CoQ 2.0.213, a different Japanese-translation mod from the Workshop broke MutationFactory and produced 2370 exceptions.
- **If there are several game versions, check the intro text, dialogue, and menus on every version.** A translation added for one version can break another (CoQ: a paragraph translation added for Diaspora turned the first sentence of the 2.0.211 intro text back into English).
