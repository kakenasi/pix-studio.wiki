# シーンリプレイ XML

シーンリプレイ (回想モード) 画面のレイアウトを定義します。

**実装**: `script/CSceneSystem2.cpp`
**読み込み元**: 既定 `system\scene\scene.xml` (`pix.xml` の `<scene file="..."/>` 参照)
**スクリプトから起動**: `scenereplay.open(label)`

## ルート `<scenemode>`

```xml
<scenemode x="100" y="100"
           stepx="260" stepy="160"
           column="4" row="3">

    <next x="1200" y="640" file="ui\next.png" over="ui\next_over.png" on="ui\next_on.png"/>
    <prev x="80" y="640" file="ui\prev.png" over="ui\prev_over.png" on="ui\prev_on.png"/>

    <thumbnail empty="ui\thumb_empty.png" folder="thumbnail\"/>
</scenemode>
```

## ルート要素属性

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | サムネ表示開始位置 |
| `stepx`, `stepy` | int | 1 枚毎の間隔 |
| `column` | int | 列数 |
| `row` | int | 行数 |

## ナビゲーションボタン

### `<next>` / `<prev>`

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 位置 |
| `file` | string | 通常時画像 |
| `over` | string | ホバー時画像 |
| `on` | string (任意) | 押下時画像 |

## サムネ

### `<thumbnail>`

| 属性 | 型 | 説明 |
|---|---|---|
| `empty` | string | 未開放時の空白画像 |
| `folder` | string | サムネディレクトリ |
