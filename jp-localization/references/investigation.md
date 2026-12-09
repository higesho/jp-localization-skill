# 調査（エンジン特定・テキストとフォントの所在・版差）

括弧内は、その手法が出てきたタイトル。

## 実行形式とエンジンを特定する
形式によって次の手が決まるので、最初に確かめる。

### DOS（DOSBox 同梱）
- **Watcom DOS/4G LE**（DOS/16M スタブ 0xf444）
  - `le.py`／`ledis.py` で逆アセンブルする。リンクアドレスは code 0x10000、data 0x60000 などになっている（Al-Qadim、Fantasy Empires、Menzoberranzan、EoB3、HoMM1/2）。
  - LE 解析が誤るエンジンもある（DreamForge／Ravenloft）。その場合はファイルオフセットのパターンで当てる。
- **Borland 実モード＋VROOMM オーバーレイ**：セレクタ表を解決する（Dark Sun、Stronghold、Spelljammer）。
- **EXEPACK**（Turbo Pascal、QuickBASIC）
  - 判定は "RB" シグネチャだけでは足りない。入口コード `8cc0051000` と relocs=0 も確認する（Gold Box）。
  - DLL 内で展開して MZ を作り直す。minalloc は再計算する。
- **圧縮されていて静的パッチできない exe**（SEA-AXE／Hillsfar など）：fopen のたびに従来メモリをシグネチャ検索してパッチする。
- **TSR 型 COM が可能な構成**：MM2/MM3、Ultima V。

### Windows
- **ASLR**：DllCharacteristics 0x40 を見る。
  - ASLR がなければ固定アドレスで直接フックできる（Arcanum、FoT、HoMM3/4、Dungeon Lords）。
  - ASLR があれば `GetModuleHandle(NULL)-0x400000` でずらす（BTTF Ep3）。
- **RTTI が残っている**：vtable を名前で探せる（Divinity II、KOTOR2）。
- **COFF シンボルが残っている**：シンボル名で MinHook を当てる（IVAN）。
- **オープンソースの再実装がある**：関数アドレスの手がかりになる（Arcanum の arcanum-ce）。
- **SteamStub**（ディスク上の .text が暗号化されている）
  - DllMain 時点で復号済みなら、そこでフックする（Interceptor、Eschalon）。
  - 復号されていなければ、実行中のプロセスからダンプしてアドレスを取る。最初の Direct3DCreate9 などで late_init してからパッチする（SpellForce 2 FiD、BTTF、D2R）。
  - exe ファイルを書き換えると "Application load error 3:0000065432" で起動しない。メモリ上で直すか、proxy DLL を使う（Mystara HD）。
  - 直接起動には `steam_appid.txt` か env `SteamAppId` が必要。置いたものはテスト後に消す。
- **パック済みの exe**：IAT フックは効く（HoMM7）。

### 新しめのエンジン
エンジンごとの事例を title-index.md で引く。
- Infinity EE：BG/IWD
- Unity Mono：Fallout Shelter
- Unity IL2CPP：Wasteland 3
- Godot：Battle at Antares
- UE1：Enforcer
- UE3：HoMM7
- Odyssey：KOTOR
- Eclipse：Dragon Age
- Telltale：BTTF
- Electron：Emerald Woods
- id Tech 3：RTCW
- LEGO TT：LEGO 各作

## エンジンに残った日本語の痕跡を探す
- 隠し言語スロットがある（Mystara の言語表 index 5）。
- 未使用の ja_JP 対応がある（BG2EE 2.7 の exe は MEIRYO を知っている）。
- 公式日本語版の残骸がある（LEGO Batman 3）。
- 言語 ID 0x411 を返すとクラッシュする作品がある（LEGO Marvel、Batman 3）。その場合は 0x409 を返し、英語枠に日本語を入れる。

## テキストの所在
**「どこで読まれるか」より「どこで表示文字列になるか」で探す。** 例：TxtToString（Elite）、IL2CPP BuildLookup（W3）、I2 LanguageSource（Fallout Shelter）。実行中のメモリから英語を全件ダンプして原文にする方法もある。

### 描画関数は一式で特定する
draw、putchar、文字幅、fit、wrap、linecount、改行、split をそろえて押さえる。そろえばほぼ全文を押さえられる（HoMM3 は 9 関数、Divine Divinity も 9 関数、Fantasy Empires は 3 関数で全文）。一部だけ残すと、そこに英語向けの処理が残る。

### テキストの出所はすべて洗う
- exe の文字列プール、.data の固定長表、アーカイブ、マップのヘッダ、スクリプトメッセージ。
- セーブデータ。Beyond Divinity のクエスト文は data.000 の中にあった。
- 画像に焼き込まれた文字。
- 抽出漏れの実例：
  - 色コードで包まれた文字列（EoB1）
  - 4 文字の文字列（EoB2）
  - `<...>` をタグとみなして 164 行を落とした（HoMM6）
  - 列番号の誤り（HoMM3 のアーティファクト説明が全部英語だった）
  - ヘッダ部の未抽出（HoMM4）
  - ゲーム固有の呼び出し種別の漏れ（Geneforge）

### 既知の格納形式
- 7bit packed：GPL／Al-Qadim、Krynn
- 6bit packed で 0x80 が長さ：ECL／Gold Box、DQK
- Westwood 2 文字辞書／bigram：DragonStrike、Hillsfar
- XOR 0xDC：Menzoberranzan
- `+0x37` 符号化：Dungeon Hack など
- オフセット表付きのリソース（HACK.TBL）：本体と一緒に作り直す
- UFO の ENGLISH.DAT：table[i] が文字列 i-1 を指す（1 ずれに注意）
- 独自アーカイブ：HoMM6 .orc（変形 ZipCrypto）、HoMM7 upk（LZO）、LEGO GAME.DAT、Divinity II .dv2
- 鍵の再実装が難しい暗号は、ゲーム自身の関数を DLL から呼んで復号する。抽出は unicorn でエミュレートする（BTTF Ep5 の Blowfish）。

### フォントの所在
- Mac NFNT（SYSFILE.LIB／Al-Qadim）
- GFF 内の FONT リソース（Krynn）
- 画面の GIF 上の行（Fantasy Empires）
- far ptr の 8x8 フォント（Gold Box）
- ローダ COM 内（Shadow Sorcerer）
- Scaleform/GFx の swf（HoMM6、Divinity II）
- TMP/NGUI（Unity）
- ft2 テクスチャ（LEGO）

## DOSBox のアドレス
DOSBox 内部のグローバル（CallBack_Handlers、cpu_regs、Segs、TLB、DOS21 ハンドラ、GFX_StartUpdate/EndUpdate、RENDER）は、ビルドごとに位置が違う。

### 主なビルドの差
- Steam 0.74-3：基準
- GOG 0.74-2.1：+0xe000。IllegalHandler は -0x10
- SVN：+0x3b000
- Archives 0.74-3：+0x2020
- Steam 0.74（一部）：Segs.val が 32bit（segstep 4）
- Steam 0.72、inXile 0.74：別の表を持つ

### 対策
- DOSBox.exe の md5 とバイトチェックで `g_builds[]`／`verify_dosbox()` の表を選ぶ。新しいパッチには必ずこのデュアルビルド検査を入れる（gog-dosbox-support）。
- 各アドレスは、それを参照しているコードと突き合わせて検証する（Drakkhen の REF 表）。
- コールバックは遅延インストールする。最初に EXE が fopen された時点で、CB_HANDLERS の空きスロットに入れる（UFO）。
- GOG 版が手元になくても、GOG DOSBox を借りて Steam 版のデータで試す（`win.py start gog`）。readme には「GOG 版本体は未検証」と書く。

## 関数やデータをパターンで探す
- 版が変わる可能性があれば、アドレスを固定しない。fixup と rel32 をマスクした署名で探す（`msig.py`、`sigs.py`、`find_code`）。
  - 固定アドレスを先に試し、外れたら実行セクションで一意ヒットを探す（Dragonshard、ToEE の UI スケール float）。
  - 早期アクセス作品は検索ベースで当てる（Emerald Woods）。
- アップデート後は `check_exe.py` でフック箇所を照合する（Elite）。
- 起動時にフック位置のバイト列を照合し、違う版では何もしない（Eschalon の game_ok）。
- 同じソースでも、コンパイルが違えば署名は一致しない（TFTD は UFO と別）。

## 版差・派生版を洗う
- Steam/GOG/Epic、Classic/DC、Aspyr 版、ファンパッチ（MOO2 1.51）、非公式パッチ（Arcanum UAP）。
- MOD：HoMM3 HD Mod は exe を複製するので、exe 名に頼れない。独自の #en.ini を持つ。HoMM7 の H7.5 と UCP は INT なしの独自パッケージを持つ。
- DLC あり／なしの違い（Dredmor）。
- 版の判別はサイズ＋CRC で行う。新版が出たときのために差分スクリプトを用意しておく（BaA の baa_update.py）。
- 未対応の版はページに明記する（Geneforge の GOG/Epic）。

## コピーガード
- 先に比較処理を見る。Steam/GOG 版で既に無効化されていれば、答えを表示する必要はない（MOO1、Spelljammer、Al-Qadim など）。
- 有効なら、ゲームのデータから答えを復号して「（答え：…）」と表示する（RoA2 の PASSWORD.DAT、Gold Box、Krynn、DragonStrike、Stronghold、Ravenloft）。
- テストでは、ログに出した答えで突破する。

## 調査用の小道具
- peek.py：メモリを覗く
- stacks.py：スタックを見る
- eip.py：凍結した位置を判定する
- tdis.py、ledis.py、fdis.py：逆アセンブル
- dbxmap.py：DOSBox のアドレスを対応させる
- RAM 配置表：バッファの重なりを防ぐ（Dragon View で名前バッファがグリフバッファに重なった）
