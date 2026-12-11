# Pre-release checks and handling bug reports

The distribution steps (hosting, release pages, announcements) are not covered here. This file covers only the steps for verifying the quality of what you distribute.

## Pre-release checklist

### Build
- [ ] The build is clean, with no test code.
  - Confirm by string search that no test identifiers, cmd.txt, or log strings remain in the DLL.
  - Make the script that builds the release zip reject test DLLs.
- [ ] Your own PE files have VERSIONINFO, no RWX sections, and as few raw English strings as possible.
- [ ] The proxy DLL has the same number of exports as the real one (192 for winmm).
  - With the proxy loaded first, confirm that LoadLibrary of other system DLLs such as dinput.dll still succeeds.
- [ ] For DOSBox titles, checks for every build (Steam, GOG, SVN, etc.) are included.
- [ ] A version check is included, and the patch does nothing on a different version.
- [ ] In the release build, dbg() is removed together with its arguments, so never put calls with side effects in dbg() arguments.

### In-game checks
- [ ] **Pressed every hotkey in every menu.**
  - Go through character creation to the end. Check that the key letter appears before each JP item.
  - Open at least one script-driven choice menu (such as the destination from the first town) and compare its buttons with the English version.
  - Translating while the button row is being assembled (sprintf, etc.) loses the initial letters. Prepend the initial letter at draw time.
- [ ] **Played one conversation through to the end.** Check the whole flow: the line appears -> choose -> the reply appears -> close.
- [ ] **Read the drawn text at full size and compared it with the translation.**
  - Read at least one each of: a confirmation dialog, help or reference text, and a long description.
  - If the drawn log allows automatic cross-checking, do that too.
- [ ] Command words that the game compares are not translated (translation.md).
- [ ] Riddle answers are not printed. Copy-protection answers are displayed (not needed if the store version has already disabled the check).
- [ ] Tested with the settings players actually use.
  - Example: HoMM3's HD Mod defaults to mode 5 (32-bit color), which differed from the mode used in testing.
  - Also test without DLC, with mods, on derivative editions, on the GOG version, and with each scaler.
- [ ] Works with non-ASCII paths.
  - For a Documents folder named "ドキュメント" (the Japanese name of Documents), reproduce it by creating a fake Personal folder in a test registry setup.
  - Passing EUC file names to A-series APIs garbles them. Convert to W-series APIs (SetCurrentDirectoryA included).
- [ ] Checked save compatibility.
  - Glyph codes are fixed.
  - Text is converted back to English on save, or only the display is translated.
  - Checked the behavior after removing the patch, and wrote it in the readme.
  - If some features do not work with original saves, announce it.
- [ ] Listed every kind of entry skipped during extraction, and checked each one.
- [ ] Inventoried the images and noted in the readme where baked-in English was left.
- [ ] Extracted the release zip, installed it following the included instructions, and launched the game (smoke test).
  - For games where the release DLL's window appears on screen and steals focus, do the launch check of the release layout with the test DLL. Load the release DLL with the 32-bit `C:\Windows\SysWOW64\rundll32.exe "<dll>",<export name>` and confirm exit code 0 (Syberia).
- [ ] No path in the zip contains `\`. Confirm that the output of `python -c "import zipfile,sys;print([n for n in zipfile.ZipFile(sys.argv[1]).namelist() if chr(92) in n])" X.zip` is empty. A zip with `\` separators opens in 7-Zip or Expand-Archive but is reported as "corrupt" by other extractors (Eschalon Book I).
- [ ] Cleaned up after testing (last section of testing.md).
- [ ] Kept the previous version's zip and DLL.

## What goes into the release
- **Zip contents**
  - The patch DLL or data.
  - Instructions (if the file name is Japanese, e.g. 読んでください.txt ("please read"), use UTF-8 with BOM and CRLF).
  - Font license text (OFL.txt, etc.).
  - If you modified a GPL engine, include the modified source.
- **Notes on building the zip**
  - For Japanese file names, choose the encoding with extractor compatibility in mind, e.g. keep cp932 and do not set the UTF-8 flag.
  - Do not use PowerShell's Compress-Archive, because it writes `\` as the path separator inside the zip.
  - Check that files the release script does not pick up (extra DLLs, etc.) are not missing.
- **When making an update**, base it on the previous version's zip and replace only the changed files; this causes fewer accidents.
- **What to write in the instructions**
  - Overview, how to install, how to uninstall (deleting the files returns the game to English).
  - Supported versions and untested areas (e.g. the GOG version of the base game is untested).
  - Known issues. Before listing one, zoom in and compare with the English version to see whether it happens there too. There have been cases where an issue that also occurs in the English version was listed as a known issue.
  - Credits.
  - A sentence stating that the release contains none of the original game's programs or data.
- **When posting screenshots**
  - Focus on actual gameplay screens: title screen, field, combat, and so on.
  - Capture DOS games at native resolution. Shrinking an upscaled image makes every other line disappear.
  - Blur personal information such as a Steam user name if it appears.

## Handling bug reports
1. Read the report and try to reproduce it locally. Even if it does not reproduce, fix it if there is a plausible cause. Suspect differences in the reporter's environment (version, mods, settings, paths, DLC).
2. Identify the cause. For things like randomly occurring struct overflows, track them down by reading the code rather than by bisecting.
3. After fixing, **look sideways for other occurrences of the same cause.**
   - Other patches that use the same engine or the same character encoding.
   - Every place with the same kind of code (fixed-length copies, uppercasing, control codes, shared pointers, etc.).
   - When a rendering quirk is found in one port, check every patch of the same lineage.
4. Bump the version and record the changes. Confirm with the requester before replying to the reporter or closing the issue.

### Prevention lessons from past reports
| Symptom | Type of cause | Prevention |
|---|---|---|
| Character creation never finishes / cannot leave town | Hotkey letter lost / translated while the buttons were being assembled | Press every key; add initial letters at draw time |
| Conversation does not advance | Translated a command word (END/CLOSE) | Find the exe's strcmp targets |
| Nearly all text is garbled | A control code discarded the following byte | Read at full size; cross-check with the drawn log |
| Class names etc. are garbled | Fixed-length copy / cutting out the first N bytes | Make the first character single-byte; add asserts |
| A different line appears | Missed a shared pointer / mid-string reference | Slots check; search for mid-string references |
| Clicks do not work | Dropped the trailing mask when rebuilding an image | Keep the trailing data |
| "Not enough disk space" / garbled folder names | Translated the save-folder name / used A-series APIs | Keep folder names in English; use W-series APIs |
| Does not start / DLL error | Missing exports / a compatibility shim preloads DLLs | Forward all exports; test LoadLibrary |
| Antivirus false positive | Test code, RWX, raw English strings | Clean build, VERSIONINFO, translation in an external file, scan locally before release |
| Some parts stay in English | Extraction gaps (wrong column, misjudged tag, mod packages) | Validate the column structure, list of skipped kinds, scan every package |
| Garbled text after movies | The GL context was recreated | Use a separate range of texture names; recreate on width check |
| Text does not fit in the box / disappears | Overflow from a fixed rectangle | Shrink, clip, overflow log |
