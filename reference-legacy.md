# 旧コマンド (レガシー)

`com_old.cpp` などに残されている互換用の旧コマンド一覧です。新規シナリオでは [新形式](Home) を使用してください。

## ウィンドウ

| 旧コマンド | 新コマンド |
|---|---|
| `windowopen` / `openwindow` / `window_open` | `window.open()` |
| `windowclose` / `closewindow` / `window_close` | `window.close()` |
| `windowpartsload` | `window.parts.load(...)` |

## ADV メニュー

| 旧コマンド | 新コマンド |
|---|---|
| `advmenuon` | `adv.menu.on()` |
| `advmenuoff` | `adv.menu.off()` |

## フェイス

旧: `face`, `faceload`, `faceanimation`, `faceaddanimation`, `faceskin`. [顔ウィンドウ](reference-face) を参照。

## レイヤー (高レベル拡張系)

### layerload(layer, file, x, y, sx, sy, angle)

レイヤーに画像をロードします。既存と同名なら再ロードをスキップ。4:3 モードの自動スケーリング対応。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| file | 文字列 | 画像 |
| x, y | 数値 | 座標 |
| sx, sy | 数値(省略可) | 拡大率 % |
| angle | 数値(省略可) | 回転角度 |

### layerchange(layer, file, ...)

既存レイヤー画像をオーバーラップ切替で変更します。

### layerpaste(layer, file, x, y, alpha, mode)

レイヤーに画像をペースト。`mode`: 0=NORMAL, 1=ALPHA, 2=MUL。

### layerhitpaste(layer, file, x, y, alpha, mode)

マウスがヒットしている場合のみペーストします。

### layerrelease(layer) / layerreleaseall()

レイヤー解放。

### layerfadein(layer, time) / layerfadeout(layer, time)

レイヤーのフェードイン/アウト。

### layermove(layer, time, x, y, type)

レイヤー移動。

### layermovepass / layerloopmovepass(layer, type, time, x, y, ...)

レイヤー移動経路 (単発 / ループ)。`(time, x, y)` の組を可変個。

### layerzoom(layer, time, sx, sy, type)

レイヤーズーム。

### layerzoompass / layerloopzoompass(layer, type, time, sx, sy, ...)

レイヤーズーム経路 (単発 / ループ)。

### layerangle(layer, time, angle, type)

レイヤー回転。

### layeranglepass / layerloopanglepass(layer, type, time, angle, ...)

レイヤー回転経路。

### layeralpha(layer, alpha)

レイヤー不透明度 (0〜100)。

### layeralphapass / layerloopalphapass(layer, type, time, alpha, ...)

レイヤー不透明度経路。

### layer_move(layer, time, x1, y1, x2, y2, type)

旧互換: 2 点間移動。

### layer_scale(layer, time, sx1, sy1, sx2, sy2, type)

旧互換: 2 点間スケール。

### layermode(layer, mode)

描画モード: 0=NORMAL, 1=ADD, 2=SUB, 3=INV, 4=MUL。

### layertype(layer, type)

レイヤー種別: 0=DEFAULT, 1=CHARACTER, 2=MOUSECURSOR。

### layermotion(layer, motion)

モーション番号設定。

### layerskin(layer, name)

スキン (差分) 切替。HVision 設定で上書きされる場合あり。

### layeranimation(layer, name, loop)

アニメーション名設定。

### layeraddanimation(layer, name, loop, delay)

アニメーション追加。

### layercolor(layer, r, g, b)

カラーフィルタ (0〜100)。

### layerplayspeed(layer, speed)

アニメ再生速度 (% 指定)。

### layereffect(layer, type, params...)

レイヤーエフェクト (現状 EFFECTTYPE_DUST のみ実装)。

### layerposition(layer, x, y, z)

レイヤー位置設定。`z` を含めると 3D 位置。

### layershake(layer, time, power)

レイヤー個別揺らし。

### layerpriority(layer, priority)

描画優先度設定。

### layercenter(layer, x, y)

回転・拡縮中心設定。

### layercameraenable(layer) / layercameradisable(layer)

レイヤーのカメラ追従を有効/無効化。

### layer3denable(layer) / layer3ddisable(layer)

レイヤー 3D モード切替。

## レイヤー (低水準 `_LAYER_*`)

`com_old.cpp` に実装されるサブレイヤー命令。直接使う想定ではありませんが、レガシースクリプトに残ります。

| 命令 | 引数 | 用途 |
|---|---|---|
| `layer_load(layer, file)` | レイヤー, ファイル | サブレイヤー読み込み |
| `layer_load_overlap(layer, file)` | 同上 | オーバーラップ遷移付き |
| `layer_load_parts(layer, parts, file)` | レイヤー, パーツ, ファイル | パーツロード |
| `layer_load_paste(layer, file, x, y)` | 4引数 | ペースト読み込み |
| `layer_load_paste_mul(layer, file, x, y)` | 同上 | 同じ実装 |
| `layer_fadeout(layer)` | レイヤー | フェードアウト |
| `layer_position_set(layer, x, y)` | 3引数 | 位置設定 (内部 1.6 倍補正) |
| `layer_position` | 同上 | エイリアス |
| `layer_lockmouse_set(layer, flag)` | 2引数 | マウスロック |
| `layer_reference_set(layer1, layer2)` | 2引数 | 参照レイヤー設定 |
| `layer_allpass_speed(layer, set)` | 2引数 | 全パススピード設定 |

### `_LAYER_MOVEPASS_*` (ムーブパス)

`layer_movepass_init(layer, set)` でセット初期化、`_add(layer, set, time, x, y)` で経路追加、`_play(layer, set, mode)` で再生、`_push(layer, set, mode)` でプッシュ、`_type(layer, set, type)` で補間タイプ、`_clear(layer, set)` でクリア。

### `_LAYER_SCALEPASS_*` (スケールパス)

`_init` / `_add(layer, set, time, x, y)` / `_play` / `_push` / `_type` / `_clear`。

### `_LAYER_ANIME_*` (アニメ)

`_init` / `_add(layer, set, time, frame)` / `_play` / `_push` / `_clear` / `_lipsync(layer, set, mode)`。

### 無効化された命令 (`#if 0`)

以下のシンボルは登録だけされていますが、`com_old.cpp` 内で `#if 0` ブロックに囲まれており現行ビルドでは動作しません:

- `_layer_alphapass_*`
- `_layer_colorpass_*`
- `_layer_anglepass_*`
- `_layer_anime_mepachi` / `_layer_anime_kuchipaku`
- `_layer_anime_load` / `_layer_parts_load`

## サウンド

| 旧コマンド | 新コマンド | 引数 |
|---|---|---|
| `bgm(file, loopin, loopout)` | `bgm.play(file, loopin, loopout)` | 空でフェードアウト |
| `bgmonce(file)` | `bgm.play.once(file)` | 空でフェードアウト |
| `se(file, slot, loop)` | `se.play(slot, file, loop)` | 空でストップ |
| `sevolume([slot], vol)` | `se.volume(slot, vol)` | 1 引数なら slot=0 |
| `loopse(file)` | `se.play(0, file, 0)` | ループ SE |
| `bgse(file)` | (背景 SE 再生 / 空でストップ) | `pApp->GetAdv()->PlayBackgroundSE` |
| `hse(file, slot, loop)` | `se.h.play(slot, file, loop)` | |
| `bghse(file)` | (背景 H 用 SE / 空でストップ) | |
| `voice(file)` | `voice.play(0, file)` | 空でストップ |
| `bgvoice(file)` / `voice_bg(file)` | `voice.background.play(0, file)` | |
| `voicetable(track, file1, file2, ...)` | (track % リスト数 でランダム選択) | |

## スクリーン

レガシーの `black` / `blackin` / `blackout` / `white` / `whitein` / `whiteout` / `flash` / `shake` / `screen*` / `screenfilter*` などは [スクリーン](reference-screen) ページに統合済みです。

## スタッフロール

| 旧コマンド | 新コマンド |
|---|---|
| `staffrollsystem` | `staffroll.open()` |
| `addstaffrollname(name [, role])` | `staffroll.name.text(...)` |
| `addstaffrollspacer(size)` | `staffroll.spacer(size)` |
| `addstaffrollcategory(file)` | `staffroll.category.image(file)` |
| `addstaffrollcategoryname(text)` | `staffroll.category.text(text)` |
| `closestaffrollsystem` | `staffroll.close()` |

## 動画

| 旧コマンド | 新コマンド |
|---|---|
| `movie(file, ...)` | `layer.movie.play(...)` |

## ウェイト

[ウェイト](reference-wait) ページの「旧形式」セクションを参照。

## ギャラリー / シーン

[エクストラ](reference-extra) ページの「旧形式」セクションを参照。
