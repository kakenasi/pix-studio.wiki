# ミッション

ミッション選択用のグラフィックボタンを追加します。

## addmission(no, x, y, file1, file2)

ミッション選択肢を追加します (`button.image` の SELECTTYPE_MISSION 版)。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | ボタン番号 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |
| file1 | 文字列 | 通常時画像 |
| file2 | 文字列 | オーバー時画像 |

```
addmission(0, 100, 200, "mission\\m01.png", "mission\\m01_over.png")
addmission(1, 100, 300, "mission\\m02.png", "mission\\m02_over.png")
```

## adddisablemission(no, x, y, file1, file2)

無効状態のミッション選択肢を追加します。

```
adddisablemission(2, 100, 400, "mission\\m03_disabled.png", "mission\\m03_disabled.png")
```

## missionselectstart()

ミッション選択開始のマーカー (現バージョンでは未実装)。
