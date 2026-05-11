# 背景 / CG

`bg` / `cg` は背景画像・1 枚絵 (CG) の専用ロード命令です。`layer.load` よりも高レベルで、専用のレイヤーに自動配置され、フェード・ウェイトを自動制御します。

## bg(file, x, y, sx, sy)

背景画像を読み込みます。既存背景はフェードアウト → 新画像を表示。ウェイト時間も自動的に消化されます。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 画像ファイル名 |
| x | 数値(省略可) | X 座標 |
| y | 数値(省略可) | Y 座標 |
| sx | 数値(省略可) | 横拡大率 % |
| sy | 数値(省略可) | 縦拡大率 % |

```
bg("bg\\school_morning.png")
```

## bgfast(file, x, y, sx, sy)

`bg` と同じだがウェイトを取らない高速版。

```
bgfast("bg\\school_morning.png")
```

## setbgeffecttime(frames)

`bg` / `bgfast` 切替時のフェード時間を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| frames | 数値 | フレーム数 |

## setbgwaittime(frames)

`bg` 実行後の自動ウェイト時間を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| frames | 数値 | フレーム数 |

## setbglayer(layer)

`bg` が使用するレイヤー番号を変更します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 |

```
setbglayer(0)
```

## cg(file, x, y, sx, sy)

CG (1 枚絵) を読み込みます。`bg` の CG 用バージョンで、4:3 モードでの自動スケーリングに対応します。

```
cg("cg\\ev_001.png")
```

## cgfast(file, x, y, sx, sy)

`cg` のウェイトなし版。

## setcgeffecttime(frames) / setcgwaittime(frames) / setcglayer(layer)

`bg` 系と同様に CG レイヤーの効果時間・ウェイト時間・対象レイヤーを設定します。

```
setcglayer(1)
setcgeffecttime(30)
```
