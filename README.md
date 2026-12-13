# BSX MOD

BSX 向けの非公式 MOD です。
An unofficial mod for BSX. **English follows the Japanese section.**

---

## 日本語

### 概要

BFE の機体「透」と「ゲンハ」を、BSX の自機として使えるようにする MOD です。

* 機体選択画面の晴嵐の位置に透、アイランナーM の位置にゲンハを配置しています。
* 見た目、エフェクト、効果音、ボイスは BFE のものです。
* 原作の動きをできるだけ再現したうえで、BSX で遊びやすいように調整しています。

| 機体 | 移植した武装 |
|---|---|
| 透 | BFE の通常武装 63 種（Lv3 のみ）、フォースクラッシュ（FC）21 種、BFE のデータに残っていた未使用の隠し武装「マーカーミサイル」 |
| ゲンハ | BFE の技 24 種（通常 18 種、FC 6 種）。BFE では敵専用の機体です |

### 注意

> [!WARNING]
> * **導入前に、必ずセーブデータをバックアップしてください。**
> * 今後のアップデートで技を調整していくため、透、ゲンハを使ったリプレイは、アップデート後に正しく再生できなくなります。
> * `Update3.pac` を使う別の MOD とは同時に使えません。

### 導入方法

1. [Releases](../../releases) から最新の `Update3.pac` をダウンロードし、BSX のインストールフォルダ（`BaldrSky.exe` がある場所）に置きます。すでに `Update3.pac` があれば、フォルダの外へ退避してください。
2. アンインストールは、置いた `Update3.pac` を削除するだけです。ゲーム本体のファイルは書き換えません。

### 武装一覧

各武装の威力・補正・属性・技Lv・EX キャンセルのタイミングは、機体ごとの武装一覧にまとめています。

* 透: [武装一覧](weapon_list_ja.md)（[CSV](weapon_list_ja.csv)）
* ゲンハ: [武装一覧](weapon_list_genha_ja.md)（[CSV](weapon_list_genha_ja.csv)）

### 既知の不具合

* 現在わかっている不具合はありません。

### 移植内容（共通）

ほとんどの要素は原作をそのまま移植し、一部にだけ原作と異なる調整を入れています。

#### そのまま移植したもの

* **動きと計算式**: BFE と BSX は、物理もダメージ・補正の計算式もまったく違います。値を目合わせで決めず、両作の計算式を調べたうえで、BFE での動き・ダメージを BSX の式に写しています。
* **威力**: BSX の甲と同じ尺度に換算しています（例: 原作のアームジャブ ≒ 甲のジャブ）。BSX の「甲以外の自機は威力 ×1.5」の仕様も考慮済みです。
* **属性**: 原作の炎・雷の武装は、BSX の燃焼・感電になります。

#### 原作と異なる調整

* **EX キャンセル**: 多くの技に、EX キャンセルできるタイミングを設定しています。
* **早期廃熱**: 設置技など一部の武装は、当てた相手がのけぞり・ダウン中でも自機の廃熱が始まります。

### 機体ごとの調整

* 透: [透の調整](tuning_tooru.md)（ダッシュ、ダメージ、装甲、動き・見た目を変えた主な武装）
* ゲンハ: [ゲンハの調整](tuning_genha.md)（ダッシュ、動きを変えた主な技）

---

## English

### Overview

This mod adds **Tooru** and **Genha**, two mechs from BFE, as playable mechs in BSX.

* On the mech select screen, Tooru is placed in Seiran's position and Genha in the Iron Runner M's position.
* Visuals, effects, sound effects and voices come from BFE.
* BFE's movement is reproduced as closely as possible, then tuned to play well in BSX.

| Mech | Ported weapons |
|---|---|
| Tooru | BFE's 63 normal weapons (Lv3 only), the 21 Force Crushes (FC), and "Marker Missile", an unused hidden weapon left in the BFE data |
| Genha | All 24 of Genha's moves in BFE (18 normal, 6 FC). Genha is an enemy-only mech in BFE |

### Warnings

> [!WARNING]
> * **Back up your save data before installing.**
> * Moves will keep being tuned in future updates, so replays that use Tooru or Genha will not play back correctly after an update.
> * It cannot be used together with another mod that also uses `Update3.pac`.

### Installation

1. Download the latest `Update3.pac` from [Releases](../../releases) and put it in your BSX install folder (where `BaldrSky.exe` is). If an `Update3.pac` is already there, move it out of the folder.
2. To uninstall, just delete the `Update3.pac` you added. No game files are modified.

### Weapon lists

Power, scaling, element, move level and EX cancel timing for every weapon are in each mech's weapon list (Japanese).

* Tooru: [weapon list](weapon_list_ja.md) ([CSV](weapon_list_ja.csv))
* Genha: [weapon list](weapon_list_genha_ja.md) ([CSV](weapon_list_genha_ja.csv))

### Known issues

* There are no known issues at the moment.

### What was ported (both mechs)

Almost everything is ported as it is in BFE; only some parts are deliberately tuned differently.

#### Ported as in BFE

* **Movement and formulas**: BFE and BSX differ completely in physics and in their damage and scaling formulas. Instead of eyeballing values, we studied both games' formulas and mapped the BFE movement and damage onto BSX's.
* **Power**: converted to the same scale as BSX's Kou (e.g. BFE's Arm Jab ≈ Kou's Jab), taking into account BSX's 1.5x power for player mechs other than Kou.
* **Elements**: BFE's fire and lightning weapons burn and shock in BSX.

#### Tuned differently from BFE

* **EX cancel**: many moves have EX cancel windows.
* **Early heat release**: some weapons, such as traps, start your heat release even if the target is already staggered or down.

### Tuning for each mech

* Tooru: [Tooru tuning](tuning_tooru.md) (dashes, damage, armor, main movement and visual changes)
* Genha: [Genha tuning](tuning_genha.md) (dashes, main movement changes)

---

## 免責事項 / Disclaimer

本 MOD は非公式のファンメイド作品であり、原作の開発元および関係各社とは一切関係ありません。BSX・BFE および本 MOD に含まれる原作の画像・効果音・音声などの著作権は、各権利者に帰属します。本 MOD の使用は自己責任でお願いします。使用によって生じたいかなる損害（セーブデータの破損を含む）についても、作者は責任を負いません。権利者からの申し立てがあった場合は、速やかに公開を停止します。

This mod is an unofficial fan-made work and is not affiliated with the original developer or any related company. BSX, BFE, and the original images, sound effects, voices and other assets included in this mod belong to their respective rights holders. Use this mod at your own risk. The author is not responsible for any damage caused by its use, including corrupted save data. If a rights holder objects, distribution will be stopped promptly.
