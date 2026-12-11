# Bilingual review (checking meaning after translation)

**Before distribution, compare the translation against the source sentence by sentence.** Format checks alone (length, encoding, format symbols, untranslated text, glossary term application) find no meaning errors at all. For titles shipped without this step, the whole text had to be re-reviewed after errors were reported (Spiderweb Software RPGs).

Rough error rates found in review (a title of about 18,000 sentences):
- Body text: about 1.2%
- Per-character speech-style notes: about 4.5%

A single error in the speech-style notes or glossary spreads to many lines or names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Speech-style sheet (character sheet)
- **Having later workers inherit notes written first spreads errors.** When dialogue is split and translated in parallel and each worker writes speech-style notes for characters, the first worker guesses the character from the name and a few lines without seeing the introduction. Later workers follow that note, so the error spreads through the whole game.
  - Example: an innkeeper became a "haughty scholar," and a fortress's chief steward became a "shy apprentice (first-person pronoun 「僕」, a boyish 'I')"; that pronoun ended up in dozens of lines.
- **Build the character sheet before translating, from evidence, with a stronger model.** Decide using all three of:
  1. Introduction: the narration at first appearance ("A tall, matronly woman ..." etc.)
  2. The count of pronouns (he / she) in narration
  3. All of that character's dialogue (at minimum, how they speak in the source: polite or rough, broken speech)
- **Don't group characters by English name alone.** Distinguish them by "file (town) + name". Different characters share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with the same name.
  - Sometimes one speaker code is shared by many residents, as with town speech bubbles. Give those lines a neutral speech style.
- Always record gender in the character sheet. Write "unknown" explicitly. Don't give genderless characters 「あたし」「俺」 (gendered first-person pronouns: feminine 'I', rough masculine 'I') or 「〜わ」「〜ぞ」 (feminine / masculine sentence endings).

### Glossary and names
- **Decide the meaning of short words from their category, where they are defined, and usage examples.** Deciding from the name and a single example goes wrong.
  - Examples: a general-goods Plate was translated as 「板金鎧」 (plate armor), general-goods Scales as 「鱗」 (fish/dragon scales), and the Host in Divine Host as 「ホスト」 (a host, as in a party or a computer).
  - Comments in item definitions ("crap items", "junk") and whether the word appears in a list of ability names are good clues.
- **Don't pin words with the same spelling but different meanings (Ward = a rank title and a magical ward; Bolts = crossbow bolts and lightning bolts) to one translation in the glossary.** Translate each name-field entry individually.
- **Shortening a name to fit a length limit is fine. But don't replace it with a different word, or cut characters so that it becomes a different name.**
  - Not allowed: replacing Drake with 「竜」 (dragon); trimming Glantris to 「グラトリス」.
  - Always keep the personal name; shorten the title instead ("Trinket Mage Pryss" → 「細工魔術師プリス」. 「トリンケット魔術師」 loses the personal name).

## Procedure

```
1 Create review jobs (speech-style sheet -> glossary -> body text, in that order)
2 Review speech-style sheet and glossary jobs in parallel -> a human checks and merges -> apply terms to body text
3 Recreate body-text jobs (to include the fixed speech-style sheet and glossary) -> review in parallel
4 A human checks (reads every meaning-type fix) -> merge -> format checks -> build -> distribute
```

### 1. Create the jobs
Create three kinds. Each job is 1,000-2,000 lines (about 400 units).

- **Speech-style sheet jobs**: for each character, list:
  - The current notes
  - The English introduction
  - The counts of he-type / she-type pronouns in narration
  - The number of lines and sample translations (JA examples)
- **Term jobs**: for each word, list:
  - English, current translation
  - Category (character, monster, item, ability, quest name, in-text term)
  - Length limit
  - Definition notes (comments in the definition file, etc.)
  - Usage examples
- **Body-text jobs**: in conversation order.
  - At the top, include the speech-style sheet for the characters in that range and the bilingual term table.
  - Each unit shows `@key [kind] 〔speaker〕` with EN / JA side by side, plus its length limit and a hint whether it is a fragment displayed joined to its neighbors.
  - Sentences with identical source and identical translation appear only once. A fix applies to all of them.
  - Attach suspicions the tool found mechanically as `注意:` ("Note:") lines. Examples: a glossary term is missing from the translation; narration contains 「お前」 (a rude 'you'); the first-person pronoun differs from the speech-style sheet. Instruct reviewers to check each one and fix only actual errors.

### 2-3. Review in parallel
- Use a stronger model (Sonnet class) as the reviewer. Don't have the same lightweight model review what a lightweight model translated.
- Run about 15 in parallel, starting the next as each finishes.
- Reviewers return only the fixed units, as JSON.
  - Shape: `{"key", "type", "why", "ja"}`
  - `type`: meaning / omission / addition / tone / speaker / term / fragment
  - `ja`: the full text of the fixed unit
- Check the returned JSON with a validation script: key exists, symbol rules, length limits, number of separators, leading and trailing whitespace.

### 4. Human check and merge
- **For meaning, omission, addition, speaker, and fragment fixes, read every one with source, old translation, and new translation side by side.**
- For tone and term fixes, read the list of reasons (why) and look at the source only for suspicious ones.
- Write fixes you won't adopt to a rejection list. Write fixes you rewrite by hand to a manual-fix list, which takes precedence over reviewer output. Keep a log of what was merged (which key was changed how), and back up before starting.
- **If the glossary overwrites body text, fix the glossary entries too.** Sentences pinned in the glossary (quest names etc.) get reverted if you fix only the body text.
- After merging, rerun format checks, term application, and the build.
- In the release notes, state that "the translation was reviewed against the source" and list the main kinds of errors.

## What to put in the reviewer instructions
- The goal is to fix errors. Don't polish wording to taste. Don't submit anything you are unsure of.
- No skimming. Read through to the end, 250 lines at a time, and for each unit map the EN clauses, subject, object, negation, and number onto the JA.
- Errors to catch:
  - **Misread polysemy or syntax.** Examples: "Haste is requested" (please hurry) → 「加速が求められる」 ("acceleration is required"); "So I gathered" (so it seems) → 「だから集めておいた」 ("so I collected them"); "more than one space" (two or more squares) → 「一マス以上」 ("one square or more").
  - **Subject and object swapped.** Examples: "You know what I know", "If I were you".
  - **Negation, wishes, or assertions confused.** Examples: "I hope ..." → 「…はずだ」 ("... should be the case"); "You can't return" → 「戻らなくていい」 ("you don't have to return").
  - **Idioms translated literally.** Examples: "as far as I can throw one", "rolls her eyes" → 「目を回す」 ("gets dizzy").
  - **Misread onomatopoeia.** Example: "Hawk! Ptooo!" (sound of spitting phlegm) → 「タカめ！」 ("damn hawk!").
  - **Dropped sentences and additions not in the source.**
  - **Wrong speaker.** Lines spoken by the protagonist's side translated as NPC lines.
- Tone: the speech-style sheet is authoritative, and he / she in narration takes even higher precedence. Lines spoken by the protagonist's party use concise plain form (常体, non-です/ます) with no gendered feel. Narration does not address the party as 「お前たち」 (a rude 'you all').
- Before applying a speech-style entry to a different character with the same name, confirm from the introduction or location that it is the same person.
- Respect length limits and symbol rules. When fixing tone, make all first-person pronouns and sentence endings in that line consistent.
- The final reply contains only the count, a breakdown by type, and the keys of the three most serious fixes (don't have them paste full text).

## Typical fixes not to adopt
- Tone fixes that apply a different same-named character's speech style (e.g. giving a young female ghost another ghost's 「我」, an archaic, imperious 'I').
- Names that exceed the length limit. Fixes that cut characters from a name, or replace part of a name with a different word.
- Fixes that pin a common word with the same spelling but different meanings to one translation in the glossary.
- Changes to the spelling of only some entries that leave them inconsistent with the rest (if some entries can't be fixed because of the limit, keep them all consistent as they are).
- In systems that look up translations keyed by English text, fixes that rephrase a single-word shared fragment (the DidX verb "break", standalone "more"/"less", etc.) to fit one context. The same English elsewhere changes too.
- Fixes that conform to common words in an automatically built bilingual table (ordinary capitalized words like Great, Around, A rope). Build such tables only from words containing katakana, or from phrases of two or more words that are all capitalized.
- Fixes that conform to words on which bilingual tables disagree (Freehold = フリーホールド vs. Yd Freehold = イド自由領 "Yd free domain", etc.). Count which is dominant in the current translation, pick one, and unify with manual.json (the Caves of Qud case).
- Fixes where the reviewer's Japanese is unnatural. For words whose relationship (such as older/younger) the source doesn't specify, pick one in Japanese and record it, and rewrite the sentence by hand (e.g. a sentence that translated sister literally as 「姉妹」 "sisters").
