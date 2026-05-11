# レイヤーフィルター

レイヤーにエフェクトフィルタを適用します。

## layer.filter.gauss(layer, level)

ガウスぼかし(ぼかし処理)をレイヤーにかけます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| level | 数値 | ぼかし強度 (0〜300) |

```
// 強くぼかす
layer.filter.gauss(0, 200)

// フィルタ解除
layer.filter.gauss(0, 0)
```

## layer.filter.monotone(layer, r, g, b)

モノトーン(白黒風)フィルタをかけます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| r | 数値 | R 要素 (-100〜100%) |
| g | 数値 | G 要素 (-100〜100%) |
| b | 数値 | B 要素 (-100〜100%) |

```
// セピア風
layer.filter.monotone(0, 80, 60, 40)
```

## layer.filter.color(layer, r, g, b)

カラーフィルタをかけます。値が小さいほどその色成分が減衰します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| r | 数値 | R 要素 (0〜100%) |
| g | 数値 | G 要素 (0〜100%) |
| b | 数値 | B 要素 (0〜100%) |

```
// 全体を半分の明るさに
layer.filter.color(0, 50, 50, 50)
```

## layer.filter.motionblur(layer, level)

モーションブラーをかけます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| level | 数値 | ブラー強度 (0〜100) |

```
layer.filter.motionblur(0, 30)
```
