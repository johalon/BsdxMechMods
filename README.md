# BSX MOD

BFE の機体「透」と「ゲンハ」を、BSX の自機として使えるようにする非公式 MOD です。
An unofficial mod that makes Tooru and Genha from BFE playable in BSX. **English follows the Japanese section.**

---

## 日本語

### 注意

> [!WARNING]
> **セーブのバックアップ**: 入れる前に、セーブデータをフォルダごと別の場所にコピーしてください（下の「導入方法」の 1）。
>
> **`dinput8.dll` について**: この MOD には、ゲームの起動時にいっしょに読み込まれるプログラム（`dinput8.dll`）が入っています。
> * **一般的なリスク**: こうした DLL は、ゲームと同じ権限で何でも実行できます。悪意のある人が作った DLL なら、ファイルを消したり情報を盗んだりもできてしまいます。出どころの分からない DLL は入れないのが基本です。ウイルス対策ソフトが、正体の分からない DLL として止めることもあります。
> * **この MOD での確かめ方**: `dinput8.dll` のソースコードはすべて [BsdxModKit](https://github.com/johalon/BsdxModKit) で公開しています。不安な人は、ソースコードで何をしているかを確かめてください（することは、メモリの上での exe の書き換え、ゲームがセーブするときの追記、ゲームのフォルダへのログの書き込みだけです。通信や、ほかのプログラムの起動はしません）。ダウンロードしたファイルが本物かどうかは、[導入ガイド](install.md#チェックサムsha-256) の SHA-256 と比べて確かめられます。ソースから自分でビルドしたものを使うこともできます。

### 導入方法

1. **セーブのバックアップ**: 「ドキュメント」フォルダの中の `GIGA\BALDRSKY_DIVEX\Save` フォルダを、フォルダごと別の場所にコピーします。
2. [Releases](../../releases/latest) から `BsdxMechMods_v3.0.0.zip` をダウンロードします。
3. zip の中の 3 つのファイル（`Update3.pac`、`dinput8.dll`、`BsdxPatch.ini`）を、ゲームのフォルダ（`BaldrSky.exe` があるフォルダ）にコピーします。「置き換えますか」と聞かれたら、置き換えます。
4. ゲームを起動し、機体選択画面で村正の次にいる透、ゲンハを選びます。

**やめるとき**は、ゲームのフォルダからその 3 つのファイルと `BsdxPatch.log` を消すだけです。ゲーム本体のファイルは書き換えません。

ディスク版・マスターピース版の人、うまく動かない人は [導入ガイド](install.md) を見てください。

### くわしい説明

* [MOD の紹介と移植内容](about.md)
* 透: [調整の内容](tuning_tooru.md)、[武装一覧](weapon_list_ja.md)
* ゲンハ: [調整の内容](tuning_genha.md)、[武装一覧](weapon_list_genha_ja.md)

### 免責事項

本 MOD は非公式のファンメイド作品であり、原作の開発元および関係各社とは一切関係ありません。BSX・BFE および本 MOD に含まれる原作の画像・効果音・音声などの著作権は、各権利者に帰属します。本 MOD の使用は自己責任でお願いします。使用によって生じたいかなる損害（セーブデータの破損を含む）についても、作者は責任を負いません。権利者からの申し立てがあった場合は、速やかに公開を停止します。

---

## English

### Warnings

> [!WARNING]
> **Back up your saves**: before installing, copy your whole save folder to somewhere else (step 1 below).
>
> **About `dinput8.dll`**: this mod includes a program, `dinput8.dll`, that the game loads when it starts.
> * **General risk**: a DLL like this can do anything the game can. A malicious one could delete files or steal information, so as a rule, don't install DLLs from unknown sources. Antivirus software may also block it as an unknown DLL.
> * **How to check this one**: the full source code of `dinput8.dll` is public in [BsdxModKit](https://github.com/johalon/BsdxModKit). If you are unsure, check what it does there (it only patches the exe in memory, adds data when the game saves, and writes a log to the game folder; it never goes online or starts other programs). To check that your download is genuine, compare it with the SHA-256 in the [install guide](install.md#checksums-sha-256). You can also build it yourself from the source.

### Installation

1. **Back up your saves**: copy the folder `GIGA\BALDRSKY_DIVEX\Save` inside your Documents folder to somewhere else.
2. Download `BsdxMechMods_v3.0.0.zip` from [Releases](../../releases/latest).
3. Copy the 3 files in the zip (`Update3.pac`, `dinput8.dll`, `BsdxPatch.ini`) into your game folder (where `BaldrSky.exe` is). If asked, replace the existing files.
4. Start the game and pick Tooru or Genha, right after Muramasa on the mech select screen.

**To uninstall**, delete those 3 files and `BsdxPatch.log` from the game folder. No game files are modified.

If you have the disc or Masterpiece edition, or something does not work, see the [install guide](install.md).

### More details

* [About the mod and what was ported](about.md)
* Tooru: [tuning](tuning_tooru.md), [weapon list](weapon_list_ja.md) (Japanese)
* Genha: [tuning](tuning_genha.md), [weapon list](weapon_list_genha_ja.md) (Japanese)

### Disclaimer

This mod is an unofficial fan-made work and is not affiliated with the original developer or any related company. BSX, BFE, and the original images, sound effects, voices and other assets included in this mod belong to their respective rights holders. Use this mod at your own risk. The author is not responsible for any damage caused by its use, including corrupted save data. If a rights holder objects, distribution will be stopped promptly.
