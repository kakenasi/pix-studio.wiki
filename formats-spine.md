# Spine アニメーション

pix-studio は [Spine](http://esotericsoftware.com) スケルトンアニメーションに対応しています。立ち絵・キャラクターアニメ・口パク・リップシンク等に使用できます。

## 必要ファイル

Spine プロジェクトをエクスポートすると以下 3 種類のファイルが生成されます。pix-studio はこのセットを読み込みます。

| 拡張子 | 用途 | 必須 |
|---|---|---|
| `.atlas` | テクスチャアトラス定義 (テキスト) | ★ 必須 |
| `.json` | スケルトンデータ (JSON テキスト) | ★ どちらか |
| `.skel` | スケルトンデータ (バイナリ) | ★ どちらか |
| `.png` | アトラステクスチャ画像 | ★ 必須 (`.atlas` から参照) |

### ファイル名規約

ファイル名のベースを共通にします (例: `heroine.atlas` / `heroine.json` / `heroine.png`)。

レイヤーロード命令には `.atlas` ファイルを指定すると、内部で対応する `.json` (または `.skel`) と `.png` を読み込みます。

## 既定スキン

ロード時に **`"normal"`** という名前のスキンが既定でセットされます。このため、Spine プロジェクトで `normal` スキンを定義してください。

スキンの切替は `layerskin(layer, name)` を使用します。

## スクリプトからの利用

```
// Spine スケルトンを読み込み
layerload(0, "character\\heroine.atlas", 0, 0)

// アニメーション再生
layeranimation(0, "walk", 1)

// アニメーション追加 (キュー)
layeraddanimation(0, "idle", 1, 0)

// スキン切替
layerskin(0, "naked")

// 再生速度
layerplayspeed(0, 200)  // 2倍速
```

| 命令 | 用途 |
|---|---|
| `layerload(layer, file.atlas, ...)` | Spine スケルトン読み込み |
| `layeranimation(layer, name, loop)` | アニメーション切替 |
| `layeraddanimation(layer, name, loop, delay)` | アニメ追加 |
| `layerskin(layer, name)` | スキン切替 |
| `layerplayspeed(layer, speed)` | 再生速度 (%) |

## 制限事項

| 項目 | 制限 |
|---|---|
| 対応 Spine バージョン | Spine Editor 3.7 系で出力 |
| ファイル名 | 半角英数字推奨 |
| アニメーショントラック数 | 最大 5 |
| 既定スキン名 | `normal` (必須) |

## ライセンス

Spine ランタイムは Esoteric Software の **Spine Runtimes Software License** に従います。商用利用には Spine の Editor ライセンスが必要です。

詳細: https://esotericsoftware.com/spine-purchase

## ファイル配置の慣例

| 用途 | フォルダ |
|---|---|
| キャラ立ち絵 | `character\<キャラ名>\` |
| エフェクト | `effect\spine\` |

例:
```
data/character/heroine/heroine.atlas
data/character/heroine/heroine.json
data/character/heroine/heroine.png
```
