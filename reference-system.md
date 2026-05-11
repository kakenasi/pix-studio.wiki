# システム

ADV メニュー、メニュー切替、ダイアログ、ブックマーク、ランダム、タイトル/終了、スキップ、外部実行などのシステム系命令です。

## ADV メニュー

### adv.menu.on()

ADV メニュー(画面上下の操作 UI)を有効にします。

```
bgm.fadeout(120)
wait.frame(60)
adv.menu.on()
```

### adv.menu.off()

ADV メニューを無効にします。

```
label title
adv.menu.off()
```

### menu.change.top(name)

画面上部のメニューを切り替えます (AutomaticWindowSwitching 有効時)。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | メニュー名 |

```
menu.change.top("default")
```

### menu.change.bottom(name)

画面下部のメニューを切り替えます。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | メニュー名 |

```
menu.change.bottom("default")
```

## ダイアログ

### dialog.input.text(message, default, maxlen)

文字入力ダイアログを表示します。入力結果は `ChoiceName` 変数に格納されます。

| 引数 | 型 | 説明 |
|---|---|---|
| message | 文字列 | ダイアログのメッセージ |
| default | 文字列 | 初期入力値 |
| maxlen | 数値 | 最大文字数 |

```
dialog.input.text("名前を入力してください", "", 16)
// 結果は ChoiceName に格納される
```

### dialog.yesno(message)

YES/NO ダイアログを表示します。結果(YES=1, NO=0)は `ChoiceName` に格納されます。

| 引数 | 型 | 説明 |
|---|---|---|
| message | 文字列 | 問い合わせメッセージ |

```
dialog.yesno("セーブしますか？")
if ChoiceName = 1 then bookmark.save()
```

## ブックマーク (セーブ・ロード)

### bookmark.load()

ロード画面を開きます。

```
bookmark.load()
```

### bookmark.save()

セーブデータを記録してセーブ画面を開きます。

```
bookmark.save()
```

### bookmark.select()

ブックマーク選択画面を開きます。

```
bookmark.select()
```

## ランダム

### random.get(min, range)

`min` から `min + range - 1` の整数乱数を取得し、`ChoiceName` 変数に格納します。

| 引数 | 型 | 説明 |
|---|---|---|
| min | 数値 | 最小値 |
| range | 数値 | 範囲幅 |

```
random.get(1, 100)
// ChoiceName に 1〜100 の乱数が入る
```

### random.seed(seed)

乱数のシードを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| seed | 数値 | シード値 |

```
random.seed(12345)
```

## タイトル・終了

### system.title()

タイトルに戻る確認ダイアログを表示します。

```
system.title()
```

### system.quit()

ゲーム終了確認ダイアログを表示します。

```
system.quit()
```

## スキップ

### skip.on() / skip.off()

スキップモードを開始 / 停止します(現状実装は予約のみ)。

## 外部アプリ実行

### exec(file)

YES/NO ダイアログ確認後に外部アプリを起動します。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 実行ファイルパス |

```
exec("readme.txt")
```
