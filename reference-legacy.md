# 旧コマンド (レガシー)

`com_old.cpp` に残されている互換用の旧コマンド一覧です。新規シナリオでは [新形式](Home) のコマンドを使用してください。

旧形式は括弧やカンマを省略する書き方で、新形式とはコマンド名も異なる場合があります。スクリプトを保守する際の参考としてください。

## ウィンドウ

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `windowopen` | `window.open()` | なし |
| `windowclose` | `window.close()` | なし |

## フェイス

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `face` / `faceload` | `face.load()` | "file" [, x, y] [, sx, sy] |

```
face "face\\ch01.png" 100 200
face.load("face\\ch01.png", 100, 200)  // 新形式
```

## ボイス

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `voice` | `voice.play(0, ...)` | "file" |
| `bgvoice` | `voice.background.play(0, ...)` | "file" |

## レイヤー

| 旧コマンド | 新コマンド | 備考 |
|---|---|---|
| `layerrelease` | `layer.release(layer)` | |
| `layerreleaseall` | `layer.release.all()` | |
| `layercolor` | `layer.filter.color(layer, r, g, b)` | |
| `layerloadcounter` | `layer.counter.font.load(...)` | |
| `layersetcounter` | `layer.counter.set(...)` | |
| `layerchangecounter` | `layer.counter.change(...)` | |
| `layerrandomcounter` | (新形式に対応なし) | |
| `layersetcounterposition` | `layer.counter.position(...)` | |
| `layerload` | `layer.load(...)` | |

## サウンド

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `se` | `se.play(slot, file, loop)` | "file" [, slot, loop] |
| `sevolume` | `se.volume(slot, vol)` | |
| `bgm` | `bgm.play(file, loopin, loopout)` | "file" [, loopin, loopout] |
| `bgmonce` | `bgm.play.once(file)` | "file" |

## ADV メニュー

| 旧コマンド | 新コマンド |
|---|---|
| `advmenuon` | `adv.menu.on()` |
| `advmenuoff` | `adv.menu.off()` |

## ウェイト

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `wait` | `wait.frame(frames)` | フレーム数 |
| `waitms` | `wait.frame(ms/15)` | ミリ秒(15分割でフレーム化) |
| `kwait` | `wait.key.frame(frames)` | フレーム数 (キャンセル可) |
| `kwaitms` | (相当なし) | ミリ秒 |
| `kwait2` | `wait.key.frame(frames)` | キャンセル + Next 押下対応 |
| `waitbgm` | `wait.bgm()` | なし |
| `keywait` | `wait.key()` | なし |
| `waitlayerdone` | `wait.layer(layer)` | レイヤー番号 (-1 で全) |

## 動画

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `movie` / `moviewait` | `layer.movie.play(...)` | "file" [, x, y] [, sx, sy] |

## スクリーン

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `black` | `screen.black()` | なし |
| `blackout` | `screen.black.out(speed)` | speed (0で0.02) |
| `blackin` | `screen.black.in(speed)` | speed |
| `whitein` | `screen.white.in(speed)` | speed |
| `whiteout` | `screen.white.out(speed)` | (Gamma 呼び出しはコメントアウト) |
| `screenblackout` | `screen.black.out(time)` | time |
| `screenblackin` | `screen.black.in(time)` | time |
| `screenwhiteout` | `screen.white.out(time)` | time |
| `screenwhitein` | `screen.white.in(time)` | time |

## スタッフロール

| 旧コマンド | 新コマンド |
|---|---|
| `staffrollsystem` | `staffroll.open()` |
| `addstaffrollname` | `staffroll.name.text(...)` |
| `addstaffrollspacer` | `staffroll.spacer(...)` |
| `addstaffrollcategory` | `staffroll.category.image(...)` |
| `addstaffrollcategoryname` | `staffroll.category.text(...)` |
| `closestaffrollsystem` | `staffroll.close()` |

## ギャラリー / シーン

| 旧コマンド | 新コマンド |
|---|---|
| `gallery` | (旧: `new CGallerySystem`) |
| `galleryopen` | `gallery.open()` |
| `galleryclose` | `gallery.close()` |
| `setgallerydataall` | (連続ファイル名で一括登録) |
| `setgallerydata` | (位置指定で登録) |
| `resetgallerydata` | `gallery.data.reset()` |
| `addgallerydata` | `gallery.data.add(...)` |
| `resetscenedata` | `scenereplay.data.reset()` |
| `addscenedata` / `adddirectscenedata` | `scenereplay.data.add(name, thumb)` |
| `addsubscenedata` | (子シーン登録) |
| `sceneopen` | `scenereplay.open(label)` |
| `sceneclose` | `scenereplay.close()` |
| `setscenereplaydataall` | (連続 name, thumb 登録) |

## ボタン

| 旧コマンド | 新コマンド |
|---|---|
| `setbutton` / `addbutton` | `button.image(...)` |

## 低水準レイヤー命令 (`_LAYER_*`)

| 旧コマンド | 用途 |
|---|---|
| `_layer_load` | レガシー画像ロード |
| `_layer_load_overlap` | トランジション付きロード |
| `_layer_load_parts` | レイヤーパーツのロード |
| `_layer_load_paste` | ロード後ペースト |
| `_layer_load_paste_mul` | ロード後ペースト (乗算) |
| `_layer_fadeout` | フェードアウト |
| `_layer_position_set` | 位置設定 |
| `_layer_lockmouse_set` | マウスロック設定 |
| `_layer_allpass_speed` | 全パススピード設定 |
| `_layer_scalepass_play` / `push` / `add` / `init` / `clear` / `type` | スケールパスアニメーション |
| `_layer_movepass_play` / `push` / `add` / `init` / `clear` / `type` | 移動パスアニメーション |
| `_layer_anime_play` / `push` / `add` / `init` / `clear` | アニメーションフレーム |
| `_layer_anime_lipsync` | リップシンク |
| `_layer_reference_set` | 親レイヤー設定 |

これらの低水準命令は内部実装用です。シナリオライターが直接使う想定ではありませんが、既存スクリプトに残っている場合があります。

`_layer_anglepass_*` / `_layer_colorpass_*` / `_layer_anime_mepachi` / `_layer_anime_kuchipaku` / `_layer_parts_load` / `_layer_anime_load` は `#if 0` でビルドから外されており、現在のビルドでは動作しません。
