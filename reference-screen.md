# スクリーン

画面全体のフェード・フラッシュ・揺らし・カラーフィルタ・移動・拡縮を制御します。

## 新形式 (推奨)

### screen.white() / screen.black()

画面を即座に白/黒にします。

### screen.white.in(time) / screen.white.out(time)

ホワイトイン (白から戻る) / ホワイトアウト (白くなる)。

| 引数 | 型 | 説明 |
|---|---|---|
| time | 数値 | フレーム数 |

```
screen.white.out(60)
```

### screen.black.in(time) / screen.black.out(time)

ブラックイン / ブラックアウト。`screen.blackin` `screen.blackout` も同義。

```
screen.black.out(60)
```

## 即時系 (レガシー)

### black() / blackin(speed) / blackout(speed)

旧形式の黒画面命令。`black` は即時黒、`blackin` / `blackout` は速度パラメータでフェードします。

| 引数 | 型 | 説明 |
|---|---|---|
| speed | 数値(省略可) | 速度パーセント (省略時 0.02f) |

### white() / whitein(speed) / whiteout(speed)

旧形式の白画面命令。

```
flash()
whitein(60)
```

### flash(speed)

短い白フラッシュ (`White()` + `WhiteIn(speed)`)。

| 引数 | 型 | 説明 |
|---|---|---|
| speed | 数値(省略可) | 速度 (省略時 0.05f) |

### shake(time)

画面を揺らします。

| 引数 | 型 | 説明 |
|---|---|---|
| time | 数値(省略可) | 揺らし時間 (省略時 60) |

```
shake(60)
```

## Gamma 系 (フレーム指定)

### screenwhitein(frames) / screenwhiteout(frames) / screenblackin(frames) / screenblackout(frames)

`pApp->Gamma(time, mode)` ベースのスクリーンフェード命令 (フレーム数で指定)。

| 引数 | 型 | 説明 |
|---|---|---|
| frames | 数値 | フレーム数 |

```
screenblackout(60)
```

### screenflash(frames)

即座に白くしてから指定フレーム数で元に戻すフラッシュ。

| 引数 | 型 | 説明 |
|---|---|---|
| frames | 数値 | フレーム数 |

```
screenflash(30)
```

### screenvibration(frames, power)

画面振動。

| 引数 | 型 | 説明 |
|---|---|---|
| frames | 数値 | 振動時間 (フレーム) |
| power | 数値 | 強度 |

```
screenvibration(60, 5)
```

## ミリ秒指定版

各上記命令の MS 版が用意されており、内部で `(ms/15)` フレームに変換されます。

- `screenwhiteinms(ms)` / `screenwhiteoutms(ms)`
- `screenblackinms(ms)` / `screenblackoutms(ms)`
- `screenflashms(ms)` / `screenvibrationms(ms, power)`

```
screenblackoutms(900)  // 900 ms ≒ 60F
```

## カラーフィルタ

### screencolor(r, g, b)

全画面にグローバルカラーフィルタを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| r | 数値 | R (0〜100) |
| g | 数値 | G (0〜100) |
| b | 数値 | B (0〜100) |

```
screencolor(50, 50, 100)  // 青みがかる
```

## スクリーンフィルタ (高度)

### screenfiltermono(layer, r, b, alpha)

モノクロフィルタをかけます。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| r | 数値 | R 成分 |
| b | 数値 | B 成分 |
| alpha | 数値(省略可) | 不透明度 % |

### screenfiltergauss(layer, size, alpha) / screenfiltergaussfast(layer, size, alpha)

ガウスぼかしを適用します。`fast` 版は高速処理。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| size | 数値 | ぼかしサイズ |
| alpha | 数値(省略可) | 不透明度 % |

```
screenfiltergauss(0, 20)
```

### screenfilterhsb(layer, r, g, b, sat, lum, alpha)

### screenfilterrgb(layer, r, g, b, sat, lum, alpha)

HSB / RGB カラーシフトフィルタを適用します (実装は内部的に共通)。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |
| r, g, b | 数値 | 色成分 (0〜100) |
| sat | 数値 | 彩度 (0〜100) |
| lum | 数値 | 輝度 (0〜100) |
| alpha | 数値(省略可) | 不透明度 % |

### screenfiltermotionblur(layer, size, alpha)

モーションブラーフィルタを適用します。

### screenfilterremove()

全スクリーンフィルタを削除します。

```
screenfilterremove()
```

## 位置・移動・拡縮

### screenposition(x, y)

画面表示位置をオフセットします。

| 引数 | 型 | 説明 |
|---|---|---|
| x | 数値 | X オフセット |
| y | 数値 | Y オフセット |

### screenmovepass(type, time, x, y, ...)

画面全体を `(time, x, y)` の経路で移動 (単発)。

| 引数 | 型 | 説明 |
|---|---|---|
| type | 数値 | 補間タイプ |
| time, x, y | 数値の三つ組 | 経路データ |

### screenzoompass(type, time, sx, sy, ...)

画面全体を `(time, scaleX%, scaleY%)` の経路でズーム (単発)。

```
screenzoompass(0, 60, 150, 150)
```

`screenloopmovepass` / `screenloopzoompass` も登録されていますが、現行ソースで対応 case が見当たらず実質ノーオペです。
