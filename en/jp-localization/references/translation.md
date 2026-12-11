# Translation pipeline

## Standard flow
```
extract.py        Extract source text to src.json / units.json (with ID, speaker, context, max bytes)
chunk(s).py       Chunk in conversation order with speakers (text/chunks/cNNN.json)
(translation)     Run Haiku subagents in parallel (use Workflow; 7 agents x 4 chunks, up to 20 concurrent)
check_chunk.py    Check placeholders, tags, length, untranslated text; retranslate failures
merge.py          Merge. Priority: fixes.json (English keys) > fixes_auto > out/. Also normalizes
postfix.py        Unify terms and spellings (postfix.tsv / replace.json; supports * and regex)
make_data / make_patch.py   Generate the patch blob, data files, TLK, etc.
make_font.py      Collect the character set from the whole translation and build glyphs/atlases
build.bat [test]  Build the DLL (test build when given the test argument)
make_zip / make_dist / make_release.py   Build the distribution zip (refuses if a test DLL is included)
```

## Before translating
- **Create a glossary `glossary.md/tsv` and a style sheet `style.md/tone.md`.** Decide each speaker's first-person pronoun and speech style up front (SpellForce 2).
- **Settle proper nouns first with Sonnet, then translate the body text with Haiku.** Context-heavy text such as map descriptions was translated with Sonnet (fheroes2).
- **Find and reuse existing translations.**
  - Reuse translations from sister titles or predecessors by exact English match (TFTD reused 559 lines from UFO, HoMM1 689 lines from HoMM2, UA 916 lines from DQK, FiD 21,093 lines from SF2).
  - Use proper nouns from an official Japanese release (Dungeon Lords).
  - Use terms from fan wikis (FoT, Elite).
  - Incorporate fan-translation mods (DA:O, Darkest Hour). If the English has changed, adopt the old translation only when the % format specifiers match.
  - Existing proper nouns take precedence over guesses derived from the glossary (BG2EE).
- **Unify terms across a series.** Build a series-wide term sheet (classes, races, alignments, proper nouns, skill names) and use it in every title. If the source novels have a Japanese translation, follow its spellings.
- **Check length limits.**
  - Read the loader's limits from the exe (MOO2's msglimits.py; exceeding them force-quits with "too long").
  - Enforce limits for fixed-length records and fields at merge time (Dungeon Lords: 21/31 bytes; HoMM3: hero names 6 characters). Exceeding them corrupts stats or crashes (Dungeon Hack).
  - Giving Haiku overly strict limits shrinks the translated terms. Fix them afterwards with regex replacements (Stronghold's replace.json).
  - Translations that don't fit an in-place replacement are left in English and listed (UA).

## Bilingual review after translation
**After format checks, always compare the meaning against the source.** Review the speech-style sheet and glossary first, then the body text. The procedure, reviewer instructions, and typical fixes to reject are in [review.md](review.md).
- Building the character sheet by having later workers inherit the first worker's notes spreads guesses gone wrong across the whole game. Build it before translating, from introductions, pronouns, and dialogue.
- Decide the meaning of short terms from their category, where they are defined, and usage examples (a general-goods Plate is 「皿」 "dish").

## Strings that must not be translated
**Leave strings the game compares, saves, or parses in English, and translate them only at draw time.**
- **How to find them**: intersect the strings in scripts/data with the constant strings in the exe. For each hit, check how the exe references it. If it is pushed (push offset) and then strcmp/strncmp is called, it is a keyword, so don't translate it. Put such words in the patch builder's NEVER list (keep_en.json).
- **Real cases**
  - Dark Sun's END/CLOSE/MAP/BOOK. Translating them froze conversations and blocked progress.
  - Wizardry 7's answer lists `{02}…/`.
  - Seth's temple name (Arena). It had to be written with the same padded concatenation as the comparison source.
  - LED dates (BTTF), `[empty]`, resource IDs (HoMM7; translating "Middle" in HoMM4 crashed it).
  - Cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland).
  - The name table used to build sprite file names (HoMM1). An English copy was kept and references were redirected.
  - Literals merged with config keys (BaA), save names, input fields.
- **Also leave strings that become save-folder or profile names in English.** In BG2EE, "disk full" appeared only on the reporter's PC.
- **If some code matches translated labels against English, convert them back to English before matching** (Arcanum's follower commands).
- **Engines that use a name's initial or first N characters for comparison or file names**: keep a table mapping Japanese names back to English names (LoL's voice file names; Ultima V's JOIN uses the first 3 characters).
- **Words used both as exe literals and in file I/O: handle them as separate kinds** (Eschalon's EMPTY).
- **Keywords the player types**: write the English alongside, e.g. 「町長（MAYOR）」 ("mayor (MAYOR)"). Keep riddle answers as English input and add 「答えは英語で入力」 ("enter the answer in English"). Never print the answer itself.
- **Puzzles**: verify that numbers and names needed to solve them survive in the translation (MM3). Make answers multiple choice: list the correct answer alongside confusable candidates and a "type it yourself" option (Bard's Tale).

## LLM translation pitfalls and post-processing
- **Deduplicating by English and merging causes short words to be mistranslated without context.** Examples: E/N/S/W → 東西南北 (the four compass directions as kanji), Space → 宇宙 (outer space), Save → 救う (rescue), Open → 営業中 ("open for business"), "OK" → 普通 ("ordinary"). Review short UI strings separately (ui_short.py). Fix with per-ID overrides (keyfix.json).
- **unify_dupes erases per-speaker variations** (Geneforge). Lines shared by multiple speakers get a neutral speech style (Arcanum).
- **General words in the glossary get enforced too aggressively** (Divine Divinity's glossfix).
- **Unify terms with explicit replacements, not fuzzy matching.** There were false hits between Shade/Fade (DA:O).
- **Haiku dropped names containing é** (Hexplore). Restore the case of % format specifiers (HoMM4).
- **Song lyrics and the like may be refused for translation.** Translate those by hand (DA:O).
- **Reject fixes at merge time that drop English brand names** (Elite).
- **If the English has no quotation marks, remove 「」** (SpellForce).
- **Gender/pronoun tokens**: expand into two versions, dialog and dialogF (BG/EE). Adjust the protagonist's speech style in bulk (KOTOR's scan_pc / apply_pcfix).
- **False positives in the keep-English check**: "Ghost Planet 1.1" was classified as a file name (HoMM2).
- **When long text is split**: have the translator split it, using "-" for empty parts (Gold Box).

## Check scripts
- **check_all.py**: checks MISSING / TOKENS / ASCII / MOJIBAKE / NO_GLYPH (SpellForce 2).
- **Spelling variants**: katavar.py, name_scan.py, names.py, glosscheck.py.
- **Missed extraction / leftover English**: scan_gap.py, cache_scan.py, h75_missing.py (scans every package).
- **Overflow**: build.py's check(), wrapsim.py, texttest.py (runs every string through width calculation, wrap, and drawing).
- **qa_text.py**: checks conditional prompts, quantity fragments, and color-marker spans (Eschalon).
- **Shared pointers**: *_slots.py checks for tables pointing at the same targets.

## Transcribing voice and movies
- Get per-word timestamps with faster-whisper. For some videos, rerun with VAD turned off.
- The flow is as follows (FoT, SpellForce, KOTOR, DeathKeep).
  1. movie_words.py
  2. movie_units.py (corrections via the FIX dictionary)
  3. Translate by hand to create movies_ja.txt
  4. movie_build.py
  5. gen_moviesub.py (breaks lines at punctuation and particle positions)

## Review builds (versions for collaborators to check)
- F12 toggles English/Japanese and shows the bilingual-table IDs (MOO2, BaA, taiyaku.py).
- Adding ID tags to short fixed-length fields crashed the game. Test saving and loading too.
- Wrap review-only code in markers (`#review{ }`) and strip it at release (pkg.py). Rebuild the normal version after the review.

## Where post-release fixes go
- Collect fixes in `fixes.json` (English keys, highest priority). If rerunning the extraction tool would shift IDs, leave the tool alone and add the fix via fixes (HoMM6).
- Use per-key overrides (keyfix.json). Confirm that output without overrides is byte-identical (HoMM7).
- Placing the translation in a UTF-8 TSV outside the DLL lets users fix it. It also helps against AV false positives (W3, Darkest Hour).

## Pitfalls in template and list detection
- **Strip placeholder tokens before checking whether English remains.** `$day`, `=name=`, `*x*` were counted as Latin letters, so even correctly translated templates were discarded as "English remained" (CoQ).
- **When reordering "A, B and C", reorder only if every item was translated.** Passing capitalized words through as proper nouns turned "Save and Quit" into 「Save、Quit」.
