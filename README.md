# BSX MOD

BFE の機体「透」「ゲンハ」「リヴァイアサン」「YUKI」とジンキの「モリビト」を BSX の自機として使えるようにし、この 5 機が敵として出る地獄ステージを追加する非公式 MOD です。
An unofficial mod for BSX that adds Tooru, Genha, Leviathan and YUKI from BFE and Moribito from JINKI as playable mechs, plus Hell mode stages where you fight them. **English follows the Japanese section.**

---

## 日本語

### 注意

> [!WARNING]
> **セーブのバックアップ**
>
> MOD 適用後、セーブデータが壊れることがあります。必ずバックアップしてください。
>
> **dinput8.dll について**
>
> この MOD には、`dinput8.dll` が入っています。一般的に、dll は exe と同じようにマルウェア等のリスクがあるので、出どころのわかるものだけ導入してください。
>
> この MOD では、ソースコードを [BsdxModKit](https://github.com/johalon/BsdxModKit) で公開しています。

### 導入方法

1. [Releases](../../releases/latest) から最新の zip（`BsdxMechMods_v….zip`）をダウンロードします。
2. zip の中の 3 つのファイル（`Update3.pac`、`dinput8.dll`、`BsdxPatch.ini`）を、ゲームのフォルダ（`BaldrSky.exe` があるフォルダ）にコピーします。「置き換えますか」と聞かれたら、置き換えます。
3. ゲームを起動し、機体選択画面で追加機体を確認します。追加ステージは、地獄の 101〜111 です。

パッケージ版・マスターピース版の人、うまく動かない人は [導入ガイド](install.md) を見てください。

### やめるとき

ゲームのフォルダから、上の 3 つのファイルと `BsdxPatch.log`・`BsdxPatch.prev.log` を消すだけです。ゲーム本体のファイルは書き換えません。

### くわしい説明

* [MOD の紹介と移植内容](about.md)
* 透: [調整の内容](tuning_tooru.md)、[武装一覧](weapon_list_ja.md)
* ゲンハ: [調整の内容](tuning_genha.md)、[武装一覧](weapon_list_genha_ja.md)
* リヴァイアサン: [調整の内容](tuning_leviathan.md)、[武装一覧](weapon_list_leviathan_ja.md)
* YUKI: [調整の内容](tuning_yuki.md)、[武装一覧](weapon_list_yuki_ja.md)
* モリビト: [武装一覧](weapon_list_moribito_ja.md)

### 免責事項

本 MOD は非公式のファンメイド作品であり、原作の開発元および関係各社とは一切関係ありません。BSX・BFE および本 MOD に含まれる原作の画像・効果音・音声などの著作権は、各権利者に帰属します。本 MOD の使用は自己責任でお願いします。使用によって生じたいかなる損害（セーブデータの破損を含む）についても、作者は責任を負いません。権利者からの申し立てがあった場合は、速やかに公開を停止します。

---

## English

### Warnings

> [!WARNING]
> **Back up your saves**
>
> Save data may get corrupted after you apply the mod. Always back it up.
>
> **About dinput8.dll**
>
> This mod includes `dinput8.dll`. Like an exe, a dll can in general carry malware or similar risks, so only install ones whose source you know.
>
> The source code for this mod's dll is public in [BsdxModKit](https://github.com/johalon/BsdxModKit).

### Installation

1. Download the latest zip (`BsdxMechMods_v….zip`) from [Releases](../../releases/latest).
2. Copy the 3 files in the zip (`Update3.pac`, `dinput8.dll`, `BsdxPatch.ini`) into your game folder (where `BaldrSky.exe` is). If asked, replace the existing files.
3. Start the game and check the added mechs on the mech select screen. The added stages are Hell 101 to 111.

If you have the package or Masterpiece edition, or something does not work, see the [install guide](install.md).

### Uninstall

Delete the 3 files above, `BsdxPatch.log` and `BsdxPatch.prev.log` from the game folder. No game files are modified.

### More details

* [About the mod and what was ported](about.md)
* Tooru: [tuning](tuning_tooru.md), [weapon list](weapon_list_ja.md) (Japanese)
* Genha: [tuning](tuning_genha.md), [weapon list](weapon_list_genha_ja.md) (Japanese)
* Leviathan: [tuning](tuning_leviathan.md), [weapon list](weapon_list_leviathan_ja.md) (Japanese)
* YUKI: [tuning](tuning_yuki.md), [weapon list](weapon_list_yuki_ja.md) (Japanese)
* Moribito: [weapon list](weapon_list_moribito_ja.md) (Japanese)

### Disclaimer

This mod is an unofficial fan-made work and is not affiliated with the original developer or any related company. BSX, BFE, and the original images, sound effects, voices and other assets included in this mod belong to their respective rights holders. Use this mod at your own risk. The author is not responsible for any damage caused by its use, including corrupted save data. If a rights holder objects, distribution will be stopped promptly.
