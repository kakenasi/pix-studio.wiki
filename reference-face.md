# 顔ウィンドウ (フェイス)

立ち絵に重ねる顔差分などのフェイス画像表示を制御します。動画ファイルにも対応します。

## 新形式

### face.load(file, x, y, sx, sy)

フェイス画像を読み込んで表示します。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 画像ファイル名 |
| x | 数値(省略可) | X 座標 (省略時 0) |
| y | 数値(省略可) | Y 座標 (省略時 0) |
| sx | 数値(省略可) | 横拡大率 % (省略時 100) |
| sy | 数値(省略可) | 縦拡大率 % (省略時 100) |

```
face.load("face\\CE01X001F.png")
face.load("face\\CE01X001F.png", 76, 460)
face.load("face\\CE01X001F.png", 76, 460, 50, 50)
```

### face.load.paste(file, x, y)

読み込み済みフェイス画像に別の画像をペースト合成します。

```
face.load.paste("face\\CE01X001F_eye.png", 0, 0)
```

### face.filter.color(r, g, b)

カラーフィルタを適用します。値が小さいほどその色成分が減衰します。

```
face.filter.color(50, 50, 50)
```

## 旧形式

### face(file, x, y, sx, sy) / faceload(file, x, y, sx, sy)

`face.load` の旧名。空文字も許容します。

```
face("face\\CE01X001F.png")
```

## アニメーション

### faceanimation(name, loop)

フェイスのアニメーション名を切り替えます。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | アニメーション名 |
| loop | 数値(省略可) | ループフラグ (1 で有効) |

```
faceanimation("blink", 1)
```

### faceaddanimation(name, loop, delay)

フェイスにアニメーションを追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | アニメーション名 |
| loop | 数値(省略可) | ループフラグ |
| delay | 数値(省略可) | 遅延フレーム |

```
faceaddanimation("smile", 0, 0)
```

## スキン

### faceskin(name)

フェイスのスキン (差分) を切り替えます。コンフィグの `HVision` 設定で自動上書きされる場合があります (1=裸, 2=裸エプロン, 3=ボンデージ)。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | スキン名 |

```
faceskin("normal")
```
