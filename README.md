# BSX MOD

BFE の機体「透」と「ゲンハ」を、BSX の自機として使えるようにする非公式 MOD です。
An unofficial mod that makes Tooru and Genha from BFE playable in BSX. **English follows the Japanese section.**

---

## 日本語

### 注意

> [!WARNING]
> * **入れる前に、セーブデータをフォルダごとバックアップしてください**（下の「導入方法」の 1）。
> * MOD を更新すると、透、ゲンハを使ったリプレイは正しく再生できなくなります。
> * `Update3.pac` や `dinput8.dll` を使うほかの MOD とは、いっしょに使えません。
> * ウイルス対策ソフトが `dinput8.dll` を止めることがあります。中身は [BsdxModKit](https://github.com/johalon/BsdxModKit) で公開しています。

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
> * **Back up your whole save folder before installing** (step 1 below).
> * After you update the mod, replays that use Tooru or Genha will not play back correctly.
> * It cannot be used together with another mod that also uses `Update3.pac` or `dinput8.dll`.
> * Some antivirus software may block `dinput8.dll`. Its source code is public in [BsdxModKit](https://github.com/johalon/BsdxModKit).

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
