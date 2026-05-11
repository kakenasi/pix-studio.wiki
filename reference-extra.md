# エクストラ

ギャラリー(CG モード)、シーンリプレイ(回想モード)、エキストラメニューに関する命令群です。

## ギャラリー

### gallery.data.add(thumb, file1, file2, ...)

ギャラリーに CG データを 1 エントリ追加します。最初の引数がサムネイル、以降が表示画像群です。

| 引数 | 型 | 説明 |
|---|---|---|
| thumb | 文字列 | サムネイル画像 |
| file1, file2, ... | 文字列 | 表示画像群 |

```
gallery.data.add("thumb\\cg001.png", "cg\\001.png", "cg\\001_b.png")
```

### gallery.data.part.add(thumb, file, x, y, ...)

パーツ単位で CG データを追加します。`(file, x, y)` の組を繰り返します。

| 引数 | 型 | 説明 |
|---|---|---|
| thumb | 文字列 | サムネイル画像 |
| file, x, y | 文字列, 数値, 数値 | パーツファイルと位置(3つ組を繰り返し) |

### gallery.data.reset()

ギャラリーデータをリセットします。

### gallery.open()

ギャラリー画面を開きます。

### gallery.close()

ギャラリー画面を閉じます。

## シーンリプレイ

### scenereplay.data.add(name, thumb)

シーンリプレイにシーンを追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | シーン名(再生時にラベルとして利用) |
| thumb | 文字列 | サムネイル画像 |

```
scenereplay.data.add("scene01", "thumb\\scene01.png")
```

### scenereplay.data.reset()

シーンリプレイデータをリセットします。

### scenereplay.open(label)

ラベル位置を起点にシーンリプレイを開始します。

| 引数 | 型 | 説明 |
|---|---|---|
| label | 識別子 | ラベル名 |

```
scenereplay.open(scene01_start)
```

### scenereplay.close()

シーンリプレイを閉じます。

### scene.skip.stop()

シーンスキップを無効化します。

## エキストラ画面

### extra.open()

エキストラメニュー (`extra`) を開きます。

```
extra.open()
```

### extra.close()

エキストラを閉じます (現状はプレースホルダ)。

### extra.gallery.category / extra.gallery.add / extra.scene.category / extra.scene.add

エキストラメニュー内のギャラリー・シーン情報を管理する命令群。現状の実装はプレースホルダで具体的な処理は行いません。
