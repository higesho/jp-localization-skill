# Encodings, fonts, glyphs, and line breaking

## Choosing an encoding
- **Default to EUC-JP.** Both bytes are 0xA1 or higher, so they never collide with ASCII control symbols (~ @ % ^ etc.) (Dungeon Lords, HoMM3, Arcanum, IVAN, fheroes2, LoL).
- **If the game is originally SJIS, keep it SJIS** (Hexplore, Darkest Hour). Engines that use UTF-16 are used as-is (FoT, Enforcer, SpellForce).
- **Examples of custom encodings built around a game's constraints.**
  - lead 0x80-0xBF / trail 0xC0-0xFE (Al-Qadim, HoMM2). Exclude control codes and special glyphs.
  - lead 0x80-0x9F / trail 0xA0-0xFF, excluding 0xE1 (UFO).
  - lead 0x01-0x1F / trail 0x21-0x7F (DragonStrike). Stronghold used lead 0x02-0x1F minus 09/0a/0d/1a/1b.
  - Single-byte dynamic codes 0x80-0xFF assigned with a 128-entry LRU, writing glyphs into the slots (Gold Box, Krynn). Strings that get reused must be reassigned right before drawing and have their LRU stamps refreshed; otherwise they turn into garbage (Dark Sun 1).
  - Make only the most frequent characters single-byte (MM2: 87 chars, Stronghold: 128 chars). Some use a ring that dynamically assigns only the characters currently on screen (Wasteland: 96 slots).
  - For data that only passes 7-bit, use lowercase a-z as lead bytes and use no lowercase letters in the translation (WotL). If only ASCII passes, use self-synchronizing 6-bit symbols (UA).
  - To avoid towupper in a Unicode engine, use 0x4E00 + JIS number (SpellForce). Some use the Private Use Area (PUA) (Grimoire, Darkest Hour's F0xx).
- **Pin glyph codes in a file (codes.json).** If codes change on every rebuild, names stored in save games turn into garbage (BaA, Apocalypse).

## Places where the game's own text handling breaks things (search for all of them and fix)
- **Uppercasing**: toupper, CharUpperBuff, `add/sub 0x20`, Latin-1 conversion. These corrupt lead bytes (HoMM1/2, Darkest Hour, ToEE, Apocalypse, Dungeon Lords). Scan the whole code and NOP the offending spots.
- **Signed reads via `movsx`, signed isalnum**: values 0x80 and up become negative. Change to movzx, or turn every such spot into a callback (Menzoberranzan: 11 spots, HoMM4, Krynn's cbw).
- **CP_ACP in MultiByteToWideChar**: replace with 28591 or 20932 (Divine Divinity, ToEE).
- **wcstombs under the C locale**: JP text becomes empty or "(null)" (FoT, SpellForce).
- **Control codes**
  - 0x1F discarded the next byte, dropping the JP lead byte (MOO2).
  - Writing 0xFF as `{c0}` during extraction wiped out NPC action codes (Ultima V).
  - `%` is interpreted as a format string (UA).
  - `^` is the hotkey marker (Spelljammer, UA).
- **Collisions with symbols used for other purposes**
  - Rune character codes got decoded as JP lead bytes (Ultima V).
  - A frame tile was mistaken for ■ (Ultima II).
- **Characters missing from EUC**: full-width minus (HoMM3). × is missing in cp932 (SpellForce 2).
- **Engines that draw the shadow three times before the main text**: keep the lead-byte state past the trail byte (MOO2).
- **Strings that are cut byte by byte**: `%s-%c`, class[0]+'/', copying the first 3-4 bytes of a name, `%c%c%c%c`, strncpy. Force the first character to be single-byte and pad the rest with spaces. Guard this with asserts at build time (MM2, MM3, Stronghold's FORCE1).

## Supplying glyphs
- **The standard DOS approach**: skip the lead byte; on the trail byte, write the glyph into a one-character font slot (0x7F/0xFF etc.) and let the game draw it (Al-Qadim, Collection 3, Krynn). Alternatively the DLL draws the glyph itself and returns a value that makes the game skip it (Spelljammer, HoMM2, UFO).
- **Build a fake one-glyph font, or a Mode X sprite** (Collection 3).
- **If you build glyphs in the game's own glyph format, the game's renderer adds color and shadow** (HoMM4, Divine Divinity's shadow font). For text color, draw an "H" once and read back the pixels (Interceptor). Match outlines and shadows to the way the game draws its own font.
- **Atlases**
  - Add glyphs per texture and recompute the UVs of the original glyphs (SpellForce).
  - Enlarge the font page (Dragonshard's A8L8). Merge font pages at runtime (Enforcer). Composite glyphs into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed-length buffer. Leave the file alone and swap the font in the setup function instead. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - **GL**: keep a cache per context. Use a dedicated texture-name range from 0x7f000000 up. Check widths and regenerate. Do not use glPixelTransfer (KOTOR).
- **Load OS fonts at runtime**: TMP's CreateFontAsset (W3), CreateDynamicFontFromOSFont (Fallout Shelter). This avoids shipping fonts in the patch.
- **TMP fallback submeshes for Japanese glyphs are missing from lists a UI widget collected earlier.** Tooltip frameworks (ModelShark.Tooltip and similar) gather CanvasRenderer/Graphic components before showing and fade in only those. A TMP_SubMeshUI created later stays at alpha 0, so only the Japanese part shows blank. Hook the show call and re-collect the lists first (Caves of Qud Look panel).
- **Collect the character set from the entire translation**, including characters used by C strings inside the exe (LEGO SW was missing 「比」). If users can edit the translation, include every cp932 character (Darkest Hour).
- **Noto Serif JP VF lacks 「岸」 and 「≒」.** Fill them in from Yawamin with add_missing (Arcanum, HoMM4).
- **When the game's font lacks a glyph, the game may fall back to English.** Provide a path that can draw JP even in small fonts (Grimoire).

## Fonts to use (all freely licensed)
- **Around 8px**: Misaki 8x8. Compress to 5-6 rows for small fields (Fantasy Empires' squash.py). Misaki also works for 10px lines (FoT).
- **12-16px**: Shinonome 12/14/16, k8x12. For tall-pixel 320x400 modes, use k8x12 (Ravenloft).
- **High-resolution atlases and images**: Noto Sans/Serif JP, BIZ UDGothic, Mgen+, Yawamin (proportional kana in HoMM5), Klee One (handwritten style / RealRTCW).
- **Choosing a size**: pick the typeface and size from the line height. Add padding around punctuation (Hexplore, HoMM3).

## High-resolution overlay (DOSBox)
- Have the game draw at 8px and record glyph positions. In DOSBox's GFX_EndUpdate / RENDER_EndUpdate, overdraw 12/14/16px glyphs onto the scaled output (Drakkhen, Arena, MOO1).
- Support every scaler (normal/hq/sai/tv/scan, 2x/3x) and aspect correction. Take the row mapping from Scaler_Aspect (Drakkhen).
- Read scalerSourceCache (320-wide, 8-bit). Reading the output-side VRAM dropped the game to 16 fps (MOO1).
- On screens that reuse buffers, tracking the recorded positions breaks down. Search the screen every frame and paint over the matches instead (Arena's QScan).
- Judge stroke thickness on an enlarged image, not a downscaled one.

## Advance widths
- **EE engines advance by ink width.** Full-width fixed-pitch fonts leave gaps, so use a proportional version (IWDEE).
- **In LEGO ft2 the game adds letter spacing.** Set advance to the ink width.
- **Scaleform places the baseline at the hhea ascent.** Unless you adjust Noto's asc/desc, descenders get clipped (HoMM6).
- **Give trail bytes zero width, or don't count them in width calculation.** Lead bytes return width 0.
- **When only inline widths exist**: make bytes 0x80 and up measure as half a full-width character (HoMM1's sprite 5Fh).

## Line breaking and kinsoku (Japanese line-breaking rules)
- **Games that break lines only at spaces**: insert separator spaces between JP characters and draw them with zero width. The game's own wrap then works unchanged (Spelljammer, UFO, Interceptor, Enforcer, Eschalon 2).
  - A space right after JP gets zero width only if the next character is also JP (UFO).
  - Insert break spaces only after full-width characters; a space after ASCII keeps its width. Suppress break-space insertion with U+2060 (BTTF).
  - For Godot, insert U+200B (BaA). 0x1F can stand in for the break space (Menzoberranzan).
- **When replacing wrap itself**: treat each Japanese character as one word. Allow a break before JP. Let 「、。」 (comma and period) hang at the line end; bind 「 (opening bracket) to the following character. Do not break inside a run of katakana. Forbid breaks that leave only the last single character on the next line (Krynn, HoMM2, fheroes2, SpellForce 2, Demon Stone).
- **When there are two wrap functions**: apply the same treatment to the second wrap function that measures the box size. Forgetting it cut off the last line (Al-Qadim).
- **When you change the line height**: also fix downstream layout calculations (button y positions etc.) (EoB1).
- **EE engines**: the combination of half-width space + line break + long CJK text drops sentences. Use a full-width space or U+00A0 (BGEE, IWDEE).
- **Games where auto-wrap stops**: wrapping stops if the string contains `\r\n` (LEGO).
- **NGUI's WrapText**: replace it, and insert '\n' to satisfy keepCharCount (Fallout Shelter).
- **Overflow**: shrink the em size until the text fits. If the rectangle extends outside the window nothing is drawn, so clip it (Arcanum).
- **String concatenation**: for names built as "%s %s %s", remove the spaces or reorder the words (Beyond Divinity, Divine Divinity, SpellForce 2).
