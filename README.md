# BSX MOD

BSX 向けの非公式 MOD です。
An unofficial mod for BSX. **English follows the Japanese section.**

---

## 日本語

### 概要

BFE の機体「透」と「ゲンハ」を、BSX の自機として使えるようにする MOD です。

* 機体選択画面の晴嵐の位置に透、アイランナーM の位置にゲンハを配置しています。
* 見た目・エフェクト・効果音・ボイスは BFE のものです。
* 原作の動きをできるだけ再現したうえで、BSX で遊びやすいように調整しています。

| 機体 | 移植した武装 |
|---|---|
| 透 | BFE の通常武装 63 種（Lv3 のみ）、フォースクラッシュ（FC）21 種、BFE のデータに残っていた未使用の隠し武装「マーカーミサイル」 |
| ゲンハ | BFE の技 24 種（通常 18 種、FC 6 種）。BFE では敵専用の機体です |

### 注意

> [!WARNING]
> * **導入前に、必ずセーブデータをバックアップしてください。**
> * 今後のアップデートで技を調整していくため、透・ゲンハを使ったリプレイは、アップデート後に正しく再生できなくなります。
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

### 透

#### 調整

**ダッシュ**

* ブーストダッシュ: BFE には無いため、回避（ドッジ）用のアクションとして新しく追加しました。
* ノーマルダッシュ: BFE のダッシュは速いため、BSX の通常移動として扱える速さにしています。
* サーチダッシュ: 溜めなしですぐ最高速になり、とても速くしています。原作の上位プレイヤーが使っていた高速ダッシュ（バグ技）を再現するためです。

**ダメージ**

* コンボ補正: 各武装が原作に近い役割（コンボの序盤向き・後半向きなど）になるように、甲の数値を割り当てています。
* 通常武装: 最低値（コンボ後半の下限）を、技ごとの役割を原作から保ったまま計算し直しています。目安は、イニシャライザ前は原作よりわずかに弱く、イニシャライザを挟んだコンボ全体では原作の約 2 倍です。
* FC: イニシャライザを使ったコンボを控えめにする代わりに、FC が強い機体にしています。
* 連射系（火炎放射器・ガトリング砲など）: 全弾当てたときの強さは保ち、補正がかかりきったコンボ後半でだけ弱くなるようにしています。

**装甲**

* 地上で出した近接技の多くと一部の射撃に、最後の攻撃判定までの装甲を付けています。甲より武装が少ないぶん、コンボの選択肢を増やすためです。

**動き・見た目を変えた主な武装**

| 武装 | 調整 |
|---|---|
| ブーストアッパー・ジャンピングニー | 技の後、着地まで落下して終わる |
| サイドステップキック | 敵が自分と同じ高さまで跳ね上がる。ヒット後はサーチダッシュでキャンセルできる |
| エア・タックル | 突進の後、一瞬宙に残ってから落ちる |
| ギャラクティックストライク | 空中でも飛び上がる。ジャンプの頂点か、攻撃ボタンを離すと突進する。飛び上がりの前進と降下が速い |
| マインナックル | 空中の突進中は敵の高さへ緩やかに寄る。爆風で空中の敵が浮く |
| クラッシュハンマー | 高いところから出しても、着地してから攻撃する。落下が長いほど威力が上がる（甲と同じ） |
| 青龍刀 | 上昇・下降・サーチダッシュの勢いを残して振れ、当てた敵も一緒に運ぶ |
| スライディングキック | 空中で出すと、甲と同じ角度で斜め下へ落ちながら蹴る |
| スウィングワイヤー | 慣性が残る。空中で出すと上昇する |
| スプレッドパンチ | 跳ね返った後、機体 1 つぶん落ちるまで技が続き、その間 EX キャンセルできる |
| シールド | ダッシュ中に出すと甲のように滑る |
| ホーミングミサイル | 甲くらい敵の高さを追う。空中の敵は当たったその場でふわっと漂う |
| DDミサイル・グラルパトン（FC） | 時間で爆発せず、着地か敵に当たるまで落ちる。落下中の直撃が強い |
| 火炎放射器 | 当たり判定の上下の幅を、見た目に合わせて約半分に |
| ラインレーザー | 照射中も敵のほうへ向く |
| サテライトレーザー | 1 本目を敵の真上に落とし、ビームが甲と同じく敵に乗る |
| リバースフィールド | 場が出ている間ずっと当たる |
| ガトリングビット・レーザービット | 敵の近くを回り、敵の高さに合わせて動く |
| 対空バルカンビット | ビット本体が地面を走り、敵をすり抜けて真下から撃つ |
| スタンロッド | 感電中に少しずつダメージが入り、火花が出る |
| フォトンブラスター | 小さい段階の弾が壁で爆発せず、時間で次の段階へ進む。エリアの外へ出ない |
| マインスイーパ | 撃ち終わりの硬直も武装でキャンセルできる |
| 月華衝・T・K・O・インペリアルファイナル・キャノンブレイカー | 演出（カメラ・暗転・スロー・拘束）を見やすく |
| ギガンテックフィールド | 場を大きくし、敵を押し出しにくく |
| グラビティフィールド | ボタンを押す長さで吹き飛ばしのタイミングを調整できる。吹き飛ばしの瞬間に短い無敵があり、敵の弾をはじき飛ばす |
| 対空スプレッドボム | 横は前の勢いを残したまま、技の間は高さを保つ |
| EPX手榴弾（FC） | 投げた瞬間に FC ゲージが 0.5 本たまる。最後までレバーで動ける |
| 透の弾全般 | 敵の弾に対する強さを、甲の同じ種類の弾に合わせた（下げたものはなし） |

### ゲンハ

BFE ではプレイヤーが使えない機体のため、守るべき原作のコンボはありません。原作の技の形を残しつつ、BSX の自機として遊べるように、透より大きく手を入れています。

#### 調整

* **ダッシュ**: ノーマルダッシュ・ブーストダッシュ・サーチダッシュは、ジルベルトを元にした性能です。効果音は BFE のものです。
* **打撃技**: 前の技の勢いを強く受け、敵の吹き飛びにゲンハの上下の動きが乗ります（ジルベルトのブレード技くらい）。
* **射撃・設置技の移動**: 撃っている間の慣性やレバーでの移動を、ジルベルトの近い武装に合わせています。

**動きを変えた主な技**

| 技 | 調整 |
|---|---|
| 突き・地獄突き・昇天撃・禍刃・凶刃 | 出しながら踏み込む |
| 昇天撃 | 1 ヒット目から敵を跳ね上げる |
| 斬手 | ボタンを押す長さで飛距離を調整できる。押している間は山なりに動き、EX キャンセルできる。離すと急降下して敵を叩きつけ、バウンドさせる。空中でも同じように飛び上がる |
| 地走り | 空中で出すと、斜め下へゆるやかに滑りながら蹴る。地上の敵も浮く |
| 月輪斬・快 | 空中で出すと、前進せずにその場で速く回る。最後に当たれば敵を跳ね上げる |
| 棘・神・棘（FC） | 空中で出すと、敵を叩き落としながら一緒に落ち、着地でもう一度攻撃（落下が長いほど強い）してから棘が出る。棘は敵のまわりに生える |
| 風車刀・裏・風車刀・烈風陣 | 刃が壁を抜けず、フィールドの外へ出ない。刃が大きいときは敵を中心へ引き寄せる。どの当たりでも敵がのけぞる |
| 裏・風車刀 | ボタンを押し続けると、ヒートゲージを使って刃を投げ続ける |
| 烈風陣 | 最後の刃を出すまで装甲が付く。刃が長く残る |
| ゴキブリ弾・ゴキブリ大量繁殖弾（FC） | ゴキブリがランダムに這いながら、敵をなんとなく追う。通常技は 4 回に分けて撃つ |
| ワイヤーマイン・死神の手（FC） | ワイヤーマインは一度に 3 個撒く。死神の手は撒く間隔が短い。どちらも近くに散らばる |
| 神・昇天跳撃（FC） | 打ち上げた敵の高さへ追いかけ、落下が長いほど最後の一撃が強い |
| 神・風車刀（FC） | 最後の爆発を大きく（威力 250・燃焼）し、カメラ揺れなどの演出を追加 |
| 神・月輪斬（FC） | 攻撃中に前進し、最後の一撃まで当たりやすく |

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

### Tooru

#### Tuning

**Dashes**

* Boost dash: BFE has none, so it was added as a new dodge action.
* Normal dash: BFE's dash is fast, so it was set to a speed that works as BSX's regular movement.
* Search dash: reaches full speed immediately and is very fast, to reproduce the high-speed dash (a bug technique used by top BFE players).

**Damage**

* Combo scaling: each weapon is given Kou's values so that it keeps a role close to the one it had in BFE (combo starter, late-combo move, and so on).
* Normal weapons: the minimum damage (the floor late in a combo) is recalculated while keeping each move's role from BFE. As a guide, damage before the Initializer is slightly below BFE, and a full combo with the Initializer does about 2x BFE.
* FCs: combos with the Initializer are kept modest, and in exchange Tooru's FCs are strong.
* Rapid-fire weapons (Flamethrower, Gatling Gun, etc.): full damage when every shot lands is kept; they only get weaker late in a combo when scaling is maxed out.

**Armor**

* Most melee moves and a few shots used on the ground have armor until their last attack. Tooru has fewer weapons than Kou, so this gives more options for building combos.

**Main movement and visual changes**

| Weapon | Change |
|---|---|
| Boost Upper, Jumping Knee | After the move, Tooru falls until landing |
| Side Step Kick | Launches the enemy up to your own height. After a hit you can cancel with a search dash |
| Air Tackle | Hangs in the air for a moment after the dash |
| Galactic Strike | Also rises when used in the air. Dives at the top of the jump or when you release the attack button. Faster forward rise and dive |
| Mine Knuckle | Drifts toward the enemy's height during the aerial dash. The blast floats airborne enemies |
| Crash Hammer | Even from high up, attacks only after landing. The longer the fall, the stronger the slam (same as Kou) |
| Seiryu Blade | Keeps your rising, falling or search-dash momentum and carries the enemy along |
| Sliding Kick | In the air, kicks while falling diagonally at the same angle as Kou's |
| Swing Wire | Keeps momentum. Rises when used in the air |
| Spread Punch | After the bounce, the move lasts until you fall one body height, and you can EX cancel during it |
| Shield | Slides like Kou's when used during a dash |
| Homing Missile | Follows the enemy's height like Kou's. Airborne enemies drift in place when hit |
| DD Missile, Gralpaton (FC) | No timer; falls until it hits the ground or an enemy. The falling direct hit is strong |
| Flamethrower | The hitbox is about half as tall, to match the flames |
| Line Laser | Keeps turning toward the enemy while firing |
| Satellite Laser | The first beam drops right above the enemy, and beams ride on the enemy like Kou's |
| Reverse Field | Hits for as long as the field is out |
| Gatling Bit, Laser Bit | Circle close to the enemy and follow its height |
| Anti-Air Vulcan Bit | The bit runs along the ground, passes through the enemy and fires from below |
| Stun Rod | Deals small damage with sparks while the enemy is shocked |
| Photon Blaster | The small stage no longer explodes on walls; it moves to the next stage over time. Never leaves the area |
| Mine Sweeper | The recovery after firing can be canceled with a weapon |
| Gekka-sho, T.K.O., Imperial Final, Cannon Breaker | Clearer presentation (camera, darkening, slow motion, hold) |
| Gigantic Field | Bigger field that pushes enemies out less |
| Gravity Field | How long you hold the button sets when the blast goes off. Brief invincibility at the blast, which also knocks enemy shots away |
| Anti-Air Spread Bomb | Keeps your horizontal momentum while holding your height during the move |
| EPX Grenade (FC) | Adds half an FC gauge bar when thrown. You can move with the stick the whole time |
| Tooru's shots in general | Strength against enemy shots matches Kou's shots of the same kind (none lowered) |

### Genha

Genha cannot be played in BFE, so there are no original combos to preserve. The shape of each BFE move is kept, but Genha is reworked more heavily than Tooru to play well as a BSX mech.

#### Tuning

* **Dashes**: the normal, boost and search dashes are based on Gilberto's. The sound effects are from BFE.
* **Strikes**: carry strong momentum from the previous move, and Genha's vertical movement carries into the enemy's knockback (about as much as Gilberto's blade moves).
* **Movement while shooting**: momentum and stick movement during shots and traps match Gilberto's closest weapons.

**Main movement changes**

| Move | Change |
|---|---|
| Thrust, Hell Thrust, Ascension Strike, Calamity Blade, Fell Blade | Step forward as they come out |
| Ascension Strike | Launches the enemy from the first hit |
| Zanshu | How long you hold the button sets the distance. While held, Genha arcs through the air and can EX cancel; on release, Genha dives, slams the enemy down and bounces it. Jumps the same way in the air |
| Ground Run | In the air, kicks while sliding gently downward. Also lifts grounded enemies |
| Moon Ring Slash: Swift | In the air, spins fast in place without moving forward. Launches the enemy if the last hits land |
| Thorn, God Thorn (FC) | In the air, Genha falls with the enemy while knocking it down, attacks again on landing (stronger after a longer fall), then the thorns come out. Thorns grow around the enemy |
| Windmill Blade, Reverse Windmill Blade, Gale Formation | Blades stop at walls and never leave the field. Large blades pull the enemy to the center. Every hit makes the enemy flinch |
| Reverse Windmill Blade | Hold the button to keep throwing blades, using the heat gauge |
| Gale Formation | Armor until the last blade comes out. Blades last longer |
| Roach Shot, Roach Mass Breeding Shot (FC) | Roaches crawl around randomly while loosely chasing the enemy. The normal version fires in 4 bursts |
| Wire Mine, Hand of Death (FC) | Wire Mine lays 3 mines at once; Hand of Death lays them at shorter intervals. Both scatter close by |
| God Ascension Leap (FC) | Chases the launched enemy's height; the longer the fall, the stronger the last hit |
| God Windmill Blade (FC) | Bigger final explosion (250 damage, burn) with camera shake and other effects |
| God Moon Ring Slash (FC) | Moves forward while attacking, so the last hit connects more reliably |

---

## 免責事項 / Disclaimer

本 MOD は非公式のファンメイド作品であり、原作の開発元および関係各社とは一切関係ありません。BSX・BFE および本 MOD に含まれる原作の画像・効果音・音声などの著作権は、各権利者に帰属します。本 MOD の使用は自己責任でお願いします。使用によって生じたいかなる損害（セーブデータの破損を含む）についても、作者は責任を負いません。権利者からの申し立てがあった場合は、速やかに公開を停止します。

This mod is an unofficial fan-made work and is not affiliated with the original developer or any related company. BSX, BFE, and the original images, sound effects, voices and other assets included in this mod belong to their respective rights holders. Use this mod at your own risk. The author is not responsible for any damage caused by its use, including corrupted save data. If a rights holder objects, distribution will be stopped promptly.
