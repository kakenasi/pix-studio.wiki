# カメラ

カメラの移動・ズーム・揺らしを「パス (時刻+値の連続データ)」形式で指定します。`(time, value, ...)` の組を可変個並べると、その経路で再生されます。

## 移動

### cameramovepass(type, time1, x1, y1, time2, x2, y2, ...)

カメラを指定経路で移動します。

| 引数 | 型 | 説明 |
|---|---|---|
| type | 数値 | 補間タイプ |
| time, x, y | 数値の三つ組 | 各キーフレーム (フレーム, X, Y) |

```
// 30フレームで (100, 0) → 30 フレームで (200, 50) へ移動
cameramovepass(0, 30, 100, 0, 30, 200, 50)
```

### cameraloopmovepass(type, time, x, y, ...)

`cameramovepass` のループ再生版。

```
cameraloopmovepass(0, 60, 100, 0, 60, -100, 0)
```

## ズーム

### camerazoompass(type, time, sx, sy, ...)

カメラズームを指定経路で変化させます。

| 引数 | 型 | 説明 |
|---|---|---|
| type | 数値 | 補間タイプ |
| time, sx, sy | 数値の三つ組 | (時間, 横倍率 %, 縦倍率 %) |

```
camerazoompass(0, 60, 150, 150)  // 60Fで 1.5倍へ
```

### cameraloopzoompass(type, time, sx, sy, ...)

`camerazoompass` のループ再生版。

## 角度

### cameraanglepass(type, time, angle, ...)

カメラ角度を指定経路で変化させます。

| 引数 | 型 | 説明 |
|---|---|---|
| type | 数値 | 補間タイプ |
| time, angle | 数値の二つ組 | (時間, 角度) |

```
cameraanglepass(0, 60, 15)  // 60F で +15度回転
```

### cameralooopanglepass(type, time, angle, ...)

`cameraanglepass` のループ再生版。

## 揺らし

### camerashake(time, speed, width, height)

カメラを揺らします (単発)。

| 引数 | 型 | 説明 |
|---|---|---|
| time | 数値 | 持続時間 (フレーム) |
| speed | 数値 | 揺らしスピード |
| width | 数値 | X 方向の幅 |
| height | 数値 | Y 方向の幅 |

```
camerashake(60, 4, 20, 20)
```

### cameraloopshake(time, speed, width, height)

カメラ揺らしのループ版。

```
cameraloopshake(60, 4, 10, 10)
```

## カメラ中心

### setcameracenter(x, y)

カメラの中心座標を変更します。

| 引数 | 型 | 説明 |
|---|---|---|
| x | 数値 | 中心 X |
| y | 数値 | 中心 Y |

```
setcameracenter(640, 360)
```
