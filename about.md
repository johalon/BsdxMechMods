# MOD の紹介と移植内容 / About the mod

[README に戻る / Back to README](README.md)
**English follows the Japanese section.**

---

## 日本語

### 概要

BFE の機体「透」と「ゲンハ」、ジンキの「モリビト」を、BSX の自機として使えるようにする MOD です。

* 機体選択画面では、村正の次にモリビト、透、ゲンハの順で並んでいます。
* 透とゲンハの見た目、エフェクト、効果音、ボイスは BFE のものです。透、ゲンハは、原作の動きをできるだけ再現したうえで、BSX で遊びやすいように調整しています。
* モリビトは、[NeXAS_DX](https://github.com/Karaik/NeXAS_DX) の移植を収録しています。技の数値は [DX_MOD_PAC](https://github.com/Karaik/DX_MOD_PAC) の JINKI強化版.pac 相当です。
* 追加機体は新しい機体の枠を使うため、この MOD は `dinput8.dll` が無いと起動しません。

| 機体 | 移植した武装 |
|---|---|
| 透 | BFE の通常武装 63 種（Lv3 のみ）、フォースクラッシュ（FC）21 種、BFE のデータに残っていた未使用の隠し武装「マーカーミサイル」 |
| ゲンハ | BFE の技 24 種（通常 18 種、FC 6 種）。BFE では敵専用の機体です |
| モリビト | 通常 17 種、FC 4 種 |

### 既知の不具合

* 現在わかっている不具合はありません。

### 透、ゲンハの移植内容（共通）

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
* モリビト: [武装一覧](weapon_list_moribito_ja.md)（[CSV](weapon_list_moribito_ja.csv)）

武装一覧には、各武装の威力・補正・属性・技Lv・EX キャンセルのタイミングをまとめています。

---

## English

### Overview

This mod adds **Tooru** and **Genha** from BFE and **Moribito** from JINKI as playable mechs in BSX.

* On the mech select screen, Moribito, Tooru and Genha come right after Muramasa, in that order.
* Tooru's and Genha's visuals, effects, sound effects and voices come from BFE. Their BFE movement is reproduced as closely as possible, then tuned to play well in BSX.
* Moribito: This is the port from [NeXAS_DX](https://github.com/Karaik/NeXAS_DX). Move values are equivalent to JINKI強化版.pac (enhanced) in [DX_MOD_PAC](https://github.com/Karaik/DX_MOD_PAC).
* The added mechs use new mech slots, so the mod does not start without `dinput8.dll`.

| Mech | Ported weapons |
|---|---|
| Tooru | BFE's 63 normal weapons (Lv3 only), the 21 Force Crushes (FC), and "Marker Missile", an unused hidden weapon left in the BFE data |
| Genha | All 24 of Genha's moves in BFE (18 normal, 6 FC). Genha is an enemy-only mech in BFE |
| Moribito | 17 normal moves, 4 FC |

### Known issues

* There are no known issues at the moment.

### What was ported (Tooru and Genha)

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
* Moribito: [weapon list](weapon_list_moribito_ja.md) ([CSV](weapon_list_moribito_ja.csv), Japanese)

The weapon lists give power, scaling, element, move level and EX cancel timing for every weapon.
