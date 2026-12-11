---
name: jp-localization
description: Step-by-step guide for building patches that translate English PC games into Japanese. Covers DOS/DOSBox titles, native Windows titles, and newer engines such as Unity, Unreal, Infinity EE and Electron. Handles identifying the engine and choosing an injection method, text encoding, fonts and line breaking, parallel translation with LLM subagents, test harnesses, pre-release checks, and responding to bug reports from players. Use it for any request about Japanese localization of a game or fixing its translated text, such as "translate this game into Japanese", "make a Japanese patch", "JP patch", "build a translation patch", "日本語化", "日本語化パッチ", or "fix the Japanese patch".
---

# Game Japanese Localization Patch Skill

This guide collects procedures, decisions and pitfalls that carry over between titles, drawn from Japanese patches for about 100 English PC games. Titles in parentheses are the games where a technique or lesson came up. Use them as leads when working on a game with a similar engine.

## Rules

1. **Never overwrite game files.** Removing the patch DLL or data must restore English. Where possible, keep the translation outside the DLL as UTF-8 text the player can edit. If the game has an override mechanism that needs no DLL, use it first.
2. **Ship no original program code or data.** Distribute images as diffs (XOR or similar) restored at runtime, or generate them at runtime.
3. **Draw distributed glyphs and text in images only with freely licensed fonts (SIL OFL and similar).** Examples: Noto, BIZ UD, Misaki, Shinonome, k8x12, Klee One, Yawamin, Mgen+. Bundle the license text and credit the fonts in the readme. Do not use commercial fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses.** These include command words, keywords, resource IDs, strings used to build file names, save-folder names and cheat codes. Translate them only at draw time (see "Strings that must not be translated" in references/translation.md).
5. **Keep every menu hotkey.** Before release, press every key of every menu in the real game. Take character creation all the way to the end.
6. **Never print riddle answers outright.** Use multiple choice, with misleading candidates and an "enter it yourself" option. Manual-lookup copy protection is the opposite: showing the answer is fine. If the retail build accepts any answer, though, nothing is needed. Check the comparison code first.
7. **Do not interfere with the user's use of the PC.** During tests, do not bring the game to the foreground, move the real mouse, or go full screen. Inject input in the background and capture the screen without stealing focus (references/testing.md). If foreground interaction is truly needed, ask the user first.
8. **Ship no test code.** Separate it with `#ifdef <PREFIX>_TEST` and enable it only in `build.bat test`. Give your own PE files a VERSIONINFO (author name, release page URL, language 0x0411). Leftover test code or a missing VERSIONINFO invites antivirus false positives.
9. **A proxy DLL must forward every export of the real system DLL.** For winmm that is 192. Do not pick them by hand; generate them from the real DLL. Forwarding only some breaks loading of other system DLLs on users' machines.
10. **Write scripts containing backslashes with the file-writing tool.** Shell heredocs mangle `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
11. **Get the user's permission before downloading external files** such as fonts, mods and packages.
12. **For games with online features, check the EULA before starting.** Read the clauses on translation, modification, mods and server communication. Also confirm that the data sent to the server is identical to the English version's.

## Overall flow

```
0 Go/no-go → 1 Investigation → 2 Choose injection method → 3 Encoding, fonts, line breaking
 → 4 Extract, translate, merge → 5 Test → 6 Pre-release checks → 7 Bug reports
```

Detailed techniques are in references/. Read only what the current stage needs.

| Stage | File to read |
|---|---|
| 0-1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection method | [references/injection.md](references/injection.md) |
| 3 Encoding, fonts, line breaking | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, speech-style sheet, glossary) | [references/review.md](references/review.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6-7 Pre-release checks, bug reports | [references/release.md](references/release.md) |
| Finding cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Go/no-go
- Confirm the target version. Check Steam, GOG, Epic, classic vs. new editions, and whether fan patches or mods exist.
- Look in [references/title-index.md](references/title-index.md) for cases with the same engine or sister titles. Translations from a sister title can be reused by exact English match.
- For games with online features, check the EULA (Rule 12).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_jp\`), laid out as `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Record findings in `notes.md`, with one section per version.
- Identify the exe format. For DOS: Watcom LE, Borland, EXEPACK, Turbo Pascal and so on. For Windows: 32/64-bit, ASLR, SteamStub, RTTI present or not. Identify the engine at the same time.
- Find how text is stored and where the font lives. Identify the drawing functions as a full set (draw, width, wrap, line break).
- Text may come from more than one place. Sweep exe strings, data files, save data, maps, scripts and text baked into images.

### 2-3. Choosing the method
1. Consider methods in this order:
   1. Override without a DLL
   2. File replacement through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (a table that looks up the translation by a hash of the English text)
2. Choose an encoding range that does not collide with the game's control codes. When in doubt, use EUC-JP (both bytes 0xA1 or higher).

### 4. Translation
1. extract
2. chunk (in dialogue order, with speakers)
3. Translate in parallel with LLM subagents, supplying the glossary and style sheet. Decide proper nouns and the character table (gender, first-person pronoun, speech style) first with a stronger model, then translate the body text with a lightweight model. Build the character table from introductions, he/she in narration, and dialogue lines, and key characters by "file + name".
4. check_chunk
5. merge (priority: fixes.json, then automatic fixes, then out)
6. postfix (spelling unification)
7. make_data / make_font
8. build
9. **Bilingual review**: compare the translation with the source sentence by sentence, revising the speech-style sheet, the glossary and the meaning of the body text ([references/review.md](references/review.md)). Do not release on format checks alone.

For a series, share the term table across titles to keep them consistent.

### 5. Testing
- Build the test version with a unique window title, input via shared memory, and a log of drawn text (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation. Glancing at shrunken screenshots misses garbled characters.
- After testing, restore the cfg, saves, registry, any DLLs you placed, and steam_appid.txt.

### 6. Pre-release checks
- Complete the entire checklist in [references/release.md](references/release.md). The distribution procedure itself is out of scope.

### 7. Bug reports
- When a report arrives, first try to reproduce it. Even if it does not reproduce, fix it if the cause makes sense. Suspect differences in the reporter's environment (version, mods, settings, non-ASCII paths, DLC).
- After fixing, look sideways for the same cause elsewhere: other patches using the same engine or the same encoding, and every instance of the same code pattern.
- Add generalizable lessons to this skill's references.
