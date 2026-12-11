# 注入方式

## 方式の優先順位
1. **DLL なしのオーバーライド**（最優先）。ゲームが既に読む上書き経路を使う。
   - DA:O の override フォルダ
   - Infinity EE の `lang/ja_JP` と override、WeiDU mod（EET では compatibility.tbl に行を追加）
   - UE3 の `Localization\JPN`
   - HoMM6 の連番 Data23.orc（msimg32.dll と併用）
   - HoMM5 の pak 優先順位
   - 注意：上書きはファイル単位なので、欠けた ID は空欄になる。英語を含めた完全なファイルを同梱する。ユーザーフォルダに同名ファイルがあると、ゲーム側のファイルが丸ごと隠れる（HoMM7）。
2. **proxy DLL によるファイルのリダイレクト**
   - CreateFileA/W（IAT）、FindFirstFile、fopen をフックする。
   - `%TEMP%` か `%LOCALAPPDATA%\<略称>_JP` に再構築した訳入りファイルを読ませる。
   - キャッシュのキーにはサイズと mtime を入れる。
   - キャッシュフォルダ名はタイトルごとに変える。UFO と TFTD で同じ名前にしたら、互いのキャッシュを消し合った。
3. **ロード時の差し替え**
   - 対象はローダ関数：mes ローダ（Arcanum）、テーブル読込（HoMM4 は先頭 2 行の FNV で表を識別）、memcpy（SpellForce）、ReadString（HoMM3）、GetString（Hexplore）。
4. **描画時の差し替え**
   - フォント・描画関数を置き換え、`FNV(英文)` から訳を表で引く。DLL に英文を持たずに済む。
   - 引けなければ次の順で試す：%s/%d パターン → 既知の断片への分割 → `{0}` テンプレート照合（IVAN、Dredmor の戦闘文）。
   - 合成文の %s 引数も訳す。呼び出し元は戻りアドレスで見分ける（context.json に呼び出し元ごとの訳を書く）。

## proxy DLL の選び方
- **exe か依存 DLL が import している DLL を選ぶ。** 候補は winmm、version、dinput8、dinput、dsound、wsock32、msimg32、DWrite、wing32、opengl32。
- **互換 shim が System32 版を先に読む DLL は使えない。** AcGenral/apphelp が version.dll を先読みする（HoMM3 は wsock32、W3 は winmm に切り替えた）。
- **DOSBox 系は DOSBox フォルダに winmm.dll を置く。**
- **エクスポートは本物から生成し、全部転送する。**
  - `gen_proxy.py` を使う。winmm は 192（194）個、version は 17 個。
  - フォワーダは `#pragma comment(linker,"/export:...")` で作る。
  - リリース前に、proxy を先に読んだ状態で dinput.dll などの LoadLibrary を試す。83 個しか転送しなかったときは、dinput.dll が mmioCreateChunk を見つけられず、利用者の環境でエラーになった。
- **XInput などは DllMain で読み込まず、遅延ロードする。**
- **フックは MinHook を使う。** データは RCDATA（LZ4/LZNT1）で埋め込むか、外部ファイルに置く。

## DOSBox 系
- **コールバック命令 `FE 38 nn` をゲームコードに埋め込み、C 側で処理する。**
  - 書く前に元バイトを確認する。リロケーション語にかぶる位置（`mz.py check`）や、ジャンプ先になっている番地は避ける。
  - 複数の関数が共有する出口（pop/ret）には入れない。代わりに入口で戻り先をトランポリンへ書き換える（Ravenloft）。
  - DOS4GW はエントリ jmp 直後の "WATCOM" を検査するので、その jmp は書き換えない（HoMM2）。
  - push を模倣するときは ES = PHYS_ES>>4 を使う。Segs.val を読むと 0 になった（DragonStrike）。
  - フックから戻るときは、ゲームの前提（B=0 など）を守る（Dragon View）。
- **パッチの当て方は 3 通り。**
  1. fopen 時に、パッチ済みのコピーを返す。
  2. INT21 3D/3F/42/3E を横取りして、仮想ファイルを返す（Drakkhen）。
  3. 圧縮 exe なら、fopen のたびに従来メモリを検索してパッチする。
- **ファイルは自前の CRT で読む。** msvcrt の FILE* を混ぜたら DOSBox が落ちた（HoMM2）。
- **DOSBox の conf も fopen フックで私的コピーに差し替えられる。** スケーラの補正などに使える（MOO1、Wasteland）。
- **エミュレータの応用。** SNES ROM をメモリ上でパッチできる（Dragon View）。GL プロキシで 8x8 グリフを照合して置き換える方法もある（Ultima II）。

## exe 内の文字列の置き場所
- **その場で詰める。** バイト上限がある。
- **空き領域へ再配置し、参照（fixup、push imm、`mov ax,imm; jmp`、far ポインタ組）を全部書き換える。**
  - 空き領域の候補：未使用のエラーメッセージ領域（Al-Qadim の EXE_RETARGET）、空き DOS MCB を切り出した 4KB（"HFJP" など）、フォント直後のスクラッチ領域、LE オブジェクトの vsize より後ろ。
  - vsize より前に置くと、スタックや BSS を潰す（HoMM1 はロード画面で停止した）。
  - 空きがなければ、その場で上書きし、次の呼び出しで元に戻す（DQK）。
- **末尾共有と途中参照に注意する。**
  - 末尾共有の例："MALE"＝"FEMALE"+2、Black Knight→Knight、アライメント文字が職業名の末尾にある、fopen のモード "r" が文字列末尾と共有されている。
  - 途中参照の例：'@R@Digging…'
  - 該当箇所は個別のキー（MM3 の `P.<slot>`）で再配置する。複数の表で指し先が重複していないかを検査するスクリプトを用意する（`mm3_slots.py`）。
- **固定長の表は全エントリをその場で書き換える。** 先頭のポインタだけ付け替えると、残りのエントリが別のメモリを読む（Avernum）。
- **in-place の訳を 0 で埋めると、順に辿るレコードが壊れる。** 末尾以外の文字列の後ろに余分な 0 を置かない（HotL）。
- **リテラルの差し替えは、命令の種類をホワイトリストで限定した箇所だけにする**（Eschalon 2）。
- **バッファを広げる・サイズを保つ。**
  - デコードバッファの malloc サイズを拡大する（Al-Qadim 0x12c→0x800）。
  - 元のサイズを保つ必要がある箇所はパディングする（イントロ、GFF フレーム）。

## リソース・画像の再構築
- **画像に焼き込まれた文字の扱い。** 形式が解けて自由フォントで描けるなら描き直す。解けなければ英語のまま残し、ページに書く。
- **パレット以降の末尾データ（クリック判定マスクなど）は必ず残す。** 捨てたら世界地図のクリックが効かなくなった（Arena）。
- **ボタンのフレーム 1 は差分ではなく全体画像のことが多い。** 元と同じ形式で再エンコードする。サイズを変えたら、ヘッダの w,h も直す（MOO2 の LBX）。
- **元サイズに合わないファイルは差し替えない。** DAT のエントリ表を EOF より後ろの仮想領域へ向ける（LEGO LOTR）。
- **一覧取得関数をフックして仮想ファイルを差し込む。** zz~jp.pk3 という名前にしてソート順で勝たせる（RTCW）。
- **全エントリを棚卸しして、画像の訳漏れを防ぐ**（MOO2 の LBX）。
- **アトラスを作ったら、生成物をデコードして元と比較する。** 新しいグリフが元のグリフ領域に食い込んでいた（LEGO LOTR）。テクスチャサイズの上限も確認する（LEGO SW は 2MB 固定だったのを 16MB にパッチした）。

## エンジン別のランタイムフック
- **Mono**：mono_runtime_invoke の初回で C# DLL を読み込み、C# から JIT 済みメソッドを detour する（Fallout Shelter）。
- **IL2CPP**：il2cpp_init の後に BuildLookup をフックする。gc_disable と write barrier を使わないと落ちる（W3）。
- **Electron**：version.dll から package.json を差し替えて独自 main を読ませ、protocol.interceptFileProtocol で配信する（Emerald Woods）。
- **UE1**：.int をリダイレクトする。GlobalSetProperty と GNatives の文字列定数をラップする（Enforcer）。
- **UE3**：GetCommandLineW をフックして `-LANGUAGE=JPN` を足す（HoMM7）。
- **言語判定の分岐をバイトパターンで NOP にする**（HoMM6 の 0x409 skip）。
- **メモリ上で表を書き換えるときは、オブジェクトが構築される前に書く**（Mystara）。
- **PhysicsFS 系は CreateFile が効かない。** XML_Parse と PHYSFS_mount をフックする（Dredmor）。
- **id Tech 3 x64**：SDL_LoadFunction をフックする（RealRTCW）。

## 版の違いに強い差し込み（Harmony / C#）
- **差し込み先は検索で決める。** 引数の型の並びで決め打ちしない（Caves of Qud v1.2 の Hooks.cs）。
  - 型は完全名で探し、見つからなければゲームのアセンブリを単純名で探す。名前空間の移動に強くなる。メソッドが見当たらなければ入れ子の型（Origin.Loader など）も探す。
  - メソッドは名前の候補で集める。差し込む側の関数の引数（名前、`__0` などの位置、型、ref、`__instance`、`__result`）から「相手に必要なもの」を割り出し、合う候補だけに当てる。
  - 差し込む側の引数は、名前ではなく位置 `__0` で受ける。型は共通の親（`IReadOnlyList<string>`、`object`）で受ける。2.0.211 の `string[]`/`List<string>` と 2.0.213 の `IReadOnlyList<string>` を 1 本で受けられた。
  - 起動ログに「どの差し込みがどの関数に当たったか」と「見つからなかったもの」を一覧で出す。版でしか存在しない型の差し込みは、型があるときだけ試す。
- **1 つの DLL で複数の版に対応したか確かめる。** 各版の Managed を ref/<版> に写し、それぞれを参照してコンパイルする。`ilspycmd --ilcode` の出力からメンバー参照（call/callvirt/newobj/ldfld …）の行だけ取り出して比べる（tools/compat_check.py）。同じなら、その DLL はどちらの版でも同じ関数を呼ぶ。違う所はリフレクション（Compat.cs）に替える。
- **ゲームの拡張メソッドと名前がぶつかることがある。** `string[].Contains` が新しい版の参照で ZString の拡張に解決され、コンパイルが通らなかった。`Array.IndexOf` を使う。
- **公式の翻訳の入口があれば、そこに訳を渡す。** CoQ 2.0.213 の `XRL.Language.Strings.TryGetString(Context, ID, out Result)` は、外れると Result に ID（英語の雛形）を入れて false を返す。後置きで訳表を引いて Result を差し替え、`__result = true` にする。会話は true のときしか結果を使わない。部分訳（行ごとの一部訳）はここでは使わない。断片 "There" が入り込んで、導入文に混ざった。
  - 公式の例ファイル（ExampleLanguage/*.example.xml の ▶ 印）から、訳すべき属性の規則（タグ、part、属性）を学び、データ全体に当てて抽出する。例に載っていない所（CoQ では Origins の導入文 <p>）は別に拾う。

## ムービー字幕
- **フック先。**
  - Bink：BinkOpen、BinkCopyToBuffer、BinkClose を IAT でフックする（FoT、SpellForce、KOTOR、TFTD）。
  - Smacker：SmackToBuffer、SmackDoFrame（HoMM3、DeathKeep）。
  - DirectShow/WMV：RTTI で vtable を探し、DoRenderSample で描画する（Divinity II）。
  - 音声トリガー型：再生関数を名前ハッシュでフックする（RTCW、Fantasy Empires の DM 音声）。
- **字幕帯の画素は、毎フレーム描く前に退避分から戻す。** 差分デコードや 2 枚のバッファを交互に使う作りに対応するため。ゲームが前フレームをコピーする挙動は、計測してから設計する（DeathKeep）。
- **ムービーは名前か、幅・高さ・フレーム数で識別する。** 画面全体に引き伸ばす場合は伸縮比を補正する（SpellForce）。
- **焼き込み字幕は帯を消して上書きする。** 検出には movie_cards.py を使う（KOTOR）。
- **ムービーの前後で GL コンテキストやテクスチャが作り直されることがある。** わざと喪失させるテスト（KJP_SIMLOSS）で、再生成の経路を確かめる。
- **HD Mod の環境では字幕を切った。** フックするとロゴ動画が固まった（HoMM3）。
- **まず、音声入りの動画がどれかを確かめる**（HoMM3 は約 240 本中 2 本）。
- 書き起こしの手順は translation.md を見る。
