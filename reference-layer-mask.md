# レイヤーマスク

レイヤーにマスク画像を適用して、部分的な切り抜き表現を行います。

## layer.mask.load(layer, file, x, y)

レイヤーにマスク画像を読み込みます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| file | 文字列 | マスク画像ファイル |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

```
layer.mask.load(0, "mask\\circle.png", 0, 0)
```

## layer.mask.release(layer)

マスク画像を解放します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |

```
layer.mask.release(0)
```

## layer.mask.position(layer, x, y)

マスクの表示位置を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

## layer.mask.position.move(layer, time, x, y, ...)

マスクの移動アニメーションを設定します。`(時間, X, Y)` の組を複数指定して移動経路を作ります。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| time | 数値 | 移動時間 |
| x | 数値 | 移動先 X |
| y | 数値 | 移動先 Y |
| ... | | (time, x, y) を繰り返し |

```
// 60フレームで (100, 100) → 60フレームで (300, 200) へ移動
layer.mask.position.move(0, 60, 100, 100, 60, 300, 200)
```

## layer.mask.position.move.type(layer, type)

マスク移動の補間タイプを指定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| type | 数値 | 補間タイプ |

## layer.mask.color(layer, color)

マスクするカラーを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| color | 数値 | カラー値 |

## layer.mask.color.background(layer, color)

マスクの背景カラーを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| color | 数値 | カラー値 |
