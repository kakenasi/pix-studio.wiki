# DLC

DLC (追加コンテンツ) 関連の命令群です。

## ヌードモード

### nudemode.on(logo, x, y)

ヌードパッチを有効化し、ロゴを表示します。

| 引数 | 型 | 説明 |
|---|---|---|
| logo | 文字列 | ロゴ画像ファイル |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

```
nudemode.on("dlc\\nude_logo.png", 100, 100)
```

### nudemode.set(file1, file2)

ヌードモード用のファイル置換を登録します。

| 引数 | 型 | 説明 |
|---|---|---|
| file1 | 文字列 | 元ファイル |
| file2 | 文字列 | 置換先ファイル |

```
nudemode.set("ch\\heroine_a.png", "ch\\heroine_a_nude.png")
```

## ウォーターガン

### watergun.on()

ウォーターガンモードを有効化します。スコープ画像が `dlc\\dlc002\\scope.png` で表示されます。

```
watergun.on()
```
