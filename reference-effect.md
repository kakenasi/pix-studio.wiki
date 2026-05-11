# エフェクト

パーティクル、雨、トランジションなどの全画面エフェクトです。

## effect.particle(type, init, amount, speed, angle, jitter, alpha, depth)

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

## effect.rain(file, init, amount, speed, angle, jitter, alpha, depth)

雨を降らせます。`file` を空にするとシステム内蔵のパーティクル画像を使用します。`amount` を 0 にすると停止・解放されます。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | パーティクル画像 (空でシステム描画) |
| init | 数値 | 開始時表示量 |
| amount | 数値 | 全体パーティクル量 (0で停止) |
| speed | 数値 | 速度(ドット) |
| angle | 数値 | 降下方向角度 (0〜360) |
| jitter | 数値 | 角度のゆらぎ (0〜360) |
| alpha | 数値 | 透明度 % (0〜100) |
| depth | 数値 | 奥行き幅 % (0〜100) |

```
// 通常の雨
effect.rain("", 0, 100, 16, 90, 4, 50, 100)

// 停止
effect.rain("", 0, 0, 0, 0, 0, 0, 0)
```

## transition.super(file, speed, size)

スーパートランジションを実行します。マスク画像を使った高機能トランジションです。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | マスク画像 |
| speed | 数値 | 速度 (0で60) |
| size | 数値 | サイズ (0で255) |

```
transition.super("mask\\circle.png", 60, 255)
```
