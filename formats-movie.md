# 動画フォーマット

pix-studio が再生可能な動画形式を解説します。

## 対応形式

| 拡張子 | 形式 | 推奨度 | 備考 |
|---|---|---|---|
| `.ogv` | Ogg Theora Video | ★★★ | ライセンスフリー / 音声含む |
| `.mpg` | MPEG-1 / MPEG-2 | ★★ | レガシー対応 |

> **OGV を推奨**。音声トラックも同時再生されます。

## アルファチャネル付き動画

ファイル名に `(a)` を含めると、**動画の右側半分をアルファチャネル** として扱うモードが有効になります。

例: `op_movie(a).ogv` の場合
- 左半分: RGB (描画される画像)
- 右半分: アルファマスク (グレースケール)

これにより、透過部分を持つキャラ動画・エフェクト動画を扱えます。

## 動画再生命令

```
// 通常動画 (スキップ可)
layer.movie.play(0, "movie\\op.ogv", 0, 0)

// キャンセル不可動画 (ロゴ等)
layer.movie.play.nocancel(0, "movie\\logo.ogv", 0, 0)

// 旧形式
movie("movie\\op.ogv")
```

### 動画レイヤーの停止

レイヤーを解放すれば動画も停止します。

```
layer.release(0)
```

## 音声

OGV ファイル内の音声トラックも自動的に再生され、BGM ボリュームに連動します。

## ファイル配置の慣例

| 用途 | フォルダ | 例 |
|---|---|---|
| オープニング | `movie\` | `movie\\op.ogv` |
| エンディング | `movie\` | `movie\\ed.ogv` |
| ロゴ | `movie\` | `movie\\logo.ogv` |
| イベント | `movie\event\` | `movie\\event\\ev01.ogv` |

## OGV ファイル作成のヒント

外部ツールでの OGV エンコード例 (FFmpeg):

```
ffmpeg -i input.mp4 -c:v libtheora -c:a libvorbis -q:v 7 -q:a 5 output.ogv
```

- `-q:v 7` 程度で十分な画質
- 音声 (libvorbis) は OGG Vorbis として埋め込まれる
- ループ再生する動画は最初と最後を滑らかにつなぐと自然
