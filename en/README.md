# jp-localization (English edition)

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

This folder holds the English edition of the `jp-localization` skill: a guide for building **Japanese** translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files). The content matches the Japanese edition in [`../jp-localization/`](../jp-localization/); only the documentation language differs. Use this edition when you work with Claude in English.

It collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others).

## Contents

| File | What it covers |
|---|---|
| `jp-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Choosing an encoding, what the game's own text code breaks, supplying glyphs, free fonts, hi-res overlays, advance widths, line breaking and kinsoku |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character and speech-style sheets, glossary errors, reviewer instructions, fixes not to apply |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `jp-localization/references/`.)

## Usage

- **Claude Code**: put the `jp-localization` folder from this directory in `~/.claude/skills/` or in a project's `.claude/skills/`. Install only one edition (English or Japanese); both use the skill name `jp-localization`.
- **Claude apps (claude.ai etc.)**: zip the `jp-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.
- **Run directly in browser**: to walk through the workflow without local setup or a specific local agent, [run the jp-localization skill online](https://socialistic.ai/en/skill/jp-localization-skill-839574?utm_source=github&utm_medium=readme&utm_campaign=20261213-static-page-skill-creators&utm_content=hyperlink).

## Notes

- Everything here is experience from specific games, editions and environments. It may not apply as-is to another game; always verify on the real game.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Script and folder names (`extract.py`, `win.py`, `_jp/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](../LICENSE): free to use, modify and redistribute.
