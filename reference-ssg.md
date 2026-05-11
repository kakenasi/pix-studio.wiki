# SSG (新スタジア)

SSG 系コマンドはアイテム取得演出と SSG メニュー画面の制御を行います。

## SSG UI

### ssgstart(priority)

SSG UI を生成し優先度を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| priority | 数値 | レイヤー優先度オフセット |

```
ssgstart(0)
```

### ssgend()

SSG を閉じます。

### ssgcolor(r, g, b)

SSG の色を変更します。

| 引数 | 型 | 説明 |
|---|---|---|
| r | 数値 | R (0〜255) |
| g | 数値 | G (0〜255) |
| b | 数値 | B (0〜255) |

### ssgalpha(alpha)

SSG の不透明度を変更します。

| 引数 | 型 | 説明 |
|---|---|---|
| alpha | 数値 | 不透明度 % (0〜100) |

## SSG アイテム一覧

### ssgitemopen()

SSG アイテム一覧画面を開きます。

### ssgitemclose()

SSG アイテム一覧画面を閉じます。

### ssgitemrefresh()

SSG アイテム一覧表示を更新します。

### ssgitemreset()

グローバルアイテムをすべてクリアします。

```
ssgitemreset()
```

## アイテム追加・削除

### ssgitemadd(name)

アイテムを取得し、画面右側にアイテム取得演出を表示します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | アイテム名 |

```
ssgitemadd("KEY01")
```

### ssgitemadd2(name)

`ssgitemadd` と同様だが、画面中央に大型バナー演出を表示します。

```
ssgitemadd2("LEGENDARY_SWORD")
```

### ssgitemremove(name)

グローバルアイテムから削除します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | アイテム名 |

## アイテム使用時のジャンプ

### ssgitemgoto(name, label)

特定アイテム使用時のジャンプ先ラベルを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | アイテム名 |
| label | 文字列 | ジャンプ先ラベル |

```
ssgitemgoto("KEY01", "open_door_event")
```

### ssgdefaultitemgoto(label)

未割当アイテム使用時のデフォルトジャンプ先を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| label | 文字列 | デフォルトラベル |

## アイテムの有効/無効

### ssgitemenable(name) / ssgitemdisable(name)

アイテムを有効化/無効化します。

```
ssgitemenable("KEY01")
ssgitemdisable("KEY01")
```

## SSG 選択肢

### addssgselect(no, file1, file2)

SSG 用の選択肢ボタンを追加します。位置は自動で進められます。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | ボタン番号 |
| file1 | 文字列 | 通常時画像 |
| file2 | 文字列(省略可) | オーバー時画像 |

```
addssgselect(0, "ssg\\btn01.png", "ssg\\btn01_over.png")
```
