# ボタン

画像ボタン・テキストボタン・スライダー・選択肢ボタンの作成と表示・選択を行います。

ボタンを登録した後、`button.get()` / `select.wait()` / `getbutton(var)` などで選択を待ち、押されたボタン ID が変数に格納されます。

## 新形式

### button.image(id, x, y, base, over)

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
```

### button.get()

ボタン押下を待ちます。押された ID は `ChoiceName` 変数に格納されます。

### button.off(id) — id を無効化
### button.fixed(id, flag) — id を固定表示
### button.active(id, flag) / button.area(id, flag) — id を有効/無効切替
### button.mark(id, x, y, file) — マーク画像追加
### button.clip(x, y, w, h) — 矩形クリップ
### button.slider.vertical(...) — 縦スライダー
### button.close() — ボタンを閉じて解放

詳細は前バージョンの記述を参照してください。

## 旧形式 (グラフィカル選択肢)

### setbutton(no, x, y, file1, file2) / addbutton(no, x, y, file1, file2)

`button.image` の旧名。`setbutton` と `addbutton` は同じ実装で、グラフィックボタンを追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | ボタン番号 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |
| file1 | 文字列 | 通常時画像 |
| file2 | 文字列(省略可) | オーバー時画像 |

```
addbutton(0, 100, 200, "btn\\a.png", "btn\\a_over.png")
addbutton(1, 100, 300, "btn\\b.png", "btn\\b_over.png")
```

### adddisablebutton(no, x, y, file1, file2)

無効状態のグラフィックボタンを追加します。

### setbuttonposition(no, x, y)

既存ボタンの位置を変更します。

```
setbuttonposition(0, 150, 250)
```

### getbuttonposition(no, varX, varY)

ボタンの現在位置を 2 つの変数に格納します。

```
getbuttonposition(0, x, y)
```

### getbutton(var) / getselect(var)

選択を開始し、ボタン押下を待機。結果を変数に格納します。

```
getbutton(choice)
if choice = 0 then goto opt_a
```

### getbuttonrealtime(var)

待機せずに即座に現在のボタン選択状態を取得します。

### select(var, text1, text2, ...)

テキスト選択肢を即座に追加して選択待ちに入ります。

| 引数 | 型 | 説明 |
|---|---|---|
| var | 識別子 | 結果格納変数 |
| text1, text2, ... | 文字列 | 選択肢テキスト (可変個) |

```
select(choice, "はい", "いいえ", "わからない")
if choice = 0 then goto yes
```

### buttonselect(var)

選択待機モードに入ります (ボタン登録は事前に行っておく)。

```
addbutton(0, 100, 200, "btn1.png", "btn1_over.png")
addbutton(1, 100, 300, "btn2.png", "btn2_over.png")
buttonselect(choice)
```

### getbuttonselect(var)

待機せずに即座に現在の選択 ID を取得します。

### clearbutton()

すべてのボタン情報をクリアします。

```
clearbutton()
```

## テキスト選択肢追加

### addtextselect(no, text1, text2)

テキスト型の選択肢を 1 つ追加します (位置は自動)。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | ボタン番号 |
| text1 | 文字列 | 表示テキスト |
| text2 | 文字列(省略可) | ホバー時テキスト |

```
addtextselect(0, "はい", "はい")
addtextselect(1, "いいえ", "いいえ")
```

## ボタン装飾 (説明・タイトル・マーク)

### addbuttondesc(no, x, y, desc)

ボタンに説明テキストを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | ボタン番号 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |
| desc | 文字列 | 説明テキスト |

### addbuttondesctitle(no, x, y, title)

ボタンの説明タイトルを設定。

### addbuttondescbg(no, x, y, file)

ボタンの説明背景画像を設定。

### addbuttontitle(no, x, y, title)

ボタンのタイトル文字列を設定。

### addbuttonmark(no, x, y, file)

ボタンにマーク画像を設定。

```
addbutton(0, 100, 200, "btn.png", "btn_over.png")
addbuttondesc(0, 200, 200, "クリックでスタート")
addbuttontitle(0, 100, 150, "Start")
```

## アイコンセレクト

### select_icon_init()

アイコンセレクトを初期化 (全アイコンを解放) します。

### select_icon_add(id, file, text)

アイコンを追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | アイコン ID |
| file | 文字列 | アイコン画像 |
| text | 文字列 | テキスト |

```
select_icon_init()
select_icon_add(0, "icon\\a.png", "アイテムA")
select_icon_add(1, "icon\\b.png", "アイテムB")
```

## スライダー

### button.slider.vertical(bx, by, bfile, sx, sy, sfile, sofile)

縦スライダー UI を生成します。詳細は前述の記述を参照。
