# レイヤー

画像レイヤーの読み込み・解放・ペースト・フェード・移動・動画再生を行います。複数のレイヤーが重ね合わせで描画されます。

関連:
- [カウンター](reference-layer-counter)
- [フィルター](reference-layer-filter)
- [マスク](reference-layer-mask)

## 読み込み・解放

### layer.load(layer, file, x, y, sx, sy, angle)

画像をレイヤーに読み込んで表示します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| file | 文字列 | 画像ファイル名 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |
| sx | 数値(省略可) | 横拡大率 % |
| sy | 数値(省略可) | 縦拡大率 % |
| angle | 数値(省略可) | 回転角度 |

```
layer.load(0, "bg\\school.png", 0, 0)
layer.load(1, "ch\\heroine.png", 320, 100, 80, 80)
```

### layer.load.legacy(layer, file, x, y, sx, sy, angle)

旧仕様 (カメラ無効、中心を左上原点) でレイヤーを読み込みます。`layer.load` との互換用。

### layer.paste(layer, file, x, y, alpha, mode)

既にあるレイヤー画像の上に別の画像をペーストします。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | 対象レイヤー番号 |
| file | 文字列 | 画像ファイル名 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |
| alpha | 数値 | 不透明度 % |
| mode | 数値 | 0=PASTE, 1=PASTEALPHA, 2=PASTE_MUL |

```
layer.paste(0, "overlay.png", 0, 0, 100, 0)
```

### layer.release(layer1, layer2)

レイヤーを解放します。1 つだけ、または範囲指定で複数を解放できます。メモリ確保のため、使用しなくなったレイヤーはこの命令で解放してください。

| 引数 | 型 | 説明 |
|---|---|---|
| layer1 | 数値 | 解放するレイヤー番号(範囲指定時は開始) |
| layer2 | 数値(省略可) | 範囲指定時の終了レイヤー番号 |

```
layer.release(0)
layer.release(10, 20)
```

### layer.release.all()

全レイヤーを解放します。

```
layer.release.all()
```

## 表示・描画モード

### layer.mode.draw(layer, mode)

レイヤーの描画モードを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| mode | 数値 | 描画モード |

### layer.alpha(layer, alpha)

レイヤーの不透明度を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| alpha | 数値 | 不透明度 % |

```
layer.alpha(0, 50)
```

## フェード

### layer.fade.in(layer, alpha, time)

レイヤーをフェードインします。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| alpha | 数値 | 目標不透明度 |
| time | 数値 | フェード時間(フレーム) |

```
layer.fade.in(0, 100, 60)
```

### layer.fade.out(layer, alpha, time)

レイヤーをフェードアウトします。スキップ時は即座に解放されます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| alpha | 数値 | 目標不透明度 |
| time | 数値 | フェード時間(フレーム) |

```
layer.fade.out(0, 0, 60)
```

## 移動

### layer.move(layer, x, y, time, type)

レイヤーを指定位置へ移動します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| x | 数値 | 移動先 X |
| y | 数値 | 移動先 Y |
| time | 数値 | 移動時間(フレーム) |
| type | 数値(省略可) | 補間タイプ |

```
layer.move(0, 320, 240, 60)
```

## 動画再生

### layer.movie.play(layer, file, x, y, sx, sy)

動画レイヤーを再生します。NEXT キーでスキップ可能。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| file | 文字列 | 動画ファイル名 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |
| sx | 数値(省略可) | 横拡大率 % |
| sy | 数値(省略可) | 縦拡大率 % |

```
layer.movie.play(0, "movie\\op.mp4", 0, 0)
```

### layer.movie.play.nocancel(layer, file, x, y, sx, sy)

`layer.movie.play` のキャンセル不可版。スキップできない動画 (権利表示など) に使用します。

```
layer.movie.play.nocancel(0, "movie\\logo.mp4", 0, 0)
```
