# 素材フォーマット — 概要

pix-studio が読み込み可能な素材ファイルの一覧です。

| 種別 | 主形式 | 解説 |
|---|---|---|
| 画像 | **PNG** / JPG / BMP / TGA / DDS / GIF | [画像](formats-image) |
| 動画 | **OGV** (Ogg Theora) / MPG | [動画](formats-movie) |
| 音声 | **OGG Vorbis** / OPUS (圧縮) / WAV (非圧縮) | [音声](formats-audio) |
| アニメーション | Spine (`.atlas` + `.json` / `.skel`) | [Spine](formats-spine) |
| アニメーション | SpriteStudio (`.ssa` / `.ssax` / `.sss` / `.sssx` / `.ssf`) | [SpriteStudio](formats-spritestudio) |

## 推奨フォーマット

| 用途 | 推奨 | 理由 |
|---|---|---|
| 背景・立ち絵・UI | PNG (RGBA) | 透過対応・可逆圧縮 |
| 動画 | OGV (Ogg Theora) | 音声と共に再生可能、ライセンスフリー |
| BGM | OGG Vorbis | ループポイント (loopin/loopout) 指定可、圧縮 |
| ボイス | OGG Vorbis | 圧縮、軽量 |
| 効果音 (SE) | OGG Vorbis | 圧縮 |
| 短い SE (重複再生) | WAV 等の非圧縮 | デコード負荷が無く同時多発再生に強い |
| キャラアニメ | Spine | スケルトン+メッシュ、3D 連携可 |
| エフェクト | SpriteStudio | 軽量、汎用 |

## スクリプト内の使用例

```
// 画像
layer.load(0, "bg\\school.png", 0, 0)

// 動画
layer.movie.play(0, "movie\\op.ogv", 0, 0)

// BGM
bgm.play("bgm\\theme.ogg", 0, 0)

// SE
se.play(0, "se\\click.ogg", 1)

// ボイス
voice.play(0, "voice\\ch01_001.ogg")
```

詳細は各ページを参照してください。
