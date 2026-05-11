# エフェクト

パーティクル、雨、トランジション、汎用エフェクトレイヤーの命令群です。

## パーティクル

### effect.particle(type, init, amount, speed, angle, jitter, alpha, depth)

汎用パーティクルを生成します。

| 引数 | 型 | 説明 |
|---|---|---|
| type | 数値 | パーティクル種類 (1=雨など) |
| init | 数値 | 初期表示量 |
| amount | 数値 | 全体パーティクル量 |
| speed | 数値 | 移動速度(ドット) |
| angle | 数値 | 降下方向角度 (0〜360) |
| jitter | 数値 | 角度のゆらぎ (0〜360) |
| alpha | 数値 | 透明度 % (0〜100) |
| depth | 数値 | 奥行き幅 % (0〜100) |

```
effect.particle(1, 0, 100, 16, 90, 4, 50, 100)
```

### effect.rain(file, init, amount, speed, angle, jitter, alpha, depth)

雨を降らせます。`file` を空にするとシステム内蔵のパーティクル画像を使用します。`amount` を 0 にすると停止・解放されます。

```
// 通常の雨
effect.rain("", 0, 100, 16, 90, 4, 50, 100)
// 停止
effect.rain("", 0, 0, 0, 0, 0, 0, 0)
```

## トランジション

### transition.super(file, speed, size)

スーパートランジションを実行します (高機能なマスク付きトランジション)。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | マスク画像 |
| speed | 数値 | 速度 (0で60) |
| size | 数値 | サイズ (0で255) |

```
transition.super("mask\\circle.png", 60, 255)
```

### transition(file, speed, size)

旧形式トランジション。`transition.super` とほぼ同じ機能で、内部で `CTransition` を生成します。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | マスク画像 |
| speed | 数値(省略可) | 速度 (既定 120) |
| size | 数値(省略可) | サイズ (既定 255) |

```
transition("mask\\fade.png", 120, 255)
```

## 汎用エフェクトレイヤー

### effect(file, x, y, sx, sy)

エフェクトレイヤーに画像を加算合成 (`SURFACE_ADD`) で読み込みフェードインします。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | エフェクト画像 |
| x | 数値(省略可) | X 座標 (省略時画面フィット) |
| y | 数値(省略可) | Y 座標 |
| sx | 数値(省略可) | 横拡大率 % |
| sy | 数値(省略可) | 縦拡大率 % |

```
effect("effect\\sparkle.png")
```

### seteffectlayer(layer)

`effect` が使用するレイヤー番号を変更します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |

```
seteffectlayer(8)
```
