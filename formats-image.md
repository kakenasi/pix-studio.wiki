# 画像フォーマット

pix-studio が読み込み可能な静止画像形式を解説します。

**実装**: `vs2017/src/graphic/CSurface.cpp::Load()`
**根幹 API**: DxLib `LoadGraph()`

## 対応形式

| 拡張子 | 形式 | 推奨度 | 備考 |
|---|---|---|---|
| `.png` | Portable Network Graphics | ★★★ | 既定 / アルファ対応 / 可逆圧縮 |
| `.jpg` / `.jpeg` | JPEG | ★★ | アルファ非対応 / 不可逆圧縮 / 大画像で軽量 |
| `.bmp` | Bitmap | ★ | 非圧縮 / 容量大 |
| `.tga` | Targa | ★★ | アルファ対応 / 軽量 |
| `.dds` | DirectDraw Surface | ★★ | GPU 圧縮 / VRAM 効率良 |
| `.gif` | GIF (静止のみ) | ★ | 256色制限 |

> DxLib の `LoadGraph()` がサポートする形式が読み込み可能です。pix-studio のシナリオは **PNG** を前提に作成されています。

## アルファチャネル

- PNG (RGBA), TGA (32-bit), DDS (DXT5 等) — アルファ完全対応
- JPG, BMP, GIF — アルファ非対応

### 乗算済みアルファ

エンジンは **乗算済みアルファ** (Premultiplied Alpha) で画像を読み込みます。

```cpp
SetUsePremulAlphaConvertLoad(TRUE);
nHandle[0] = LoadGraph(fullpath.c_str());
```

通常のストレート α 画像も自動変換されます。

### カラーキー

`(R=0, G=255, B=0)` (純緑) が透過色として登録されますが、`SetUseTransColor(FALSE)` で無効化されており、α チャネルを優先します。

### ファイル名に `(a)` を含む場合

`(a)` を含むファイル名は **動画の右側半分をアルファチャネルとして扱う** モードに切り替わります (`SetMovieRightImageAlphaFlag(true)`)。動画 + アルファ用途で使用します。

## 画像読み込みのスクリプト命令

| 命令 | 用途 |
|---|---|
| `layer.load(layer, file, x, y, sx, sy, angle)` | レイヤーに画像を読み込み |
| `layer.paste(layer, file, x, y, alpha, mode)` | 既存レイヤーへペースト |
| `bg(file, ...)` | 背景レイヤーへ読み込み |
| `cg(file, ...)` | CG レイヤーへ読み込み |
| `chara(layer, file, ...)` | 立ち絵レイヤーへ読み込み |
| `face.load(file, ...)` | フェイス画像 |
| `window.parts.load(slot, file, x, y)` | ウィンドウパーツ |
| `button.image(id, x, y, base, over)` | ボタン画像 |

## 解像度・サイズ

- 制限なし (GPU の最大テクスチャサイズに依存、通常 8192×8192)
- メモリ・VRAM 使用量とロード速度のバランスで適切なサイズを選択
- 大きすぎる画像はロードが遅くなるため、必要解像度に合わせる

## プラットフォーム別の備考

### Windows 版 (DxLib)

上記の全形式が利用可能。デフォルトで PNG を推奨。

### PSP 版

`.png` を `.gim` (PSP 専用画像形式) に置換して読み込まれます。

```cpp
CFile::strReplace(_filename, ".png", ".gim");
```

PSP 用ビルドでは PNG 画像を事前に GIM へ変換しておく必要があります。

### Android 版

DxLib Android 版が PNG / JPG を主にサポートします。

## ファイル配置の慣例

| 用途 | フォルダ | 例 |
|---|---|---|
| 背景 | `bg\` | `bg\\school.png` |
| CG (1 枚絵) | `cg\` | `cg\\ev_001.png` |
| 立ち絵 | `ch\` または `chara\` | `ch\\heroine.png` |
| ウィンドウ素材 | `window\` / `frame\` | `frame\\FRM_06.png` |
| ボタン | `btn\` / `button\` | `btn\\start.png` |
| メニュー | `menu\` | `menu\\save.png` |
| ダイアログ | `dialog\` | `dialog\\save.png` |
| エフェクト | `effect\` | `effect\\rain.png` |
| マスク | `mask\` | `mask\\circle.png` |
| サムネ | `thumbnail\` | `thumbnail\\cg001.png` |
