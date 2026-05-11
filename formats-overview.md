# 素材フォーマット — 概要

pix-studio が読み込み可能な素材ファイルの一覧です。Windows 版は **DxLib** ベース、PSP/Android 版は専用の代替パスを持ちます。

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

## エンジン構造

### 画像読み込み

すべての画像は最終的に `CSurface` クラスが管理し、`LoadGraph()` (DxLib API) を呼び出します。
- 主要パス: `vs2017/src/graphic/CSurface.cpp`
- PNG 既定。乗算済みアルファ (`SetUsePremulAlphaConvertLoad(TRUE)`) で読み込まれます。
- 透過カラーは `(R=0, G=255, B=0)` がデフォルト (`SetTransColor(0, 255, 0)`)。

### 音声読み込み

- 主要パス: `vs2017/src/sound/CSound.cpp`
- 拡張子で圧縮タイプを自動判定:
  - `.ogg`, `.opus` → `DX_SOUNDDATATYPE_MEMPRESS` (メモリ展開、圧縮維持)
  - その他 → `DX_SOUNDDATATYPE_MEMNOPRESS` (メモリ展開、非圧縮)
- 3D サウンドにも対応 (`Set3DPositionSoundMem`)。

### スクリプト内の使用例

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
