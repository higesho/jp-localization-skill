# エンジン・方式別の事例索引

新しい作品と同じエンジンや同じ方式を使った事例を探すための表。各 reference ファイルで括弧内にタイトル名が出てくる箇所に、具体的な手法が書いてある。

## DOSBox 上の DOS 作品（DOSBox フォルダに winmm.dll proxy を置く）
| 種類 | タイトル | 主な手法 |
|---|---|---|
| Gold Box（Turbo Pascal、ECL スクリプト） | Pool of Radiance ほか Gold Box 各作 | EXEPACK を DLL 内で展開、1 バイトの動的コードを LRU で割り当て、ホットキーを残す |
| Krynn／Dark Sun（Borland、GFF、7bit 圧縮） | Champions/Death Knights/Dark Queen of Krynn、Dark Sun 1/2 | strcmp で比較するコマンド語を訳さない、ボタンの組み立て中に訳さない |
| Westwood | Eye of the Beholder 1/2、DragonStrike、Lands of Lore | 描画時の FNV 表、2 文字辞書、音声ファイル名を英語名に戻す |
| SSI の Watcom LE 作品 | EoB3（AESOP）、Dungeon Hack、Menzoberranzan | LE の解析、movsx の全箇所をコールバック化 |
| Dragonlance シルバーボックス | Shadow Sorcerer、Dragons of Flame、Heroes/War of the Lance | QuickBASIC の EXEPACK、7bit データ、Mode X スプライト |
| GPL（Mac NFNT） | Al-Qadim | 文字列を未使用領域へ移す、wrap 関数が 2 つある |
| DreamForge | Ravenloft 2 作 | 320x400 で k8x12、共有している出口にフックしない |
| その他の SSI | Spelljammer、Stronghold、Fantasy Empires、DeathKeep | 末尾共有の文字列、VROOMM、DM 音声の字幕、Smacker の字幕 |
| 高解像度オーバーレイ | Arena、Drakkhen、Master of Orion | スケーラ後の画面に 12〜16px で上描き |
| LE 文字列の再配置 | Heroes of M&M 1/2、X-COM UFO/TFTD | fixup の書き換え、vsize より後ろに置く、大文字化の演算を NOP にする |
| LBX 画像の描き直し | Master of Orion 2、Battle at Antares（Godot） | 画像フレームの形式、長さの上限を exe から読む、グリフのコードを固定 |
| TSR COM＋DAT | Might and Magic 2/3、Ultima V | 頻出字を 1 バイト化、先頭バイトを 1 バイト字にする |
| OpenGL proxy | Ultima II | 8x8 グリフを照合して置き換える |
| inXile DOSBox | Wasteland | 段落画像の描き直し、グリフリング |
| wing32.dll（Win3.x） | Wizardry 7 Gold | 回答リストを訳さない |
| エミュレータ上の ROM | Dragon View（SNES） | メモリ上で ROM をパッチ、RAM 配置表 |

## ソース改造ビルド
| タイトル | 主な手法 |
|---|---|
| fheroes2 | EUC-JP、必要な時に生成するグリフ、GPL ソースの同梱 |
| ScummVM（Xeen） | エンジン本体の改造 |

## Windows ネイティブ作品（proxy DLL とフック）
| 方式・エンジン | タイトル |
|---|---|
| dinput.dll、描画関数の差し替え | Arcanum |
| wsock32、描画関数 9 本、HD Mod 対応 | Heroes of M&M 3 |
| ゲームのフォント形式でグリフを作る | Heroes of M&M 4 |
| version.dll、フォント API の置き換え | Divine Divinity、Beyond Divinity |
| dinput8.dll、D3D9、EUC-JP | Dungeon Lords |
| フォントのセットアップ関数で差し替え | Demon Stone |
| パターン検索でフック位置を特定 | Dragonshard |
| DWrite.dll | Temple of Elemental Evil |
| dsound.dll、Bink の字幕 | Fallout Tactics、Hexplore |
| 表示時のテンプレート照合 | IVAN |
| SJIS、訳文を外部ファイルに置く | Darkest Hour |
| SDL_ttf、PhysicsFS | Dungeons of Dredmor |
| BlitzMax、XOR の画像差分 | Eschalon Book I/II |
| drawn ログで照合 | Geneforge、Avernum |
| PUA のラベル | Grimoire |
| exe の文字列プールの再配置 | X-COM Apocalypse |
| スプライトフォント | X-COM Interceptor |
| Unreal Engine 1 | X-COM Enforcer |
| アトラス、ムービー字幕、SteamStub | SpellForce 1/2 |
| RTTI の vtable、DirectShow の字幕 | Divinity II |
| Bink の IAT 字幕、GL | Knights of the Old Republic 1/2 |

## 新しめのエンジン
| エンジン | タイトル |
|---|---|
| Infinity Engine EE（DLL なし、WeiDU） | Baldur's Gate EE/SoD/EET、BG2EE、Icewind Dale EE |
| Eclipse（override フォルダ、TLK） | Dragon Age: Origins |
| Unreal Engine 3（Localization フォルダ） | Might & Magic Heroes VII |
| 独自アーカイブ、Scaleform | Might & Magic Heroes VI |
| pak の優先順位 | Heroes of M&M V |
| Unity IL2CPP | Wasteland 3 |
| Unity | Wasteland 2 |
| Unity Mono＋C# DLL | Fallout Shelter |
| Telltale | Back to the Future |
| Electron | Emerald Woods |
| Virtools（GDI 描画。字幕は空白でだけ折り返す） | Syberia |
| Virtools（日本語フォントは 2 文字の「\n」でだけ改行。画像は .syb 内にあり VxBigFile::Find をフック） | Syberia II |
| Unity Mono（version.dll＋埋め込み C# DLL、旧 TMP のフォント資産を中身ごと差し替え） | Syberia 3 |
| Unity 2022 Mono x64（version.dll＋埋め込み C# DLL、Harmony はゲーム同梱。表示時の雛形翻訳、生成される歴史の文章はコードから文の骨組みと部品を抜き出して DF 風のテンプレート表で訳す（遅延読み込み・アンカー語索引）。差し込み先を名前と引数の形で検索し、IL のメンバー参照比較で 1 つの DLL を複数の版に対応させる） | Caves of Qud |
| id Tech 3 | Return to Castle Wolfenstein、RealRTCW |
| LEGO TT（ft2 フォント、DAT） | LEGO 各作 |
| オンライン作品（EULA に注意） | Elite Dangerous |
| SteamStub、メモリ上の表 | Mystara HD |
