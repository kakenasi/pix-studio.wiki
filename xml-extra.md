# エキストラ XML

エキストラメニュー画面 (ギャラリー、シーンリプレイ、サウンドルーム等の入口) を定義します。

**実装**: `config/CSystemExtra.cpp`
**読み込み元**: `pix\extra\extra.xml` (`pix.xml` の `<extra file="..."/>` 参照)
**スクリプトから起動**: `extra.open()`

## 構造

`<config>`、`<gallery>`、`<extra>` の 3 つのルートが混在します。

```xml
<extra>
    <text id="title">
        <jpn>エキストラ</jpn>
        <eng>Extra</eng>
    </text>
</extra>

<config>
    <sound over="se\over.ogg" click="se\click.ogg" cancel="se\cancel.ogg" ok="se\ok.ogg"/>
    <thumbnail width="240" height="135"/>
</config>

<gallery>
    <thumbnail folder="thumbnail\"/>
    <event folder="event\"/>
</gallery>
```

## `<config>` セクション

### `<sound>` — UI 効果音

| 属性 | 用途 |
|---|---|
| `over` | マウスオーバー |
| `click` | クリック |
| `cancel` | キャンセル |
| `ok` | OK 確定 |

### `<thumbnail>` — サムネサイズ

| 属性 | 型 | 説明 |
|---|---|---|
| `width` | int | サムネ幅 (既定 240) |
| `height` | int | サムネ高さ (既定 135) |

## `<gallery>` セクション

### `<thumbnail>` — サムネディレクトリ

| 属性 | 型 | 説明 |
|---|---|---|
| `folder` | string | サムネフォルダ (既定 `"thumbnail\\"`) |

### `<event>` — イベントディレクトリ

| 属性 | 型 | 説明 |
|---|---|---|
| `folder` | string | イベント用フォルダ |

## `<extra>` セクション

### `<text>` — 多言語テキスト辞書

```xml
<extra>
    <text id="someKey">
        <jpn>日本語</jpn>
        <eng>English</eng>
    </text>
</extra>
```

`id` 属性で索引し、`getDialogText` / `getText` 経由で取得します。
