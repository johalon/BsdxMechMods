# 透の調整 / Tooru tuning

BSX MOD の透について、原作から変えた点です。[README](README.md) に戻る。

**English follows the Japanese section.**

---

## 日本語

**ダッシュ**

* ブーストダッシュ: BFE には無いため、回避（ドッジ）用のアクションとして新しく追加しました。
* ノーマルダッシュ: BFE のダッシュは速いため、BSX の通常移動として扱える速さにしています。
* サーチダッシュ: 溜めがごく短く（5F）、とても速くしています。原作の上位プレイヤーが使っていた高速ダッシュ（バグ技）を再現するためです。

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
| ブーストアッパー、ジャンピングニー | 技の後、着地まで落下して終わる |
| サイドステップキック | 敵が自分と同じ高さまで跳ね上がる。ヒット後はサーチダッシュでキャンセルできる |
| エア・タックル | 突進の後、一瞬宙に残ってから落ち、着地の動作で終わる。着地するまでの間も EX キャンセルできる |
| ギャラクティックストライク | 空中でも飛び上がる。ジャンプの頂点か、攻撃ボタンを離すと突進する。飛び上がりの前進と降下が速い |
| マインナックル | 空中の突進中は敵の高さへ緩やかに寄る。爆風で空中の敵が浮く |
| クラッシュハンマー | 高いところから出しても、着地してから攻撃する。落下が長いほど威力が上がる（甲と同じ） |
| 青龍刀 | 上昇、下降、サーチダッシュの勢いを残して振れ、当てた敵も一緒に運ぶ |
| スライディングキック | 空中で出すと、甲と同じ角度で斜め下へ落ちながら蹴る |
| スウィングワイヤー | 慣性が残る。空中で出すと上昇する |
| スプレッドパンチ | 跳ね返った後、機体 1 つぶん落ちるまで技が続き、その間 EX キャンセルできる。広がるエネルギーに当たった空中の敵は少し上がる |
| シールド | ダッシュ中に出すと甲のように滑る |
| ホーミングミサイル | 甲くらい敵の高さを追う。空中の敵は当たったその場でふわっと漂う。ダウン中の敵には当たらない。威力と最低値は控えめ |
| DDミサイル、グラルパトン（FC） | 時間で爆発せず、着地か敵に当たるまで落ちる。落下中の直撃が強い。DDミサイルは高く上がる |
| マルチプルミサイル | ミサイル本体は、ダウン中の敵に当たらない |
| 火炎放射器 | 当たり判定の上下の幅を、見た目に合わせて約半分に |
| ラインレーザー | 照射中も、ゆっくり敵のほうへ向く（真のラインレーザーと同じ速さ） |
| 浮遊機雷 | ダウン中の敵に当たらない |
| サテライトレーザー | 警告音と予告線が 8 本出てから、線と同じ位置にビームが降る。ビームが甲と同じく敵に乗る |
| リバースフィールド | 場が出ている間ずっと当たる |
| ガトリングビット、レーザービット | 敵の近くを回り、敵の高さに合わせて動く。レーザービットの威力と最低値は控えめ |
| ボミングビット | ビット本体は、同じ敵に 20F に 1 回だけ当たる。上昇から落下まで、敵を緩く追う |
| 対空バルカンビット | ビット本体が地面を走り、敵をすり抜けて真下から撃つ。敵ののけぞりは真の同じ武装と同じ |
| スタンロッド | 感電中に少しずつダメージが入り、火花が出る |
| フォトンブラスター | 小さい段階の弾が壁で爆発せず、時間で次の段階へ進む。エリアの外へ出ない |
| マインスイーパ | 撃ち終わりの硬直も武装でキャンセルできる |
| 月華衝、T・K・O、インペリアルファイナル、キャノンブレイカー | 演出（カメラ、暗転、スロー、拘束）を見やすく |
| ギガンテックフィールド | 場を大きくし、敵を押し出しにくく。最後の爆発だけ当たっても、敵を浮かせる |
| グラビティフィールド | ボタンを押す長さで吹き飛ばしのタイミングを調整できる。吹き飛ばしの瞬間に短い無敵があり、敵の弾をはじき飛ばす |
| 対空スプレッドボム | 横は前の勢いを残したまま、技の間は高さを保つ |
| 波動砲、対空スプレッドボム、サテライトレーザー | 当たったときだけ、次の武装でキャンセルできる |
| ギガンテックフィールド、鳳凰落とし、貫壁、集束波動砲、ガトリング T-150（FC） | 演出の後に溜めが入り、それから攻撃する（演出の後 34〜45F） |
| EPX手榴弾（FC） | 投げた瞬間に FC ゲージが 0.5 本たまる。最後までレバーで動ける |
| 透の弾全般 | 敵の弾に対する強さを、甲の同じ種類の弾に合わせた（下げたものはなし） |

---

## English

Changes from BFE for Tooru. Back to the [README](README.md).

**Dashes**

* Boost dash: BFE has none, so it was added as a new dodge action.
* Normal dash: BFE's dash is fast, so it was set to a speed that works as BSX's regular movement.
* Search dash: starts after a very short wind-up (5F) and is very fast, to reproduce the high-speed dash (a bug technique used by top BFE players).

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
| Air Tackle | Hangs in the air for a moment after the dash, then falls and ends with a landing motion. You can EX cancel until then |
| Galactic Strike | Also rises when used in the air. Dives at the top of the jump or when you release the attack button. Faster forward rise and dive |
| Mine Knuckle | Drifts toward the enemy's height during the aerial dash. The blast floats airborne enemies |
| Crash Hammer | Even from high up, attacks only after landing. The longer the fall, the stronger the slam (same as Kou) |
| Seiryu Blade | Keeps your rising, falling or search-dash momentum and carries the enemy along |
| Sliding Kick | In the air, kicks while falling diagonally at the same angle as Kou's |
| Swing Wire | Keeps momentum. Rises when used in the air |
| Spread Punch | After the bounce, the move lasts until you fall one body height, and you can EX cancel during it. Airborne enemies hit by the spreading energy rise a little |
| Shield | Slides like Kou's when used during a dash |
| Homing Missile | Follows the enemy's height like Kou's. Airborne enemies drift in place when hit. Does not hit downed enemies. Power and minimum damage are modest |
| DD Missile, Gralpaton (FC) | No timer; falls until it hits the ground or an enemy. The falling direct hit is strong. DD Missile rises high |
| Multiple Missile | The missiles themselves do not hit downed enemies |
| Flamethrower | The hitbox is about half as tall, to match the flames |
| Line Laser | Slowly keeps turning toward the enemy while firing (as fast as Makoto's Line Laser) |
| Floating Mine | Does not hit downed enemies |
| Satellite Laser | A warning sound and 8 guide lines appear first, then beams drop exactly on the lines. Beams ride on the enemy like Kou's |
| Reverse Field | Hits for as long as the field is out |
| Gatling Bit, Laser Bit | Circle close to the enemy and follow its height. Laser Bit's power and minimum damage are modest |
| Bombing Bit | The bit hits the same enemy at most once every 20F, and loosely follows the enemy from its rise to its fall |
| Anti-Air Vulcan Bit | The bit runs along the ground, passes through the enemy and fires from below. The stagger matches Makoto's version |
| Stun Rod | Deals small damage with sparks while the enemy is shocked |
| Photon Blaster | The small stage no longer explodes on walls; it moves to the next stage over time. Never leaves the area |
| Mine Sweeper | The recovery after firing can be canceled with a weapon |
| Gekka-sho, T.K.O., Imperial Final, Cannon Breaker | Clearer presentation (camera, darkening, slow motion, hold) |
| Gigantic Field | Bigger field that pushes enemies out less. The final explosion launches enemies even if nothing else hit |
| Gravity Field | How long you hold the button sets when the blast goes off. Brief invincibility at the blast, which also knocks enemy shots away |
| Anti-Air Spread Bomb | Keeps your horizontal momentum while holding your height during the move |
| Wave Cannon, Anti-Air Spread Bomb, Satellite Laser | Can be canceled into another weapon only on hit |
| Gigantic Field, Phoenix Drop, Wall Piercer, Focused Wave Cannon, Gatling T-150 (FC) | The charge now comes after the cutscene, then the attack (34 to 45F after the cutscene) |
| EPX Grenade (FC) | Adds half an FC gauge bar when thrown. You can move with the stick the whole time |
| Tooru's shots in general | Strength against enemy shots matches Kou's shots of the same kind (none lowered) |
