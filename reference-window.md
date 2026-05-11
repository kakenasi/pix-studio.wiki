# ウィンドウ

メッセージウィンドウの開閉・読み込み・パーツ制御を行います。

## window.open()

メッセージウィンドウを開きます。テキスト表示時には自動で開くため、明示的に呼ぶ必要はありません。

```
window.open()
```

## window.close()

メッセージウィンドウを閉じます。再びテキストが表示されると自動で開きます。

```
window.close()
```

## window.load(name)

メッセージウィンドウの設定を切り替えます。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | ウィンドウ設定名 |

```
window.load("default")
```

## window.parts.load(slot, file, x, y)

ウィンドウに付属するパーツ画像(装飾・アイコン等)を読み込みます。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | パーツスロット (0〜7) |
| file | 文字列 | 画像ファイル名 |
| x | 数値 | ウィンドウからの相対 X 座標 |
| y | 数値 | ウィンドウからの相対 Y 座標 |

```
window.parts.load(0, "frame\\FRM_06C03.png", 10, 10)
```

## window.parts.release(slot)

読み込んだウィンドウパーツを解放します。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | パーツスロット (0〜7) |

```
window.parts.release(0)
```

## window.change(name)

メッセージウィンドウの設定を切り替えます (AutomaticWindowSwitching 有効時)。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | ウィンドウ設定名 |

```
window.change("narrow")
```
