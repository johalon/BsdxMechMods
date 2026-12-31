# リヴァイアサンの調整 / Leviathan tuning

BSX MOD のリヴァイアサンについて、原作から変えた点です。[README](README.md) に戻る。

**English follows the Japanese section.**

---

## 日本語

BFE ではプレイヤーが使えない機体のため、守るべき原作のコンボはありません。原作の技の形を残しつつ、BSX の自機としても敵としても戦えるように調整しています。

**機体**

* **HP**: 600（透は 500）。
* **装甲**: 常に 1 ブロックの装甲があります（ノインツェーンと同じ）。
* **ダッシュ**: ブーストダッシュは短いワープです。サーチダッシュはグレゴリーと同じ性能です。

**動きを変えた主な技**

| 技 | 調整 |
|---|---|
| 星、月 | 当たらなければ、着地の後に大きな隙がある。当たったときは次の武装でキャンセルできる。飛び上がりの間は EX キャンセルできる |
| 星 | 敵を真下へ叩きつけ、バウンドさせる |
| 花 | 敵に当たった瞬間に、子弾を撒きながらの連続攻撃に移り、最後に爆発する |
| 虹 | 溜めを長くし（60F）、溜めの光球にも当たりを付けた。撃つ方向は、技を出した瞬間に決まる |
| 雷 | 敵に当たると、その場で爆発する。発射から約 30F は、壁や敵の弾に当たっても爆発しない |
| 光 | 弾は高さ 400px に浮き、真下に予告線が出る |
| 殻 | 最後に殻がふくらんで破裂する |
| 闇 | 黒いバリアにも当たりがある。弾に当たった敵を少しだけ引き寄せる |
| 魂 | 弾が壁を通り抜け、早めに爆発する |
| 糸 | 太く、敵を強く押す。撃った後はほとんど向きを変えない |
| 無 | 敵と同じくらいの高さへワープする。近い敵からは離れ、遠い敵には近づいて、射撃に向いた間合いを取る |
| 幻 | 空中で出しても、地上へワープする。近い敵からは離れ、遠い敵には近づく |
| 夢 | 敵より高い位置へワープする。敵に近すぎるときは、少し離れた位置に出る |
| 揺 | 横には動かず、敵と同じ高さへワープする。真横に撃つ技につなげやすい |
| 永遠の世界（FC） | 画面の外の遠くにいる敵も引き寄せる。敵が範囲に入ると画面が止まり、一撃を与える。どの敵が範囲に入っても発動する |
| 安らぎの歌（FC） | 溜めの間は暗くなる。撃つ方向は、技を出した瞬間に決まる |
| 輪廻（FC） | 弾がステージの端でも爆発する |
| FC 3 種 | 出した瞬間にその場で止まり、終わるまで慣性やレバーで動かない（安らぎの歌は、撃つ反動で後ろへ下がる） |

* **技の装甲**: 永遠の世界と輪廻は 10 ブロック、安らぎの歌は 5 ブロック、殻は 3 ブロック、闇は 2 ブロックです。
* **早期廃熱**: 花、雷、光、闇、魂、惑に付けています。

---

## English

Changes from BFE for Leviathan. Back to the [README](README.md).

*Move names are kept in Japanese, with a literal meaning by the author on first use.*

Leviathan cannot be played in BFE, so there are no original combos to preserve. The shape of each BFE move is kept, and Leviathan is tuned to work in BSX both as your mech and as an enemy.

**Mech**

* **HP**: 600 (Tooru has 500).
* **Armor**: always has 1 block of armor (same as Neunzehn).
* **Dashes**: the boost dash is a short warp. The search dash performs the same as Gregory's.

**Main movement changes**

| Move | Change |
|---|---|
| 星 (Star), 月 (Moon) | A long recovery after landing if they miss; on hit you can cancel into another weapon. You can EX cancel while rising |
| 星 (Star) | Slams the enemy straight down and bounces it |
| 花 (Flower) | The moment it hits an enemy, goes into a multi-hit attack that scatters small shots, then explodes |
| 虹 (Rainbow) | Longer charge (60F), and the charging orb also hits. The direction is fixed when you start the move |
| 雷 (Thunder) | Explodes on the spot when it hits an enemy. For about 30F after firing, walls and enemy shots do not set it off |
| 光 (Light) | The shot floats at a height of 400px, with a guide line below it |
| 殻 (Shell) | The shell swells and bursts at the end |
| 闇 (Darkness) | The black barrier also hits. Enemies hit by the shots are pulled in slightly |
| 魂 (Soul) | Shots pass through walls and explode sooner |
| 糸 (Thread) | Thick beams that push the enemy hard. Barely turns after firing |
| 無 (Nothing) | Warps to about the enemy's height. Backs away from a close enemy and closes in on a far one, to a good distance for shooting |
| 幻 (Illusion) | Warps to the ground even when used in the air. Backs away from a close enemy and closes in on a far one |
| 夢 (Dream) | Warps above the enemy. If the enemy is too close, appears a little farther away |
| 揺 (Sway) | Warps to the enemy's height without moving sideways. Sets up moves that fire straight ahead |
| 永遠の世界 (Eternal World, FC) | Pulls in enemies even from far off screen. When an enemy enters the range, the screen stops and one big hit lands. Any enemy in range triggers it |
| 安らぎの歌 (Song of Peace, FC) | The screen darkens during the charge. The direction is fixed when you start the move |
| 輪廻 (Samsara, FC) | Shots also explode at the edge of the stage |
| All 3 FCs | Leviathan stops the moment they start and does not move with momentum or the stick until they end (安らぎの歌 pushes it back when it fires) |

* **Armor during moves**: 10 blocks for 永遠の世界 and 輪廻, 5 for 安らぎの歌, 3 for 殻, 2 for 闇.
* **Early heat release**: 花, 雷, 光, 闇, 魂 and 惑.
