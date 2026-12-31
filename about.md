# MOD の紹介と移植内容 / About the mod

[README に戻る / Back to README](README.md)
**English follows the Japanese section.**

---

## 日本語

### 概要

BFE の機体「透」「ゲンハ」「リヴァイアサン」「YUKI」とジンキの「モリビト」を BSX の自機として使えるようにし、この 5 機が敵として出る地獄ステージを追加する MOD です。

* 機体選択画面では、村正の次に、モリビト、透、ゲンハ、リヴァイアサン、YUKI の順で並んでいます。
* モリビト以外の 4 機の見た目、エフェクト、効果音、ボイスは BFE のものです。原作の動きをできるだけ再現したうえで、BSX で遊びやすいように調整しています。
* モリビトは、[NeXAS_DX](https://github.com/Karaik/NeXAS_DX) の移植を収録しています。技の数値は [DX_MOD_PAC](https://github.com/Karaik/DX_MOD_PAC) の JINKI強化版.pac 相当です。
* 追加機体は新しい機体の枠を使うため、`dinput8.dll` が無いと、選んだときにゲームが閉じます。

| 機体 | 移植した武装 |
|---|---|
| 透 | BFE の通常武装 63 種（Lv3 のみ）、フォースクラッシュ（FC）21 種、BFE のデータに残っていた未使用の隠し武装「マーカーミサイル」 |
| ゲンハ | BFE の技 24 種（通常 18 種、FC 6 種）。BFE では敵専用の機体です |
| リヴァイアサン | BFE の技 18 種（通常 15 種、FC 3 種）。BFE では敵専用の機体です |
| YUKI | BFE の片瀬雪希の技 21 種（通常 19 種、FC 2 種）。BFE では敵専用の機体です |
| モリビト | 通常 17 種、FC 4 種 |

### 追加ステージ（地獄 101〜111）

地獄の一覧の最後に、最初から選べる状態で並びます。BFE の BGM 6 曲とマップ 4 つも移植しています。

| 地獄 | ステージ | ランク | 敵 | BFE の曲・マップ |
|---|---|---|---|---|
| 101 | ゼロツー・発進準備完了 | C | モリビト | - |
| 102 | 電子の世界へようこそ | B | 透 | 電子の世界へようこそ、フォース・軍施設広場 |
| 103 | 黒い狂刃・ゲンハ | C | ゲンハ | 運命の皮肉、フォース・森の草地 |
| 104 | ボンバー☆雪希ちゃん | C | YUKI | マシン・パントマイム |
| 105 | リヴァイアサン覚醒 | A | リヴァイアサン | リヴァイアサン、フォース・終着点 |
| 106 | 青のカモフラージュ部隊 | S | 永二、透、レイン、モリビト | ブレイン・ショック |
| 107 | 妹・はーれむっ♪ | ∞ | 真、しずか、YUKI、リヴァイアサン | - |
| 108 | ゲンハ・大好き！ | S | ゲンハ（6 機） | トランス・バイヴレーション |
| 109 | ギガンティックバトル！ | A | トランキライザー、リヴァイアサン、ノインツェーンほか（自機も敵も巨大化） | - |
| 110 | サイバースペース終焉の危機 | SSS | リヴァイアサン、トランキライザー、ノインツェーン | - |
| 111 | 電子の世界で悪夢をみた | ∞ | リヴァイアサン、透、YUKI | 運命の皮肉、フォース・アリーナ |

* 111 は、BFE の地獄モードの最後のステージを再現したものです。
* 透、ゲンハ、リヴァイアサン、YUKI の敵としての動きは、BFE の AI を移植し、BSX に合わせて調整しています。
* 追加したマップは、練習モードのマップ変更には出ません。
* 5 機は、サバイバルとアリーナにも敵として出ます。バルドＥＳの 41 層から先にも、ランダムで現れます。

### 既知の不具合

* 現在わかっている不具合はありません。

### 透、ゲンハ、リヴァイアサン、YUKI の移植内容（共通）

ほとんどの要素は原作をそのまま移植し、一部にだけ原作と異なる調整を入れています。

#### そのまま移植したもの

* **動きと計算式**: BFE と BSX は、物理もダメージ・補正の計算式もまったく違います。値を目合わせで決めず、両作の計算式を調べたうえで、BFE での動き・ダメージを BSX の式に写しています。
* **威力**: BSX の甲と同じ尺度に換算しています（例: 原作のアームジャブ ≒ 甲のジャブ）。BSX の「甲以外の自機は威力 ×1.5」の仕様も考慮済みです。
* **属性**: 原作の炎・雷の武装は、BSX の燃焼・感電になります。

#### 原作と異なる調整

* **EX キャンセル**: 多くの技に、EX キャンセルできるタイミングを設定しています。
* **早期廃熱**: 設置技など一部の武装は、当てた相手がのけぞり・ダウン中でも自機の廃熱が始まります。

### 機体ごとの調整と数値

* 透: [透の調整](tuning_tooru.md)（ダッシュ、ダメージ、装甲、動き・見た目を変えた主な武装）、[武装一覧](weapon_list_ja.md)（[CSV](weapon_list_ja.csv)）
* ゲンハ: [ゲンハの調整](tuning_genha.md)（ダッシュ、動きを変えた主な技）、[武装一覧](weapon_list_genha_ja.md)（[CSV](weapon_list_genha_ja.csv)）
* リヴァイアサン: [リヴァイアサンの調整](tuning_leviathan.md)（移動、ダメージ、動きを変えた主な技）、[武装一覧](weapon_list_leviathan_ja.md)（[CSV](weapon_list_leviathan_ja.csv)）
* YUKI: [YUKI の調整](tuning_yuki.md)（ダッシュ、ダメージ、動きを変えた主な技）、[武装一覧](weapon_list_yuki_ja.md)（[CSV](weapon_list_yuki_ja.csv)）
* モリビト: [武装一覧](weapon_list_moribito_ja.md)（[CSV](weapon_list_moribito_ja.csv)）

武装一覧には、各武装の威力・補正・属性・技Lv・装甲・EX キャンセルのタイミングをまとめています。

---

## English

### Overview

This mod adds **Tooru**, **Genha**, **Leviathan** and **YUKI** from BFE and **Moribito** from JINKI as playable mechs in BSX, plus Hell mode stages where these 5 mechs appear as enemies.

* On the mech select screen, the added mechs come right after Muramasa, in this order: Moribito, Tooru, Genha, Leviathan, YUKI.
* Except for Moribito, the mechs' visuals, effects, sound effects and voices come from BFE. Their BFE movement is reproduced as closely as possible, then tuned to play well in BSX.
* Moribito: This is the port from [NeXAS_DX](https://github.com/Karaik/NeXAS_DX). Move values are equivalent to JINKI強化版.pac (enhanced) in [DX_MOD_PAC](https://github.com/Karaik/DX_MOD_PAC).
* The added mechs use new mech slots, so without `dinput8.dll` the game closes when you pick one.

| Mech | Ported weapons |
|---|---|
| Tooru | BFE's 63 normal weapons (Lv3 only), the 21 Force Crushes (FC), and "Marker Missile", an unused hidden weapon left in the BFE data |
| Genha | All 24 of Genha's moves in BFE (18 normal, 6 FC). Genha is an enemy-only mech in BFE |
| Leviathan | All 18 of its moves in BFE (15 normal, 3 FC). Enemy-only in BFE |
| YUKI | All 21 of Yuki Katase's moves in BFE (19 normal, 2 FC). Enemy-only in BFE |
| Moribito | 17 normal moves, 4 FC |

### Added stages (Hell 101 to 111)

They are at the end of the Hell mode list and can be selected from the start. 6 BGM tracks and 4 maps from BFE are ported as well. Stage names below are the author's translations; the game shows them in Japanese.

| Hell | Stage | Rank | Enemies | Music and map from BFE |
|---|---|---|---|---|
| 101 | Zero-Two, Ready for Launch | C | Moribito | - |
| 102 | Welcome to the Electronic World | B | Tooru | music and map |
| 103 | The Black Mad Blade, Genha | C | Genha | music and map |
| 104 | Bomber Yuki-chan | C | YUKI | music |
| 105 | Leviathan Awakens | A | Leviathan | music and map |
| 106 | The Blue Camouflage Squad | S | Eiji, Tooru, Rain, Moribito | music |
| 107 | Little Sister Harem | ∞ | Makoto, Shizuka, YUKI, Leviathan | - |
| 108 | We Love Genha! | S | Genha (6 in total) | music |
| 109 | Gigantic Battle! | A | Tranquilizer, Leviathan, Neunzehn and more (you and the enemies are giant) | - |
| 110 | Cyberspace on the Brink | SSS | Leviathan, Tranquilizer, Neunzehn | - |
| 111 | A Nightmare in the Electronic World | ∞ | Leviathan, Tooru, YUKI | music and map |

* 111 recreates the last stage of BFE's Hell mode.
* The 5 mechs also appear as enemies in Survival and Arena, and at random in Baldr ES from floor 41.
* As enemies, Tooru, Genha, Leviathan and YUKI use their BFE AI, ported and tuned for BSX.
* The added maps do not appear in the map list of the practice mode.

### Known issues

* There are no known issues at the moment.

### What was ported (Tooru, Genha, Leviathan and YUKI)

Almost everything is ported as it is in BFE; only some parts are deliberately tuned differently.

#### Ported as in BFE

* **Movement and formulas**: BFE and BSX differ completely in physics and in their damage and scaling formulas. Instead of eyeballing values, we studied both games' formulas and mapped the BFE movement and damage onto BSX's.
* **Power**: converted to the same scale as BSX's Kou (e.g. BFE's Arm Jab ≈ Kou's Jab), taking into account BSX's 1.5x power for player mechs other than Kou.
* **Elements**: BFE's fire and lightning weapons burn and shock in BSX.

#### Tuned differently from BFE

* **EX cancel**: many moves have EX cancel windows.
* **Early heat release**: some weapons, such as traps, start your heat release even if the target is already staggered or down.

### Tuning and numbers for each mech

* Tooru: [Tooru tuning](tuning_tooru.md) (dashes, damage, armor, main movement and visual changes), [weapon list](weapon_list_ja.md) ([CSV](weapon_list_ja.csv), Japanese)
* Genha: [Genha tuning](tuning_genha.md) (dashes, main movement changes), [weapon list](weapon_list_genha_ja.md) ([CSV](weapon_list_genha_ja.csv), Japanese)
* Leviathan: [Leviathan tuning](tuning_leviathan.md) (movement, damage, main movement changes), [weapon list](weapon_list_leviathan_ja.md) ([CSV](weapon_list_leviathan_ja.csv), Japanese)
* YUKI: [YUKI tuning](tuning_yuki.md) (dashes, damage, main movement changes), [weapon list](weapon_list_yuki_ja.md) ([CSV](weapon_list_yuki_ja.csv), Japanese)
* Moribito: [weapon list](weapon_list_moribito_ja.md) ([CSV](weapon_list_moribito_ja.csv), Japanese)

The weapon lists give power, scaling, element, move level, armor and EX cancel timing for every weapon.
