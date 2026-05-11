# ダイアログ

セーブ・ロード・終了などのシステム確認ダイアログの表示位置と画像を設定する XML タグ群です。

設定ファイル(主にダイアログ用の設定ファイル)内で記述します。`x` `y` は座標、`file` は画像ファイルです。

## `<quicksave>` — クイックセーブ確認

```
<quicksave x="640" y="360" file="dialog\\quicksave.png">
```

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | 数値 | X 座標 |
| `y` | 数値 | Y 座標 |
| `file` | 文字列 | 画像ファイル |

## `<save>` — セーブ確認

```
<save x="640" y="360" file="dialog\\save.png">
```

## `<quickload>` — クイックロード確認

```
<quickload x="640" y="360" file="dialog\\quickload.png">
```

## `<load>` — ロード確認

```
<load x="640" y="360" file="dialog\\load.png">
```

## `<exit>` — ゲーム終了確認

```
<exit x="640" y="360" file="dialog\\exit.png">
```

## `<systemmenu>` — システムメニュー

```
<systemmenu x="640" y="360" file="dialog\\systemmenu.png">
```

## `<title>` — タイトル復帰確認

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | 数値 | X 座標 |
| `y` | 数値 | Y 座標 |
| `file` | 文字列 | 画像ファイル |
| `label` | 文字列 | ジャンプ先ラベル |

```
<title x="640" y="360" file="dialog\\title.png" label="title">
```

## `<delete>` — セーブデータ削除確認

```
<delete x="640" y="360" file="dialog\\delete.png">
```

## `<overwrite>` — セーブデータ上書き確認

```
<overwrite x="640" y="360" file="dialog\\overwrite.png">
```

## `<sound>` — ダイアログ用効果音

ダイアログ操作時の SE を指定します。

| 属性 | 型 | 説明 |
|---|---|---|
| `open` | 文字列 | 表示時 SE |
| `close` | 文字列 | 閉じる時 SE |
| `click` | 文字列 | クリック時 SE |
| `over` | 文字列 | マウスオーバー SE |
| `cancel` | 文字列 | キャンセル SE |

```
<sound open="se\\dlg_open.ogg" close="se\\dlg_close.ogg" click="se\\dlg_click.ogg" over="se\\dlg_over.ogg" cancel="se\\dlg_cancel.ogg">
```
