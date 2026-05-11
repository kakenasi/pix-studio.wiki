# メッセージウィンドウ XML

テキスト本文を表示するウィンドウのレイアウト・フォント・プロンプトアイコン・効果音を定義します。

**読み込み元**: `pix\messagewindow\jp\messagewindow.xml` 等
**実装**: `script/CAdvText.h::CAdvText(string xml)` (xml はルートタグ名)
**スクリプトから切替**: `window.load(name)` で `name` をルートタグ名として読み込む

## ルート要素 `<messagewindow>`

(ルートタグ名は読み込み時の引数で可変)

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | ウィンドウ X 座標 |
| `y` | int | ウィンドウ Y 座標 |
| `width` | int | テキスト領域幅 (既定 800) |
| `height` | int | テキスト領域高さ (既定 800) |
| `file` | string | ベース画像ファイル |

## `<facewindow>` — フェイスウィンドウ位置

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | フェイス画像 X オフセット |
| `y` | int | フェイス画像 Y オフセット |

## `<font>` — 本文フォント

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | テキスト描画 X 位置 |
| `y` | int | テキスト描画 Y 位置 |
| `width` | int | 描画領域幅 |
| `height` | int | 描画領域高さ |
| `size` | int | フォントサイズ |
| `weight` | int | フォントウェイト |
| `fontno` | int | フォントハンドル番号 (>0 で有効) |
| `file` | string | フォントファイル名 (`g_BaseFolder + file` で解決) |
| `name` | string (UTF-8) | フォント名 |
| `color` | `#RRGGBB` | 文字色 |
| `edgecolor` | `#RRGGBB` | 縁取り色 (任意) |
| `shadowcolor` | `#RRGGBB` | 影色 (任意) |

## `<prompt>` — 続行プロンプトアイコン

メッセージ送り待ち時に表示するアイコンです。

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | X 座標 |
| `y` | int | Y 座標 |
| `file` | string | プロンプト画像 |
| `effect` | string | `"blink"` / `"flipx"` / `"flipy"` / `"rotate"` |
| `positiontype` | int | 0=ウィンドウ基準, 1=文字末尾基準 |

## `<button><sound>` — 効果音

| 属性 | 型 | 説明 |
|---|---|---|
| `click` | string | クリック時 SE |
| `over` | string | マウスオーバー SE |
| `cancel` | string | キャンセル SE |

## サンプル

```xml
<messagewindow x="40" y="440" width="1200" height="280" file="window\base.png">
    <facewindow x="0" y="-200"/>
    <font x="80" y="500" width="1120" height="220"
          size="28" name="BIZ-UDPMincho"
          color="#FFFFFF" edgecolor="#000000" shadowcolor="#000000"/>
    <prompt x="1200" y="680" file="window\prompt.png" effect="blink" positiontype="0"/>
    <button>
        <sound click="se\click.ogg" over="se\over.ogg" cancel="se\cancel.ogg"/>
    </button>
</messagewindow>
```
