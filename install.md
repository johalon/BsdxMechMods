# 導入ガイド / Install guide

[README](README.md) の手順で動かないときや、パッケージ版・マスターピース版を使っているときに読んでください。
**English follows the Japanese section.**

---

## 日本語

### 使える BSX の版

| 版 | 必要なこと |
|---|---|
| DMM 版 | そのまま使えます |
| パッケージ版 | 1.07 にアップデートしておいてください（ディスクレス版 1.08 でもかまいません）。4GB パッチ（下）も当てるのがおすすめです |
| マスターピース版 | 1.09 にアップデートし、ディスクレスパッチを当てておいてください。4GB パッチ（下）も当てるのがおすすめです |

* **公式のアップデートパッチ**: メーカーの公式サイトがもう無いため、手に入りにくくなっています。自分で探すか、MOD の制作者に SNS で直接問い合わせてください。
* **4GB パッチ**: パッケージ版とマスターピース版は、かるたさんの [LAA 化パッチ](https://note.com/karuta12jp/n/n5e0df8c529dc) を当てると、「メモリ確保に失敗しました」で落ちにくくなります。配布と使い方はリンク先を見てください。DMM 版には要りません。

### zip に入っているファイル

| ファイル | 役割 |
|---|---|
| `Update3.pac` | 追加データ本体 |
| `dinput8.dll` | ゲームの起動時に、メモリの上だけで exe の動きを少し変える部品（BsdxPatch）。ボイスが出る機体数の上限を取り去る、機体数の上限を上げる、などをします。exe のファイルは書き換えません |
| `BsdxPatch.ini` | `dinput8.dll` の設定。普段は触らなくてかまいません |

3 つとも、ゲームのフォルダ（`BaldrSky.exe` があるフォルダ）に置きます。ゲームを起動すると、同じフォルダに `BsdxPatch.log`（記録）ができます。

### 更新するとき

新しい zip の 3 つのファイルを**必ず 3 つとも**、ゲームのフォルダに上書きします。一部だけ新しくすると、追加機体の新しい成績や装備が保存されないことがあります。前のバージョンの `Update3.pac` だけを置いていた人も、3 つとも置いてください。

v2.0.0 で遊んだ透とゲンハの成績・装備は、v3.0.0 には引き継がれません（黒い空、カゲロウ・凛のものとして残ります）。この 2 機の装備は、装備画面で付け直してください。黒い空とカゲロウ・凛には透とゲンハの装備が残っているので、この 2 機の装備も見直してください。

### そのほかの注意

* **リプレイ**: 技の調整が変わるため、MOD を更新すると、追加機体が出る前のリプレイは正しく再生できなくなります。
* **ほかの MOD**: `Update3.pac` や `dinput8.dll` を使うほかの MOD とは、いっしょに使えません（同じ名前のファイルを上書きしてしまうため）。
* **セーブ**: `dinput8.dll` は、ゲームがセーブするときに、増やした機体の枠の分をセーブの末尾に書き足します。MOD を外して遊ぶときは、先に `Save` フォルダを丸ごとバックアップしてください。**MOD なしで起動して終了すると、追加機体の成績・装備はセーブから消えます。** その次に起動すると、ゲームが自動で作る控え（`ConfigOK.dat`）からも消えます。元からある機体の分は消えません。
* **機体情報**: ゲームは、機体情報の一覧をどこまで下げたかをセーブに残します。追加機体の所まで下げたまま MOD を外したり v2.0.0 に戻したりすると、機体情報を開いたときにゲームが落ちることがあります。外す前に、一覧をいちばん上に戻して閉じ、ゲームを普通に終了してください。もう落ちるようになった人は、v3.0.0 の 3 つのファイルを入れ直して、同じようにすれば直ります。

### `dinput8.dll` を自分でビルドする

配布している `dinput8.dll` を使いたくない人は、[BsdxModKit](https://github.com/johalon/BsdxModKit) の `tools/bsdxpatch` にあるソースから自分でビルドできます。Visual Studio（C++ のビルドツール）を入れて、次のようにします。

```
build_msvc.bat 出力フォルダ
```

コンパイラの版などでファイルの中身が少し変わるので、SHA-256 は配布物と同じにならないことがあります。

### 困ったとき

* **`dinput8.dll` が効いているか確かめたい**: ゲームを一度起動して終了したあと、ゲームのフォルダの `BsdxPatch.log` をメモ帳で開き、`[voice]` と `[slots]` で始まる行が「適用」になっているか見てください。ログが無ければ、`dinput8.dll` がゲームのフォルダにあるか確かめてください。「見つからない」になっていたら、ゲームの版が上の表と違います。その場合、追加機体は使えません。表にある版で遊んでください。
* **追加機体を選ぶと、何も出ずにゲームが閉じる**: `dinput8.dll` がゲームのフォルダに無いか、効いていません。タイトルや元からある機体は普通に動くので、気づきにくいです。上の項目のとおりに確かめてください。`BsdxPatch.log` は、ゲームを起動した日時のものか（1 行目）も見てください。
* **`dinput8.dll` が消えた、起動を止められた**: ウイルス対策ソフトのしわざです。下のチェックサムと同じファイルなら、ウイルス対策ソフトの除外に入れてください。気になる人はソースを [BsdxModKit](https://github.com/johalon/BsdxModKit) で確かめられます。
* **落ちた、おかしな動きをした**: `BsdxPatch.log` と `BsdxPatch.prev.log`（1 つ前の起動の記録）を添えて、MOD の制作者に SNS で直接教えてください。

### チェックサム（SHA-256）

| ファイル | SHA-256 |
|---|---|
| `Update3.pac` | `10A28ECB48E8C325A63F55C9C132FC1E2D70E053A76E1018824CDF51B2F2306E` |
| `dinput8.dll` | `BA3AD7F3636B77B410BF7F16516FE0BD1F0CA29671ACA4FA1C083FF41EFCB993` |

---

## English

### Supported editions

| Edition | What you need |
|---|---|
| DMM | Works as is |
| Package | Update it to 1.07 (the discless 1.08 also works). The 4GB patch below is recommended |
| Masterpiece | Update it to 1.09 and apply the discless patch. The 4GB patch below is recommended |

* **Official update patches**: the maker's website is gone, so they are hard to find. Look for them yourself, or contact the mod author directly on social media.
* **4GB patch**: for the package and Masterpiece editions, karuta's [LAA patch](https://note.com/karuta12jp/n/n5e0df8c529dc) (Japanese) makes "memory allocation failed" crashes less likely. Get it and its instructions from that page. The DMM edition does not need it.

### Files in the zip

| File | What it does |
|---|---|
| `Update3.pac` | The mod's added data |
| `dinput8.dll` | BsdxPatch. When the game starts, it changes how the exe behaves in memory only: it removes the limit on how many mechs can have voices, raises the mech limit, and so on. The exe file is never modified |
| `BsdxPatch.ini` | Settings for `dinput8.dll`. You normally don't need to touch it |

Put all 3 in the game folder (where `BaldrSky.exe` is). Starting the game creates a log, `BsdxPatch.log`, in the same folder.

### Updating

Overwrite **all 3 files** in your game folder with the ones from the new zip. If you update only some of them, new records and loadouts of the added mechs may not be saved. If you only had `Update3.pac` from an earlier version, still copy all 3.

Tooru's and Genha's records and loadouts from v2.0.0 do not carry over to v3.0.0 (they stay as Black Sora's and Kagerou Rin's). Set Tooru's and Genha's loadouts again on the equipment screen, and check Black Sora's and Kagerou Rin's as well.

### Other notes

* **Replays**: moves get retuned, so after you update the mod, older replays with any of the added mechs will not play back correctly.
* **Other mods**: it cannot be used together with another mod that also uses `Update3.pac` or `dinput8.dll` (the files would overwrite each other).
* **Saves**: when the game saves, `dinput8.dll` appends the data for the extra mech slots to the end of the save. Before you play without the mod, back up the whole `Save` folder. **If you start and quit the game without the mod, the added mechs' records and loadouts are removed from the save.** The next start removes them from the copy the game keeps (`ConfigOK.dat`) as well. The original mechs' data stays.
* **Machine Data**: the game saves how far you scrolled the Machine Data list. If you leave it scrolled down to the added mechs and then remove the mod or go back to v2.0.0, the game may crash when you open Machine Data. Before removing the mod, scroll the list to the top, close it and quit the game normally. If it already crashes, put the 3 files of v3.0.0 back and do the same.

### Building `dinput8.dll` yourself

If you'd rather not use the distributed `dinput8.dll`, build it from the source in `tools/bsdxpatch` of [BsdxModKit](https://github.com/johalon/BsdxModKit) with Visual Studio (C++ build tools):

```
build_msvc.bat OUTPUT_FOLDER
```

The output varies a little with the compiler version, so its SHA-256 may not match the distributed file.

### Troubleshooting

* **Is `dinput8.dll` working?**: start and quit the game once, then open `BsdxPatch.log` in the game folder and look at the lines starting with `[voice]` and `[slots]` (the log is in Japanese: 適用 = applied, 見つからない = not found). If there is no log, check that `dinput8.dll` is in the game folder. If they were not applied, your edition is not one listed above, and the added mechs cannot be used. Use an edition listed above.
* **The game closes without a message when you pick an added mech**: `dinput8.dll` is missing from the game folder or not working. The title screen and the original mechs still work, so this is easy to miss. Check it as described above, and make sure the date on the first line of `BsdxPatch.log` is the time you started the game.
* **`dinput8.dll` disappeared or was blocked**: your antivirus did that. If the file matches the checksum below, add it to your antivirus exclusions. You can check the source in [BsdxModKit](https://github.com/johalon/BsdxModKit).
* **Crashes or odd behavior**: contact the mod author directly on social media, with your `BsdxPatch.log` and `BsdxPatch.prev.log` (the log of the previous start).

### Checksums (SHA-256)

See the table in the Japanese section above.
