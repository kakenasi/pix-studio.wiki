# メッセージウィンドウ XML

テキスト本文を表示するウィンドウのレイアウト・フォント・プロンプトアイコン・効果音を定義します。

**読み込み元**: `pix\messagewindow\jp\messagewindow.xml` 等
**実装**: `script/CAdvText.h::CAdvText(string xml)` (xml はルートタグ名)
**スクリプトから切替**: `window.load(name)` で `name` をルートタグ名として読み込む

## 全体構成

![メッセージウィンドウ全体構成](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/messagewindow_sample.png)

メッセージウィンドウは、本文フォント (`<font>`)、続行プロンプト (`<prompt>`)、フェイス窓 (`<facewindow>`)、ベース画像 (`file` 属性)、効果音 (`<button><sound>`) で構成されます。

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

## デザインサンプル

メッセージウィンドウのベース画像 (`file` 属性) のデザイン例:

![ウィンドウデザイン例1](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/82a3a6da76ec317fbd77304ac16b74c9.png)
![ウィンドウデザイン例2](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/e321562a0d5a3a7bc256b37a82f4f2e4.png)
![ウィンドウデザイン例3](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/bcf6b517a6d907ae73aca9355995399e.png)
![ウィンドウデザイン例4](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/587f64c84f3dd9d97442bba5cd09f2c7.png)

長文用に自動拡張されるウィンドウ素材の例:

![長いウィンドウの素材例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/window.png)

続行プロンプトアイコンの例:

![プロンプト素材1](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/22ca6dc7471de8cf2636e0035d130d07.png)
![プロンプト素材2](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/308c2010a51336e6eb362de9589c43a7.png)

## XML サンプル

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
