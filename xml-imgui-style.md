# ImGui スタイル XML

ImGui ベースの UI (ダイアログ、システムコンフィグ等) の色とサイズを定義します。

**実装**: `config/CImguiStyle.cpp::Initialize(xml)`
**読み込み元**:
- `pix\dialog\style.xml`
- `pix\systemConfig\style.xml`

## ルート `<style>`

```xml
<style>
    <background color="#1F1F1F" alpha="100"/>
    <text color="#FFFFFF" alpha="100"/>
    <textDesc color="#CCCCCC" alpha="100"/>
    <textDisabled color="#666666" alpha="100"/>

    <border color="#444444" alpha="80"/>
    <borderShadow color="#000000" alpha="40"/>

    <windowBg color="#222222" alpha="95"/>
    <childBg color="#333333" alpha="100"/>
    <popupBg color="#222222" alpha="95"/>
    <menuBarBg color="#1A1A1A" alpha="100"/>

    <frameBg color="#3A3A3A" alpha="100"/>
    <frameBgHovered color="#4A4A4A" alpha="100"/>
    <frameBgActive color="#5A5A5A" alpha="100"/>

    <titleBg color="#222222" alpha="100"/>
    <titleBgActive color="#444444" alpha="100"/>
    <titleBgCollapsed color="#1A1A1A" alpha="50"/>

    <button color="#3A3A3A" alpha="100"/>
    <buttonHovered color="#4A4A4A" alpha="100"/>
    <buttonActive color="#5A5A5A" alpha="100"/>

    <scrollbarBg color="#1A1A1A" alpha="100"/>
    <scrollbarGrab color="#3A3A3A" alpha="100"/>
    <scrollbarGrabHovered color="#4A4A4A" alpha="100"/>
    <scrollbarGrabActive color="#5A5A5A" alpha="100"/>

    <checkMark color="#FFFFFF" alpha="100"/>
    <sliderGrab color="#3A3A3A" alpha="100"/>
    <sliderGrabActive color="#5A5A5A" alpha="100"/>

    <header color="#3A3A3A" alpha="100"/>
    <headerHovered color="#4A4A4A" alpha="100"/>
    <headerActive color="#5A5A5A" alpha="100"/>

    <separator color="#444444" alpha="100"/>
    <separatorHovered color="#666666" alpha="100"/>
    <separatorActive color="#888888" alpha="100"/>

    <resizeGrip color="#3A3A3A" alpha="100"/>
    <resizeGripHovered color="#4A4A4A" alpha="100"/>
    <resizeGripActive color="#5A5A5A" alpha="100"/>

    <closeButton color="#3A3A3A" alpha="100"/>
    <closeButtonHovered color="#4A4A4A" alpha="100"/>
    <closeButtonActive color="#5A5A5A" alpha="100"/>

    <plotLines color="#FFFFFF" alpha="100"/>
    <plotLinesHovered color="#FFCC00" alpha="100"/>
    <plotHistogram color="#FFFFFF" alpha="100"/>
    <plotHistogramHovered color="#FFCC00" alpha="100"/>

    <textSelectedBg color="#4A6A8A" alpha="80"/>
    <modalWindowDarkening color="#000000" alpha="60"/>
    <dragDropTarget color="#FFCC00" alpha="100"/>
    <navHighlight color="#FFCC00" alpha="100"/>

    <window paddingx="8" paddingy="8" rounding="4" border="1"/>
    <frame paddingx="4" paddingy="4" rounding="2" border="0"/>
    <item spacingx="8" spacingy="4" innerSpacingx="4" innerSpacingy="2"/>
    <indent spacing="20"/>
    <scroll barSize="14" rounding="4"/>
    <grab minSize="10" rounding="4"/>
    <popup border="1"/>
    <child border="1"/>
</style>
```

## 色要素 — 共通属性

| 属性 | 型 | 説明 |
|---|---|---|
| `color` | `#RRGGBB` | 色 |
| `alpha` | int | 不透明度 (0〜100) |

### 利用可能な色要素

- 基本: `background` / `text` / `textDesc` / `textDisabled` / `border` / `borderShadow`
- ウィンドウ系: `windowBg` / `childBg` / `popupBg` / `menuBarBg`
- フレーム系: `frameBg` / `frameBgHovered` / `frameBgActive`
- タイトル系: `titleBg` / `titleBgActive` / `titleBgCollapsed`
- ボタン系: `button` / `buttonHovered` / `buttonActive`
- スクロールバー系: `scrollbarBg` / `scrollbarGrab` / `scrollbarGrabHovered` / `scrollbarGrabActive`
- 入力系: `checkMark` / `sliderGrab` / `sliderGrabActive`
- ヘッダ系: `header` / `headerHovered` / `headerActive`
- セパレータ系: `separator` / `separatorHovered` / `separatorActive`
- リサイズ系: `resizeGrip` / `resizeGripHovered` / `resizeGripActive`
- 閉じるボタン系: `closeButton` / `closeButtonHovered` / `closeButtonActive`
- プロット系: `plotLines` / `plotLinesHovered` / `plotHistogram` / `plotHistogramHovered`
- 選択系: `textSelectedBg` / `modalWindowDarkening` / `dragDropTarget` / `navHighlight`

## 幾何要素

### `<window>` — ウィンドウ装飾

| 属性 | 型 | 説明 |
|---|---|---|
| `paddingx` | int | 横パディング |
| `paddingy` | int | 縦パディング |
| `rounding` | int | 角丸半径 |
| `border` | int | 枠線太さ |

### `<frame>` — フレーム装飾

`window` と同じ属性。

### `<item>` — アイテム間隔

| 属性 | 型 | 説明 |
|---|---|---|
| `spacingx` | int | 横間隔 |
| `spacingy` | int | 縦間隔 |
| `innerSpacingx` | int | 内側横間隔 |
| `innerSpacingy` | int | 内側縦間隔 |

### `<indent>`

| 属性 | 型 | 説明 |
|---|---|---|
| `spacing` | int | インデント幅 |

### `<scroll>` — スクロールバー

| 属性 | 型 | 説明 |
|---|---|---|
| `barSize` | int | バー太さ |
| `rounding` | int | 角丸 |

### `<grab>` — つまみ

| 属性 | 型 | 説明 |
|---|---|---|
| `minSize` | int | 最小サイズ |
| `rounding` | int | 角丸 |

### `<popup>` / `<child>` — ポップアップ・子ウィンドウ

| 属性 | 型 | 説明 |
|---|---|---|
| `border` | int | 枠線太さ |
