# ボタン

画像ボタンやスライダーの作成・表示・選択を行います。

ボタンを `button.image` などで登録した後、`button.get()` で選択を待ち、結果(押されたボタン番号)が `ChoiceName` 変数に格納されます。

## button.image(id, x, y, base, over)

画像ボタンを登録します。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | ボタン ID |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |
| base | 文字列 | 通常時画像 |
| over | 文字列 | マウスオーバー時画像 |

```
button.image(0, 100, 200, "btn\\start.png", "btn\\start_over.png")
button.image(1, 100, 300, "btn\\option.png", "btn\\option_over.png")
```

## button.get()

ボタン押下を待ちます。押されたボタンの ID が `ChoiceName` 変数に格納されます。

```
button.image(0, 100, 200, "btn\\a.png", "btn\\a_over.png")
button.image(1, 100, 300, "btn\\b.png", "btn\\b_over.png")
button.get()
if ChoiceName = 0 then goto choice_a
if ChoiceName = 1 then goto choice_b
```

## button.off(id)

指定 ID のボタンを無効化(押せなくする)します。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | ボタン ID |

```
button.off(2)
```

## button.fixed(id, flag)

ボタンを固定状態(常に押下状態の見た目)にします。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | ボタン ID |
| flag | 数値 | 0=通常, 1=固定 |

```
button.fixed(0, 1)
```

## button.active(id, flag) / button.area(id, flag)

ボタンを有効化/無効化します。`button.area` は同じ処理の別名です。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | ボタン ID |
| flag | 数値 | 0=無効, 1=有効 |

```
button.active(0, 1)
```

## button.mark(id, x, y, file)

ボタンに装飾マーク画像を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | ボタン ID |
| x | 数値 | マーク画像 X 座標 |
| y | 数値 | マーク画像 Y 座標 |
| file | 文字列 | マーク画像ファイル |

```
button.mark(0, 10, 10, "btn\\new.png")
```

## button.clip(x, y, w, h)

ボタンの当たり判定領域を矩形で制限します。

| 引数 | 型 | 説明 |
|---|---|---|
| x | 数値 | クリップ X |
| y | 数値 | クリップ Y |
| w | 数値 | 幅 |
| h | 数値 | 高さ |

## button.slider.vertical(bx, by, bfile, sx, sy, sfile, sofile)

縦スライダー UI を生成します。

| 引数 | 型 | 説明 |
|---|---|---|
| bx | 数値 | ベース X |
| by | 数値 | ベース Y |
| bfile | 文字列 | ベース画像 |
| sx | 数値 | バー初期 X |
| sy | 数値 | バー初期 Y |
| sfile | 文字列 | バー画像 |
| sofile | 文字列 | バーオーバー画像 |

```
button.slider.vertical(100, 50, "slider\\base.png", 105, 60, "slider\\bar.png", "slider\\bar_over.png")
```

## button.close()

登録済みのボタンを閉じて解放します。

```
button.close()
```
