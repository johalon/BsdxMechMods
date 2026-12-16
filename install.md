# 導入ガイド / Install guide

[README](README.md) の手順で動かないときや、パッケージ版・マスターピース版を使っているときに読んでください。
**English follows the Japanese section.**

---

## 日本語

### 使える BSX の版

| 版 | 必要なこと |
|---|---|
| DMM 版 | そのまま使えます |
| パッケージ版 | 公式の最終アップデートを当てておいてください（公式のプロテクトなし版 1.08 でもかまいません）。4GB パッチ（下）も当てるのがおすすめです |
| マスターピース版 | update109 とディスクレスパッチを当てておいてください。4GB パッチ（下）も当てるのがおすすめです |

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

新しい zip の 3 つのファイルで、ゲームのフォルダのファイルを置き換えます。前のバージョンの `Update3.pac` だけを置いていた人も同じです。

### そのほかの注意

* **リプレイ**: 技の調整が変わるため、MOD を更新すると、透、ゲンハを使った前のリプレイは正しく再生できなくなります。
* **ほかの MOD**: `Update3.pac` や `dinput8.dll` を使うほかの MOD とは、いっしょに使えません（同じ名前のファイルを上書きしてしまうため）。
* **セーブ**: `dinput8.dll` は、ゲームがセーブするときに、増やした機体の枠の分をセーブの末尾に書き足します。MOD を外したゲームでも、同じセーブをそのまま読めます。ただし MOD なしで一度セーブすると、書き足した分（増やした枠の機体の成績・装備）は消えます。v3.0.0 の透とゲンハは元からある枠を使っているので、この影響はありません。

### `dinput8.dll` を自分でビルドする

配布している `dinput8.dll` を使いたくない人は、[BsdxModKit](https://github.com/johalon/BsdxModKit) の `tools/bsdxpatch` にあるソースから自分でビルドできます。MinGW-w64（32 ビット）で次のようにします。

```
i686-w64-mingw32-gcc -O2 -Wall -shared -static-libgcc -o dinput8.dll src/bsdxpatch.c src/dinput8.def -Wl,--enable-stdcall-fixup -s
```

コンパイラの版などでファイルの中身が少し変わるので、SHA-256 は配布物と同じにならないことがあります。

### 困ったとき

* **`dinput8.dll` が効いているか確かめたい**: ゲームを一度起動して終了したあと、ゲームのフォルダの `BsdxPatch.log` をメモ帳で開き、`[voice]` と `[slots]` で始まる行が「適用」になっているか見てください。ログが無ければ、`dinput8.dll` がゲームのフォルダにあるか確かめてください。「見つからない」になっていたら、ゲームの版が上の表と違います。その場合、`dinput8.dll` は何もしません（機体はそのまま使えます）。
* **`dinput8.dll` が消えた、起動を止められた**: ウイルス対策ソフトのしわざです。下のチェックサムと同じファイルなら、ウイルス対策ソフトの除外に入れてください。気になる人はソースを [BsdxModKit](https://github.com/johalon/BsdxModKit) で確かめられます。
* **セーブのフォルダが見つからない**: 「ドキュメント」が OneDrive の中にある PC では、`OneDrive\ドキュメント\GIGA\BALDRSKY_DIVEX\Save` にあります。
* **MOD を前のバージョンに戻したら、地獄モードなどで落ちるようになった**: MOD の 3 つのファイルをいったん全部外して、ゲームを起動し、そのまま終了します。そのあと戻したいバージョンの MOD を入れ直してください。
* **落ちた、おかしな動きをした**: `BsdxPatch.log` を添えて、MOD の制作者に SNS で直接教えてください。

### チェックサム（SHA-256）

| ファイル | SHA-256 |
|---|---|
| `Update3.pac` | `AEACAC2525527E9CFDB3C3DDF2C13D003715BED58276873BE35E1F308608435C` |
| `dinput8.dll` | `1384B5659DB96F985E73625A9C5C9D955A868D40C3ED36A45C051AEC8A74EE86` |

---

## English

### Supported editions

| Edition | What you need |
|---|---|
| DMM | Works as is |
| Package | Apply the official final update (the official no-protect 1.08 also works). The 4GB patch below is recommended |
| Masterpiece | Apply update109 and the discless patch. The 4GB patch below is recommended |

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

Replace the 3 files in your game folder with the ones from the new zip. This is the same if you only had `Update3.pac` from an earlier version.

### Other notes

* **Replays**: moves get retuned, so after you update the mod, older replays that use Tooru or Genha will not play back correctly.
* **Other mods**: it cannot be used together with another mod that also uses `Update3.pac` or `dinput8.dll` (the files would overwrite each other).
* **Saves**: when the game saves, `dinput8.dll` appends the data for the extra mech slots to the end of the save. The game without the mod still reads the same save. If you save once without the mod, though, the appended data (records and loadouts of mechs in the extra slots) is lost. Tooru and Genha in v3.0.0 use existing slots, so they are not affected.

### Building `dinput8.dll` yourself

If you'd rather not use the distributed `dinput8.dll`, build it from the source in `tools/bsdxpatch` of [BsdxModKit](https://github.com/johalon/BsdxModKit) with MinGW-w64 (32-bit):

```
i686-w64-mingw32-gcc -O2 -Wall -shared -static-libgcc -o dinput8.dll src/bsdxpatch.c src/dinput8.def -Wl,--enable-stdcall-fixup -s
```

The output varies a little with the compiler version, so its SHA-256 may not match the distributed file.

### Troubleshooting

* **Is `dinput8.dll` working?**: start and quit the game once, then open `BsdxPatch.log` in the game folder and look at the lines starting with `[voice]` and `[slots]` (the log is in Japanese: 適用 = applied, 見つからない = not found). If there is no log, check that `dinput8.dll` is in the game folder. If they were not applied, your edition is not one listed above, and `dinput8.dll` does nothing (the mechs still work).
* **`dinput8.dll` disappeared or was blocked**: your antivirus did that. If the file matches the checksum below, add it to your antivirus exclusions. You can check the source in [BsdxModKit](https://github.com/johalon/BsdxModKit).
* **Can't find the save folder**: if your Documents folder is inside OneDrive, it is at `OneDrive\Documents\GIGA\BALDRSKY_DIVEX\Save`.
* **After going back to an older mod version, the game crashes in Hell mode etc.**: remove all 3 mod files, start the game and quit, then install the version you want again.
* **Crashes or odd behavior**: contact the mod author directly on social media, with your `BsdxPatch.log`.

### Checksums (SHA-256)

See the table in the Japanese section above.
