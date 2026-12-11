# 文字コード・フォント・グリフ・改行

## 文字コードの選び方
- **既定は EUC-JP。** 2 バイトとも 0xA1 以上なので、ASCII の制御記号（~ @ % ^ など）とぶつからない（Dungeon Lords、HoMM3、Arcanum、IVAN、fheroes2、LoL）。
- **元が SJIS の作品は SJIS のまま扱う**（Hexplore、Darkest Hour）。UTF-16 のエンジンはそのまま使う（FoT、Enforcer、SpellForce）。
- **ゲームの制約に合わせて独自コードを作る場合の例。**
  - lead 0x80-0xBF / trail 0xC0-0xFE（Al-Qadim、HoMM2）。制御コードと特殊グリフは除外する。
  - lead 0x80-0x9F / trail 0xA0-0xFF。0xE1 は除外する（UFO）。
  - lead 0x01-0x1F / trail 0x21-0x7F（DragonStrike）。Stronghold は lead 0x02-0x1F から 09/0a/0d/1a/1b を除外した。
  - 1 バイトの動的コード 0x80-0xFF を LRU 128 で割り当て、スロットへグリフを書き込む（Gold Box、Krynn）。使い回される文字列は表示直前に割り当て直し、LRU のスタンプを更新する。そうしないと文字化けする（Dark Sun 1）。
  - 頻出する字だけを 1 バイトにする（MM2 は 87 字、Stronghold は 128 字）。表示中の字だけを動的に割り当てるリングもある（Wasteland は 96 枠）。
  - 7bit しか通らないデータでは小文字 a-z を lead にし、訳文に小文字を使わない（WotL）。ASCII しか通らないなら自己同期型の 6bit 記号を使う（UA）。
  - Unicode のエンジンで towupper を避けるには 0x4E00 + JIS 番号を使う（SpellForce）。私用領域 PUA を使う例もある（Grimoire、Darkest Hour の F0xx）。
- **グリフコードはファイル（codes.json）に固定する。** 再ビルドのたびにコードが変わると、セーブ内の名前が化ける（BaA、Apocalypse）。

## ゲーム側の文字処理が壊す箇所（全部検索して潰す）
- **大文字化**：toupper、CharUpperBuff、`add/sub 0x20`、Latin-1 変換。lead バイトが壊れる（HoMM1/2、Darkest Hour、ToEE、Apocalypse、Dungeon Lords）。コード全体を走査して該当箇所を NOP にする。
- **`movsx` による符号付き読み、signed isalnum**：0x80 以上が負になる。movzx にするか、該当箇所を全部コールバックにする（Menzoberranzan は 11 箇所、HoMM4、Krynn の cbw）。
- **MultiByteToWideChar の CP_ACP**：28591 か 20932 に置き換える（Divine Divinity、ToEE）。
- **C ロケールの wcstombs**：JP が空か "(null)" になる（FoT、SpellForce）。
- **制御コード**
  - 0x1F が次の 1 バイトを読み捨て、JP の lead が欠けた（MOO2）。
  - 抽出時に 0xFF を `{c0}` と書いたため、NPC の動作コードが消えた（Ultima V）。
  - `%` は書式文字列として解釈される（UA）。
  - `^` はホットキー記号（Spelljammer、UA）。
- **他の用途の記号との衝突**
  - ルーン文字のコードを JP の lead としてデコードしてしまった（Ultima V）。
  - 枠のタイルを ■ と誤認した（Ultima II）。
- **EUC に無い文字**：全角マイナス（HoMM3）。cp932 で × が欠ける（SpellForce 2）。
- **影を 3 回描いてから本体を描くエンジン**：lead の状態を trail の後も保持する（MOO2）。
- **バイト単位で切り出される文字列**：`%s-%c`、class[0]+'/'、名前の先頭 3〜4 バイトのコピー、`%c%c%c%c`、strncpy。先頭を 1 バイト字に強制し、足りない分は空白で埋める。ビルド時に assert で守る（MM2、MM3、Stronghold の FORCE1）。

## グリフの供給
- **DOS 系の定番**：lead はスキップし、trail で 1 文字分のフォントスロット（0x7F/0xFF など）にグリフを書き込んでから描かせる（Al-Qadim、Collection 3、Krynn）。DLL が自前で描いて、ゲームにはスキップさせる値を返す方法もある（Spelljammer、HoMM2、UFO）。
- **1 グリフだけの偽フォントや、Mode X スプライトを作る**（Collection 3）。
- **ゲーム自身のグリフ形式で作れば、色や影はゲームの描画処理で付く**（HoMM4、Divine Divinity の shadow font）。文字色は「H」を一度描いて画素を読み取る（Interceptor）。縁取りや影は、ゲームのフォントの描き方に合わせる。
- **アトラス**
  - テクスチャごとにグリフを足し、元グリフの UV を再計算する（SpellForce）。
  - フォントページを拡大する（Dragonshard の A8L8）。実行時にフォントページを結合する（Enforcer）。既存フォントにグリフを合成する（Elite の DefineFont3）。
  - フォントファイルを大きくしたら固定長バッファがあふれた。ファイルは触らず、セットアップ関数で差し替える。未使用セルには space のレコードを入れる。幅 0 のレコードは読込を壊した（Demon Stone）。
  - **GL**：コンテキストごとにキャッシュを持つ。テクスチャ名は 0x7f000000 以降の専用範囲を使う。幅をチェックして再生成する。glPixelTransfer は使わない（KOTOR）。
- **実行時に OS フォントを読む**：TMP の CreateFontAsset（W3）、CreateDynamicFontFromOSFont（Fallout Shelter）。配布物にフォントを入れずに済む。
- **TMP のフォールバックで出る日本語のサブメッシュは、UI 部品が先に集めた描画物の一覧に入らない。** ツールチップ類（ModelShark.Tooltip など）は表示前に CanvasRenderer/Graphic を集めて、その分だけ不透明にする。後から作られた TMP_SubMeshUI は alpha 0 のまま残り、日本語部分だけ空欄になる。表示の直前に一覧を集め直すフックを入れる（Caves of Qud の「見る」画面）。
- **収録文字は訳文全体から集める。** exe 内の C 文字列が使う字も含める（LEGO SW で「比」が欠けた）。利用者が訳文を編集できる形式なら、cp932 の全字を入れる（Darkest Hour）。
- **Noto Serif JP VF には「岸」「≒」が無い。** Yawamin から add_missing で補う（Arcanum、HoMM4）。
- **ゲームのフォントにグリフが無いと、英語にフォールバックすることがある。** 小さいフォントでも JP を描ける経路を作る（Grimoire）。

## 使うフォント（すべて自由ライセンス）
- **8px 前後**：美咲 8x8。小さい欄には 5〜6 行に圧縮する（Fantasy Empires の squash.py）。10px の行にも美咲を使う（FoT）。
- **12〜16px**：東雲 12/14/16、k8x12。320x400 の縦長ピクセルでは k8x12（Ravenloft）。
- **高解像度のアトラス・画像**：Noto Sans/Serif JP、BIZ UDGothic、Mgen+、Yawamin（プロポーショナル仮名は HoMM5）、Klee One（手書き風／RealRTCW）。
- **サイズの選び方**：行の高さで字体とサイズを選ぶ。句読点には余白を足す（Hexplore、HoMM3）。

## 高解像度オーバーレイ（DOSBox）
- ゲームには 8px で描かせ、グリフの位置を記録しておく。DOSBox の GFX_EndUpdate／RENDER_EndUpdate で、拡大後の出力に 12/14/16px のグリフを上描きする（Drakkhen、Arena、MOO1）。
- 全スケーラ（normal/hq/sai/tv/scan、2x/3x）と aspect に対応させる。行の対応は Scaler_Aspect から取る（Drakkhen）。
- scalerSourceCache（320 幅の 8bit）を読む。出力側の VRAM を読むと 16fps に落ちた（MOO1）。
- バッファを使い回す画面では、記録した位置の追跡が破綻する。毎フレーム画面を検索して、一致した箇所を塗る（Arena の QScan）。
- 線の太さは、縮小画像ではなく拡大して判断する。

## 字送り
- **EE エンジンはインク幅で字送りする。** 全角固定幅のフォントだと隙間ができるので、プロポーショナル版にする（IWDEE）。
- **LEGO ft2 はゲームが字間を足す。** advance はインク幅にする。
- **Scaleform はベースラインを hhea ascent に置く。** Noto は asc/desc を調整しないと、ディセンダが切れる（HoMM6）。
- **trail は幅 0 にするか、幅計算で数えない。** lead バイトは幅 0 を返す。
- **インライン幅しかない場合**：0x80 以上を全角の半分の幅で測らせる（HoMM1 のスプライト 5Fh）。

## 改行・禁則
- **空白でしか改行しないゲーム**：JP 文字の間に区切り用の空白を挿入し、描画時は幅 0 にする。そうすれば、ゲーム本来の wrap がそのまま動く（Spelljammer、UFO、Interceptor、Enforcer、Eschalon 2）。
  - JP の直後の空白は、次も JP のときだけ幅 0 にする（UFO）。
  - 改行用の空白は全角文字の後だけに入れる。ASCII の後の空白は幅を持つ。改行用空白の挿入を U+2060 で抑止する（BTTF）。
  - Godot には U+200B を入れる（BaA）。改行用の空白は 0x1F で代用できる（Menzoberranzan）。
- **wrap 自体を置き換える場合**：和文は 1 文字を 1 単語として扱う。JP の前で改行できるようにする。「、。」はぶら下げ、「 は次の文字と結合する。カタカナの連続の途中では切らない。最後の 1 文字だけが次の行に残る改行は禁止する（Krynn、HoMM2、fheroes2、SpellForce 2、Demon Stone）。
- **wrap 関数が 2 つある場合**：箱のサイズを測る第 2 の wrap 関数にも同じ処理を入れる。忘れて最終行が切れた（Al-Qadim）。
- **行の高さを変えた場合**：後段の配置計算（ボタンの y など）も直す（EoB1）。
- **EE エンジン**：半角スペース＋改行＋長い CJK の組み合わせで文が欠落する。全角スペースか U+00A0 にする（BGEE、IWDEE）。
- **自動改行が止まる作品**：`\r\n` を含むと止まる（LEGO）。
- **NGUI の WrapText**：置き換え、keepCharCount のために '\n' を挿入する（Fallout Shelter）。
- **はみ出し対策**：収まるまで em を縮める。矩形がウィンドウ外へはみ出すと何も描かれないので、クリップする（Arcanum）。
- **文字列の結合**："%s %s %s" 形式の名前は空白を詰めるか、語順を入れ替える（Beyond Divinity、Divine Divinity、SpellForce 2）。
