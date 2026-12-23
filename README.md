# jp-localization — ゲーム日本語化パッチ作成スキル

> 13 言語のどれからどれへでも訳せる統合版は [game-localization-skill](https://github.com/higesho/game-localization-skill) にあります。各言語版の一覧：https://higesho.github.io/ja/skills/

英語の PC ゲームを日本語化するパッチを作るための手順書です。Claude 用のスキル形式（`SKILL.md` と参照ファイル）で書いてあります。

DOS/DOSBox の作品から、Windows ネイティブの作品、Unity・Unreal・Infinity Engine EE・Electron などの新しめのエンジンまで、約 100 本の日本語化で得た手法・判断・落とし穴をまとめました。

*A Claude skill (written in Japanese) for building Japanese fan-translation patches for English PC games: engine identification, injection methods, encodings/fonts/line breaking, LLM-assisted translation pipelines, test harnesses, pre-release checks and bug-report handling.*

**English edition:** [`en/`](en/) — the same skill with English documentation, for use in English-language environments.

## 内容

| ファイル | 内容 |
|---|---|
| `jp-localization/SKILL.md` | 守ること、作業全体の流れ |
| `references/investigation.md` | 実行形式とエンジンの特定、テキストとフォントの所在、DOSBox のビルド差、SteamStub、版の違い、コピーガード |
| `references/injection.md` | 注入方式の優先順位、proxy DLL の選び方、文字列の再配置、リソースの再構築、エンジン別のランタイムフック、ムービー字幕 |
| `references/encoding-fonts.md` | 文字コードの選び方、ゲーム側の文字処理が壊す箇所、グリフの供給、自由フォント、高解像度オーバーレイ、字送り、改行と禁則 |
| `references/translation.md` | 抽出から並列翻訳、統合、表記統一までのパイプライン、訳してはいけない文字列、LLM 翻訳の落とし穴、検査スクリプト、音声の書き起こし |
| `references/review.md` | 翻訳後の対訳チェック：原文と一文ずつ突き合わせる見直し、人物表（口調表）と用語集の誤りの元と防ぎ方、担当への指示、取り込まない直し |
| `references/testing.md` | フォーカスを奪わない入力の注入、画面の取得、描画文字ログによる自動照合、よくあるハマり、後始末 |
| `references/release.md` | 配布前チェックリスト、配布物の中身、不具合報告への対応と再発防止表 |
| `references/title-index.md` | エンジン・方式からタイトルを引く事例索引 |

（`references/` は `jp-localization/references/` のことです。）

## 使い方

- **Claude Code**：`jp-localization` フォルダを `~/.claude/skills/` か、プロジェクトの `.claude/skills/` に置きます。「〇〇を日本語化して」のような依頼をすると、Claude がこのスキルを読み込みます。
- **Claude アプリ（claude.ai など）**：`jp-localization` フォルダを zip にまとめ、スキルのアップロード機能で追加します。
- 人が読む手順書としてもそのまま使えます。
- **ブラウザからそのまま実行**：ローカルへの導入や特定のエージェントに依存せず試したい場合は、[PCゲーム日本語化パッチ作成をブラウザ上で開く](https://socialistic.ai/ja/skill/jp-localization-skill-839574?utm_source=github&utm_medium=readme&utm_campaign=20261213-static-page-skill-creators&utm_content=hyperlink) から手順を実行できます。

## 注意

- 書いてある内容は、特定の作品・版・環境で確かめた経験則です。別の作品にそのまま当てはまるとは限らないので、必ず実機で確かめてください。
- パッチを作ったり配布したりするときは、各ゲームの利用規約（EULA）と著作権を守ってください。配布物には原作のプログラムやデータを含めず、フォントはライセンスが許すものだけを使ってください。オンライン要素のある作品では、特に注意が必要です。
- スクリプト名やフォルダ名（`extract.py`、`win.py`、`_jp/` など）は、作業での呼び名の例です。このリポジトリにツール本体は入っていません。

## ライセンス

[CC0 1.0 Universal](LICENSE)：自由に使い、改変し、再配布できます。
