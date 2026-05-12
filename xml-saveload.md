# セーブロード XML (UI 色設定)

セーブ/ロード画面の色を定義します。基本構造は [UI スタイル XML](xml-imgui-style) と同じですが、本ページはセーブロード画面が個別に参照する色一覧を整理したものです。

**読み込み元**: コンフィグ用 XML (言語によって `\jp\` ↔ `\en\` が置換される)

## ルート `<config>`

```xml
<config>
    <background color="#1F1F1F" alpha="100"/>
    <text color="#FFFFFF" alpha="100"/>
    <!-- ... -->
</config>
```

## 色要素

各タグの属性は共通:

| 属性 | 型 | 説明 |
|---|---|---|
| `color` | `#RRGGBB` | 色 |
| `alpha` | int | 不透明度 (0〜100) |

利用される色要素:

- 基本: `background` / `text` / `textDesc` / `textDisabled` / `border` / `borderShadow`
- ウィンドウ: `windowBg` / `childBg` / `popupBg` / `textSelectedBg`
- フレーム: `frameBg` / `frameBgHovered` / `frameBgActive`
- タイトル: `titleBg` / `titleBgActive` / `titleBgCollapsed` / `menuBarBg`
- ボタン: `button` / `buttonHovered` / `buttonActive`
- セパレータ: `separator`
- スクロールバー: `scrollbarBg` / `scrollbarGrab` / `scrollbarGrabHovered` / `scrollbarGrabActive`
- リサイズ: `resizeGrip` / `resizeGripHovered` / `resizeGripActive`
- 閉じるボタン: `closeButton` / `closeButtonHovered` / `closeButtonActive`
- ヘッダ: `header` / `headerHovered` / `headerActive`

色を統一する場合は [UI スタイル XML](xml-imgui-style) と同一の値を流用できます。
