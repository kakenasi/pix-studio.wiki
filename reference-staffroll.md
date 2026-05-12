# スタッフロール

エンドロール表示の制御を行います。`staffroll.open()` で開始し、名前・カテゴリ・画像・スペーサーを追加して、`staffroll.close()` で終了します。

## 開始・終了

### staffroll.open()

スタッフロールを開始します(省略可能 — 最初の追加命令で自動的に開始されます)。

```
staffroll.open()
```

### staffroll.close()

スタッフロールを終了します。

```
staffroll.close()
```

## カテゴリ

### staffroll.category.text(name)

カテゴリ見出し(テキスト)を追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | カテゴリ名 |

```
staffroll.category.text("Scenario")
```

**表示例 (カテゴリテキスト + スペーサー)**
![staffroll.category.text の表示例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/img_5b3e2de11070d-e1530801665704.png)

### staffroll.category.image(file)

カテゴリ画像を追加します。中央寄せで表示されます。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | カテゴリ画像 |

```
staffroll.category.image("staffroll\\cat_scenario.png")
```

**表示例 (画像ベースのスタッフロール)**
![staffroll.category.image の表示例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/img_5b3e349f78eec-e1530803394363.png)

## 名前

### staffroll.name.text(role, name)

役職とスタッフ名を 1 行追加します。`name` のみの呼び出しもできます。

| 引数 | 型 | 説明 |
|---|---|---|
| role | 文字列(省略可) | 役職 |
| name | 文字列 | 名前 |

```
staffroll.name.text("Scenario", "山田 太郎")
staffroll.name.text("名前のみの表示")
```

**表示例**
![staffroll.name.text の表示例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/img_5b3e299334a6a-e1530800581834.png)

### staffroll.name.text.center(name)

名前を中央寄せで表示します。

```
staffroll.name.text.center("中央寄せの名前")
```

### staffroll.name.image(file1, file2)

画像で名前(または役職 + 名前)を追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| file1 | 文字列 | 1 枚目の画像 |
| file2 | 文字列(省略可) | 2 枚目の画像 |

```
staffroll.name.image("staffroll\\name01.png", "staffroll\\name01_role.png")
```

### staffroll.name.image.center(file)

画像名前を中央寄せで表示します。

```
staffroll.name.image.center("staffroll\\name_center.png")
```

## 画像

### staffroll.image(file, x, y, ?, speed, scale, alpha)

スタッフロール内に任意の画像を追加します。Y 座標は画面下からの相対値です。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 画像ファイル |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標(画面下からの相対) |
| (3) | 数値 | (用途未文書化) |
| speed | 数値 | 移動速度 (0で1) |
| scale | 数値 | 拡大率 (0で1、それ以外/100) |
| alpha | 数値 | 不透明度 (0で1、それ以外/100) |

**表示例 (イベント画像をスタッフロール内に挿入)**
![staffroll.image の表示例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/img_5b3e4e3207faa-e1530809937785.png)

## スペーサー

### staffroll.spacer(size)

行間のスペースを追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| size | 数値 | スペース量 |

```
staffroll.spacer(100)
```

## フォント設定

### staffroll.text.size(size)

通常テキストのフォントサイズを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| size | 数値 | フォントサイズ |

### staffroll.text.official.size(size)

役職テキストのフォントサイズを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| size | 数値 | フォントサイズ |

### staffroll.text.color(r, g, b)

テキスト色を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| r | 数値 | R (0〜255) |
| g | 数値 | G (0〜255) |
| b | 数値 | B (0〜255) |

### staffroll.text.color.edge(r, g, b)

テキストの縁取り色を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| r | 数値 | R (0〜255) |
| g | 数値 | G (0〜255) |
| b | 数値 | B (0〜255) |
