# システム

ADV メニュー、メニュー切替、ダイアログ、ブックマーク、ランダム、タイトル/終了、スキップ、外部実行、システムダイアログ起動などのシステム系命令です。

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

### menu.change.top(name) / menu.change.bottom(name)

画面上下のメニューを切り替えます (AutomaticWindowSwitching 有効時)。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | メニュー名 |

```
menu.change.top("default")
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
```

### dialog.yesno(message)

YES/NO ダイアログを表示します。結果(YES=1, NO=0)は `ChoiceName` に格納されます。

```
dialog.yesno("セーブしますか？")
if ChoiceName = 1 then bookmark.save()
```

## ブックマーク (セーブ・ロード) - 新形式

### bookmark.load() / bookmark.save() / bookmark.select()

ブックマーク (セーブ/ロード) 関連の UI を開きます。

```
bookmark.load()
bookmark.save()
bookmark.select()
```

## システムダイアログ起動 (レガシー)

### loadsystem()

ロードダイアログを開きます (スクリーンショット付き)。

```
loadsystem()
```

### savesystem()

セーブダイアログを開きます (スクリーンショット付き)。

```
savesystem()
```

### qloadsystem()

クイックセーブスロットを読み込みます。

```
qloadsystem()
```

### autoloadsystem()

オートセーブスロットを読み込みます。

```
autoloadsystem()
```

### configsystem()

コンフィグ画面を開きます。

```
configsystem()
```

## ランダム

### random.get(min, range)

`min` から `min + range - 1` の整数乱数を `ChoiceName` に格納します。

| 引数 | 型 | 説明 |
|---|---|---|
| min | 数値 | 最小値 |
| range | 数値 | 範囲幅 |

```
random.get(1, 100)
```

### random.seed(seed)

乱数のシードを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| seed | 数値 | シード値 |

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

### reset()

タイトル画面に戻ります (`TITLE` ラベルへジャンプ)。

```
reset()
```

### quit()

ゲームを即時終了します。

```
quit()
```

### playend()

プレイ終了処理を実行します。

```
playend()
```

## ブラウザ起動

### www(url)

外部ブラウザで URL を開きます。

| 引数 | 型 | 説明 |
|---|---|---|
| url | 文字列 | URL |

```
www("https://example.com")
```

## 外部アプリ実行

### exec(file)

YES/NO ダイアログ確認後、外部アプリを起動します。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 実行ファイルパス |

```
exec("readme.txt")
```

## スキップ

### skip.on() / skip.off()

スキップモードを開始 / 停止します(現状実装は予約のみ)。

## コンフィグ取得

### getuserconfig(var)

ユーザーがコンフィグ画面で設定したカスタム値 (`UserData01`) を変数に格納します。

| 引数 | 型 | 説明 |
|---|---|---|
| var | 識別子 | 格納先変数 |

```
getuserconfig(my_config)
```

## シーンリプレイ起動

### scenereplaysystem()

シーンリプレイモードに切り替えてシーンリプレイシステムを生成します。

```
scenereplaysystem()
```
