# Spine アニメーション

pix-studio は [Spine](http://esotericsoftware.com) スケルトンアニメーションを統合しています。立ち絵・キャラクターアニメ・口パク・リップシンク等に使用できます。

**実装**: `vs2017/src/graphic/Spine/cspine.cpp` (`CSpine` クラス)
**ランタイム**: spine-c (Esoteric Software 公式 C ランタイム)
**バージョン**: spine-runtimes 3.7-beta / master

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

`CSpine::Load(filename)` は引数として `.atlas` ファイルパスを受け取り、内部で `.atlas` → `.json` 拡張子を置換してスケルトンを読み込みます。

```cpp
string skeletonFile = filename;
CStringScanner::Replace(skeletonFile, ".atlas", ".json", false);
```

## 読み込み API

```cpp
CSpine* spine = new CSpine();
spine->Load("character\\heroine.atlas", 1.0f);  // .atlas + .json + .png
```

### 個別ロード

```cpp
spine->LoadAtlas("character\\heroine.atlas");
spine->LoadSkeleton("character\\heroine.json", 1.0f);  // または .skel
```

## 既定スキン

ロード時に **`"normal"`** という名前のスキンが既定でセットされます。

```cpp
spSkeleton_setSkinByName(skeleton, "normal");
```

このため、Spine プロジェクトで `normal` スキンを定義してください。

### スキン切替

```cpp
spine->SetSkin("naked");
```

## アニメーション

### アニメーション再生

```cpp
spine->SetAnimation("walk", 0, 1);  // track=0, loop=1
```

### アニメーション追加 (キュー)

```cpp
spine->AddAnimation("attack", 0.5f, 0, 0);  // delay=0.5, track=0, loop=0
```

### アニメーションミックス

```cpp
spine->MixAnimation("idle", 0.4f);  // mix=0.4f
```

### スピード調整

```cpp
spine->SetAnimationSpeed(2.0f);  // 2倍速
```

## 描画

```cpp
spine->Update(deltaTime);
spine->Draw(time, x, y, alpha, scaleX, scaleY, angle, mode);
```

## スクリプトからの利用

[レイヤー (旧コマンド)](reference-legacy) の `layeranimation` 系を経由してアニメーション制御できます。

```
layerload(0, "character\\heroine.atlas", 0, 0)
layeranimation(0, "walk", 1)
layeraddanimation(0, "idle", 1, 0)
layerskin(0, "normal")
```

| 命令 | 用途 |
|---|---|
| `layerload(layer, file.atlas, ...)` | Spine スケルトン読み込み |
| `layeranimation(layer, name, loop)` | アニメーション切替 |
| `layeraddanimation(layer, name, loop, delay)` | アニメ追加 |
| `layerskin(layer, name)` | スキン切替 |
| `layerplayspeed(layer, speed)` | 再生速度 (%) |

## 当たり判定 (Bounding Box)

```cpp
spine->aabbContainsPoint(x, y);              // 点の包含判定
spine->aabbIntersectsSegment(x1, y1, x2, y2); // 線分との交差判定
spine->aabbIntersectsSegment(otherSpine);     // 他のスケルトンとの交差判定
```

## 制限事項

| 項目 | 制限 |
|---|---|
| Spine バージョン | 3.7-beta / master (Spine Editor 3.7 系で出力) |
| ファイル名 | 半角英数字推奨 |
| アニメーショントラック | 5 (`animationName[5]`) |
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
