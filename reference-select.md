# 選択肢

シナリオ中のテキスト選択肢を表示します。

## select.text(no, text1, text2, x, y)

選択肢を 1 つ追加します。複数回呼ぶと選択肢が増えます。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | 選択肢番号(0 から) |
| text1 | 文字列 | 表示テキスト 1 (通常表示用) |
| text2 | 文字列 | 表示テキスト 2 (選択中表示用など) |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

```
select.text(0, "名前入力", "名前入力", 320, 200)
select.text(1, "ランダム", "ランダム", 320, 250)
select.text(2, "その他", "その他", 320, 300)
```

## select.wait()

選択されるまで待機します。選択されたインデックスは `ChoiceName` 変数に格納されます。`sel = select.wait()` のように戻り値として受けることもできます。

```
select.text(0, "はい", "はい", 320, 200)
select.text(1, "いいえ", "いいえ", 320, 250)
select.wait()

if ChoiceName = 0 then goto yes_label
if ChoiceName = 1 then goto no_label
```

選択待機中はスキップ/オートが自動的に一時停止されます。
