# レイヤーカウンター

数値カウンター(HP、スコア等)とゲージをレイヤー上に描画する命令群です。

カウンターは「フォント画像 + 桁数」の組で構成され、レイヤーに対して複数のスロットを持つことができます。

## フォント設定

### layer.counter.font.load(layer, slot, file, count)

カウンター用フォント画像を読み込みます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| file | 文字列 | フォント画像ファイル |
| count | 数値 | 桁数(分割数) |

```
layer.counter.font.load(0, 0, "counter\\num.png", 10)
```

**フォント画像の例**

0〜9 の数字を等幅で並べた画像を `count` 個に分割して使用します。

![カウンター用フォント素材の例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/num1.png)

### layer.counter.font.interval(layer, slot, count, interval)

文字間隔を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| count | 数値 | 文字数 |
| interval | 数値 | 間隔 |

### layer.counter.font.width(layer, slot, width)

文字幅(字間)を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| width | 数値 | 字間 |

### layer.counter.font.zerofill(layer, slot, flag)

ゼロフィル(先頭桁の 0 埋め)を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| flag | 数値 | 0=無効, 1=有効 |

### layer.counter.font.minus(layer, slot, no)

マイナスを表す文字番号を指定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| no | 数値 | 文字番号 |

### layer.counter.font.plus(layer, slot, no)

プラスを表す文字番号を指定します。

## 位置

### layer.counter.position(layer, slot, x, y)

カウンターの表示位置を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

## 値の操作

### layer.counter.set(layer, slot, value)

カウンターの値を即時設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| value | 数値 | 設定値 |

```
layer.counter.set(0, 0, 100)
```

### layer.counter.change(layer, slot, value, time)

カウンターの値をアニメーション付きで変更します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| value | 数値 | 目標値 |
| time | 数値 | 変化時間 (0で60) |

```
layer.counter.change(0, 0, 0, 120)
```

### layer.counter.add(layer, slot, value)

カウンターに加算します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| value | 数値 | 加算値 |

## ゲージ

### layer.counter.gauge.load(layer, slot, file, n1, n2)

ゲージ画像を読み込みます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| slot | 数値 | カウンタースロット |
| file | 文字列 | ゲージ画像 |
| n1 | 数値 | 分割数等 |
| n2 | 数値 | 分割数等 |
