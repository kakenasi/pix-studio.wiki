# エクストラ

ギャラリー(CG モード)、シーンリプレイ(回想モード)、エキストラメニューに関する命令群です。新形式と旧形式 (連続文字列で登録するスタイル) があります。

## 新形式ギャラリー

### gallery.data.add(thumb, file1, file2, ...)

CG データを 1 エントリ追加します。最初の引数がサムネイル、以降が表示画像群。

```
gallery.data.add("thumb\\cg001.png", "cg\\001.png", "cg\\001_b.png")
```

### gallery.data.part.add(thumb, file, x, y, ...)

パーツ単位で CG データを追加します (3 つ組を繰り返し)。

### gallery.data.reset() / gallery.open() / gallery.close()

ギャラリーデータをリセット、画面を開閉します。

## 旧形式ギャラリー

### galleryopen() / galleryclose()

旧形式のギャラリー画面開閉。`gallery.open()` `gallery.close()` と同じ動作。

```
galleryopen()
galleryclose()
```

### gallerysystem()

最古のギャラリーシステムを開きます (`CGallerySystem` を生成)。

### resetgallerydata()

ギャラリーデータをリセットしてポジションを 0 に戻します。

### addgallerydata(file1, file2, ...)

現在のギャラリー位置に画像を追加し、ポジションを進めます。

```
addgallerydata("cg\\001.png", "cg\\001_b.png", "cg\\001_c.png")
```

### setgallerydataall(file1, file2, ...)

連続文字列を 0 から順にギャラリー登録します。

### setgallerydata(no, file1, file2, ...)

指定インデックスから順に登録 (既存データはクリア)。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | 開始インデックス |
| file1, file2, ... | 文字列 | 画像ファイル群 |

## 新形式シーンリプレイ

### scenereplay.data.add(name, thumb)

シーンを追加します。

### scenereplay.data.reset() / scenereplay.open(label) / scenereplay.close()

リセット、開く、閉じる。

```
scenereplay.data.add("scene01", "thumb\\scene01.png")
scenereplay.open(scene01_start)
```

## 旧形式シーンリプレイ

### sceneopen(label) / sceneclose()

旧形式のシーンリプレイ開閉。

### resetscenedata() / addscenedata(name, thumb)

リセット / 追加。

```
resetscenedata()
addscenedata("scene01", "thumb\\scene01.png")
addscenedata("scene02", "thumb\\scene02.png")
```

### setscenereplaydataall((name, thumb), (name, thumb), ...)

連続ペアでシーンデータを一括登録。

```
setscenereplaydataall("scene01", "thumb\\01.png", "scene02", "thumb\\02.png")
```

## シーン管理

### scene(name)

現在のシーン名を設定し、グローバルフラグに保存します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | シーン名 |

```
scene("ch01_morning")
```

### scenetitle(text)

セーブタイトルを設定します。空文字でない場合はインフォメーション表示 + オートセーブを実行します。

| 引数 | 型 | 説明 |
|---|---|---|
| text | 文字列 | シーンタイトル |

```
scenetitle("第1章 出会い")
```

### sceneend()

シーンリプレイ中なら抜け、それ以外はセーブタイトルをクリアします。

```
sceneend()
```

### getscenereplay(var)

シーンリプレイモード中なら `var=1`、それ以外は `var=0` を格納します。

```
getscenereplay(is_replay)
if is_replay = 1 then goto replay_mode
```

### scene.skip.stop()

シーンスキップを無効化します。

## エキストラ画面

### extra.open() / extra.close()

エキストラメニュー画面の開閉。

```
extra.open()
```

### extra.gallery.category / extra.gallery.add / extra.scene.category / extra.scene.add

エキストラ画面内のギャラリー・シーン情報管理 (現バージョンでは未実装)。
